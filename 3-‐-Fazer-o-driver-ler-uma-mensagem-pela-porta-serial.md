# 🧩 Descrição da Implementação

 O objetivo desta tarefa foi implementar a função usb_read_serial() no arquivo serial.c, permitindo que o driver se comunique com o dispositivo SmartLamp via USB Serial e leia o valor atual do sensor de luminosidade (LDR).
      A função usb_read_serial() utiliza a chamada: usb_bulk_msg( )

 Essa função realiza a leitura da resposta enviada pelo firmware no formato: RES GET_LDR X

O processo de implementação consistiu em: 
* Utilizar usb_bulk_msg() para preencher o buffer usb_in_buffer com a resposta do dispositivo.
* Utilizar a variável actual_size para verificar o tamanho real da mensagem.
* Extrair o valor X da resposta.
* Converter X para inteiro.
* Atualizar a variável LDR_value.

Comandos Utilizados
* make: Compila o módulo do kernel (serial.c), gerando o arquivo [serial.ko](http://serial.ko/).
* sudo insmod [serial.ko](http://serial.ko/): Insere o módulo no kernel, ativando a leitura via porta serial.
* sudo dmesg: Exibe mensagens do kernel, incluindo logs gerados pelo driver com printk(), útil para verificar a resposta do SmartLamp.


# ⚠️ Dificuldades
Durante o desenvolvimento, encontramos diversas dificuldades ao lidar com buffers e strings no espaço do kernel:

* O buffer usb_in_buffer é um ponteiro bruto (raw pointer), o que exigiu atenção especial na leitura e interpretação dos dados.
* A função while usada para processar os bytes da resposta precisou de ajustes para retornar uma string completa.
* A leitura estava ocorrendo byte a byte, então foi necessário criar um vetor auxiliar para armazenar e concatenar os bytes recebidos corretamente.
* Além disso, o buffer estava incluindo lixo de memória junto à resposta válida, o que dificultou a extração exata do valor X.

![Passo 5](https://github.com/user-attachments/assets/39b67ae9-4a0e-423b-aaea-e2f7b2c9b551)



# ✅ Contribuições

**Amon**:  Implementou a função usb_read_serial() e a lógica principal de leitura.

**Alex**: Criou o vetor auxiliar para armazenar os bytes da resposta.

**Stella**: Identificou o erro na lógica da função while, que estava dificultando a leitura correta.

**Hellmut**: Auxiliou na construção e manipulação do vetor para montagem da resposta.

