# Benchmarks

As medições foram feitas em outubro de 2026 no ambiente de desenvolvimento: um PC Windows com Docker Desktop e um celular com Android 12 na mesma rede Wi-Fi. Os casos de teste (TC) citados estão em [testing.md](testing.md).

## Metas

| ID | Requisito | Medida ou verificação |
|---|---|---|
| RNF01 | Desempenho | Briefing com cache quente: p95 ≤ 1 s; com uma fonte travada, resposta em ≤ 4 s (TC31, TC13) |
| RNF06 | Portabilidade | `docker compose up` em notebook de 8 GB com ≤ 2 GB de RAM somados (TC28) |

## Metodologia

### Latência do briefing (TC31)

O script [`apps/api/scripts/medir-latencia.ts`](../apps/api/scripts/medir-latencia.ts) faz 1 requisição de aquecimento e depois 30 `POST /v1/briefings` em sequência, com o exemplo do contrato (`packages/contracts/examples/briefing-request.json`), contra uma API que já está no ar. Os tempos são medidos no cliente, e o script imprime p50, p95, máximo e mínimo. O percentil usa o método do posto mais próximo (*nearest-rank*).

```powershell
cd apps/api
node --import tsx scripts/medir-latencia.ts            # padrão: http://localhost:3000
node --import tsx scripts/medir-latencia.ts http://192.168.1.20:3000
```

O exemplo do contrato inclui a Linha 4. Com `ARTESP_KEY` no servidor, a medição gasta no máximo 1 chamada à ARTESP, porque o TTL dos trilhos é de 6 min.

### Fonte lenta (TC13)

Com o clima atrasado em 10 s, o briefing precisa responder em até 4 s, com o clima `unavailable` ou `stale`. O teste é de ponta a ponta e usa os provedores simulados.

### Memória (TC28)

`docker compose up` seguido de `docker stats`, somando a RAM dos containers.

## Resultados

| Data | Medição | Resultado |
|---|---|---|
| 10/10/2026 | Briefing real (`POST /v1/briefings`) | FAVORÁVEL/ALTA, 5 dimensões `fresh`; 1,98 s a frio e 14 ms com cache |
| 13/10/2026 | Primeira conexão com Open-Meteo e página do Metrô no container | Até 31 s (motivou `network.ts`, `warm-up.ts` e `refresh-ahead.ts`) |
| 13/10/2026 | Primeira consulta ao PostGIS a frio | 5,6 s |
| 13/10/2026 | Briefing logo após reiniciar (com as correções) | 1,1 s, 5 dimensões `fresh`; após 17 min parado, clima `fresh` em 0,65 s |
| 13/10/2026 | Ao vivo no container (contrato 1.4.0) | `POST /v1/briefings` em 1.906 ms (1ª) e 11 ms (2ª, com cache), válido no contrato; `GET /v1/mapa/camadas` em 42 ms, com 292 pontos e 12 regiões `fresh` |
| 14/10/2026 | TC31 (30 briefings, cache quente) | p95 = 387 ms |
| 14/10/2026 | TC28 | 127 MiB |

Os tempos limite, os TTL e os limites de uso de cada fonte estão em [architecture.md](architecture.md#35-falhas-ttl-e-limites). Os demais resultados medidos (cobertura, suítes, build do `.apk`) estão em [testing.md](testing.md#52-resultados-medidos).
