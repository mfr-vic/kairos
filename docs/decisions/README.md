# Decisões de arquitetura

Cada escolha passou primeiro pelas restrições eliminatórias R1 a R5 ([4.5](../requirements.md#45-restrições)). As alternativas restantes foram comparadas por análise multicritério (MCDA), com soma ponderada de 7 critérios: domínio prévio, produtividade, adequação técnica, valor para Sistemas Distribuídos, maturidade, risco operacional e coesão com a stack, com análise de sensibilidade em quatro cenários de peso e simulação de Monte Carlo. Uma diferença menor que 0,20 entre as duas primeiras opções foi tratada como empate técnico (a escolha não é crítica) e desempatada pelo Monte Carlo e pela escolha original.

| ADR | Decisão | Observação |
|---|---|---|
| 01 | Monólito modular (API agregadora); worker separado só como opcional (RF27) | Empate técnico com "monólito e worker". A API não guarda estado de usuário, o que permite escalar no futuro |
| 02 | React Native, Expo SDK 57 e TypeScript | Desenvolvimento no Expo Go, sem módulos nativos fora dele no núcleo |
| 03 | Node.js 24 e Fastify 5 | Empate técnico com Express e FastAPI; uma só linguagem nos dois lados |
| 04 | REST/JSON versionado em `/v1`, erros RFC 9457 | Atualização por *pull*, sem canal do servidor para o app |
| 05 | PostgreSQL e PostGIS | Empate técnico com GeoJSON e Turf em memória (plano B, não usado) |
| 06 | `CachePort` com LRU em memória obrigatório; Valkey só junto com o worker | Com um processo de API o LRU basta; cache compartilhado só se justifica com mais de um processo. Valkey (BSD) em vez de Redis pela licença |
| 07 | TanStack Query v5 com *persister* | Último briefing offline (RF17) |
| 08 | WebView, Leaflet e tiles raster do OSM | Funciona no Expo Go. Alternativa: MapLibre GL JS com OpenFreeMap. Google Maps exigiria chave com faturamento (vetado pela R1) |
| 09 | Zod em `packages/contracts` para entradas da API, respostas das fontes e respostas no app | Mesmo schema nas três pontas |
| 10 | npm workspaces | Dependências internas com `"*"` (o npm não suporta `workspace:*`) |
| 11 | EAS Build (plano gratuito), perfil `preview` gera `.apk` | Cerca de 6 builds no máximo; HTTP liberado para a rede local (`usesCleartextTraffic`) |
| 12 | SQL escrito à mão e migrations `.sql` | As funções PostGIS (`ST_DWithin`, `ST_Transform`) ficam legíveis; ORMs as representam mal |
| 13 | Geometria do trajeto: TomTom, OSRM, linha reta. A linha reta só alimenta a consulta de alagamento por raio e nunca é exibida como rota ou distância | Revisada em 14/10/2026 (antes: OSRM, linha reta). `geometria.fonte` indica a usada |
| 14 | Fontes por dimensão: Open-Meteo (clima e ar), Olho Vivo (ônibus), ARTESP (linhas 4 a 9), Direto do Metrô (1, 2, 3, 15 e reserva de 4 e 5), GeoSampa (alagamento), TomTom (rotas e trânsito), OSRM (reserva de rota), Nominatim (endereço) | Revisada em 14/10/2026: TomTom adotada (exceção à R1); KMZ do Olho Vivo abandonado; CPTM fora (anti-bot). Ver [fontes de dados](../data-sources.md) |
| 15 | Nominatim chamado só pelo backend, com cache de 30 dias, User-Agent identificado e sem autocomplete (proibido pela política do serviço); GPS como alternativa para a origem | Busca só ao confirmar |
| 16 | Vitest e `fastify.inject()` na API e no contrato; jest-expo e React Native Testing Library no app | Ferramentas padrão do ecossistema |
| 17 | Expo Router (rotas por arquivo) | No Android, telas empilhadas como modal com cabeçalho (sem `formSheet`) e proteção contra toque duplo |
| 18 | Docker Compose: `db` e `api`; `cache` (Valkey) e `worker` no perfil `sd-avancado` | Meta de ≤ 2 GB de RAM; na apresentação, roteador ou hotspot próprio (redes institucionais isolam aparelhos) |
| 19 | Demonstração em celular físico, com a tela espelhada no notebook pelo scrcpy | Emulador como plano B (pesado para 8 GB) |
