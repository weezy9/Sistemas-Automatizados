# Semáforo Inteligente — Controle Automatizado de Cruzamento Urbano

*Disciplina:* Sistemas Automatizados – Engenharia de Software (USJT)  
*Professor:* Robson Calvetti  
*Avaliação:* A3 (2026.2)

---

## Objetivo do Projeto

Desenvolvimento, modelagem e simulação de um *Sistema Automatizado de Semáforo Inteligente* para o controle de tráfego de um cruzamento urbano de quatro acessos (Via A e Via B), integrando sinalização veicular e travessia de pedestres com foco em segurança, acessibilidade e adaptação à demanda.

---

## Arquitetura do Sistema

A solução foi estruturada em quatro camadas funcionais:

1. *Aquisição de Dados (Sensores):* botão de solicitação de travessia, sensor infravermelho (IR) de presença na faixa, sensores de fluxo veicular nas Vias A e B e sensor crepuscular de luminosidade (LDR_Escuro).
2. *Processamento e Controle (CLP / Ladder):* análise de demanda, temporização sequencial, retenção de pedidos (circuito de selo) e intertravamentos de segurança.
3. *Atuação (Atuadores):* semáforos veiculares (Via A e Via B), semáforo de pedestres, buzzer sonoro de acessibilidade e painel de status/contagem.
4. *Monitoramento (Opcional):* camada conceitual prevista para integração futura via rede (Wi-Fi/MQTT) com dashboard e registro de dados.

---

## Funcionamento e Regras Operacionais

- *Ciclo Veicular Sequencial:* alternância automática entre Via A e Via B com *20 s de sinal verde* e *3 s de amarelo*, protegidos por intervalos de segurança.
- *Tempo Adaptativo por Demanda:* sensores de presença estendem dinamicamente o tempo de verde para *25 s ou 30 s* quando há fila persistente na via ativa.
- *Prioridade e Travessia de Pedestres:*
  - Ao acionar o botão de pedestre (ou sensor IR) durante o verde dos carros, o controlador memoriza o pedido e reduz o tempo máximo do verde veicular de *20 s para 15 s*, antecipando a transição com segurança.
  - A travessia é calibrada em *13 s de verde* (com *buzzer sonoro* ativo para acessibilidade) seguidos de *7 s de vermelho piscante* para conclusão segura da passagem.
- *Intertravamentos de Segurança e Manutenção:* bloqueio mútuo por contatos normalmente fechados (NC) garantindo que fluxos conflitantes nunca recebam sinal verde simultaneamente, além de chave de manutenção (Manut) para parada segura e limpeza de estados.
- *Modo Noturno:* acionamento automático de iluminação urbana e faróis via sensor de luminosidade (LDR_Escuro).

---

## Como Foi Construído

### 1. Lógica de Controle em Ladder (PLC Fiddle — 20 Degraus)
Para validação limpa e legível diretamente no *PLC Fiddle, o núcleo essencial do controle foi otimizado para **20 degraus* usando lógica combinacional e intertravamento direto:
- *Degraus 1 a 8:* bloco de pedestres (retenção do pedido, liberação intertravada, 13 s de verde + buzzer, 7 s de vermelho piscante com clock e reset automático).
- *Degraus 9 e 10:* rotina de manutenção (Manut) para bloqueio seguro e limpeza de pedidos.
- *Degraus 11 a 20:* controle sequencial das Vias A e B (20 s de verde, 3 s de amarelo), bloqueio mútuo e saídas explícitas de Vermelho_A e Vermelho_B.

### 2. Simulador Interativo 3D/2D (HTML5 / CSS3 / JavaScript)
Ambiente web autocontido que executa em tempo real a malha completa de *95 redes Ladder e 16 temporizadores TON* (varredura de 20 ms), contando com:
- Cena isométrica *3D* com alternância para vista técnica *2D*;
- *20 pedestres diversos* distribuídos pelas quatro faixas;
- Alternância entre *Modo Noturno* e *Modo Diurno* (LDR_Escuro);
- Visualização ao vivo das redes Ladder energizadas e tabela de temporizadores;
- Bateria de *12 testes automatizados* executados diretamente no motor Ladder (incluindo validação de intertravamentos, tempos calibrados e redução de 20 s para 15 s no acionamento do botão).

---

## Como Executar

- *Simulador 3D/2D:* basta abrir o arquivo .html do simulador diretamente em qualquer navegador moderno (não requer instalação ou servidor).
- *Programa Ladder:* importe o arquivo .plcfiddle na plataforma [PLC Fiddle](https://www.plcfiddle.com/) e inicie a execução para testar entradas, bobinas e temporizadores em tempo real.

---

## Integrantes da Equipe
* Alissa Novais Wenceslau Ferreira - RA: 823115360
* Carlos Eduardo Basílio Vieira dos Santos - RA: 823148800
* Carol Ornelas de Almeida - RA: 823115679
* Jessica Thais Quenallata Cuela - RA: 82423659
* Mayara Borges de Carvalho - RA: 823113068
* Felipe Menegazzi Garofalo- RA: 824152542
* Támer Issa Ubaid - RA: 823119535
