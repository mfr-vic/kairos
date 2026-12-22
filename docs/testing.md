# Testes

Os requisitos e as regras citados na coluna "Alvo" (RF, RNF, RN) estão em [requirements.md](requirements.md) e os ADR em [decisions/](decisions/README.md).

**Ferramentas (ADR 16).** Vitest em `packages/contracts` e `apps/api` (rotas com `fastify.inject`, sem abrir porta; adaptadores contra fixtures reais, sem rede); Jest (`jest-expo`) e React Native Testing Library no app. Os testes espelham o caminho do código em `test/` de cada pacote. Os de integração do PostGIS são pulados se o banco não estiver ativo.

## 5.1 Casos de teste

| ID | Alvo | Procedimento | Critério de aprovação | Cobertura |
|---|---|---|---|---|
| TC01 | RF01 | Novo trajeto com GPS na origem e destino por endereço | Coordenadas válidas, trajeto persistido | Testes do app |
| TC02 | RF01 | Buscar "Av. Paulista, 1000" | ≥ 1 resultado em ≤ 3 s | Testes da rota. Em teste ao vivo, a primeira busca após subir o container levou 4,4 s, acima do limite; as seguintes ficaram dentro dele |
| TC03 | RF02 | Buscar "875A", escolher sentido e parada | Códigos salvos no trajeto | Testes da API e do app |
| TC04 | RF03 | Abrir o seletor de trilhos | Só linhas com fonte (1, 2, 3, 4, 5, 15; mais 6 a 9 com chave) | Testes da API e do app |
| TC05 | RF04 | Fechar e reabrir o app; editar um trajeto; excluir um | Estado coerente | Testes do app |
| TC06 | RF05 a RF12 | Briefing de trajeto completo com fontes reais | Resposta válida no schema; tela renderiza | Conferido ao vivo ([benchmarks.md](benchmarks.md)) |
| TC07 | RN01 a RN08 | Um caso por regra e fronteiras (2,5/2,6 e 7,6/7,7 mm/h; 300 m; 50 µg/m³; 20 min) | 100 % aprovados | Testes unitários (RN09 tem testes próprios) |
| TC08 | RF13 | Todas `fresh`; uma `stale`; duas `unavailable`; clima `unavailable` | ALTA, MÉDIA, BAIXA, BAIXA | Testes unitários |
| TC09 | RF14 | Séries horárias sintéticas | Janela correta ou `null` | Testes unitários |
| TC10 | RF10 | Trajeto a < 300 m de um ponto conhecido e outro a > 300 m | Motivo presente ou ausente; distância ±10 m do PostGIS | Integração com PostGIS |
| TC11 | RF20 | Importar duas vezes | Contagem igual à fonte, sem duplicação, índice GiST | Integração; 292 pontos; reimportação de 13/10/2026 com o mesmo hash, sem alterações |
| TC12 | RF15, RNF02 | Cenário `sptrans-fora` | 200; ônibus `unavailable`; confiança ≤ MÉDIA | Ponta a ponta |
| TC13 | RF15, RNF01 | Clima com 10 s de atraso | Resposta em ≤ 4 s; clima `unavailable` ou `stale` | Ponta a ponta |
| TC14 | RF15, RNF10 | JSON malformado e campo ausente | Dimensão `unavailable`; log de validação; sem 5xx | Ponta a ponta |
| TC15 | RF12, RF13 | Cenário `dados-obsoletos` | `stale`; confiança MÉDIA | Ponta a ponta |
| TC16 | RF16 | Dois briefings iguais em 10 s | Segundo sem chamada externa (miss, depois hit) | Ponta a ponta |
| TC17 | RF16, RNF03 | 50 briefings em 1 h simulada (relógio simulado) | ARTESP chamada ≤ 12 vezes | Testes do limitador |
| TC18 | RF15 | Fonte simulada sempre falhando, 5 briefings | Breaker abre após o 3º; 3 chamadas | Ponta a ponta |
| TC19 | RF17 | API parada; reabrir o briefing | Último briefing com aviso, sem travar | Testes do app |
| TC20 | RF17 | Modo avião | Idem | Testes do app |
| TC21 | RNF10 | `POST /v1/briefings` com lat = 200 e sem destino | 400 `application/problem+json` (RFC 9457) | Testes com `inject`; conferido também no container (10/10/2026) |
| TC22 | RF01 | Salvar sem destino ou com nome vazio | Não salva; mensagem em pt-BR | Testes do app |
| TC23 | RF18 | Uma fonte em falha; abrir Provedores | Fonte indisponível, com último sucesso | Tela implementada; sem execução formal registrada |
| TC24 | RF19 | Ativar cada cenário; depois `DEMO_MODE=false` | Veredito conforme o cenário; 404 com o modo desligado | Testes dos cenários e das rotas |
| TC25 | RNF04 | Descompactar o `.apk` e procurar os segredos | 0 ocorrências | 0 ocorrências (14/10/2026) |
| TC26 | RNF05 | `eas build -p android --profile preview` | `.apk` válido | Build concluído (14/10/2026) |
| TC27 | RNF05 | Instalar o `.apk` e executar o TC06 | Fluxo completo sem erro | Fluxo completo no celular (15/10/2026) |
| TC28 | RNF06 | `docker compose up` e `docker stats` | RAM total ≤ 2 GB | 127 MiB (14/10/2026) |
| TC29 | RF24 | (a) OSRM real; (b) OSRM bloqueado | (a) `osrm`; (b) `linha-reta` e 200 | Testes do serviço de geometria |
| TC30 | RNF11 | Abrir "Sobre" e o rodapé do briefing | Todas as atribuições | Testes do app |
| TC31 | RNF01 | 30 briefings com cache quente na rede local | p95 ≤ 1 s | p95 = 387 ms (14/10/2026, `apps/api/scripts/medir-latencia.ts`) |

## 5.2 Resultados medidos

| Data | Medição | Resultado |
|---|---|---|
| 13/10/2026 | Briefing com L2 e L8 e chave ARTESP | ATENÇÃO/ALTA, `rail` = `artesp+metro-sp` com o detalhe da L8 |
| 13/10/2026 | Contraste de cores (AA) | Todos os pares ≥ 4,5:1, exceto a bolinha da Linha 3 (4,02:1), sempre acompanhada do nome |
| 14/10/2026 | Cobertura da API (`npm run test:coverage -w apps/api`) | 98,4 % (`rules` 100 %; `providers` de 95 % a 100 %) |
| 14/10/2026 | Suítes na versão final | contracts: 19 testes; API: 564 testes (mais 1 pulado sem Valkey); app: 120 suítes e 625 testes; build, lint, typecheck e `expo-doctor` (21/21) sem erros |
| 14/10/2026 | Reprodução a partir de cópia limpa (`.env.example` sem chaves, banco novo) | Compose ok; importação de 292 pontos, idempotente; briefing FAVORÁVEL/BAIXA com tempo, ar, alagamento e Metrô `fresh` |
| 14/10/2026 | Build EAS do `.apk` final (`kairos.apk`, versionCode 2) | Concluído; 100,1 MB (4 ABIs), bundle JS de 3,8 MB |
| 14/10/2026 | TC25 no `.apk` final | 1.296 arquivos varridos contra 7 segredos do `.env`: 0 ocorrências |
| 15/10/2026 | TC27 no celular (`.apk` final) | Fluxo completo funcionando |

As medições de latência, partida a frio e memória estão em [benchmarks.md](benchmarks.md).

## Integração contínua

O workflow [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) roda a cada push na `main` e a cada pull request, em quatro jobs:

| Job | O que executa |
|---|---|
| Lint, typecheck e build | `npm ci`, `npm run build` (contrato e API), `npm run lint` e `npm run typecheck` nos três pacotes |
| Testes do contrato | `npm test -w packages/contracts` |
| Testes da API e cobertura | Sobe `db` (PostGIS) e `cache` (Valkey) pelo `docker-compose.yml` do repositório, aplica as migrations, importa os pontos do GeoSampa e roda `npm run test:coverage -w apps/api`, incluindo os testes de integração. O resumo da cobertura aparece na página da execução e o relatório HTML fica como artefato |
| Testes do app | `npm test -w apps/mobile` (Jest) |

O job da API falha se a cobertura de linhas ficar abaixo de 70 % (RNF12). A importação do GeoSampa depende do WFS da prefeitura: se ele estiver fora do ar, o passo registra um aviso e os testes TC10 e TC11 são pulados, como acontece em uma máquina sem o banco.
