# Καιρός

[![CI](https://github.com/mfr-vic/kairos/actions/workflows/ci.yml/badge.svg)](https://github.com/mfr-vic/kairos/actions/workflows/ci.yml)

Aplicativo Android para quem se desloca em São Paulo e quer saber se sai agora ou espera. Para cada trajeto cadastrado, um backend próprio consulta em paralelo clima, qualidade do ar, ônibus, Metrô e trens, trânsito e pontos históricos de alagamento, e devolve um veredito com os motivos, a fonte e a idade de cada dado.

*Kairós* (καιρός) é "momento oportuno" em grego. O projeto é a atividade prática da disciplina de Sistemas Distribuídos e foi desenvolvido por Victor Ribeiro.

## Demonstração

[![Vídeo de demonstração do Καιρός no YouTube](https://img.youtube.com/vi/3u-hWAqDQU4/hqdefault.jpg)](https://youtu.be/3u-hWAqDQU4)

O vídeo está no [YouTube](https://youtu.be/3u-hWAqDQU4) e o `.apk` na página de [Releases](https://github.com/mfr-vic/kairos/releases/latest).

## O problema

Quem se desloca em São Paulo consulta separadamente previsão do tempo, qualidade do ar, ônibus, Metrô, trem e risco de alagamento. Cada provedor atualiza em ritmo próprio e tem confiabilidade diferente, e a pessoa precisa cruzar tudo isso à mão para decidir se sai ou espera.

O público-alvo são pessoas com deslocamentos recorrentes de transporte público, como o caminho entre casa e faculdade ou trabalho.

## A solução

O app guarda os trajetos no aparelho (origem, destino, linhas de ônibus e de trilhos) e pede um briefing à API. A resposta traz:

- um veredito: Favorável, Atenção, Aguardar ou Indeterminado;
- os motivos, cada um ligado a uma regra explícita. Chuva acima de 7,6 mm/h nas próximas 2 h, por exemplo, resulta em Aguardar;
- a melhor janela meteorológica nas próximas 6 h;
- um nível de confiança, que cai quando alguma fonte está desatualizada ou fora do ar;
- a fonte, o horário da observação e o estado (`fresh`, `stale` ou `unavailable`) de cada dado.

Quando uma fonte falha ou demora, o briefing sai com as dimensões que responderam, e a que faltou aparece como indisponível, com o motivo. Sem conexão com a API, o app mostra o último briefing salvo e avisa há quantos minutos ele está desatualizado.

O app também tem abas de alertas e de mapa (Leaflet com OpenStreetMap e camadas de alagamento, chuva, temperatura e trânsito) e telas que mostram ao vivo o estado das fontes e o registro de requisições. Cada tela está descrita em [docs/requirements.md](docs/requirements.md#12-telas).

## Screenshots

| Trajetos | Briefing: Atenção | Briefing: Aguardar | Briefing: Indeterminado |
|---|---|---|---|
| <img src="docs/screenshots/trajetos.jpg" width="200" alt="Aba Trajetos com o veredito Favorável e a lista do que fazer agora"> | <img src="docs/screenshots/briefing-atencao.jpg" width="200" alt="Briefing com veredito Atenção por qualidade do ar ruim"> | <img src="docs/screenshots/briefing-aguardar.jpg" width="200" alt="Briefing com veredito Aguardar por chuva forte e melhor horário para sair"> | <img src="docs/screenshots/briefing-indeterminado.jpg" width="200" alt="Briefing Indeterminado quando clima, ônibus e trilhos não respondem"> |

| Alertas | Regras de decisão | Estado das fontes | Registro de requisições |
|---|---|---|---|
| <img src="docs/screenshots/alertas.jpg" width="200" alt="Aba Alertas com trânsito intenso e UV alto"> | <img src="docs/screenshots/regras.jpg" width="200" alt="Aba Sobre com as regras que levam a cada veredito"> | <img src="docs/screenshots/estado-das-fontes.jpg" width="200" alt="Tela Estado das fontes com tempo limite, circuit breaker e TTL de cada cache"> | <img src="docs/screenshots/registro-de-requisicoes.jpg" width="200" alt="Registro das requisições do app à API, com tempo e tamanho de cada resposta"> |

## Arquitetura em resumo

```mermaid
flowchart LR
  APP["App Android<br/>React Native + Expo"] -- "HTTP/JSON /v1" --> API["API agregadora<br/>Node.js 24 + Fastify 5"]
  API --> DB[("PostgreSQL + PostGIS<br/>pontos de alagamento")]
  API --> FONTES["Fontes externas<br/>Open-Meteo · SPTrans · ARTESP · Metrô<br/>TomTom · OSRM · Nominatim"]
```

São três partes: o app (React Native com Expo SDK 57), a API agregadora (Node.js 24 com Fastify 5) e o banco (PostgreSQL com PostGIS), todas em TypeScript. O contrato entre app e API é um pacote de schemas Zod, `packages/contracts`, que valida as entradas da API, as respostas das fontes e as respostas recebidas pelo app.

A cada briefing, a API consulta as fontes em paralelo, com tempo limite de 3 s por fonte e prazo global de 4 s. Cada fonte tem cache com TTL próprio e um circuit breaker que abre após 3 falhas seguidas e fica aberto por 60 s. Veredito, confiança e janela saem de funções puras (regras RN01 a RN09), testadas sem rede. O risco de alagamento vem de uma consulta espacial (`ST_DWithin`) entre a geometria do trajeto e as ocorrências de alagamento importadas do GeoSampa, num raio de 300 m.

O backend roda em Docker no PC e o celular o acessa pela rede Wi-Fi local. Os componentes, o fluxo de um briefing e a tabela de TTL e limites por fonte estão em [docs/architecture.md](docs/architecture.md). As 19 decisões de arquitetura estão em [docs/decisions/](docs/decisions/README.md).

## Principais resultados

Medições de outubro de 2026 no ambiente de desenvolvimento: um PC com Docker Desktop e um celular Android 12 na mesma rede Wi-Fi.

| Medida | Resultado | Meta |
|---|---|---|
| Latência do briefing com cache quente (p95 de 30 requisições) | 387 ms | ≤ 1 s |
| Briefing com as fontes reais | 1,98 s a frio e 14 ms com cache | |
| Memória dos containers | 127 MiB | ≤ 2 GB |
| Cobertura de testes da API | 98,4 % (`rules` em 100 %, `providers` de 95 % a 100 %) | ≥ 70 % das linhas |
| Testes automatizados | 19 no contrato, 564 na API e 625 no app | |
| Segredos no `.apk` final | 0 ocorrências em 1.296 arquivos, procurando 7 segredos do `.env` | 0 |

As primeiras conexões do container com as fontes chegaram a levar 31 s. Essa medição motivou os módulos `network.ts`, `warm-up.ts` e `refresh-ahead.ts` da API. Com eles, um briefing logo após reiniciar levou 1,1 s.

O workflow de integração contínua repete build, lint, typecheck, as três suítes de teste e o relatório de cobertura a cada push. O estado atual aparece no selo do topo e na aba [Actions](https://github.com/mfr-vic/kairos/actions). A metodologia das medições está em [docs/benchmarks.md](docs/benchmarks.md) e os casos de teste em [docs/testing.md](docs/testing.md).

## Como executar

Você precisa de Docker Desktop, Node.js 24 e um celular Android na mesma rede do PC. As chaves das fontes são opcionais: sem elas, ônibus, trânsito, rota a pé e as linhas 6 a 9 ficam de fora.

```powershell
git clone https://github.com/mfr-vic/kairos
cd kairos
Copy-Item .env.example .env              # no macOS e no Linux: cp
docker compose up -d --build             # banco (PostGIS) e API na porta 3000
curl.exe http://localhost:3000/v1/health
npm install
npm run db:import-geosampa -w apps/api   # importa os pontos de alagamento
```

Depois, instale no celular o `kairos.apk` da página de [Releases](https://github.com/mfr-vic/kairos/releases/latest) e informe o endereço do PC em Sobre, "Estado das fontes", "Servidor da API". O passo a passo completo, com firewall, Expo Go, chaves, modo demonstração e problemas comuns, está em [docs/getting-started.md](docs/getting-started.md).

Para desenvolver:

```powershell
npm run build       # contrato e API
npm test            # contracts e API (Vitest) e app (Jest)
npm run lint
npm run typecheck
```

## Documentação

| Documento | Conteúdo |
|---|---|
| [docs/getting-started.md](docs/getting-started.md) | Instalação completa, variáveis do `.env`, chaves, modo demonstração e problemas comuns |
| [docs/architecture.md](docs/architecture.md) | Componentes, fluxo de um briefing, API v1, falhas, TTL e limites, estrutura do código e convenções |
| [docs/requirements.md](docs/requirements.md) | Objetivos, telas, requisitos funcionais e não funcionais, regras de negócio e escopo |
| [docs/testing.md](docs/testing.md) | Ferramentas, casos de teste TC01 a TC31, resultados e integração contínua |
| [docs/benchmarks.md](docs/benchmarks.md) | Metodologia e resultados de desempenho |
| [docs/data-sources.md](docs/data-sources.md) | Fontes, provas de acesso, limitações, trabalho futuro e licenças dos dados |
| [docs/decisions/](docs/decisions/README.md) | Método de escolha e os 19 registros de decisão de arquitetura (ADR) |

## Contexto e licença

O Καιρός é a atividade prática supervisionada (APS) da disciplina de Sistemas Distribuídos. Ele não é um produto comercial e não tem suporte nem garantia de funcionamento. Os alertas são orientativos e não substituem a Defesa Civil (199), os Bombeiros (193) nem os avisos do INMET. O escopo se limita à cidade de São Paulo e a fontes gratuitas, que não exigem cartão de crédito.

O código está sob a licença MIT ([LICENSE](LICENSE)). Os dados seguem a licença de cada fonte, e algumas restringem o uso comercial: ARTESP em CC BY-NC 4.0, Open-Meteo gratuita apenas para uso não comercial e TomTom em plano gratuito proprietário. Qualquer uso fora do contexto acadêmico exige rever todas elas. Os detalhes estão em [docs/data-sources.md](docs/data-sources.md#licenças-e-créditos-dos-dados).

Desenvolvido por Victor Ribeiro ([@mfr-vic](https://github.com/mfr-vic)).
