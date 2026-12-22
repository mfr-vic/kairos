# Fontes de dados

| Fonte | Dado | Acesso | Licença ou termos |
|---|---|---|---|
| Open-Meteo Forecast | Clima atual e horário, nascer e pôr do sol | Público, sem chave | API gratuita só para uso não comercial; dados CC BY 4.0, com atribuição obrigatória |
| Open-Meteo Air Quality | MP2,5 horário e média de 24 h, índice | Público, sem chave | Idem, mais atribuição ao CAMS (Copernicus). Modelo global de 0,4° (cerca de 45 km), atualizado a cada 12 h: estimativa, não medição |
| SPTrans Olho Vivo v2.1 | Linhas, paradas, previsão de chegada | Token gratuito (cadastro) | Termos do cadastro de desenvolvedor da SPTrans |
| ARTESP, API Trilhos | Situação das linhas 4 a 9 (ViaQuatro, ViaMobilidade, Linha Uni, TIC Trens) com a explicação da operadora | Chave com aprovação manual; 12 req/h | CC BY-NC 4.0 (não comercial, com atribuição); [termos](https://ccm.artesp.sp.gov.br/termos-de-uso-das-apis) |
| Metrô, página "Direto do Metrô" | Situação das linhas 1, 2, 3 e 15 (e 4 e 5 de reserva) | HTML renderizado no servidor; `robots.txt` permite | Sem termos de uso explícitos: o app cita a fonte e o servidor consulta no máximo a cada 5 min |
| TomTom (Routing e Traffic Flow) | Rotas de carro com trânsito e a pé; tiles de fluxo de trânsito | Chave gratuita, sem cartão | Proprietária (© TomTom), termos do plano gratuito |
| OSRM (servidor demo) | Rota de carro de reserva | Público; ≤ 1 req/s; uso não comercial; sem garantia | Dados © OpenStreetMap contributors (ODbL) |
| Nominatim (OSMF) | Endereço para coordenadas | Público; ≤ 1 req/s; User-Agent; cache obrigatório; sem autocomplete | ODbL, atribuição "© OpenStreetMap contributors" |
| GeoSampa (WFS) | `risco_ocorrencia_alagamento`: 292 ocorrências de 2026 (04/01 a 28/09), EPSG:31983, sem campo de endereço | Download aberto, sem cadastro | O registro de metadados não declara licença. O projeto atribui "Prefeitura de São Paulo / GeoSampa" e, por cautela, trataria uma redistribuição como *share-alike* |
| OpenStreetMap (tiles) | Mapa base | Público | ODbL, "© OpenStreetMap contributors" |

## 7.1 Provas de acesso (spikes)

Cada fonte foi investigada antes da integração, com script, fixture real (resposta capturada da fonte) e notas em `spikes/<nome>/NOTAS.md`. Nenhum arquivo contém credenciais. Os identificadores T03 a T08 referem-se às tarefas do plano de projeto.

| Spike | Pasta | Conclusão |
|---|---|---|
| T03 Open-Meteo | `spikes/open-meteo/` | Viável. A precipitação horária é a soma da hora anterior; para SP só existe o domínio `cams_global` |
| T04 Olho Vivo | `spikes/olho-vivo/` | Previsão viável (43 a 49 ms com conexão aquecida); sessão por cookie, renovada em 401. KMZ de velocidade: 7 de 8 tentativas deram 500 após cerca de 60 s e a única bem-sucedida (107 s) veio sem velocidades, então o trânsito pelo Olho Vivo foi descartado |
| T05 ARTESP | `spikes/artesp/` | `/status/` devolve todas as linhas em uma chamada; vocabulário e decisões de hora observada (ver RN06 em [requirements.md](requirements.md#43-regras-de-negócio) e [3.5](architecture.md#35-falhas-ttl-e-limites)) |
| T06 Metrô e CPTM | `spikes/metro-cptm/` | Viabilidade parcial: Metrô sim (HTML sem anti-bot, `robots.txt` permite); CPTM não (domínio inteiro atrás do Imperva Incapsula, e contornar seria antiético e instável) |
| T07 GeoSampa | `spikes/geosampa/` | WFS 2.0, EPSG:31983, 292 feições; sem endereço (o rótulo de subprefeitura não é confiável). O `shp2pgsql` não existe na imagem do PostGIS, por isso a importação é feita em Node a partir de GeoJSON |
| T08 OSRM e Nominatim | `spikes/osrm-nominatim/` | Viáveis com fila serial ≤ 1 req/s, User-Agent próprio, cache e sem autocomplete |

## 7.2 Fontes avaliadas e não usadas

| Fonte | Motivo |
|---|---|
| Site da CPTM (linhas 10 a 13) | Anti-bot em todo o domínio |
| KMZ de velocidade do Olho Vivo | Instável e sem dados no spike T04 (substituído pela TomTom) |
| Google Maps, Mapbox, HERE, Waze for Cities | Exigem faturamento ou parceria (R1) |
| Portais CKAN estadual e municipal | Sem dado em tempo real útil para a capital (avaliados em 13/10/2026) |
| CETESB QUALAR | Fora do núcleo (o ar vem do CAMS, rotulado como estimativa) |
| GTFS estático da SPTrans | Baixa sem cadastro, mas exige pipeline de importação (trabalho futuro) |
| Photon (autocomplete) e RainViewer (radar) | Não integrados (trabalho futuro); ambos exigem atribuição e o RainViewer é só para uso pessoal ou educacional |

## 9. Limitações e trabalho futuro

### 9.1 Limitações

- **Clima e ar são de modelo, não de estação.** O ar vem do CAMS (cerca de 45 km) e é sempre rotulado "estimativa de modelo", sem substituir o boletim da CETESB.
- **Trilhos cobrem 10 linhas.** As linhas 4 a 9 vêm da ARTESP (com chave) e 1, 2, 3 e 15 da página do Metrô. A CPTM (10 a 13) está fora. Linhas sem fonte somem da resposta quando há outras cobertas ([4.6](requirements.md#46-fora-do-escopo-e-limitações-de-cobertura)).
- **A página do Metrô não tem contrato.** Uma mudança no HTML deixa as linhas `unavailable`.
- **O alagamento é histórico.** Usa ocorrências de 2026 do GeoSampa, com carga mensal, e não dados em tempo real.
- **A rota de carro apenas aproxima o trajeto do ônibus**, sem reproduzi-lo.
- **A API precisa ser alcançável pelo celular** (mesma rede). Fora dela, o app mostra o último briefing salvo. Como a API não envia CORS, a versão web do app não a consulta.
- **A primeira chamada após subir o container é mais lenta**, e as seguintes ficam dentro dos prazos.
- **Cotas da TomTom e orçamento da ARTESP são contados em memória** e zeram a cada boot, e cada boot gasta uma chamada da ARTESP.
- **Dados não comerciais.** ARTESP (CC BY-NC 4.0) e o plano gratuito da Open-Meteo impedem uso comercial. Publicar o app em loja exige rever as licenças e ter uma API pública, pois o perfil `production` do EAS ainda aponta para a rede local.

### 9.2 Trabalho futuro

- Estado por linha de trilho "sem fonte", com motivo, exibido no app ([4.6](requirements.md#46-fora-do-escopo-e-limitações-de-cobertura)).
- Importação da camada `risco_ocorrencia_inundacao` do GeoSampa (294 pontos, mesmo esquema).
- GTFS estático da SPTrans para paradas offline e reserva quando o Olho Vivo cair.
- Sugestões de endereço sem rede (trajetos salvos e recentes) e autocomplete pelo Photon via API, mantendo o Nominatim só no botão "Buscar".
- Alerta de calor pela sensação térmica, inversão térmica como fator do ar, radar de chuva e linha do tempo de previsão no mapa.
- Teste automático da superfície de permissões do `.apk`, Leaflet embutido no app (hoje vem de CDN) e varredura periódica de saúde das fontes.
- Camadas estáticas de risco do GeoSampa (`risco_hidrologico`, queda de árvores) e geometria das linhas de Metrô e trem no mapa.
- Crowdsourcing e rotas multimodais (fora do escopo atual).

## Licenças e créditos dos dados

O código deste repositório está sob a licença MIT ([`LICENSE`](../LICENSE)). Os dados consumidos e exibidos pelo app pertencem às respectivas fontes e seguem as licenças delas:

- Clima e qualidade do ar: [Open-Meteo](https://open-meteo.com) (dados CC BY 4.0; API gratuita só para uso não comercial) e Copernicus Atmosphere Monitoring Service (CAMS).
- Ônibus: SPTrans, API Olho Vivo.
- Metrô e trens das concessionárias: ARTESP, API Trilhos (CC BY-NC 4.0, [termos](https://ccm.artesp.sp.gov.br/termos-de-uso-das-apis)) e página "Direto do Metrô" (metro.sp.gov.br).
- Rotas de carro e a pé e fluxo de trânsito: TomTom (© TomTom).
- Rota de reserva e endereços: OSRM e Nominatim, © OpenStreetMap contributors (ODbL).
- Pontos de alagamento: GeoSampa (Prefeitura de São Paulo).
- Mapa base: © OpenStreetMap contributors (ODbL) e biblioteca Leaflet.

Todas as atribuições aparecem no app (aba Sobre e rodapé do briefing).
