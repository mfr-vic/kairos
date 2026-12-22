# Arquitetura

Os identificadores RF, RNF e RN citados aqui estão em [requirements.md](requirements.md), os TC em [testing.md](testing.md) e os ADR em [decisions/](decisions/README.md).

## 3.1 Por que é um sistema distribuído

- **Componentes autônomos em máquinas diferentes:** celular, PC (API e banco em containers) e sete serviços externos de organizações distintas.
- **Comunicação só por mensagens:** HTTP/JSON. Nenhum componente acessa a memória de outro.
- **Falhas parciais e independentes:** a queda de uma fonte não derruba o briefing (RF15).
- **Sem relógio nem estado globais:** cada observação carrega seu carimbo de tempo, e o sistema raciocina sobre recência (RF12, RF13). A consistência fraca ou eventual é assumida explicitamente.
- **Transparência:** o app não sabe quantas fontes existem, onde estão nem como falham.
- **Concorrência:** as consultas de um briefing rodam em paralelo, com prazo global.

## 3.2 Componentes

```mermaid
flowchart TB
  subgraph Celular["Celular Android"]
    APP["App Καιρός (Expo)<br/>Expo Router · TanStack Query<br/>AsyncStorage: trajetos + último briefing"]
  end
  subgraph PC["PC (Docker)"]
    API["API Καιρός (Fastify, Node 24)<br/>BriefingService · ProviderRunner<br/>Regras / Confiança / Janela (funções puras)"]
    DB[("PostgreSQL + PostGIS<br/>flood_points · briefing_log")]
    VK[("Valkey (opcional)")]
    WK["Worker (opcional)"]
  end
  subgraph Fontes["Fontes externas (HTTPS)"]
    OM["Open-Meteo<br/>clima e ar (CAMS)"]
    SP["SPTrans Olho Vivo<br/>ônibus"]
    AR["ARTESP API Trilhos<br/>linhas 4 a 9"]
    MT["Direto do Metrô (HTML)<br/>linhas 1, 2, 3, 15 (+4, 5)"]
    TT["TomTom<br/>rotas e trânsito"]
    OS["OSRM / Nominatim<br/>rota de reserva, endereços"]
  end
  GS["GeoSampa WFS<br/>(carga em lote)"]
  APP -- "HTTP/JSON /v1 (Wi-Fi local)" --> API
  API --> DB
  API -. "perfil sd-avancado" .-> VK
  WK -.-> VK
  WK -.-> OM & MT & DB
  API --> OM & SP & AR & MT & TT & OS
  GS -- "npm run db:import-geosampa" --> DB
```

| Componente | Responsabilidade | Depende de |
|---|---|---|
| App | Cadastro e armazenamento local de trajetos, chamada à API, exibição, cache offline | API, `contracts` |
| `packages/contracts` | Schemas Zod e tipos compartilhados por app e API | Nenhum |
| BriefingService | Orquestração, prazo global, composição dos trilhos, montagem da resposta | Adaptadores, regras, FloodRisk, cache |
| Adaptadores de provedor | Chamar a fonte, validar, normalizar no envelope, mapear erros | Cliente HTTP, CachePort, CircuitBreaker |
| Regras, Confiança e Janela | Funções puras com `agora` explícito (RN01 a RN09, C1 a C3, janela) | `contracts` |
| FloodRiskService | `ST_DWithin` entre a geometria do trajeto e os pontos | PostGIS |
| RouteGeometryService | TomTom (com chave), depois OSRM, depois linha reta (esta só para o raio de alagamento, nunca exibida); nunca lança exceção | Adaptadores TomTom e OSRM, cache |
| CachePort | `get`, `set` com TTL e `getStale` | LRU em memória ou Valkey |
| Demo | Troca os adaptadores reais pelos simulados conforme o cenário, por requisição | Adaptadores simulados |

## 3.3 Fluxo de um briefing

```mermaid
sequenceDiagram
  participant App
  participant API as API (BriefingService)
  participant R as ProviderRunner (por fonte)
  participant F as Fonte externa
  App->>API: POST /v1/briefings (trajeto)
  API->>API: valida com Zod (400 problem+json se inválido)
  API->>API: geometria do trajeto (TomTom, OSRM, linha reta)
  par fan-out (Promise.allSettled, prazo global 4 s)
    API->>R: clima, ar, ônibus, trilhos, trânsito, alagamento
    R->>R: cache LRU (fresh? devolve)
    R->>R: circuit breaker aberto? usa cache vencido
    R->>R: limite de taxa
    R->>F: requisição (timeout 3 s)
    F-->>R: resposta
    R->>R: valida com Zod, gera Observation {fresh|stale|unavailable}
  end
  API->>API: RN01-RN09 (veredito), C1-C3 (confiança), janela meteorológica
  API-->>App: 200 briefing (sempre, mesmo com fontes fora)
  App->>App: valida no mesmo contrato e persiste o último briefing
```

Cada fonte passa pelo mesmo `ProviderRunner` (um por processo da API): cache LRU, circuit breaker, limitador de taxa, timeout, validação Zod e, por fim, uma `Observation` com `source`, `observedAt`, `fetchedAt`, `ttlSeconds`, `status` e, quando `unavailable`, um `motivo` obrigatório.

## 3.4 API (contrato v1)

| Rota | Uso | RF |
|---|---|---|
| `POST /v1/briefings` | Briefing de um trajeto | RF05 |
| `GET /v1/geocode?q=` | Busca de endereço (Nominatim), só ao confirmar, sem autocomplete | RF01 |
| `GET /v1/transit/bus/lines?q=` e `GET /v1/transit/bus/stops?lineCode=` | Linhas e paradas (Olho Vivo) | RF02 |
| `GET /v1/transit/rail/lines` | Linhas de trilho com fonte configurada | RF03 |
| `GET /v1/weather?lat=&lon=` | Clima para o widget "tempo agora" (mesmo cache do briefing; fonte fora devolve `unavailable`, nunca 500) | RF06 |
| `GET /v1/rota?de=lat,lon&para=lat,lon&modo=a-pe\|carro` | Rota real para o mapa (TomTom; `carro` cai para o OSRM). 400 em validação, 503 sem rota, nunca linha reta | RF24 |
| `GET /v1/mapa/transito/{z}/{x}/{y}.png` | Tiles de fluxo de trânsito da TomTom via proxy (a chave fica no servidor); zoom 10 a 18, só a área de SP; 503 sem chave ou cota | RF22 |
| `GET /v1/mapa/camadas` | Pontos de alagamento (PostGIS) e grade de chuva e temperatura (Open-Meteo, 12 regiões); camada fora vira `unavailable` | RF23 |
| `GET /v1/health` e `GET /v1/health/providers` | Liveness e estado por fonte: status, última latência, último sucesso, `requestCount`, `successCount`, `avgLatencyMs` (só chamadas reais à fonte desde o boot) | RF18 |
| `GET /v1/reports/summary` | Vereditos por dia e disponibilidade por provedor | RF26 |
| `GET` e `POST /v1/demo/scenario` | Modo demonstração (`DEMO_MODE=true` e `X-Demo-Token`) | RF19 |

Exemplos validados de requisição e resposta estão em `packages/contracts/examples/`. Os erros seguem o RFC 9457 (`application/problem+json`):

```json
{ "type": "…/validation", "title": "Entrada inválida", "status": 400,
  "detail": "trajeto.origem.lat fora do intervalo", "instance": "/v1/briefings" }
```

No app, respostas 4xx e 5xx viram mensagens em pt-BR a partir do `title`.

## 3.5 Falhas, TTL e limites

TTL (*time to live*) é o tempo em que um dado em cache é considerado atual. O cache LRU descarta primeiro o item menos usado recentemente. A tabela resume o TTL, o timeout e o limite de uso de cada fonte.

| Fonte | TTL | Timeout | Limite respeitado |
|---|---|---|---|
| Open-Meteo clima | 15 min | 3 s | Plano não comercial (< 10 mil chamadas/dia) |
| Open-Meteo ar | 60 min | 3 s | Idem |
| Olho Vivo previsão | 30 s | 3 s | Nova autenticação uma vez ao receber 401 |
| Olho Vivo linhas e paradas | 24 h | 3 s | Nenhum |
| ARTESP (linhas 4 a 9) | 6 min; uma chamada serve todas as linhas | 3 s | ≤ 10 req/h (o limite da credencial é 12); bloqueio pelo `Retry-After` do 429; sem renovação antecipada, que levaria a 12,5 req/h; 1 chamada de aquecimento por boot |
| Página Direto do Metrô | 5 min; uma consulta serve todas as linhas | 3 s | Nenhum |
| TomTom rotas | Carro 5 min; a pé 1 dia (par arredondado a cerca de 11 m) | 3 s | ≤ 600/24 h e 4/s; 429 bloqueia até o `Retry-After` |
| TomTom tiles de trânsito | 2 min (LRU próprio, 300 tiles) | 3 s | ≤ 6.000/24 h e 8/s; zoom 10 a 18, área de SP |
| OSRM (reserva de carro) | 7 dias por par origem/destino | 3 s | ≤ 1 req/s (fila serial) |
| Nominatim | 30 dias | 3 s | ≤ 1 req/s (fila serial), User-Agent próprio |
| GeoSampa no PostGIS | 24 h | 3 s | Consulta local via runner (banco fora vira `unavailable`) |

As cotas da TomTom são contadas em memória e zeram a cada boot.

**Prazo e isolamento de falhas**
- O prazo global do briefing é de 4 s. O que não respondeu vira `unavailable`, ou `stale` se houver cache vencido.
- O circuit breaker abre após 3 falhas seguidas, fica aberto por 60 s e então faz uma tentativa meio-aberta. Aberto, a dimensão sai direto do cache vencido.
- Uma resposta externa inválida (falha no schema) conta como falha, vai ao log com o trecho inválido e deixa a dimensão `unavailable`.

**Conexões frias.** Medições no container em 13/10/2026 mostraram que a primeira conexão com a Open-Meteo e com a página do Metrô chegava a 31 s, e que o Node 24 reservava só 250 ms por endereço na escolha entre IPv6 e IPv4 (o container não tem IPv6). As correções ficam em `apps/api/src/infrastructure/`:

1. `network.ts` concede 1 s por endereço na escolha de família.
2. `warm-up.ts` faz uma consulta por fonte no boot, com prazo de 15 s, sem bloquear a inicialização.
3. `refresh-ahead.ts` implementa renovação antecipada (variante de *stale-while-revalidate*) para clima, ar, Metrô e alagamento. Mantém até 50 chaves recentes, esquecidas após 6 h sem pedido, e varre a cada 30 s renovando a partir de 80 % do TTL, com prazo de fundo de 15 s fora do prazo do briefing. Não duplica renovações, respeita breaker e limitadores, e uma falha não apaga o cache bom. Custo aproximado: 5 chamadas/h por chave de clima, 1,25/h de ar e 15/h do Metrô. Fica desligada nos testes.

**Hora observada (`observedAt`).** A idade é contada de modo que um dado recém-buscado não nasça `stale`:
- Open-Meteo: fim do intervalo de `current` (900 s no clima, 3.600 s no ar), limitado ao instante atual.
- Olho Vivo: o campo `hr` traz só HH:MM, então vale o fim do minuto informado, limitado ao instante atual.
- ARTESP: `meta.timestamp` mais 5 min (fim do retrato servido), limitado ao instante atual. O `status.atualizado_em` é a hora da última mudança e deixaria toda linha normal como `stale`. Numa chamada medida, o `meta.timestamp` veio 193 s antes da resposta.
- Página do Metrô: hora da leitura bem-sucedida.

**Composição dos trilhos.** Com chave, as linhas 4 a 9 vêm da ARTESP e 1, 2, 3 e 15 da página do Metrô, em paralelo. Se a ARTESP vier sem dado, 4 e 5 caem para a página. A resposta traz uma única observação `rail`, com `fonte` e `detalhe` por linha. O `source` é `artesp`, `metro-sp` ou `artesp+metro-sp`, e o `status` é o pior entre as fontes com dado. Uma fonte que falhou sem resgate é citada no `motivo`.

**No app.** Sem conexão, o app mostra o último briefing persistido (guardado por 7 dias) e refaz a consulta quando a rede volta ou o app retorna ao primeiro plano.

## 3.6 Persistência e sincronização

- **Aparelho (AsyncStorage):** trajetos (`kairos:trajetos:v1`), último briefing por trajeto (cache persistido do TanStack Query, `kairos:query-cache:v1`), uso dos trajetos para ordenação (`kairos:uso-trajetos:v1`) e tema (`kairos:tema:v1`). Nada disso vai para o servidor.
- **PostGIS:**
  - `flood_points(id, source_id UNIQUE, occurred_on, address, geom geometry(Point,4326))`, com índice GiST (e índice por `geography`, migration 003);
  - `dataset_imports(id, source, file_hash, rows, imported_at)`, que garante a idempotência da importação;
  - `briefing_log(id, created_at, route_hash, verdict, confidence, provider_status jsonb, latency_ms)`, histórico do RF26, com índice por data (migration 004). O modo demonstração não grava.
- **Distância:** `ST_DWithin(geom::geography, :rota::geography, 300)`, em metros reais.
- **Sincronização:** não há estado de usuário no servidor. A sincronização é a revalidação temporal: o app usa `staleTime` de 60 s e refaz a consulta ao reconectar ou voltar ao primeiro plano, enquanto o servidor revalida por TTL.

## 3.7 Autenticação

Não há login de usuário (fora do escopo; ver RNF14). As credenciais das fontes ficam só no servidor e o app não recebe nenhuma chave. O endpoint de demonstração exige `DEMO_MODE=true` e o cabeçalho `X-Demo-Token`, comparado em tempo constante e nunca registrado em log.

## 3.8 Conceitos de Sistemas Distribuídos no código

| Conceito | Como aparece | Onde |
|---|---|---|
| Heterogeneidade e transparência de acesso | JSON (Open-Meteo, SPTrans, ARTESP, TomTom), HTML (Direto do Metrô) e SQL (GeoSampa no PostGIS) viram a mesma `Observation` tipada | `apps/api/src/providers/*`, `packages/contracts` |
| Concorrência com prazo | Fan-out em paralelo (`Promise.allSettled`), prazo global de 4 s e 3 s por fonte | `modules/briefing/briefing.service.ts` |
| Falha parcial e degradação controlada | Cada dimensão sai `fresh`, `stale` (até 3 vezes o TTL) ou `unavailable` com motivo; a confiança cai e o veredito sai mesmo assim | `infrastructure/provider-runner.ts` |
| Isolamento de falhas | Circuit breaker por fonte | `infrastructure/circuit-breaker.ts` |
| Replicação e frescor | Cache com TTL por fonte, renovação antecipada a 80 % e aquecimento no boot | `infrastructure/refresh-ahead.ts`, `warm-up.ts` |
| Redundância | ARTESP fora: linhas 4 e 5 pela página do Metrô. TomTom fora: OSRM | `modules/briefing/`, `modules/routing/` |
| Controle de carga | Só o servidor fala com as fontes (ARTESP ≤ 10 req/h, OSRM e Nominatim ≤ 1 req/s, cotas da TomTom), mesmo com muitos celulares | `infrastructure/rate-limiter.ts` |
| Cache compartilhado entre processos | Valkey e worker (perfil `sd-avancado`) | `infrastructure/cache/valkey-cache.ts`, `worker.ts` |
| Contrato entre nós | App e API validam com os mesmos schemas Zod, com versão em `CONTRACT_VERSION` | `packages/contracts` |
| Operação desconectada | Último briefing persistido e revalidação ao reconectar | `apps/mobile/src/shared/api/persister.ts`, `network.ts` |
| Idempotência | Importação do GeoSampa por SHA-256 do conteúdo e upsert por `source_id` | `apps/api/database/scripts/import-geosampa.ts` |
| Injeção de falhas | Modo demonstração com cenários nomeados | `modules/demo/cenarios.ts` |
| Observabilidade nas duas pontas | Servidor: log JSON por requisição e contadores por fonte. App: registro das últimas 50 chamadas (rota sem query string, status, latência, tamanho, dimensões degradadas) | `modules/health/`, `apps/mobile/src/shared/api/registro.ts` |

A tela "Como o Καιρός funciona" lê esses números ao vivo.

## 3.9 Contrato e versionamento

`packages/contracts` exporta os schemas Zod (envelope `Observation`, briefing, geo, erros, rotas) e a constante `CONTRACT_VERSION`, hoje em `1.6.0`. Todas as mudanças desde a primeira versão foram aditivas (campos novos, obrigatórios mas *nullable* quando a fonte pode não ter o valor), então só a versão menor subiu.

| Versão | Mudança |
|---|---|
| 1.1.0 | Clima: `atual.ventoKmH` e `sol {nascer, por}` |
| 1.2.0 | Clima: `codigoTempo` (WMO), `sensacaoC`, `umidadePct`, `uv`, `hoje` (máx. e mín.); `ProviderHealth.requestCount`, `successCount`, `avgLatencyMs` |
| 1.3.0 | Trilhos: `fonte` e `detalhe` (explicação da operadora) por linha |
| 1.4.0 | `GET /v1/mapa/camadas` |
| 1.5.0 | Dimensão `traffic` (distância, tempo livre e atual, atraso, nível, trechos lentos) e regra RN09 |
| 1.6.0 | `GET /v1/reports/summary` |

O schema de motivo aceita identificadores de regra de `RN01` a `RN19` (as posições após RN09 ficam reservadas) e rejeita `RN20` em diante. O estado `unavailable` sempre exige `motivo`.

## 8. Estrutura do código e convenções

```
kairos/
├── packages/contracts/   schemas Zod compartilhados (envelope, briefing, geo, erros, api) e exemplos validados
├── apps/api/
│   ├── src/infrastructure/   http-client, cache (LRU/Valkey), circuit breaker, rate limiters, ProviderRunner,
│   │                         refresh-ahead, warm-up, network
│   ├── src/providers/        um adaptador por fonte (weather, air-quality, transit, rail, routing, traffic,
│   │                         geocode, flood) e simulated/
│   ├── src/modules/          briefing, rules (RN01 a RN09, confiança, janela), transit, geocode, weather, rota,
│   │                         routing, mapa, flood-risk, health, reports, demo
│   ├── src/worker.ts         worker do perfil sd-avancado (RF27)
│   ├── database/             init.sql, migrations/ e scripts (migrate, import-geosampa)
│   ├── scripts/              conferências reais contra as fontes (verificar-*.ts) e medir-latencia.ts
│   └── test/                 espelha src/ (Vitest)
├── apps/mobile/
│   ├── src/app/              rotas (Expo Router): abas Trajetos, Alertas, Mapa, Sobre; briefing; cadastro; provedores
│   ├── src/features/         trajetos, briefing, tempo, alertas, map, itinerario, atalhos, notificacoes,
│   │                         provedores, relatorio, registro, sobre
│   ├── src/components/       primitivos visuais (ícone, botão, linhas, selos de linha, estados)
│   ├── src/theme/            tokens (cores, tipografia, espaçamento, movimento) e tema persistido
│   ├── src/shared/           cliente HTTP tipado, persister, estado de rede, navegação, háptica, textos
│   ├── src/config/           endereço da API (padrão do build ou o configurado no app)
│   ├── src/hooks/            esquema de cores do sistema (claro/escuro)
│   ├── assets/brand/         marca (sandalia-alada.svg e PNGs gerados por scripts/gerar-marca.mjs)
│   └── test/                 espelha src/ (Jest e Testing Library)
├── spikes/                   provas de acesso a cada fonte, com fixtures reais
└── docker-compose.yml        db (PostGIS), api; perfil sd-avancado: cache (Valkey) e worker
```

A lógica pura fica em `modules/rules/` e nas funções `mapear*` dos adaptadores, sem rede e sem tela. A rede fica no `ProviderRunner`, e as telas apenas compõem.

**Convenções**
- Arquivos e pastas em kebab-case, com o nome igual ao export principal (`BriefingView` em `briefing-view.tsx`). Exceções: arquivos especiais do Expo Router (`_layout.tsx`, `[id]`, `(tabs)`) e migrations (`NNN_descricao.sql`).
- O papel do arquivo vai no sufixo: `.service.ts`, `.adapter.ts`, `.routes.ts`, `.port.ts`, `.sql.ts`.
- O domínio usa pt-BR, como no contrato (`trajeto`, `briefing`, `veredito`), e os termos técnicos ficam em inglês (`infrastructure`, `cache`, `circuit-breaker`). As rotas do app são em pt-BR, e as pastas de feature levam o nome da rota.
- Os testes espelham o caminho do código em `test/` do pacote (`src/modules/rules/verdict.ts` corresponde a `test/modules/rules/verdict.test.ts`; integração usa `.integration.test.ts`). Nunca ficam em `apps/mobile/src/app/`, onde todo arquivo vira rota.
- Todo módulo ou componente novo entra com testes, e toda correção de defeito entra com um teste que reproduz o defeito.
- Imports ESM com extensão `.js`; TypeScript `~6.0` em todos os pacotes; Node 24. No app, instale dependências com `npx expo install`. Tokens visuais ficam só em `apps/mobile/src/theme/` e ícones só passam por `components/icon.tsx`.
- Os commits citam o ID da tarefa ou do requisito (por exemplo T16, RF15). Os comentários do código fazem o mesmo, referenciando as tarefas T00 a T39 do plano de projeto. Antes de commitar, rode `npm run build` e `npm test`.
