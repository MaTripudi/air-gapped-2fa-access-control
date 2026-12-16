# 🔐 Sistema de Controle de Acesso Autônomo *Air-Gapped* (2FA Físico & Auditoria)

Protótipo de engenharia embarcada desenvolvido em **C++ (Arduino UNO)** com arquitetura **100% *air-gapped* (isolada de rede)** para controle de acesso físico local, autenticação de dois fatores em hardware, travamento automático inteligente, mitigação contra força bruta e geração de trilha de auditoria.

---

## 🎯 Problema e Decisão de Arquitetura

Soluções conectadas à internet ou à nuvem ampliam a superfície de ataque e dependem de conectividade contínua para operar. Este projeto adota **segurança por isolamento físico (*air-gapped*)** e processamento determinístico na borda (*edge*):

- **Sem conectividade externa:** Nenhuma interface Wi-Fi, Bluetooth ou dependência de servidor remoto para validar credenciais ou atuar na trava.
- **Autenticação de Dois Fatores em Hardware (2FA):** Combina posse física (**tag/cartão RFID MFRC522**) e conhecimento (**PIN no teclado matricial 4x4**).
- **Trava Inteligente com Detecção de Passagem (*Auto-Lock*):** Utiliza sensor ultrassônico (**HC-SR04**) para identificar a passagem pelo acesso e retrair/acionar a trava de forma automática, além de *timeout* de segurança caso ninguém atravesse.
- **Defesa contra Força Bruta (*Lockout*):** Bloqueia novas tentativas temporariamente e dispara sinalização de alerta após sequência de falhas.
- **Observabilidade e Auditoria:** Emite logs estruturados via porta Serial (`9600 baud`) para acompanhamento em tempo real e registro de auditoria local.

---

## ⚙️ Máquina de Estados e Fluxo Operacional

1. **`LOCKED / IDLE` (Bloqueado em Repouso):** Trava acionada (`0°`), LED vermelho ativo, aguardando leitura de credencial RFID autorizada.
2. **`AWAIT_PIN` (Segundo Fator):** Tag RFID válida reconhecida; sistema solicita a digitação do PIN no teclado matricial dentro da janela de tempo configurada.
3. **`UNLOCKED` (Acesso Liberado):** Credenciais validadas; trava liberada (`90°`), LED verde aceso, sinal sonoro de confirmação e monitoramento de passagem via HC-SR04 para *auto-lock*.
4. **`LOCKOUT` (Bloqueio Temporário):** Acionado após limite de tentativas inválidas, bloqueando o fluxo e emitindo alerta sonoro/visual até o encerramento do tempo de contenção.

---

## 🧩 Componentes Utilizados

- **1x** Placa Arduino UNO + Cabo USB
- **1x** Módulo RFID **RC522** (13.56 MHz) + Tag/Cartão
- **1x** Teclado de Membrana Matricial **4x4**
- **1x** Micro Servo Motor **SG90**
- **1x** Sensor Ultrassônico **HC-SR04**
- **2x** LEDs (1x Verde, 1x Vermelho)
- **2x** Resistores (220 Ω ou 330 Ω)
- **1x** Buzzer
- **Jumpers** (Macho-Macho e Macho-Fêmea) e Protoboard

---

## 🔌 Mapa de Conexões (Pinagem)

> ⚠️ **Atenção elétrica:** O módulo **RFID-RC522** deve ser alimentado em **3.3V** (nunca em `5V`). Mantenha o `GND` comum entre os componentes.

### Alimentação
| Origem no Arduino | Destino | Observação |
| :---: | :---: | :--- |
| `3.3V` | `RFID RC522 (3.3V)` | Alimentação exclusiva em 3.3V |
| `5V` | `Servo SG90`, `HC-SR04`, `Buzzer` | Barramento de 5V |
| `GND` | `GND comum` | Terra compartilhado entre módulos e Arduino |

### Módulo RFID RC522 (SPI)
| Pino do RC522 | Pino no Arduino UNO | Função |
| :---: | :---: | :--- |
| `SDA (SS)` | `D10` | Slave Select (SPI) |
| `SCK` | `D13` | Clock SPI |
| `MOSI` | `D11` | Master Out Slave In |
| `MISO` | `D12` | Master In Slave Out |
| `RST` | `D9` | Reset do módulo |
| `3.3V` | `3.3V` | Alimentação |
| `GND` | `GND` | Referência |

### Teclado Matricial 4x4, Atuador e Sensor de Passagem
| Componente / Pino | Pino no Arduino UNO | Função |
| :---: | :---: | :--- |
| **Teclado — Linha 1** | `D8` | Varredura de linha |
| **Teclado — Linha 2** | `D7` | Varredura de linha |
| **Teclado — Linha 3** | `D6` | Varredura de linha |
| **Teclado — Linha 4** | `D5` | Varredura de linha |
| **Teclado — Coluna 1** | `D4` | Varredura de coluna |
| **Teclado — Coluna 2** | `D3` | Varredura de coluna |
| **Teclado — Coluna 3** | `D2` | Varredura de coluna |
| **Teclado — Coluna 4** | `A0` | Varredura de coluna (pino analógico como digital) |
| **HC-SR04 — TRIG** | `A1` | Disparo do pulso ultrassônico |
| **HC-SR04 — ECHO** | `A2` | Leitura do eco de retorno |
| **Micro Servo SG90 — Sinal** | `A3` | Controle PWM da trava |
| **LED Verde (+ com resistor)** | `A4` | Indicador de acesso liberado |
| **LED Vermelho (+ com resistor)** | `A5` | Indicador de bloqueio / alerta |
| **Buzzer (+)** | `D1 (TX)` *(ou pino livre conforme layout)* | Sinalização sonora e alerta |

---

## 🛠️ Como Executar

1. Clone ou baixe este repositório:
   ```bash
   git clone [https://github.com/MaTripudi/air-gapped-access-control.git](https://github.com/MaTripudi/air-gapped-access-control.git)
