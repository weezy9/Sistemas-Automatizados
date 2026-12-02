# Programa Ladder — TP11 (Célula de Separação e Transferência)

- **Link público executável (abre sem login):** https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK
- **Versão do programa:** `v1.0.0`
- **Arquivo exportado:** `./tp11-celula.json`

## Como abrir e simular
1. Acesse o link público no **PLC Simulator Online**.
2. Coloque as entradas NF (`E0_OK`, `G1_OK`, `STOP_OK`) em `1`, `HMI_OK = 1`, `MODE_AUTO = 1` e `B2 = 1` (cilindro recuado).
3. Aplique um pulso em `START` (`0 → 1 → 0`) para iniciar o ciclo contínuo (`X1` / `M1 = 1`).
4. Simule a passagem da peça com `B1 = 1` (dispara `X2` / `Y1 = 1`), avance até `B3 = 1` (dispara `X3` / `Y2 = 1`) e retorne até `B2 = 1`.
