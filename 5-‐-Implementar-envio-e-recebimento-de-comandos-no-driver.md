  A função **usb_bulk_msg** é usada para fazer a comunicação entre o driver e o dispositivo USB, no caso o SmartLamp. Ela é responsável tanto por enviar comandos quanto por receber respostas do dispositivo. Essa função é bloqueante, ou seja, ela espera até que a operação termine ou atinja o tempo limite.

  Durante o desenvolvimento, usamos a usb_bulk_msg duas vezes: primeiro para enviar comandos usando o buffer usb_out_buffer, e depois para receber as respostas usando usb_in_buffer.

  Na Task 3, tivemos dificuldades com a leitura da resposta do dispositivo. Era necessário concatenar os bytes recebidos, pois às vezes a resposta vinha quebrada em partes. Além disso, havia lixo de memória nos buffers, o que atrapalhava a comparação com a resposta esperada. Já na Task 5, corrigimos isso fazendo a limpeza correta dos buffers antes de usá-los, o que garantiu que a resposta viesse limpa e processável.

![LIMPANDO](https://github.com/user-attachments/assets/4a3dbb20-b01a-4590-ba64-c978f1488eec)

  Um problema que enfrentamos foi o uso de buffers alocados de forma estática dentro da função usb_send_cmd, o que gerava o erro: “transfer buffer is on stack”. A solução foi declarar os buffers globalmente e alocá-los dinamicamente na função usb_probe, liberando-os depois em usb_disconnect.

![PROBLEMA](https://github.com/user-attachments/assets/92e013c3-0ca6-4450-92d8-8282a9e3f5f8)

Alguns exemplos da nossa prática:

 * Leitura do valor atual do LED:
![LED](https://github.com/user-attachments/assets/04789f7d-f99a-420e-89ff-281af1cca208)

 * Alteração da intensidade do LED:
![ALTERACAO](https://github.com/user-attachments/assets/d02fa048-6829-436d-8f83-b8ce1acf437d)

 * Leitura do sensor de luz:
![LDR](https://github.com/user-attachments/assets/a36b2c90-a480-4b9d-b9ce-037517f88390)


Com isso, conseguimos implementar com sucesso o envio e recebimento de comandos entre o driver e o SmartLamp, tornando possível o controle da lâmpada e a leitura dos sensores.


Link para demonstração de tudo funcionado: [Smartlamp](https://drive.google.com/drive/folders/1j9QzOpVvo-lnnvgc7Dfy8_kREJwNn7ie?usp=sharing)