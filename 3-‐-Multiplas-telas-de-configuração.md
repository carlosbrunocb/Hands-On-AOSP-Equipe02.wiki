<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades

**Atividade**

A tela que define o padrão de desbloqueio tem múltiplas variações dependendo da entrada do usuário, são 7 no total.
Análise o arquivo encontrado na atividade 2 para:

- [x]  encontrar o Enum que define cada uma dessas variações.
- [x]  encontrar a função que faz a troca de cada variação.

**Responsáveis e Contribuições**

- **`Carlos Bruno`** :: relatório.
- **`Carlos Bruno`** :: Pesquisa e identificação dos arquivos e análise de código usando o Android Code Search.

### Análise do [ChooseLockPattern.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java?q=ChooseLockPattern&ss=android%2Fplatform%2Fsuperproject:packages%2F)

O código `ChooseLockPattern.java` implementa uma Máquina de Estados Finitos (FSM) para guiar o usuário através do processo de definição de um novo padrão de desbloqueio.

O estado da interface do usuário (UI) é gerenciado pelo enum **`Stage`**.

<img width="723" alt="image" src="https://github.com/user-attachments/assets/03af9cde-e7f2-4ee7-bbaa-5472520b3b8d" />
<br><br>

- **`Introduction`**: Estado inicial. Solicita que o usuário desenhe um padrão pela primeira vez.
- **`ChoiceTooShort`**: O padrão desenhado não atinge o comprimento mínimo de segurança.
- **`FirstChoiceValid`**: O primeiro padrão foi desenhado com o comprimento correto e está pronto para ser confirmado.
- **`NeedToConfirm`**: Solicita que o usuário desenhe o padrão novamente para verificar se é o mesmo.
- **`ConfirmWrong`**: O padrão desenhado na confirmação não corresponde ao primeiro padrão escolhido.
- **`ChoiceConfirmed`**: Os dois padrões desenhados correspondem. O processo está pronto para salvar a senha.
- **`HelpScreen`**: O usuário acessou a tela de ajuda/instruções do processo.

#### Transições de Estado
As transições são baseadas principalmente em dois eventos principais: a detecção de um padrão (`onPatternDetected`) ou a interação com os botões da interface. 

- Print da função [`onPatternDetected`](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java;l=279?q=ChooseLockPattern&ss=android%2Fplatform%2Fsuperproject:packages%2F):

<img width="719" alt="image" src="https://github.com/user-attachments/assets/d8abd7b8-e4da-4946-acff-65ecb5d5bdc3" />
<br><br>

- Exemplo de interação com a interface:
<img width="812" alt="image" src="https://github.com/user-attachments/assets/e35355ed-cfe8-40b3-a9a1-3b1f168c4544" />

#### Máquina de estados:
| Estado Atual     | Evento Acionador      | Novo Estado      | Condição de Transição                                            |
|------------------|-----------------------|------------------|------------------------------------------------------------------|
| Introduction     | Padrão Detectado      | ChoiceTooShort   | Comprimento do padrão < Mínimo                                   |
| Introduction     | Padrão Detectado      | FirstChoiceValid | Comprimento do padrão >= Mínimo                                  |
| ChoiceTooShort   | Padrão Detectado      | ChoiceTooShort   | Comprimento do novo padrão < Mínimo                              |
| ChoiceTooShort   | Padrão Detectado      | FirstChoiceValid | Comprimento do novo padrão >= Mínimo                             |
| FirstChoiceValid | Clique em "Continuar" | NeedToConfirm    | Avança para a etapa de confirmação.                              |
| NeedToConfirm    | Padrão Detectado      | ChoiceConfirmed  | Padrão desenhado COINCIDE com o padrão inicial (mChosenPattern). |
| NeedToConfirm    | Padrão Detectado      | ConfirmWrong     | Padrão desenhado NÃO COINCIDE com o padrão inicial.              |
| ConfirmWrong     | Padrão Detectado      | ChoiceConfirmed  | Novo padrão desenhado COINCIDE com o padrão inicial.             |
| ConfirmWrong     | Padrão Detectado      | ConfirmWrong     | Novo padrão desenhado NÃO COINCIDE com o padrão inicial.         |
| ChoiceConfirmed  | Sucesso/Próximo passo | FIM do Fluxo     | O padrão é salvo e a atividade é encerrada com sucesso.          |
| Qualquer Stage   | Clique em "Cancelar"  | FIM do Fluxo     | A atividade é encerrada sem salvar a senha.                      |
| Qualquer Stage   | Clique em "Ajuda"     | HelpScreen       | Exibe a tela de ajuda.                                           |
| HelpScreen       | Clique em "OK"        | Introduction     | Retorna ao início para tentar desenhar o padrão novamente.       |

<img width="601" alt="image" src="https://github.com/user-attachments/assets/abf9a273-f5b0-482e-9bfd-b02bd14deaf9" />


