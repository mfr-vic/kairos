# Como executar

Os identificadores RF, RNF e RN citados aqui estão em [requirements.md](requirements.md), os TC em [testing.md](testing.md) e os ADR em [decisions/](decisions/README.md).

O roteiro abaixo roda tudo localmente: o backend em Docker no PC e o app em um celular Android na mesma rede Wi-Fi. Nada é hospedado na nuvem.

## 2.1 Pré-requisitos

| Item | Uso | Obrigatório |
|---|---|---|
| Docker Desktop (no Windows, com WSL 2) | Banco (PostGIS) e API | Sim |
| Git | Clonar o repositório | Sim (ou baixar o ZIP) |
| Node.js 24 (inclui o npm) | Importar os pontos de alagamento e executar o app pelo Expo Go | Só para esses dois casos |
| Celular Android na mesma rede do PC | Executar o app | Sim |
| Chaves gratuitas (SPTrans, TomTom, ARTESP) | Ônibus, trânsito e rotas, linhas 6 a 9 | Não (ver [2.9](#29-funcionamento-sem-chaves)) |

O projeto foi desenvolvido e testado em um PC Windows com Docker Desktop e em um celular com Android 12. Os comandos usam PowerShell; no macOS e no Linux, troque `Copy-Item` por `cp`.

## 2.2 Clonar e configurar o `.env`

```powershell
git clone https://github.com/mfr-vic/kairos
cd kairos
Copy-Item .env.example .env
```

O `.env` fica só no PC (está no `.gitignore`) e nunca vai para o app.

| Variável | Função | Se ficar vazia |
|---|---|---|
| `DB_PASSWORD` | Senha do PostgreSQL. Defina antes do primeiro `docker compose up`, pois o banco grava a senha ao criar o volume | Senha padrão pública `kairos-dev-123` |
| `DB_PORT`, `API_PORT` | Portas expostas no PC | 5432 e 3000 |
| `NODE_ENV`, `LOG_LEVEL` | Ambiente e nível de log | Padrões |
| `SPTRANS_TOKEN` | Olho Vivo (ônibus) | Ônibus `unavailable`; a API sobe normalmente |
| `TOMTOM_KEY` | Rotas de carro e a pé, trânsito ao vivo | Rota de carro pelo OSRM, sem trânsito e sem rota a pé |
| `ARTESP_KEY` | API Trilhos (linhas 4 a 9) | Linhas 6 a 9 ausentes; 4 e 5 vêm da página do Metrô |
| `OSRM_BASE_URL`, `NOMINATIM_BASE_URL` | Servidores próprios | Servidores públicos (≤ 1 req/s, User-Agent próprio) |
| `DEMO_MODE`, `DEMO_TOKEN` | Modo demonstração ([2.11](#211-modo-demonstração)) | Modo desligado |
| `HISTORICO_SEGREDO` | Segredo do HMAC que torna o trajeto irreversível no histórico (RF26, RNF14); use 32 ou mais caracteres aleatórios | Segredo aleatório a cada boot |
| `CACHE_PASSWORD`, `CACHE_PORT`, `API_CACHE_URL`, `CACHE_URL` | Perfil opcional `sd-avancado` ([2.12](#212-perfil-opcional-sd-avancado)) | Cache LRU em memória |

Credenciais ficam só no `.env` do backend. Variáveis `EXPO_PUBLIC_*` entram no bundle do app e nunca devem guardar chaves.

## 2.3 Subir o backend

```powershell
docker compose up -d --build
docker compose ps            # kairos-db deve ficar healthy e kairos-api Up
```

São dois containers: `db` (PostGIS 16-3.4, com as tabelas `flood_points`, `dataset_imports` e `briefing_log` criadas por `apps/api/database/init.sql`) e `api` (Fastify na porta 3000). Depois de um `--build`, a API leva de 1 a 3 minutos para responder bem, porque aquece as conexões com as fontes no boot.

```powershell
curl.exe http://localhost:3000/v1/health
curl.exe http://localhost:3000/v1/health/providers
```

## 2.4 Importar os pontos de alagamento

A imagem da API não inclui os scripts de banco. A importação roda no PC (Node 24), contra o banco exposto em `127.0.0.1:5432`, lendo o mesmo `.env`:

```powershell
npm install
npm run db:import-geosampa -w apps/api
```

O script aplica as migrations pendentes (`apps/api/database/migrations/001` a `004`; também há `npm run db:migrate -w apps/api`), baixa a camada `risco_ocorrencia_alagamento` do WFS do GeoSampa (292 pontos de 2026, conferidos em 10/10/2026), converte de EPSG:31983 para 4326 no PostGIS e registra o SHA-256 do conteúdo. É idempotente (RF20, TC11): se o conteúdo não mudou, nada é alterado. Sem a importação a API funciona, mas a dimensão de alagamento nunca encontra pontos próximos.

> O npm 12 bloqueia scripts de instalação fora da lista `allowScripts` do `package.json` da raiz. Se aparecer "install scripts blocked", rode `npm install-scripts ls`, leia o script e aprove com `npm install-scripts approve <pacote>`.

## 2.5 Liberar o PC na rede local

1. Descubra o IP do PC com `ipconfig` (endereço IPv4 do adaptador Wi-Fi, por exemplo `192.168.1.20`).
2. Marque a rede como Privada, pois o Windows bloqueia conexões de entrada em redes Públicas: `Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private` (PowerShell como administrador).
3. Libere a porta 3000 no firewall:
   ```powershell
   New-NetFirewallRule -DisplayName "Kairos API 3000" -Direction Inbound -Protocol TCP -LocalPort 3000 -Action Allow -Profile Private
   ```
4. No navegador do celular, abra `http://<IP-do-PC>:3000/v1/health`. Deve aparecer `{"status":"up",...}`.

Redes de faculdade e de empresa costumam isolar os aparelhos entre si. Nesse caso, use o hotspot do celular ou um roteador próprio.

## 2.6 Instalar o `.apk`

Baixe o `kairos.apk` na página de [Releases](https://github.com/mfr-vic/kairos/releases/latest), abra o arquivo no celular e permita a instalação de apps desconhecidos se o Android pedir.

## 2.7 Apontar o app para o seu PC

O `.apk` sai do build com o endereço da máquina de desenvolvimento. Ajuste no app:

1. Abra Sobre, depois "Estado das fontes", seção "Servidor da API".
2. Digite o endereço do PC com a porta (por exemplo `192.168.1.20:3000`).
3. Toque em "Testar conexão" e, se funcionar, em "Salvar".

## 2.8 Alternativa: Expo Go

Requer Node 24 no PC e o Expo Go (compatível com o SDK 57) no celular.

```powershell
npm install
npm run build                       # compila packages/contracts (o app importa o dist) e a API
```

Crie `apps/mobile/.env` com `EXPO_PUBLIC_API_URL=http://192.168.1.20:3000` e execute:

```powershell
npm run dev -w apps/mobile          # expo start --lan; escaneie o QR code com o Expo Go
```

O Metro também precisa ser alcançável pelo celular: permita o Node.js na rede Privada ou libere a porta 8081. No Expo Go do Android os lembretes de saída (RF25) não funcionam, porque o `expo-notifications` não carrega ali (SDK 53 ou superior), e o app oculta a função. No `.apk` eles funcionam.

## 2.9 Funcionamento sem chaves

| Configuração | Funciona | Fica de fora |
|---|---|---|
| Nenhuma chave | Clima e "tempo agora" (Open-Meteo), ar (CAMS), alagamento (GeoSampa no PostGIS, após [2.4](#24-importar-os-pontos-de-alagamento)), busca de endereço (Nominatim), rota de carro de reserva (OSRM), linhas 1, 2, 3, 4, 5 e 15 pela página "Direto do Metrô" | Ônibus, trânsito, rota a pé, linhas 6 a 9 |
| Sem `TOMTOM_KEY` | Rota de carro pelo OSRM | Dimensão `traffic` (`unavailable`), camada de trânsito e rota a pé. Trajetos com ônibus ficam no máximo com confiança MÉDIA (RN09) |
| Sem `SPTRANS_TOKEN` | Todo o resto | Busca de linhas e paradas e previsão de chegada |
| Sem `ARTESP_KEY` | Linhas 4 e 5 pela página do Metrô | Linhas 6 a 9 (ver [4.6](requirements.md#46-fora-do-escopo-e-limitações-de-cobertura)) |
| Modo demonstração | Todos os cenários simulados, sem nenhuma chave | Exige `DEMO_MODE=true` e algum valor em `DEMO_TOKEN` |

## 2.10 Como obter as chaves

Todas são gratuitas e não pedem cartão.

| Chave | Onde | Observações |
|---|---|---|
| `SPTRANS_TOKEN` | <https://www.sptrans.com.br/desenvolvedores/> | Cadastro de desenvolvedor e criação de um aplicativo para receber o token do Olho Vivo |
| `TOMTOM_KEY` | <https://developer.tomtom.com/> | Copie o valor completo da chave; um valor truncado resulta em 403 |
| `ARTESP_KEY` | <https://ccm.artesp.sp.gov.br/metroferroviario/api/docs/> | Aprovação manual (pode levar dias). Limite de 12 requisições por hora por credencial. Dados CC BY-NC 4.0 |

## 2.11 Modo demonstração

O modo demonstração substitui as fontes reais por provedores simulados com cenários nomeados, o que permite mostrar regras e falhas de forma reprodutível (RF19). Os dados simulados saem marcados como `simulado:<fonte>` e têm cache, circuit breaker e saúde separados dos reais.

1. No `.env`, defina `DEMO_MODE=true` e `DEMO_TOKEN` (de preferência com 32 ou mais caracteres aleatórios). Com `DEMO_MODE=true` e sem token, a API se recusa a subir.
2. Recrie a API: `docker compose up -d api`.
3. Liste e ative cenários (o cabeçalho `X-Demo-Token` é obrigatório):

```powershell
curl.exe -H "X-Demo-Token: SEU_TOKEN" http://localhost:3000/v1/demo/scenario
curl.exe -X POST -H "X-Demo-Token: SEU_TOKEN" -H "Content-Type: application/json" `
  -d '{\"cenario\":\"chuva-forte\"}' http://localhost:3000/v1/demo/scenario
```

4. Peça o briefing no app (deslize a tela para baixo para atualizar). Para voltar às fontes reais, ative `real`.

A rota responde 404 com o modo desligado, 401 sem token, 403 com token errado e 400 com nome de cenário inválido. O cenário vale para todos os briefings enquanto estiver ativo.

Resultados esperados para o trajeto de referência (ônibus 875A-10 e Linha 1), conferidos por teste. Em trajetos sem ônibus ou sem trilhos, os cenários dessas dimensões não têm efeito.

| Cenário | Simulação | Resultado esperado |
|---|---|---|
| `real` | Nenhuma | Fontes reais |
| `normal` | Tudo tranquilo | FAVORÁVEL, confiança ALTA |
| `chuva-forte` | 12 mm/h na próxima hora | AGUARDAR (RN01) |
| `chuva-moderada` | 5 mm/h | ATENÇÃO (RN02) |
| `alagamento` | 4 mm/h e pontos a 120 m e 260 m | AGUARDAR (RN03 e RN02) |
| `ar-ruim` | MP2,5 médio de 24 h = 62 µg/m³ | ATENÇÃO (RN05) |
| `onibus-demorado` | Próximo ônibus em 35 min | ATENÇÃO (RN07) |
| `trilho-paralisado` | Primeira linha do trajeto paralisada | AGUARDAR (RN06) |
| `trilho-intervalos` | "Maiores Intervalos" com explicação da operadora | ATENÇÃO (RN06) |
| `transito-intenso` | 10 min de atraso sobre 14 min livres | ATENÇÃO (RN09, com ônibus) |
| `sptrans-fora` | Olho Vivo com HTTP 503 | FAVORÁVEL, MÉDIA, ônibus `unavailable` (TC12) |
| `dados-obsoletos` | Clima de 30 min e ônibus de 1 min atrás | FAVORÁVEL, MÉDIA, clima e ônibus `stale` (TC15) |
| `resposta-invalida` | Clima sem campo obrigatório, ar com JSON malformado | FAVORÁVEL, BAIXA, os dois `unavailable` (TC14) |
| `clima-lento` | Clima responde após 10 s | FAVORÁVEL, BAIXA, clima `unavailable` pelo timeout de 3 s (TC13) |
| `tudo-fora` | Todas as fontes fora | INDETERMINADO, BAIXA (RN08) |

O catálogo está em `apps/api/src/modules/demo/cenarios.ts` e os provedores simulados em `apps/api/src/providers/simulated/`.

## 2.12 Perfil opcional `sd-avancado`

Demonstra um cache compartilhado entre processos (RF27, ADR 06): um container Valkey e um worker separado que mantém quentes as chaves de clima, ar, Metrô e alagamento. O worker não tem credenciais e nunca chama ARTESP, Olho Vivo, TomTom, OSRM nem Nominatim.

```powershell
docker compose --profile sd-avancado up -d --build cache worker
# no .env: API_CACHE_URL=redis://cache:6379
docker compose up -d api
```

Se o Valkey cair, a API volta sozinha ao LRU em memória. Fora do Docker (`npm run dev`), use `CACHE_URL=redis://127.0.0.1:6379`.

## 2.13 Problemas comuns

- **O celular não abre `/v1/health`.** Causas habituais: rede marcada como Pública, porta 3000 bloqueada, IP errado (ele muda com DHCP) ou rede que isola aparelhos. Teste primeiro no navegador do celular.
- **Briefing INDETERMINADO ou com tudo `unavailable` logo após subir.** A API ainda está aquecendo (as primeiras conexões chegaram a 31 s em 13/10/2026). Aguarde de 1 a 3 minutos.
- **Fontes excedendo o tempo limite com a máquina sobrecarregada.** Com testes, Expo, navegador e Docker em execução ao mesmo tempo, as fontes ultrapassam 3 s e o circuit breaker abre por 60 s. Evite builds e testes durante uma demonstração.
- **Docker Desktop sem resposta** (`docker info` não retorna e os testes de integração são pulados sem aviso). Feche o Docker Desktop, rode `wsl --shutdown`, reabra, espere o engine (cerca de 2 min), suba `docker compose up -d db`, aguarde `healthy` e rode `docker compose up -d api`.
- **`db` unhealthy após fechamento abrupto do Docker.** O PostgreSQL está se recuperando. Aguarde alguns minutos e rode `docker compose up -d api`.
- **Erro de senha do banco na importação.** O `DB_PASSWORD` mudou depois da criação do volume. Volte ao valor antigo ou recrie o banco com `docker compose down -v` (apaga os dados) e importe de novo.
- **Linhas 4 a 9 sem dados da ARTESP.** O orçamento é de 12 chamadas por hora por credencial, e cada boot da API gasta uma no aquecimento. A API se limita a 10 por hora e respeita o `Retry-After` do 429. Não reinicie a API em laço nem repita `apps/api/scripts/verificar-artesp.ts`.
- **TomTom 403.** Chave copiada truncada.
- **`.apk` instalado sem conexão com a API.** Confira o "Servidor da API" ([2.7](#27-apontar-o-app-para-o-seu-pc)). O `.apk` libera HTTP sem TLS para a rede local (`usesCleartextTraffic`).
- **A versão web (`expo start --web`) não consegue chamar a API.** A API não envia cabeçalhos CORS, e o app nativo não precisa deles.

## 2.14 Desenvolvimento, testes e build do `.apk`

```powershell
npm run dev                          # API local com recarga (lê o .env da raiz; banco em 127.0.0.1)
npm run build                        # contrato e API
docker compose up -d db              # os testes de integração do PostGIS são pulados sem o banco
npm test                             # contracts e API (Vitest) e app (Jest)
npm run test:coverage -w apps/api    # cobertura da API
npm run lint
npm run typecheck
```

Na suíte completa da raiz, um arquivo ocasional pode exceder o tempo limite por sobrecarga da máquina. Nesse caso, rode o pacote isoladamente para confirmar o resultado.

O `.apk` é gerado pelo EAS Build com o perfil `preview` de `apps/mobile/eas.json` (Node 24.21.0). Use uma conta Expo própria: execute `npx eas-cli login`, remova o `extra.eas.projectId` do `app.json` (que pertence à conta do autor), rode `npx eas-cli init` em `apps/mobile` e então `npx eas-cli build --platform android --profile preview`. O gancho `eas-build-post-install` compila `packages/contracts` no servidor de build, porque o `dist` não vai no upload. Antes de cada build, inspecione o pacote enviado (`eas build:inspect --stage archive`) para garantir que não há `.env` nem chaves; depois, descompacte o `.apk` e procure os valores do `.env` (TC25). O perfil `production` (AAB para loja) existe, mas só faz sentido com uma API pública.
