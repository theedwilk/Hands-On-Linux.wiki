# 2 - Compilar e rodar o driver mínimo no notebook

Nesta tarefa utilizamos os arquivos presentes na pasta `smartlamp-kernel-module`, em especial o arquivo `probe.c` que representa o driver mínimo a ser compilado e testado.

---

## 🧰 Etapas realizadas

Acessamos o diretório do projeto com o comando:

```bash
cd ~/Hands-On-Linux/smartlamp-kernel-module

Abrimos o arquivo Makefile e alteramos para que ele compilasse o arquivo probe.c como módulo. Para isso, modificamos a linha correspondente adicionando:

obj-m += probe.o

Depois disso, executamos o comando make para compilar o driver:

```bash
make

Esse processo gerou o arquivo probe.ko, que é o módulo carregável do kernel.

## 🔎 Descobrindo o ID do dispositivo SmartLamp

Com o ESP32 conectado na porta USB do notebook, utilizamos o comando:

```bash
lsusb

Ele retornou uma linha contendo:


Bus 001 Device 007: ID 10c4:ea60 Silicon Labs CP210x UART Bridge

Esses valores (Vendor ID 10c4 e Product ID ea60) são os que foram usados no probe.c com a diretiva MODULE_ALIAS, permitindo que o kernel associe nosso módulo ao dispositivo automaticamente quando ele for conectado.

## ⚙️ Carregando e testando o driver

Para inserir o módulo compilado no kernel, usamos:


sudo insmod probe.ko

Verificamos se o módulo foi carregado com sucesso utilizando:


lsmod | grep probe

E por fim, rodamos:


sudo dmesg

Esse comando mostrou a mensagem esperada, indicando que o driver respondeu corretamente à conexão do dispositivo:
"SmartLamp: Dispositivo conectado ..."

E ao desconectarmos o ESP32 da USB, também apareceu:
"SmartLamp: Dispositivo desconectado."

## 🖼️ Evidência de funcionamento

![task2](https://github.com/user-attachments/assets/f3902fd8-17e8-47df-a0d8-8115f2fbe01b)

