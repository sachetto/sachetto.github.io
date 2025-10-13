## Programando a aplicação

Ok, até aqui foi a parte mais trabalhosa!
Vimos como configurar o driver da RPi para permitir o uso de sua porta USB em modo HID, de modo que ela se comporte como um periférico — no nosso caso, um teclado.

Agora vem a parte divertida: a implementação da lógica do teclado **em C**.

Como mencionei no início do post, minha intenção era desenvolver o projeto completamente em **linguagem C**.
O primeiro passo, portanto, foi criar uma lógica simples que simulasse o pressionamento de uma tecla.

Durante os testes anteriores, quando enviamos o caractere 'a', a RPi enviou 8 bytes de dados através do dispositivo `/dev/hidg0`.
Esses bytes representam o estado das teclas e modificadores conforme o protocolo HID de teclados.

Para quem quiser se aprofundar nesse assunto, recomendo a leitura deste excelente artigo que explica o protocolo em detalhes:
👉 [The USB Keyboard Protocol – Ivan Imbert (2024)](https://blog.gistre.epita.fr/posts/ivan.imbert-2024-09-09-the_usb_keyboard_protocol/)

Como cada tecla no protocolo HID possui um código próprio, minha ideia foi buscar alguma biblioteca que já contivesse esses mapeamentos prontos — e, claro, encontrei uma!

Como dizem: “*nada se cria, tudo se copia*” 😄
Encontrei um arquivo chamado *keycodes.h*, disponível no projeto [QMK Firmware](https://github.com/qmk/qmk_firmware/blob/master/quantum/keycodes.h), que é um firmware open source para teclados mecânicos.

Esse arquivo contém a definição dos códigos de todas as teclas, seguindo o padrão HID, o que facilita bastante a implementação.
Com ele, pude simplesmente importar os códigos necessários em vez de mapeá-los manualmente.

Abaixo um exemplo de códio para algumas teclas do teclado:

```c
    KC_A = 0x0004,
    KC_B = 0x0005,
    KC_C = 0x0006,
    KC_D = 0x0007,
    KC_E = 0x0008,
    KC_F = 0x0009,
    KC_G = 0x000A,
    KC_H = 0x000B,
    KC_I = 0x000C,
```

Eu peguei apenas o arquivo de keycodes, porque queria desenvolver o resto das funcionalidades do zero.

Com os códigos das teclas disponíveis, criei uma versão bem simples para tentar "pressionar" várias teclas em sequência:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>

#include "keycodes.h"

int sentLetter(int fd, unsigned char value)
{
    unsigned char report[8] = {0}; 
    report[2] = value;

    if (write(fd, report, sizeof(report)) < 0) {
        perror("Write failed");
        close(fd);
        return 1;
    }

    // Small delay to simulate key hold time
    usleep(100000); // 100ms

    // Release key (send all zero report)
    memset(report, 0, sizeof(report));
    if (write(fd, report, sizeof(report)) < 0) {
        perror("Write failed (release)");
        return 1;
    }

    return 0;
}

int main()
{
    int fd;
    const char *device = "/dev/hidg0";

    // Open the HID gadget device
    fd = open(device, O_RDWR);
    if (fd < 0) {
        perror("Failed to open HID device");
        return 1;
    }

    // Small delay to switch to target window
    usleep(5000000); // 5 seconds

    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_A);
    sentLetter(fd, KC_ENTER);

    close(fd);
    return 0;
}
```

### O que está acontecendo (explicação passo a passo)

 - Na `main` eu defino o caminho do dispositivo HID (`/dev/hidg0`) — é o dispositivo que criamos quando ativamos o gadget HID na RPi.

 - Abrimos o dispositivo com `open(...)` como se fosse uma porta serial — escrita direta em `/dev/hidg0` envia os relatórios HID para o host.

 - Os 5 segundos (`usleep(5000000)`) dão tempo para você trocar de janela no computador host (por exemplo, abrir o Bloco de Notas) — caso você esteja desenvolvendo via SSH na RPi e o host seja a mesma máquina, isso evita que as teclas sejam “digitadas” na janela errada.

 - A função `sentLetter` monta um relatório HID de 8 bytes (a estrutura padrão para teclados HID simples):

    - report[2] (índice 2, terceira posição) recebe o keycode da tecla que queremos “pressionar” (por exemplo KC_A).

    - Primeiro fazemos o write com esse relatório (simula pressionar a tecla).

    - Esperamos um pequeno intervalo (100 ms) para simular o tempo de manutenção da tecla.

    - Enviamos um relatório todo zero (simula o release — soltar a tecla).

 - O write pode falhar — o código agora checa o retorno e reporta via perror se algo acontecer.


### Compilação e execução

 - Compile com:

```bash
gcc -o keyboard keyboard.c
```

 - Provavelmente você precisará de permissões root para abrir `/dev/hidg0`. Execute com sudo ou ajuste permissões do dispositivo:

```c
sudo ./keyboard
```

### Capturando o estado do botão via GPIO

Uma vez que o teste com a escrita direta em `/dev/hidg0` funcionou, passei para a próxima etapa: capturar o pressionamento de um botão físico via GPIO da RPi. Para facilitar a interface com o hardware, procurei por uma biblioteca pronta e encontrei a [WiringPi](https://github.com/WiringPi/WiringPi) .

Segui o README da própria biblioteca: clonei o repositório na RPi e executei o script `./build` para compilar/instalar.

A partir do exemplo de leitura de pino digital da biblioteca fiz pequenas modificações e cheguei a um código simples cujo objetivo era apenas detectar quando o botão sobe (press) e quando desce (release):

```c
#include <wiringPi.h> // Include WiringPi library!
#include <stdio.h>

typedef struct 
{
    int pin;
    int state;
    int last_state;
}button_st;

static button_st button1 = {17, LOW, LOW};


int main(void)
{
    int value = LOW;

    printf("Start\n");

    // uses BCM numbering of the GPIOs and directly accesses the GPIO registers.
    wiringPiSetupGpio();

    // pin mode ..(INPUT, OUTPUT, PWM_OUTPUT, GPIO_CLOCK)
    // set pin 17 to input
    pinMode(button1.pin, INPUT);

    // pull up/down mode (PUD_OFF, PUD_UP, PUD_DOWN) => down
    pullUpDnControl(button1.pin, PUD_DOWN);

    while (1)
    {
        button1.state = digitalRead(button1.pin);

        if (HIGH == button1.state && LOW == button1.last_state)
        {
            printf("PINO EM ALTO!\n");
            button1.last_state = button1.state;
        }
        else if (LOW == button1.state && HIGH == button1.last_state)
        {
            printf("PINO EM BAIXO!\n");
            button1.last_state = button1.state;
        }
    }
}

```

A ideia é simples: detectar borda de subida e descida para saber quando o botão foi pressionado e liberado.

### Integrando GPIO + HID

Com os dois testes funcionando (envio de teclas via `/dev/hidg0` e leitura de GPIO), juntei as funcionalidades em um único programa. Abaixo está a versão aprimorada e pronta para uso. Principais melhorias nesta versão:

```c
#include <wiringPi.h> // Include WiringPi library!
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <fcntl.h>
#include <unistd.h>

#include "keycodes.h"

typedef struct 
{
    int pin;
    int state;
    int last_state;
}button_st;

static button_st button1 = {17, LOW, LOW};

int sentLetter(int fd, unsigned char value)
{
    unsigned char report[8] = {0}; 
    report[2] = value;

    if (write(fd, report, sizeof(report)) < 0) {
        perror("Write failed");
        close(fd);
        return 1;
    }

    // Small delay to simulate key hold time
    usleep(100000); // 100ms

    // Release key (send all zero report)
    memset(report, 0, sizeof(report));
    if (write(fd, report, sizeof(report)) < 0) {
        perror("Write failed (release)");
    }
}

int main()
{
    int fd;
    const char *device = "/dev/hidg0";

    // Open the HID gadget device
    fd = open(device, O_RDWR);
    if (fd < 0) {
        perror("Failed to open HID device");
        return 1;
    }

    // Initialize WiringPi and set up the button pin
    wiringPiSetupGpio();
    pinMode(button1.pin, INPUT);
    pullUpDnControl(button1.pin, PUD_DOWN);

    while (1)
    {
        button1.state = digitalRead(button1.pin);

        if (HIGH == button1.state && LOW == button1.last_state)
        {
            printf("PINO EM ALTO!\n");
            button1.last_state = button1.state;

            sentLetter(fd, KC_A);
            sentLetter(fd, KC_A);
            sentLetter(fd, KC_ENTER);
        }
        else if (LOW == button1.state && HIGH == button1.last_state)
        {
            printf("PINO EM BAIXO!\n");
            button1.last_state = button1.state;
        }
    }


    close(fd);
    return 0;
}
```

### Como compilar e executar

1. Salve como hid_button.c.

2. Compile:

```bash
gcc -o hid_button hid_button.c -lwiringPi
```

3. Execute (provavelmente é necessário sudo para abrir `/dev/hidg0`):

```bash
sudo ./hid_button
```

## Conclusão

Com isso, concluímos esta primeira etapa do projeto.
Nos dois posts vimos desde a configuração da RPi como um dispositivo HID — usando o framework USB Gadget e o driver dwc2 — até a implementação de uma aplicação em C capaz de enviar comandos de teclado e responder ao pressionamento de um botão físico via GPIO.

O resultado é uma base sólida para criar periféricos personalizados, como teclados programáveis, controladores, ou dispositivos de automação que interagem diretamente com o computador hospedeiro.

Mas essa é só a ponta do iceberg.
Espero que alguém venha depois de mim para expandir esse projeto, mostrando como:

 - adicionar mais botões e criar macros de teclado completas;

 - implementar combinações de teclas (modificadores), como Ctrl, Alt e Shift;

 - explorar outras classes USB, como Serial (CDC) e Armazenamento (Mass Storage);

 - e, quem sabe, integrar tudo em uma interface gráfica ou aplicação remota para configurar o comportamento do dispositivo.

Se você chegou até aqui, parabéns — configurar e programar a RPi como HID não é trivial, mas abre um mundo de possibilidades incríveis.
Fique à vontade para deixar sugestões, dúvidas ou ideias sobre o que explorar nos próximos capítulos!

Eu também quero fazer um post mostrando o ambiente que usei para fazer essa brincadier.

Ah! Eu já ia me esquecendo. Segue o link para os repostiórios do github dos projetos.

 - [MonoKeyPi](https://github.com/sachetto/MonoKeyPi)
 - [PiGPIOHandler](https://github.com/sachetto/PiGPIOHandler)