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
<br>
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

