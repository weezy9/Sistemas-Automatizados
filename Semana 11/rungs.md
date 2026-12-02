# Descrição dos Rungs — TP11 (`v1.0.0`)

| Rung | Bloco Funcional | Expressão / Comportamento |
| :--- | :--- | :--- |
| 01 | Permissivo SAFE | `SAFE := E0_OK AND G1_OK` |
| 02 | Borda START | `START_EDGE := START AND NOT START_PREV AND NOT INIT AND NOT RST_EDGE; START_PREV := START` |
| 03 | Borda RESET | `RST_EDGE := RESET_CMD AND NOT RST_PREV; RST_PREV := RESET_CMD` |
| 04 | Alarmes Memorizados e FAULT | `ALM_SAFE, ALM_SENSOR (B2 AND B3), ALM_A_TIMEOUT, ALM_R_TIMEOUT; FAULT := OR(alarmes)` |
| 05 | Aviso Comunicacao HMI | `ALM_COM := NOT HMI_OK (nao ativa FAULT)` |
| 06 | Autorizacao RUN | `RUN := SAFE AND NOT FAULT AND STOP_OK AND MODE_AUTO AND ((START_EDGE AND B2) OR RUN)` |
| 07 | Armamento Manual (MAN_ARM) | `Bloqueia comando manual mantido apos STOP ou perda HMI` |
| 08 | Etapa X0 (Repouso) | `STEP_0 := NOT FAULT AND NOT STEP_1 AND NOT STEP_2 AND NOT STEP_3` |
| 09 | Etapa X1 (Transporte M1) | `SET por (STEP_0 AND RUN) ou (STEP_3 AND B2); RESET por (STEP_1 AND B1) ou NOT RUN` |
| 10 | Etapa X2 (Avanco Y1) | `SET por (STEP_1 AND B1); RESET por (STEP_2 AND B3) ou NOT RUN` |
| 11 | Etapa X3 (Retorno Y2) | `SET por (STEP_2 AND B3); RESET por (STEP_3 AND B2) ou NOT RUN` |
| 12 | Etapa X4 (Falha) | `STEP_4 := FAULT` |
| 13 | Timeout Avanco | `TON_AVANCO(IN := Y1 AND NOT B3, PT := 3000ms)` |
| 14 | Timeout Retorno | `TON_RETORNO(IN := Y2 AND NOT B2, PT := 3000ms)` |
| 15 | Saida Esteira M1 | `M1 := SAFE AND NOT FAULT AND STOP_OK AND (STEP_1 OR (NOT MODE_AUTO AND HMI_OK AND MAN_ARM AND MAN_M1 AND B2))` |
| 16 | Saida Avanco Y1 | `Y1 := SAFE AND NOT FAULT AND STOP_OK AND NOT Y2 AND NOT B3 AND (STEP_2 OR (NOT MODE_AUTO AND HMI_OK AND MAN_ARM AND MAN_Y1))` |
| 17 | Saida Retorno Y2 | `Y2 := SAFE AND NOT FAULT AND STOP_OK AND NOT Y1 AND NOT B2 AND (STEP_3 OR (NOT MODE_AUTO AND HMI_OK AND MAN_ARM AND MAN_Y2))` |
| 18 | Sinalizacoes e INIT | `L_RUN := RUN; L_FAULT := FAULT; L_SAFE := SAFE; INIT := 0` |
