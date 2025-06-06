Welcome to the Hands-On-Linux wiki!

Neste utilizamos os seguintes materiais: 
    1 ESP32
    1 LED vermelho
    1 resistor de 220Ω (para o LED)
    1 LDR (sensor de luz)
    1 resistor de 10kΩ (para o divisor de tensão com o LDR)
    Jumpers (fios de conexão)
    1 protoboard

🔧 Como montamos o circuito:
1. Posicionamos o ESP32 na protoboard, posicionando o ESP32 no centro da protoboard, de forma que seus pinos ficassem distribuídos em ambos os lados do "canal" central. Assim conseguimos acessar todos os pinos com facilidade.

2. Conectamos a alimentação com um jumper, ligamos o pino GND do ESP32 (na parte inferior esquerda) à linha azul da protoboard, que usamos como referência de terra (GND). Em seguida, conectamos o pino 3V3 (na parte superior esquerda do ESP32) à linha vermelha da protoboard, representando a alimentação de 3,3V.

3. Conectamos o LED com o ânodo (perna maior) conectado ao pino GPIO 15 do ESP32 (terceiro pino da esquerda para a direita na parte superior).
A perna menor (cátodo) conectamos a um resistor de 220Ω, e ligamos a outra extremidade do resistor à linha azul (GND) da protoboard. Dessa forma, conseguimos controlar o LED digitalmente.

4. Conectamos o sensor LDR com uma das pernas conectadas diretamente à linha de alimentação (3.3V) da protoboard. A outra perna conectamos a uma trilha da protoboard onde também ligamos um resistor de 10kΩ, com a outra ponta ligada ao GND. Um fio jumper que conecta esse mesmo ponto ao pino GPIO 2 do ESP32 (quarto pino do lado direito, de cima para baixo).

Assim, montamos um divisor de tensão que nos permite medir a luminosidade ambiente através do pino analógico GPIO 2.

![1749250846257](https://github.com/user-attachments/assets/d29d803d-9b69-4901-99fe-06c2666009f3)
![1749250864606](https://github.com/user-attachments/assets/30bdbf44-e83c-4348-b17a-127990e4a6d5)


Inicialmente, fizemos a montagem, porém para programação da firmware e teste não era permitido levar os microcontroladores ESP32 para casa, então reproduzimos o experimento no [Wokwi DevTitan-HdO01](https://wokwi.com/projects/433011844918668289) para desenvolver o firmware de acordo com o requisitos solicitados.

![Wokwi DevTitan-HdO01](https://github.com/user-attachments/assets/2bdc7485-67df-4978-862a-2deba0ac2fb7)
 
