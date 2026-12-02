# UC Sistemas Automatizados — TP11: Integração, Startup e Manutenção (Célula de Separação e Transferência)

Dossiê técnico completo de uma célula didática automatizada (**Versão `v1.0.0`**): a esteira (`M1`) conduz a peça até a estação de trabalho; o sensor (`B1`) detecta a chegada; o cilindro pneumático (`A1`, com solenoides de avanço `Y1` e retorno `Y2`, e fins de curso `B2` recuado e `B3` avançado) realiza a separação; os dispositivos de segurança (`E0` e proteção `G1`) bloqueiam qualquer movimento; a HMI seleciona o modo de operação e exibe etapas e alarmes; e um gateway publica estado, produção e diagnóstico via MQTT. O programa foi implementado e verificado caso a caso no **PLC Simulator Online**.

## 🔗 1. Link da Simulação Executável e Artefatos Entregues

* **Programa Ladder Público (abre sem login):** [Acessar Simulação no PLC Simulator Online](https://app.plcsimulator.online/urkflBCLkYo2YMsZPOFK)

| Arquivo / Pasta | Conteúdo |
| :--- | :--- |
| `io.csv` | Tags, tipos, endereços, origem e estado seguro (40 tags idênticas às do programa) |
| `requisitos.csv` | Requisitos `R01`–`R06` e premissas testadas mapeados para rungs e casos de teste |
| `grafcet.drawio` + `grafcet.pdf` | Páginas **Processo** (dispositivos e tags) e **GRAFCET** (ciclo nominal e falha) |
| `ladder/tp11-celula.json` | Programa exportado do PLC Simulator Online (`programa_e_link.md` e `rungs.md` inclusos) |
| `hmi_rede.drawio` + `hmi_rede.pdf` | Páginas **HMI** (comando, estado e permissivo) e **Rede** (zonas, protocolos e tópicos MQTT) |
| `testes.csv` | 66 casos de teste: requisito, versão, pré-condição, estímulo, esperado, obtido, evidência e conclusão |
| `casos_teste.csv`, `testes/` | Saída do verificador (esperado × obtido varredura a varredura, com integridade SHA-256) |
| `comissionamento/` | Plano de comissionamento por fases e checklist de aceite com pendências |
| `manutencao/` | Plano de manutenção por modo de falha e árvore de diagnóstico (*"M1 não parte"*) |
| `evidencias/` | 11 capturas do PLC Simulator Online nos casos decisivos e PNG de cada página dos diagramas |

## ⚙️ 2. Premissas e Convenções de Projeto

1. **Convenção Elétrica:** `E0_OK`, `G1_OK` e `STOP_OK` utilizam contatos **NF** (`1` = normal/saudável; `0` = acionado ou cabo rompido). `B1`, `B2`, `B3` e `START` são **NA**. Todas as saídas em `0` correspondem ao estado seguro.

2. **Fontes de Comando:** Painel local cabeado (`E0`, `STOP` e `START`) e HMI em rede local (seleção de modo, reset e comandos manuais do tipo *segurar para mover*). `HMI_OK` indica o estado de comunicação informado pelo driver.

3. **Ciclo Contínuo e Separação:** Enquanto `RUN = 1`, após o retorno completo (`B2`), a esteira retoma o movimento automaticamente. O avanço retira a peça da estação; caso `B1` permaneça ativo, o cilindro executa novo avanço (`T07d`).

4. **Atuador Pneumático:** Válvula de centro fechado (sem comando, o cilindro permanece na posição atual); a partida em modo automático exige o cilindro recuado (`B2 = 1`).

5. **Parada de Ciclo:** `STOP` e troca de modo configuram parada normal de ciclo (não geram falha): `RUN` cai para `0`, as etapas são zeradas e uma nova partida exige novo pulso de `START`.

6. **Diagnóstico de Falhas e Temporizações:** Falha de sensor ocorre se `B2` e `B3` forem acionados simultaneamente. Timeouts configurados em $3\text{ s}$ para avanço e retorno (valor didático).

7. **Perda de Comunicação:** Em falha da HMI (`HMI_OK = 0`), o modo automático continua, comandos da HMI são ignorados, o modo manual para e `ALM_COM` é sinalizado. A perda do broker MQTT não afeta o controle local (o CLP é autônomo em relação à supervisão).

8. **Borda de Partida e Escopo Analógico:** `START` atua por borda de subida, ignorada na primeira varredura (`INIT`) e na varredura de reset. Não há entradas analógicas; testes de faixa analógica não se aplicam.

## 🧮 3. Arquitetura Lógica, Segurança e Comunicação

### 3.1. Permissivos, Falhas e Autorização de Ciclo

* **Permissivo Físico de Segurança:**

$$
\text{SAFE} = \text{E0\_OK} \cdot \text{G1\_OK}
$$

* **Memória de Falha (Etapa `X4`):**

$$
\text{FAULT} = \text{ALM\_SAFE} + \text{ALM\_SENSOR} + \text{ALM\_A\_TIMEOUT} + \text{ALM\_R\_TIMEOUT}
$$

* A perda de `SAFE`, timeout ou falha de sensor memorizam o respectivo alarme. `ALM_COM` (perda da HMI) é apenas aviso e não ativa `FAULT`.

* Todas as saídas exigem `SAFE` e $\neg\text{FAULT}$ em série. A indicação de etapa é exclusiva: em falha, `X4` (`FAULT = 1`) e `STEP_0 = 0`.

* **Autorização de Ciclo (`RUN`) e Reset:**

$$
\text{RUN} = \text{SAFE} \cdot \neg\text{FAULT} \cdot \text{STOP\_OK} \cdot \text{AUTO} \cdot \big((\uparrow\text{START} \cdot \text{B2}) + \text{RUN}\big)
$$

* O **reset** opera por borda de subida (um pulso por reconhecimento), apaga a falha somente após a remoção da causa, ignora reset mantido quando a causa desaparece (`T14`) e nunca inicia o ciclo sem um novo pulso de `START`.

### 3.2. Conversão GRAFCET $\rightarrow$ Ladder e Modo Manual

* **GRAFCET** $\rightarrow$ **Ladder:** As etapas `X1` (transporte, `M1`), `X2` (avanço, `Y1`) e `X3` (retorno, `Y2`) são implementadas como memórias `SET/RESET`. As transições são avaliadas antes dos disparos com base nas etapas do início da varredura; com `RUN = 0`, todas as etapas são zeradas.

* **Modo Manual:** Respeita `SAFE`, `STOP`, fins de curso (`Y1` somente sem `B3`; `Y2` somente sem `B2`; `M1` somente com `B2`) e intertravamento mútuo `Y1`/`Y2`. Após `STOP` ou perda da HMI, um comando mantido não retoma o movimento (`MAN_ARM`), exigindo soltar e acionar novamente.

### 3.3. Integração Supervisória (MQTT)

* Tópicos publicados a partir do gateway: `fabrica/celula11/estado`, `fabrica/celula11/producao`, `fabrica/celula11/alarme` e `fabrica/celula11/manutencao`.

* Políticas de QoS e retenção estão detalhadas na página **Rede** (`hmi_rede.pdf`). O canal MQTT é exclusivamente unidirecional para telemetria e **não comanda a célula**.

## 🧪 4. Verificação, Testes e Auditoria

| Critério de Conferência | Resultado |
| :--- | :--- |
| Casos com resultado esperado pré-definido no motor do PLC Simulator Online (13 sequências, 270 varreduras) | **66/66 aprovados** |
| Comparação motor da plataforma $\times$ interpretador independente (varredura a varredura) | **3.510/3.510 registros idênticos** |
| Invariantes em todas as varreduras (`Y1·Y2` nunca; etapa única; `X0`/`X4` exclusivas; bloqueios de segurança e fins de curso; partida por borda válida) | **8/8 sem violação** |
| Análise de mutação (programas com defeito proposital — 12 mutantes) | **12/12 reprovados nos casos previstos** |
| Capturas da interface conferidas contra o estado interno do motor | **11/11 validadas** |
| Consistência de tags entre `io.csv`, programa Ladder, diagramas e testes | **40/40 consistentes** |

* **Validação da Fronteira de Timeout (`T04a`, `T04b`):** Com o avanço ativo e sem `B3`, na **45ª varredura (**$2.970\text{ ms}$**)** o sistema permanece sem falha; na **46ª varredura (**$3.036\text{ ms}$**)** o alarme, a transição para `FAULT` e o desligamento de `Y1` ocorrem na mesma varredura.

### Reprodução dos Artefatos (Repositório `Entregas/TP11/simulacao/`)

```bash
python gera.py tp11-celula
node chrome.mjs abre <porta> <perfil>
node testa_nativo.mjs tp11-celula
node captura.mjs tp11-celula
python verifica.py tp11-celula
python diagramas.py
python dossie.py
```

## ⚠️ 5. Decisões de Projeto e Divergências Documentadas

1. **Separação entre `SAFE` e `FAULT`:** Adotou-se a definição do enunciado ($\text{SAFE} = \text{E0\_OK} \cdot \text{G1\_OK}$) mantendo `FAULT` separado, pois incluir $\neg\text{FAULT}$ dentro de `SAFE` impediria o rearme do sistema (comportamento reproduzido e reprovado pelo mutante `MUT3`).

2. **Cobertura Estendida de Testes:** Mantidos os casos `T01`–`T06` do enunciado e adicionados `T07`–`T14` para cobrir retorno por `B2`, modo manual, fronteira de timeout, falha de sensor, `STOP`, energização, reset com `START` e reset mantido.

3. **Direção de Firewall e Modbus TCP:** O gateway (na DMZ) atua como cliente e inicia a conexão `TCP/502` no CLP utilizando apenas funções de leitura. A regra de firewall reflete o sentido da conexão (`Gateway -> CLP`, `TCP/502`), enquanto o diagrama de dados ilustra o fluxo da informação (`CLP -> Gateway`).

4. **Padronização do GRAFCET:** O diagrama foi redesenhado para garantir coerência entre transições, retorno por `B2` e tabela de etapas, adotando a nomenclatura `X0`–`X4` para evitar ambiguidade com o botão de emergência `E0`.

5. **Organização dos Arquivos:** Artefatos solicitados no enunciado mantidos na raiz; documentos complementares organizados em subpastas (`ladder/`, `testes/`, `comissionamento/`, `manutencao/`, `evidencias/`), com planilhas versionadas em CSV.

## 📚 6. Referências

* **IEC.** *IEC 61131-3:2025 — Programmable controllers — Part 3: Programming languages.* Genebra: International Electrotechnical Commission.

* **IEC.** *IEC 60848:2013 — GRAFCET specification language for sequential function charts.* Genebra: International Electrotechnical Commission.

* **ISO.** *ISO 12100:2010 — Safety of machinery — General principles for design — Risk assessment and risk reduction.* Genebra: International Organization for Standardization.

* **ISA.** *ISA-101.01 — Human Machine Interfaces for Process Automation Systems* e *ISA-18.2 — Management of Alarm Systems for the Process Industries.* Research Triangle Park: International Society of Automation.

* **IEC / NIST.** *IEC 62443 — Industrial communication networks: Network and system security* e *NIST SP 800-82 Rev. 3 — Guide to Operational Technology (OT) Security.*

* **MODBUS ORGANIZATION.** *Modbus Messaging on TCP/IP Implementation Guide.* Disponível em: <https://modbus.org/specs.php>.

* **OASIS.** *MQTT Version 5.0 / 3.1.1 — OASIS Standard.* Disponível em: <https://mqtt.org/>.

* **PLC SIMULATOR ONLINE.** *Documentation: Ladder logic, timers, counters and simulation engine.* Disponível em: <https://plcsimulator.online/docs/>.
