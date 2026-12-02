# Plano de Comissionamento por Fases — TP11 (`v1.0.0`)

## Fase 1 — Inspeção Física e Teste a Frio (I/O Check)
- Conferir continuidade dos contatos NF (`E0_OK`, `G1_OK`, `STOP_OK`) garantindo comportamento *fail-safe* em caso de cabo rompido.
- Validar acionamento individual dos sensores `B1`, `B2` e `B3` no CLP e conferir ausência de simultaneidade mecânica entre `B2` e `B3`.

## Fase 2 — Testes de Segurança e Intertravamentos
- Executar `T01` (emergência e proteção), `T06` (bloqueio de saídas), `T10` (falha `B2 · B3`) e `T04` (timeouts de 3 s em avanço/retorno).
- Validar que `FAULT` (etapa `X4`) desenergiza `M1`, `Y1` e `Y2` na mesma varredura e que o reset (`T05`, `T13`, `T14`) não religa o ciclo.

## Fase 3 — Testes Funcionais (Manual, Automático e HMI/MQTT)
- Validar modo manual (`T08`) com fins de curso, intertravamento `Y1/Y2` e rearme `MAN_ARM` (`T09`).
- Validar ciclo automático contínuo (`T02`, `T07d`), parada normal (`T03`) e publicação unidirecional nos tópicos MQTT.

## Checklist de Aceite e Pendências
| Item | Verificação | Status | Observação |
| :--- | :--- | :--- | :--- |
| 01 | 40/40 tags consistentes entre `io.csv`, Ladder e HMI | OK | Conferido na versão `v1.0.0` |
| 02 | 66/66 casos de teste aprovados no simulador | OK | 0 violações de invariantes |
| 03 | 12/12 mutantes reprovados nos casos esperados | OK | Cobertura de mutação validada |
| 04 | Medição física de tempo de ciclo e certificação NR-12 | Pendência | Aplicável somente em bancada física real |
