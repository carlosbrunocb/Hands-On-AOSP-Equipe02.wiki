# **![Ícone do IoT](https://img.icons8.com/material/24/android-os--v1.png) [DevTitans] Equipe 02: Hands-On-AOSP**

---

## ![](https://img.icons8.com/tiny-glyph/16/list.png) índice de conteúdos

> [Introdução](#Introdução)

> [AOSP](#AOSP)

> [Desenvolvedores](#Desenvolvedores)

---

## Introdução
Repositório para o trabalho prático (hands-on) sobre a alterações ou modificações da tela de desbloqueio por padrão (**pattern lockscreen**) no Android Open Source Project (AOSP). O objetivo é desenvolver um desbloqueio customizado do comportamento padrão da tela de desbloqueio do Android.

---
## <a id="AOSP"></a>![](https://img.icons8.com/android/24/android.png) [AOSP] Android Open Source Project

O Android Open Source Project (AOSP) é um código-fonte do Android disponível publicamente e modificável, onde, desenvolvedores podem baixar e modificar o AOSP para o dispositivo (Customizar o Sistema Operacional). O AOSP oferece uma implementação completa e totalmente funcional da plataforma móvel Android.

### Arquitetura do AOSP
A pilha de software para AOSP contém as seguintes camadas:
<br>
<br>
<img width="512" src="https://source.android.com/static/images/android-stack.png?hl=pt-br" alt="Arquitetura AOSP"/>
**Figura 1**: Arquitetura de pilha de software do AOSP.
<br>
<br> **App Android** <br>
App criado usando a API Android. 

<br> **App privilegiado** <br>
App criado usando uma combinação das APIs do Android e do sistema. Esses apps precisam ser pré-instalados como apps privilegiados em um dispositivo.

<br> **App do fabricante do dispositivo** <br>
App criado usando uma combinação da API Android, da API do sistema e do acesso direto à implementação do framework Android.

<br> **API do sistema** <br>
A API System representa APIs do Android disponíveis apenas para parceiros e OEMs para inclusão em aplicativos agrupados. Essas APIs são marcadas como @SystemApi no código-fonte.

<br> **API do Android** <br>
A API do Android é a API disponível publicamente para desenvolvedores de apps Android de terceiros.

<br> **Framework do Android** <br>
Um grupo de classes, interfaces e outros códigos pré-compilados em Java em que os apps são criados. 

<br> **Serviços do sistema** <br>
Os serviços do sistema são componentes modulares e focados, como system_server, SurfaceFlinger e MediaService. A funcionalidade exposta pela API do framework Android se comunica com os serviços do sistema para acessar o hardware.

<br> **Android runtime (ART)** <br>
Um ambiente de execução Java fornecido pelo AOSP. O ART realiza a tradução do bytecode do app em instruções específicas do processador que são executadas pelo ambiente de execução do dispositivo.

<br> **Camada de abstração de hardware (HAL)** <br>
Uma HAL é uma camada de abstração com uma interface padrão para os fornecedores de hardware implementarem. As HALs permitem que o Android seja independente das implementações de driver de nível inferior. Usar uma HAL permite implementar funcionalidades sem afetar ou modificar o sistema de nível superior. 

<br> **Daemons e bibliotecas nativas** <br>
Os daemons nativos nessa camada incluem init, healthd, logd e storaged. Esses daemons interagem diretamente com o kernel ou outras interfaces e não dependem de uma implementação HAL baseada no espaço do usuário.

As bibliotecas nativas nessa camada incluem libc, liblog, libutils, libbinder e libselinux. Essas bibliotecas nativas interagem diretamente com o kernel ou outras interfaces e não dependem de uma implementação HAL baseada no espaço do usuário.

<br> **Kernel** <br>
O kernel é a parte central de qualquer sistema operacional e se comunica com o hardware de um dispositivo. Sempre que possível, o kernel do AOSP é dividido em módulos independentes de hardware e módulos específicos do fornecedor.

**Comandos Válidos (recebidos via Serial)**:

```
SET_LED X - Define a intensidade do LED (X entre 0-100). Valores fora desse intervalo devem ser ignorados e retornar erro.

GET_LED - Retorna a intensidade atual do LED.

GET_LDR - Retorna o valor da leitura atual do LDR (normalizado entre 0-100).

SET_THRESHOLD X - Define o limiar de ativação automática do LED (X entre 0-100). O LED acende automaticamente quando a leitura normalizada do LDR ultrapassar esse valor.

GET_THRESHOLD - Retorna o valor atual do threshold.
```

**Respostas Esperadas (enviadas via Serial)**:

```
RES SET_LED 1 - Comando SET_LED executado com sucesso (valor válido 0-100).

RES SET_LED -1 - Erro no comando SET_LED (valor inválido ou fora do intervalo).

RES GET_LED Y - Resposta ao comando GET_LED, onde Y é o valor atual do LED (0-100).

RES GET_LDR Z - Resposta ao comando GET_LDR, onde Z é o valor atual do LDR normalizado (0-100).

RES SET_THRESHOLD 1 - Comando SET_THRESHOLD executado com sucesso.

RES GET_THRESHOLD H - Resposta ao comando GET_THRESHOLD, onde H é o valor atual do threshold (0-100).

ERR Unknown command. - Comando inválido ou não reconhecido.
```

* **`Objetivo`**:
O firmware deve responder corretamente a todos os comandos via Serial e enviar automaticamente RES GET_LDR Z a cada 2 segundos. O LED deve acender/apagar conforme os comandos SET_LED, e os comandos GET devem retornar os valores corretos.

---

## <a id="Driver"></a>![](https://img.icons8.com/ios-filled/32/arduino-uno-board.png) Driver

Software tradutor ou de interface de comunicação entre o sistema operacional e a placa ESP32 (hardware). Suas funcionalidaddes são:
* Identificar o Dispositivo conectando o SmartLamp por meio da VendorID e ProductID;
* Possibilitar o sue carregamento e verificação de atividade;
* Escrever no dispositivo, placa ESP32;
* Ler do dispositivo, placa ESP32;

**`Objetivo`**:
* O driver **`probe_2025.ko`** deve ser carregado sem erros, e as mensagens "SmartLamp: Dispositivo conectado", "SmartLamp: Configurando a porta serial..." e "SmartLamp: Baud rate configurado para 9600" devem aparecer no dmesg.

* Executar **`sudo insmod serial_write_2025.ko`** para ativar o LED do dispositivo que estará desligado, e, deve se acender imediatamente com intensidade máxima. O dmesg deve mostrar as mensagens de log confirmando a conexão, configuração serial e envio do comando.

* Carregando o driver, o dmesg deve exibir: Mensagens de conexão e configuração serial; Mensagem indicando que está aguardando resposta do dispositivo; Mensagem mostrando a resposta completa recebida automaticamente do firmware (ex: "RES GET_LDR 450");  Mensagem com o valor extraído do LDR (ex: "SmartLamp: Valor do LDR: 450"); 

* Receber automaticamente uma mensagem sem precisar enviar comando GET_LDR, pois, o firmware deve enviar dados a cada 2 segundos que será recebido pelo driver.

---

## <a id="desenvolvedores">![](https://img.icons8.com/ios-glyphs/24/conference--v1.png)  Desenvolvedores
Equipe de desenvolvedores, suas resposabilidades e contribuições.


<img width="64" height="64" src="https://img.icons8.com/color/64/badge.png" alt="badge"/>

### **Carlos Bruno Oliveira Lopes**
* Engenheiro de computação, Mestre em Ciência da Computação. Doutorando em Informática.

### **Tiago Dos Santos de Souza**

### **Vicente Farias Neto**

### **Davi Da Silva Riveiro Castro**

### **Dev 5**

### **Dev 6**

---

