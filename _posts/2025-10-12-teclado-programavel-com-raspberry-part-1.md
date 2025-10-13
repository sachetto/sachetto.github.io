## Considerações iniciais

**Fala galera!** Demorei, mas estou de volta. E, pelo rítmo, deve ser assim que vai funcionar isso aqui (posts anuais kkkkkk).

Dessa vez quero compartilhar com vocês um projeto que eu já tinha na cabeça a bastante tempo, mas que eu nunca tinha parado realmente para colocar em prática. 

Este post representa uma PoC (Proof of Concept - Prova de Conceito) de um projeto um pouco maior e mais pessoa, que por enquanto vou manter fora dos holofotes. 

A ideia dessa PoC é simples, mas divertida: criar um teclado de computador com apenas uma única tecla.

## O que você precisará
 - Uma Raspberry Pi (Raspberry Pi Zero, Zero W, or Zero 2 W - são opções as recomendadas)
 - Um cabo USB (**ATENÇÃO!** Ele precisa ser um cabo de **dados**, e não aqueles usados apenas para carregamento de dispositivos.)

## Introdução
Eu resolvi dividir o conteúdo em dois posts para não ficar algo muito extenso. Neste primeor post, vou mostrar o passo a passo que eu utilizei para desenvolver o teclado "monotecla" usando uma Raspberry Pi zero W e um push botton. Por opção pessoal, decidi implementar tudo em linguagem C!!

O projeto pode ser dividido em duas partes principais:

1. Fazer o computador reconhecer a Raspberry, conectada via USB, como um periférico. No nosso caso, esse periférico será um teclado.  
A figura abaixo mostra o antes e o depois da conexão da Raspberry no computador — note que um novo dispositivo “Keyboard” aparece.  

![HID Keyboard](../../../assets/images/dispositivos.png)

2. Detectar o pressionamento do botão usando uma das GPIOs da Raspberry.  
A imagem a seguir mostra o diagrama de pinos da Raspberry Pi Zero W (RPi) e um exemplo de ligação de um push button.  
O botão foi conectado ao VCC, ao GPIO 17 (pino 11) e ao 3V3 (pino 1).  

![GPIO](../../../assets/images/pi_zero_w_pinout.jpg)

Por que escolhi a Raspberry?  
Eu precisava de um dispositivo com uma porta USB OTG, e a Raspberry Pi Zero W que eu tinha parada em casa atendia perfeitamente.  
Cheguei a considerar usar um Arduino Uno, mas como ele não possui uma porta OTG, daria mais trabalho. Até dá pra fazer algumas adaptações, mas optei pelo caminho mais prático.

## Entendendo um pouco o modo USB Gadget

A ideia de configurar a RPi com um USB Gadget é permitir que ela se comporte como um periférico quando conectada a outro computador.
Em vez de atuar como um dispositivo host, a RPi pode emular diferentes tipos de dispositivos, como:

 - Teclado (HID)
 - Mouse (HID)
 - Adaptador Ethernet
 - Dispositivo de armazenamento
 - Porta serial

Para isso, é necessário utilizar o driver dwc2 e o framework USB Gadget disponível no Linux.

Pensando em facilitar para quem quiser reproduzir esse projeto, preparei um tutorial passo a passo com todos os procedimentos que utilizei para realizar essa configuração.

## Habilitando o modo USB Gadget

Para habilitar o controlador OTG da RPi, precisamos realizar algumas configurações no sistema.

 - Editar o arquivo `/boot/config.txt`, adicionando a linha `dtoverlay=dwc2`.

```bash
sudo nano /boot/config.txt
```

 - Em seguida, edite o arquivo `boot/cmdline.txt` (`sudo nano /boot/cmdline.txt`). Esse arquivo contém uma única linha, e nela devemos inserir `modules-load=dwc2` logo após o comando `rootwait`.

 - Salve o arquivo e reinicie a Rasp

```bash
sudo reboot
```

Após a reinicialização, a RPi estará pronta para que possamos criar o dispositivo USB.

## Criando o Gadget HID
É aqui que a RPi realmente começa a se comportar como um teclado.

 - Primeiro, carregue o módulo libcomposite. Esse módulo funciona como uma camada de abstração dentro do subsistema USB do Linux, permitindo criar múltiplos dispositivos USB virtuais (como teclado, mouse ou armazenamento) em um único hardware físico. 

```bash
sudo modprobe libcomposite
```

 - Agora, vamos criar um diretório para o nosso gadget:

```bash
cd /sys/kernel/config/usb_gadget/
sudo mkdir keyboard
cd keyboard
```

### Configurando os identificadores USB

 - Esses identificadores informam ao sistema operacional do computador host quem é o fabricante, qual o produto e a versão do dispositivo. Os valores usados aqui são apenas exemplos — você pode alterá-los se quiser personalizar o dispositivo.

```bash
echo 0x1d6b > idVendor    # Linux Foundation
echo 0x0104 > idProduct   # Example product ID
echo 0x0100 > bcdDevice   # Device release number
echo 0x0200 > bcdUSB      # USB 2.0
```

### Adicionando as strings de descrição

 - Essas strings são informações legíveis que aparecem quando o dispositivo é reconhecido pelo computador, como o nome do fabricante e o nome do produto. O código 0x409 indica o idioma (no caso, inglês dos EUA).

```bash
mkdir strings/0x409
echo "1234567890" > strings/0x409/serialnumber
echo "Raspberry Pi" > strings/0x409/manufacturer
echo "Pi Keyboard" > strings/0x409/product
```

### Criando a configuração do gadget

 - Cada dispositivo USB pode ter uma ou mais configurações, que agrupam suas funções (por exemplo, um teclado pode ser parte de uma configuração que também inclui um mouse). Aqui, estamos criando uma única configuração para o teclado HID.

```bash
mkdir configs/c.1
mkdir configs/c.1/strings/0x409
echo "Config 1: HID Keyboard" > configs/c.1/strings/0x409/configuration
echo 120 > configs/c.1/MaxPower
```
 
### Definindo a função HID

 - Agora, criamos a função HID (Human Interface Device), que é o tipo de dispositivo usado por teclados, mouses e outros periféricos de entrada.

```bash
mkdir functions/hid.usb0
echo 1 > functions/hid.usb0/protocol      # Keyboard protocol
echo 1 > functions/hid.usb0/subclass      # Boot interface
echo 8 > functions/hid.usb0/report_length # 8-byte reports
```

 - Em seguida, adicionamos a descrição do relatório HID, que define como as teclas são codificadas e enviadas ao computador.
 Cada sequência hexadecimal abaixo representa um campo da especificação HID que descreve botões, modificadores e intervalos de códigos de tecla.

```bash
echo -ne \
'\x05\x01\x09\x06\xa1\x01\x05\x07\x19\xe0\x29\xe7\x15\x00\x25\x01\x75\x01\x95\x08\x81\x02\x95\x01\x75\x08\x81\x03\x95\x05\x75\x01\x05\x08\x19\x01\x29\x05\x91\x02\x95\x01\x75\x03\x91\x03\x95\x06\x75\x08\x15\x00\x25\x65\x05\x07\x19\x00\x29\x65\x81\x00\xc0' \
> functions/hid.usb0/report_desc
```

### Vinculando a função HID à configuração

 - Aqui, fazemos o “link simbólico” entre a função HID e a configuração criada anteriormente, dizendo ao sistema que essa função faz parte do nosso dispositivo.

```bash
ln -s functions/hid.usb0 configs/c.1/
```

### Ativando o Gadget

 - Primeiro, identifique o controlador USB disponível:

```bash
ls /sys/class/udc
```

 - Depois, vincule o gadget a esse controlador (o nome pode variar dependendo do modelo):

```bash
echo 20980000.usb > UDC
```

Se tudo deu certo, o arquivo `/dev/hidg0` será criado. Para confirmar, execute: `/dev/hidg0` e ver se haverá saída.

Se ele existir, seu gadget HID está ativo!  
Agora, ao conectar a RPi em um computador, ela deve ser reconhecida como um teclado.

### Testando o envio de teclas

 - Podemos testar o teclado manualmente enviando “keystrokes” (pressionamentos de tecla) diretamente para o dispositivo `/dev/hidg0`.

 - Exemplo: pressionando e soltando a letra "a":

```bash
# Press 'a'
echo -ne '\x00\x00\x04\x00\x00\x00\x00\x00' > /dev/hidg0
# Release
echo -ne '\x00\x00\x00\x00\x00\x00\x00\x00' > /dev/hidg0
```

Por enquanto, toda essa configuração permanece ativa apenas até o próximo reboot.
Se a RPi for reiniciada, será necessário refazer todo o processo.

Para resolver isso, criei um script que executa automaticamente essas configurações a cada inicialização da RPi.

## Automatizando a configuração com um script

O script abaixo reúne todas as configurações necessárias para criar o dispositivo HID que montamos manualmente nos passos anteriores.
Ele deve ser criado em `/usr/bin/` e, no meu caso, o nome escolhido foi `keyboard_gadget.sh`.

O script abaixo reuni todas as configurações necessárias para criar o dispositivo HID que fizemos acima. Ele deve ser criado em `/usr/bin/` e, no meu caso, dei a ele o nome de `keyboard_gadget.sh`.

```bash
#!/bin/bash
modprobe libcomposite
cd /sys/kernel/config/usb_gadget/
mkdir -p keyboard
cd keyboard

echo 0x1d6b > idVendor
echo 0x0104 > idProduct
echo 0x0100 > bcdDevice
echo 0x0200 > bcdUSB

mkdir -p strings/0x409
echo "1234567890" > strings/0x409/serialnumber
echo "Raspberry Pi" > strings/0x409/manufacturer
echo "Pi Keyboard" > strings/0x409/product

mkdir -p configs/c.1/strings/0x409
echo "Config 1: HID Keyboard" > configs/c.1/strings/0x409/configuration
echo 120 > configs/c.1/MaxPower

mkdir -p functions/hid.usb0
echo 1 > functions/hid.usb0/protocol
echo 1 > functions/hid.usb0/subclass
echo 8 > functions/hid.usb0/report_length
echo -ne \
'\x05\x01\x09\x06\xa1\x01\x05\x07\x19\xe0\x29\xe7\x15\x00\x25\x01\x75\x01\x95\x08\x81\x02\x95\x01\x75\x08\x81\x03\x95\x05\x75\x01\x05\x08\x19\x01\x29\x05\x91\x02\x95\x01\x75\x03\x91\x03\x95\x06\x75\x08\x15\x00\x25\x65\x05\x07\x19\x00\x29\x65\x81\x00\xc0' \
> functions/hid.usb0/report_desc

ln -s functions/hid.usb0 configs/c.1/
udc=$(ls /sys/class/udc | head -n 1)
echo $udc > UDC
```

 - Dê permissão de execução ao script:

```bash
sudo chmod +x /usr/bin/keyboard_gadget.sh
```

### Criando um serviço do systemd

Com o script pronto e executável, podemos automatizar sua execução a cada inicialização da RPi criando um serviço do systemd.

Para isso, crie o arquivo `keyboard_gadget.service` dentro de `/etc/systemd/system/` com o seguinte conteúdo:

```ini 
[Unit]
Description=USB HID Keyboard Gadget
After=multi-user.target

[Service]
ExecStart=/usr/bin/keyboard_gadget.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Esse arquivo define um serviço simples que executa o script assim que o sistema entra no modo multiusuário, garantindo que o gadget USB seja configurado automaticamente após o boot.

### Ativando o serviço

Por fim, habilite o serviço para que ele seja iniciado automaticamente em todos os boots:

```bash
sudo systemctl enable keyboard_gadget.service
```

Com esses passos concluídos, toda vez que a RPi for ligada, ela será configurada automaticamente como um dispositivo HID (teclado).
Assim, você não precisará repetir manualmente os comandos sempre que reiniciar o sistema.


# Referências:
 - [Raspberry Pi USB Gadget Docs](https://randomnerdtutorials.com/raspberry-pi-zero-usb-keyboard-hid/)
 - [Blog](https://blog.gistre.epita.fr/posts/ivan.imbert-2024-09-09-the_usb_keyboard_protocol/)
 - [Linux Kernel Gadget API](https://github.com/raspberrypi/firmware/blob/master/boot/overlays/README)