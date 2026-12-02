# I.O.T-TERRA — Sistema de Irrigação Automática com ESP32

Firmware e diagrama técnico do projeto **TERRA**, um sistema de irrigação automática baseado em **ESP32 (ESP-WROOM-32)** com sensor capacitivo de umidade do solo V2.0 (HW-390), indicação por LED e acionamento de bomba submersível via interface de potência (MOSFET).

## Estrutura do Repositório

- [`Terra_ESP32/Terra_ESP32.ino`](Terra_ESP32/Terra_ESP32.ino) — Sketch Arduino para ESP32 com máquina de estados (`ControleTerra`), calibração persistente em NVS (`Preferences`), proteção por tempo máximo de irrigação e pausa de absorção.
- [`docs/irrigacao-esp32.html`](docs/irrigacao-esp32.html) — Folha de desenho técnico interativa com esquema de ligação e lista de conexões na protoboard.

## Pinagem Atual no Firmware (`Terra_ESP32.ino`)

| Componente | Pino ESP32 | Observação |
| :--- | :--- | :--- |
| Sensor capacitivo de umidade (AOUT) | `GPIO 4` (`D4`) | ADC2 — ao habilitar Wi-Fi/API de clima futuramente, mover para pino ADC1 (`GPIO 34`, `32`, `33` ou `35`). |
| LED indicador de status/bomba | `GPIO 18` | Conectar com resistor em série ao ânodo; cátodo ao `GND`. |
| Comando da bomba (interface MOSFET) | `GPIO 26` | **Bloqueada por segurança** (`HABILITAR_BOMBA = false`). Nunca ligar o motor diretamente ao GPIO. |

> **Nota:** O diagrama em [`docs/irrigacao-esp32.html`](docs/irrigacao-esp32.html) prevê a bomba no `D23` e LEDs em `D25`, `D26` e `D27`. Ajuste as constantes `PINO_*` no topo de `Terra_ESP32.ino` antes de habilitar a saída física da bomba.

## Comandos via Monitor Serial

Configure o Monitor Serial da Arduino IDE em **115200 baud** com final de linha **"Nova linha"**:

| Comando | Função |
| :--- | :--- |
| `seco` | Registra a leitura atual do sensor (solo seco) como referência `0%` |
| `umido` | Registra a leitura atual do sensor (solo úmido drenado) como referência `100%` |
| `auto` | Inicia o controle automático (exige calibração válida) |
| `parar` | Interrompe imediatamente o controle e desliga a saída/LED |
| `led` | Alterna o LED para teste de ligação (com o controle parado) |
| `status` | Exibe ADC atual, umidade estimada, estado da máquina e ciclos |
| `ajuda` | Lista os comandos disponíveis |

## Segurança

- A constante `HABILITAR_BOMBA` permanece `false` por padrão para permitir testes e calibração seguros apenas com o LED.
- Só altere `HABILITAR_BOMBA` para `true` após validar a etapa de potência (MOSFET/driver, diodo de roda livre, fonte dedicada da bomba e `GND` comum).
