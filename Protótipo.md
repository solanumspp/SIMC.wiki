## Objetivo:

Este guia irá te auxiliar a entender o funcionamento do código e conexões para o desenvolver o Sensor Inteligente de Monóxido de Carbono e Assinatura Térmica, que notifica o risco de incêndio via Telegram.

## Materiais necessários para este protótipo inicial:

- Computador com Arduino IDE instalado
- Módulo ESP32
- Cabo USB
- Sensor Keyes KY-026 para detecção de radiação infravermelha
- Display LCD 16x2 tipo LCD1602
- Módulo IIC LCM1602 para displays LCD 16x2
- Protoboard 2420 pontos

## Etapas:

### 1. Conexão do hardware:

Conecte o sensor MQ-9 ao ESP32:
VCC do sensor ao pino VCC do ESP32
GND do sensor ao pino GND do ESP32
Pino de saída de dados do sensor (D0) a um pino digital do ESP32 (ex: pino D2)
Conecte o módulo GSM/GPRS ao ESP32:
VCC do módulo ao pino VCC do ESP32
GND do módulo ao pino GND do ESP32
TX do módulo ao pino RX do ESP32 (ex: pino RX)
RX do módulo ao pino TX do ESP32 (ex: pino TX)

### 2. Configuração do software:

Instale as bibliotecas necessárias:
Biblioteca Adafruit_MQ9: [URL inválido removido]
Biblioteca TinyGSM: [URL inválido removido]
Crie um novo sketch no Arduino IDE.

---------------------------------------------------------------------------------
Incluindo as bibliotecas:
`C++`
`#include <Adafruit_MQ9.h>`
`#include <TinyGSM.h>`
`Use o código com cuidado.`

Definição das constantes:
`C++`
`#define MQ9_PIN D2 // Pino do sensor MQ-9`
`#define NUMERO_TELEFONE "+5511999999999" // Número de telefone para notificação`
`#define MENSAGEM_ALERTA "ATENÇÃO: Monóxido de carbono detectado! Risco de incêndio!"`

Criação as instâncias das classes:
`C++`
`Adafruit_MQ9 mq9(MQ9_PIN);`
`TinyGSM modem(Serial);`
`Use o código com cuidado.`
`content_copy`

Configuração do modem:
`C++`
`modem.restart();`
`modem.init();`
`modem.setGPRSNetwork("operadora", "usuario", "senha");`

Função para ler o valor do sensor MQ-9:
`C++`
`float readMQ9() {`
  `return mq9.getValue(MQ9_PPM);`
`}`

Função para enviar SMS de alerta:
`C++`
`void enviarSMSAlerta() {`
  `modem.sendSMS(NUMERO_TELEFONE, MENSAGEM_ALERTA);`
`}`

Função principal setup():
`C++`
`void setup() {`
  `Serial.begin(115200);`
  `mq9.begin();`
  `delay(2000); // Tempo para estabilização do sensor`
`}`


Função principal loop():
`C++`
`void loop() {`
  `float ppmCO = readMQ9();`
  `Serial.print("PPM CO: ");`
  `Serial.println(ppmCO);`

  `if (ppmCO > 50) { // Definir limite de ppmCO para acionar alerta`
    `enviarSMSAlerta();`
    `while (1); // Loop infinito para evitar envio de SMS repetidos`
  `}`

  `delay(1000); // Intervalo de leitura do sensor`
`}`

---------------------------------------------------------------------------------

### 3. Compilação e upload:

Compile o código no Arduino IDE.
Faça o upload do código para o ESP32 via cabo USB.

### 4. Teste e validação:

Exponha o sensor MQ-9 a uma fonte de monóxido de carbono.
Verifique se o SMS de alerta foi enviado para o número de telefone especificado.

