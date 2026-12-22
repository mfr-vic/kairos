# Requisitos e regras de negócio

Os identificadores usados seguem o padrão: **RF** (requisito funcional), **RNF** (requisito não funcional), **RN** (regra de negócio), **TC** (caso de teste) e **ADR** (registro de decisão de arquitetura). Os casos de teste estão em [testing.md](testing.md) e os ADR em [decisions/](decisions/README.md).

## 1.1 Problema e objetivos

Quem se desloca em São Paulo consulta separadamente previsão do tempo, qualidade do ar, ônibus, Metrô/trem e risco de alagamento. Cada provedor atualiza em ritmo próprio e tem confiabilidade diferente, e o usuário precisa cruzar essas informações manualmente para decidir se sai ou espera. O projeto propõe uma aplicação móvel distribuída que agrega essas observações para um trajeto cadastrado e devolve uma recomendação justificada, com fonte, recência e confiança de cada dado, mantendo-se funcional quando parte das fontes falha.

O público-alvo são pessoas que fazem deslocamentos recorrentes de transporte público (por exemplo, casa e faculdade ou trabalho).

| ID | Objetivo específico |
|---|---|
| OE1 | Integrar ao menos 6 fontes externas independentes por meio de adaptadores |
| OE2 | Gerar o briefing com veredito, motivos, recência e confiança por regras explícitas |
| OE3 | Responder parcialmente quando uma fonte falhar, atrasar ou devolver dado inválido |
| OE4 | Respeitar os limites de taxa das fontes com cache e TTL |
| OE5 | Cruzar o trajeto com áreas históricas de alagamento por consulta espacial (PostGIS) |
| OE6 | Entregar um `.apk` instalável e um roteiro de demonstração reprodutível, com cenários de falha |

## 1.2 Telas

| Aba | Conteúdo |
|---|---|
| Trajetos | "Tempo agora" (temperatura, sensação, chance de chuva, vento, umidade, UV, nascer e pôr do sol, próximas horas), veredito do trajeto principal e lista de trajetos. Favoritos ficam no topo; os demais são ordenados por frequência de uso ponderada por recência e horário, calculada só no aparelho |
| Briefing | Veredito com ação e motivo, melhor horário, "O que fazer agora", atrasos e obstáculos, uma seção por dimensão (ônibus, trilhos, trânsito, clima, ar, alagamento) indicando se ela pesa no veredito, fontes com falha explicadas em linguagem comum, aviso "Desatualizado" sem rede, compartilhamento como texto e atalhos para Uber e 99 quando o veredito é Aguardar |
| Alertas | Alertas de nível 0 a 3 calculados a partir do último briefing e do tempo agora, com as referências públicas usadas (AMS, CONAMA/MMA, OMS, Defesa Civil de SP, INMET) e botões que abrem o discador para 199 e 193 |
| Mapa | Leaflet com OpenStreetMap: posição do usuário, rota a pé até a origem, rota de carro da origem ao destino, distâncias, traçado do último briefing com faixa de 300 m e camadas de alagamento, chuva, temperatura e trânsito ao vivo |
| Sobre | Explicação do sistema distribuído com dados ao vivo (nós, estado, latência), estado das fontes, endereço do servidor da API, registro de requisições do aparelho, relatório agregado do servidor, lembretes de saída, tema claro/escuro e atribuições |

Sem conexão com a API, o app mostra o último briefing salvo com o aviso "Desatualizado há N min".

## 4.1 Fluxos principais

- **F1, cadastrar trajeto:** "Novo trajeto", origem (GPS ou endereço), destino, ponto de ônibus e até 3 linhas (opcional), linhas de trilho (opcional), salvar.
- **F2, sair agora?:** escolher um trajeto, `POST /v1/briefings`, ler veredito, motivos, janela, confiança e recência.
- **F3, falha parcial:** uma fonte falha, a dimensão chega `unavailable`, a confiança cai e o veredito usa só os dados disponíveis.
- **F4, sem conexão com a API:** o app mostra o último briefing salvo com "Desatualizado há N min".
- **F5, estado dos provedores:** uma tela lista cada fonte com estado, latência e último sucesso.
- **F6, demonstração:** o apresentador ativa um cenário e o briefing reflete a mudança.

## 4.2 Requisitos funcionais

Prioridade: M (obrigatório), S (desejável), C (complementar). Todos os requisitos foram implementados; o RF21 foi atendido parcialmente, por decisão de projeto.

| ID | Requisito | Prior. | Observação |
|---|---|---|---|
| RF01 | Cadastrar trajeto com nome, origem e destino (GPS ou busca de endereço) | M | |
| RF02 | Vincular um ponto de ônibus e até 3 linhas, buscados no Olho Vivo | M | |
| RF03 | Vincular linhas de trilho com fonte configurada: 1, 2, 3, 4, 5 e 15 (página do Metrô) e 6 a 9 (ARTESP, só com chave) | M | |
| RF04 | Listar, editar e excluir trajetos salvos no aparelho | M | Inclui favoritos, principal e Desfazer |
| RF05 | Solicitar o briefing de um trajeto | M | |
| RF06 | Clima atual e previsão horária (próximas 6 h) | M | |
| RF07 | Qualidade do ar (MP2,5 e índice), sempre rotulada "estimativa de modelo" | M | |
| RF08 | Previsão de chegada das linhas vinculadas no ponto | M | |
| RF09 | Status das linhas metroferroviárias vinculadas | M | |
| RF10 | Risco de alagamento: pontos históricos a até 300 m do trajeto, combinados com a chuva prevista | M | |
| RF11 | Veredito (FAVORÁVEL, ATENÇÃO, AGUARDAR, INDETERMINADO) com motivos que citam a dimensão | M | |
| RF12 | Fonte, `observedAt`, `fetchedAt` e estado (`fresh`, `stale`, `unavailable`) por dimensão | M | |
| RF13 | Confiança ALTA, MÉDIA ou BAIXA pela regra C1 a C3 | M | |
| RF14 | Melhor janela meteorológica nas próximas 6 h (ou `null`) | M | |
| RF15 | Tolerar falhas parciais: timeout por fonte, validação, circuit breaker, dado vencido | M | |
| RF16 | Cache com TTL por fonte, respeitando os limites de taxa | M | |
| RF17 | Mostrar o último briefing quando a API estiver inacessível | M | |
| RF18 | Tela e endpoint de estado dos provedores | M | |
| RF19 | Modo demonstração com cenários nomeados, só com `DEMO_MODE=true` e token | M | |
| RF20 | Importar o GeoSampa de alagamentos para o PostGIS (script idempotente) | M | |
| RF21 | Status das linhas 1, 2, 3, 4, 5 e 15 pela página "Direto do Metrô" | S | Parcial por decisão: na 4 e na 5 a ARTESP tem precedência quando há chave; CPTM (10 a 13) fora, pois o site usa anti-bot |
| RF22 | Indicador de trânsito no trajeto | S | Dimensão `traffic` (TomTom) com regra RN09 e camada de fluxo no mapa. A primeira versão, pelo KMZ do Olho Vivo, foi descartada por instabilidade e falta de velocidades (spike T04) |
| RF23 | Mapa com o trajeto e os pontos de alagamento próximos | S | Leaflet em WebView, com camadas, posição e distâncias |
| RF24 | Geometria do trajeto: TomTom, OSRM, linha reta (esta só para o raio de alagamento, nunca exibida) | M | `GET /v1/rota` nunca devolve linha reta |
| RF25 | Lembrete local no horário habitual de saída | C | Não funciona no Expo Go do Android |
| RF26 | Histórico de briefings e relatório agregado | S | |
| RF27 | Worker separado que pré-aquece o cache, com Valkey compartilhado | C | Perfil `sd-avancado` |

O app nunca exibe rota ou distância em linha reta.

## 4.3 Regras de negócio

Cada limiar tem uma referência conferida na fonte original (**[REF n]**, ver [4.3.1](#431-referências-conferidas)) ou é decisão de projeto. As constantes ficam em `apps/api/src/modules/rules/thresholds.ts`, com o ID da regra no comentário.

**Convenções.** `agora` é a hora do briefing (America/Sao_Paulo). A precipitação horária da Open-Meteo é a soma da hora anterior ao carimbo, em mm com uma casa decimal. "Próximas 2 h" são os valores com carimbo em `(agora, agora + 2 h]`. Os limiares de chuva usam `>`: com resolução de 0,1 mm, `> 2,5` equivale a `≥ 2,6` e `> 7,6` a `≥ 7,7`.

| ID | Condição | Efeito | Limiar e origem |
|---|---|---|---|
| RN01 | Algum valor horário em `(agora, agora + 2 h]` com precipitação > 7,6 mm/h (chuva forte) | AGUARDAR | 7,6 mm/h é o limite superior da chuva "moderada" da AMS [REF 1]. A janela de 2 h é decisão de projeto |
| RN02 | Maior valor horário em `(agora, agora + 2 h]` entre 2,5 (exclusive) e 7,6 mm/h (moderada) | ATENÇÃO | 2,5 mm/h é o limite superior da chuva "fraca" da AMS [REF 1] |
| RN03 | Ponto de alagamento a ≤ 300 m da geometria do trajeto e algum valor horário em `(agora, agora + 2 h]` > 2,5 mm/h | AGUARDAR (dimensão `flood`) | 300 m e 2 h são decisão de projeto (mesmo raio usado com a linha reta, ADR 13). Chuva > 2,5: fronteira da RN02 [REF 1] |
| RN04 | Ponto de alagamento a ≤ 300 m e nenhum valor em `(agora, agora + 2 h]` > 2,5 mm/h | INFORMATIVO (não altera o veredito) | Decisão de projeto |
| RN05 | Média das últimas 24 h de MP2,5 (`pm2_5` horário da Open-Meteo com `past_days=1`) > 50 µg/m³ | ATENÇÃO (dimensão `air`) | Início da faixa N3 (Ruim) do IQAr do MMA [REF 3], que coincide com o padrão PI-2 de MP2,5 em 24 h, vigente desde 01/01/2025 (Res. CONAMA 506/2024, art. 4º § 2º e Anexo I) [REF 2]. Usar a média do modelo CAMS no lugar de estação é decisão de projeto |
| RN06 | Linha de trilho vinculada com `situacao` diferente de `NORMAL` | ATENÇÃO; se `PARALISADA`, AGUARDAR | Decisão de projeto. Normalização: "Operação Normal" vira `NORMAL`; texto com "paralisad" ou "encerrad" vira `PARALISADA` (o motivo mostra o texto original); qualquer outro vira `ALTERADA`; sem dado, a dimensão fica `unavailable`, sem motivo. Textos vistos na ARTESP: "Operação Normal", "Maiores Intervalos", "Operação Encerrada"; no Metrô: "Operação Normal", "Operação Transitória" |
| RN07 | Alguma linha de ônibus vinculada com `minutosAteChegada` > 20 ou sem previsão | ATENÇÃO | Decisão de projeto |
| RN08 | AGUARDAR se houver algum motivo AGUARDAR; senão ATENÇÃO se houver algum ATENÇÃO; senão FAVORÁVEL. INDETERMINADO se o clima estiver `unavailable` e todas as dimensões de transporte vinculadas também (sem transporte vinculado, basta o clima). Motivos INFORMATIVO não contam | Veredito final | Decisão de projeto |
| RN09 | Trânsito no trajeto (TomTom) com atraso ≥ 15 min ou nível INTENSO ou PARADO. Nível pela razão entre duração atual e livre: < 1,15 LIVRE; < 1,5 MODERADO; < 2,0 INTENSO; ≥ 2,0 PARADO | ATENÇÃO se o trajeto tem ônibus vinculado (ele pega o mesmo trânsito); INFORMATIVO sem ônibus | Decisão de projeto |

**Faixas do ar exibidas (`AirValue.faixa`)**, sobre a média de 24 h de MP2,5, conforme o IQAr do MMA [REF 3] (a N1 também consta no Anexo II da CONAMA 506/2024 [REF 2]):

| Faixa | Índice IQAr | MP2,5 em 24 h |
|---|---|---|
| `BOA` (N1) | 0 a 40 | 0 a 15 µg/m³ |
| `MODERADA` (N2) | 41 a 80 | > 15 a 50 µg/m³ |
| `RUIM` (N3) | 81 a 120 | > 50 a 75 µg/m³ |
| `MUITO_RUIM` (N4) | 121 a 200 | > 75 a 125 µg/m³ |
| `PESSIMA` (N5) | 201 a 400 | > 125 a 300 µg/m³ (acima de 300 também é `PESSIMA`, por decisão de projeto) |

O app sempre mostra "estimativa de modelo" (CAMS global, cerca de 45 km de resolução). O valor não é medição de estação nem o IQAr oficial da CETESB.

**Confiança.** Cada fonte tem um TTL ([3.5](architecture.md#35-falhas-ttl-e-limites)). O estado é `fresh` se a idade for ≤ TTL, `stale` se ≤ 3 vezes o TTL e `unavailable` acima disso ou em erro. As dimensões relevantes ao trajeto são `weather`, `air` e `flood` sempre; `bus` com linha de ônibus vinculada; `rail` com linha de trilho vinculada; `traffic` só com ônibus vinculado. Sem chave ARTESP, as linhas 6 a 9 saem da observação sem impor teto extra à confiança (ver 4.6). Os critérios são decisão de projeto.

| Nível | Condição |
|---|---|
| C1, ALTA | Todas as dimensões relevantes estão `fresh` |
| C2, MÉDIA | Alguma está `stale`, ou exatamente uma está `unavailable` |
| C3, BAIXA | Duas ou mais estão `unavailable`, ou o clima está `unavailable` |

**Janela meteorológica** (decisão de projeto). É a primeira hora cheia em `(agora, agora + 6 h]` com precipitação ≤ 2,5 mm/h (no máximo chuva fraca, [REF 1]). Como o carimbo `T` soma `(T - 1 h, T]`, a hora `[H, H + 1 h]` é avaliada pelo carimbo `H + 1 h`, e só contam horas que começam em `agora` ou depois. Por exemplo, com `agora` = 08:08, a primeira janela possível é 09:00 a 10:00, avaliada pelo carimbo das 10:00. Com a RN05 ativa não há janela (`null`), pois a média de 24 h do ar não muda de hora em hora; sem clima utilizável, o resultado também é `null`. A granularidade é horária, a da fonte.

### 4.3.1 Referências conferidas

As três referências foram consultadas diretamente nas fontes originais em 10/10/2026.

1. **[REF 1]** American Meteorological Society, *Glossary of Meteorology*, verbete "Rain". <https://glossary.ametsoc.org/wiki/Rain>. Chuva "light" de traço a 0,25 cm/h; "moderate" de 0,26 a 0,76 cm/h; "heavy" acima de 0,76 cm/h. O critério de 6 minutos do verbete não se aplica porque a fonte de dados é horária.
2. **[REF 2]** Resolução CONAMA nº 506, de 5 de julho de 2024 (DOU de 09/07/2024, ed. 130, seção 1, p. 133). <https://www.in.gov.br/web/dou/-/resolucao-n-506-de-5-de-julho-de-2024-570885907>. Anexo I, MP2,5 em 24 h: PI-1 60, PI-2 50, PI-3 37, PI-4 25, PF 15 µg/m³. O art. 4º põe o PI-2 em vigor desde 01/01/2025 e o PI-3 a partir de 01/01/2033. O Anexo II define a N1 (Boa) como 0 a 40, com MP2,5 de 0 a 15 µg/m³. O art. 11 revoga o Anexo I da CONAMA 491/2018, cuja N1 de MP2,5 ia até 25 µg/m³, e por isso o projeto não usa as faixas da 491.
3. **[REF 3]** Ministério do Meio Ambiente e Mudança do Clima, "Índice de Qualidade do Ar (IQAr)". <https://www.gov.br/mma/pt-br/assuntos/meio-ambiente-urbano-recursos-hidricos-qualidade-ambiental/qualidade-do-ar/indice-de-qualidade-do-ar-iqar>. Valores atualizados de MP2,5 em 24 h: N1 0 a 15; N2 > 15 a 50; N3 > 50 a 75; N4 > 75 a 125; N5 > 125 a 300 µg/m³; índices 0 a 40, 41 a 80, 81 a 120, 121 a 200 e 201 a 400.

## 4.4 Requisitos não funcionais

| ID | Requisito | Medida ou verificação |
|---|---|---|
| RNF01 | Desempenho | Briefing com cache quente: p95 ≤ 1 s; com uma fonte travada, resposta em ≤ 4 s (TC31, TC13) |
| RNF02 | Disponibilidade parcial | A falha isolada de qualquer fonte nunca gera 5xx no briefing (TC12 a TC14) |
| RNF03 | Respeito a limites | ARTESP ≤ 12 req/h; OSRM e Nominatim ≤ 1 req/s (TC17) |
| RNF04 | Segurança de credenciais | Tokens só no `.env` do backend; nenhuma ocorrência no `.apk` (TC25) |
| RNF05 | Compatibilidade | O `.apk` instala e roda em Android 12 (TC26, TC27) |
| RNF06 | Portabilidade | `docker compose up` em notebook de 8 GB com ≤ 2 GB de RAM somados (TC28) |
| RNF07 | Usabilidade | Veredito visível sem rolar; no máximo 2 toques da abertura até o briefing |
| RNF08 | Manutenibilidade | Nova fonte exige só um novo adaptador, sem mudar o app (evidência: provedores simulados) |
| RNF09 | Observabilidade | Log JSON por requisição com `requestId`, fonte, latência, estado e *cache hit/miss* |
| RNF10 | Validação | 100 % das entradas da API e das respostas externas passam por schema Zod; entrada inválida gera 400 `problem+json` (TC21) |
| RNF11 | Licenças e atribuição | Tela "Sobre" e rodapé do briefing com Open-Meteo/CAMS, SPTrans, ARTESP (CC BY-NC 4.0), Metrô, TomTom, GeoSampa e © OpenStreetMap (TC30) |
| RNF12 | Testabilidade | Cobertura ≥ 70 % de linhas em `rules/` e `providers/` |
| RNF13 | Localização | Interface em pt-BR; horários em America/Sao_Paulo |
| RNF14 | Privacidade (LGPD) | Trajetos só no aparelho; o histórico guarda apenas um HMAC do trajeto (segredo `HISTORICO_SEGREDO`) e coordenadas arredondadas a 3 casas (cerca de 100 m); sem login |

## 4.5 Restrições

Estas restrições eliminatórias orientaram todas as escolhas de tecnologia e de fonte (ver [ADRs](decisions/README.md)):

- **R1:** gratuito, sem cartão de crédito, e público ou aberto (software de licença aberta, dados governamentais ou abertos). A única exceção é a TomTom (proprietária, plano gratuito sem cartão), adotada para rotas e trânsito porque a rota em linha reta é inviável como informação.
- **R2:** gerar `.apk` instalável em Android.
- **R3:** backend em Docker em um notebook de 8 GB de RAM e demonstração em celular Android físico.
- **R4:** respeitar limites de taxa e termos de uso das fontes.
- **R5:** caber no prazo da disciplina.

Como o desenvolvimento usa o Expo Go, o núcleo do app evita módulos nativos que ele não suporta. O plano também limitava o projeto a cerca de 6 builds no EAS.

## 4.6 Fora do escopo e limitações de cobertura

**Fora do escopo:** planejamento multimodal de rotas, lotação de ônibus (a API Olho Vivo não a fornece), login e contas, push remoto, geofencing, iOS, crowdsourcing, validação empírica com usuários e alagamento em tempo real (o CGE não tem API oficial).

**Linhas de trilho sem fonte.** Num trajeto que mistura linhas cobertas e não cobertas (por exemplo, L4 pelo Metrô e L7, que dependeria da ARTESP), as linhas sem fonte ficam fora da observação `rail` e não geram motivo nem aviso. Só quando nenhuma linha vinculada tem fonte a dimensão sai `unavailable`, com motivo. O `RailValue` tem `fonte` e `detalhe` por linha, mas não um estado "sem fonte". Isso vale para a CPTM (10 a 13) e, sem chave ARTESP, para as linhas 6 a 9. O estado por linha com motivo é trabalho futuro.
