<img width="96" height="96" src="https://img.icons8.com/fluency/96/report-file.png" alt="report-file"/>

# Relatório de Atividades

**Atividade**

Analisar o código fonte que define o comportamento desse grid $3 \times 3$

- [X] identificar a linha que compara se o desenho inserido na tela é o padrão certo.
- [X] identificar onde o o comportamento desse grid $3 \times 3$, ou seja, a activity que exibi o desenho da senha, realiza o controle de gesto e sinaliza que o padrão de seja foi desenhado e esta pronto para a verificação de correspondência (desencadeia o callback de permissão de acesso).

**Responsáveis e Contribuições**

- **`Carlos Bruno`** :: relatório.
- **`Carlos Bruno`** :: Pesquisa e identificação dos arquivos e análise de código usando o Android Code Search.

## Pesquisa no Contexto de Configuração do padrão de senha Pattern
A busca e análise de código foi realizada dentro da plataforma AOSP por meio do motor de busca [Android Code Search](https://cs.android.com/search) disponibilizado pela Google. <br>
Inicializamos nossa análise pelo arquivo: [ChooseLockGeneric.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java).

Por meio de sua análise, averiguiamos que quando o tipo Pattern de ScreenLock é selecionado na Tela para criação de um padrão de senha, uma intente é acionado para criar uma atividade pela classe `ChooseLockPattern`. Essa é responsável por gerar a tela de criação da senha do tipo _Pattern_. 
Pela inspeção dessa classe, podemos verificar de subclasse interna `ChooseLockPatternFragment` é instânciado a view da grid $3 \times 3$ utilizando a classe `LockPatternView` e `LockPatternUtils`.

## Fluxo de configuração de um Pattern Lock (desbloqueio de tela)
### 1. [ChooseLockGeneric.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java)

Essa classe é o ponto inicial do processo de escolha do método de bloqueio.
Ela apresenta as opções: NONE, SWIPE, PATTERN, PIN, PASSWORD, etc.
Quando o usuário escolhe “PATTERN”, ela instancia (via Intent ou FragmentTransaction) a classe `ChooseLockPattern`.
```java
   ...
        private Intent getIntentForUnlockMethod(int quality) {
            Intent intent = null;
            if (quality >= DevicePolicyManager.PASSWORD_QUALITY_MANAGED) {
                intent = getLockManagedPasswordIntent(mUserPassword);
            } else if (quality >= DevicePolicyManager.PASSWORD_QUALITY_NUMERIC) {
                intent = getLockPasswordIntent(quality);
            } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING) {
                intent = getLockPatternIntent(); // <-- Aqui é chamado a intent para instânciar a Tela
            }
            return intent;
        }

        ...

        protected Intent getLockPatternIntent() {
            ChooseLockPattern.IntentBuilder builder = // <-- Construção da Tela para configurar a senha
                    new ChooseLockPattern.IntentBuilder(getContext())
                            .setForFingerprint(mForFingerprint)
                            .setForFace(mForFace)
                            .setForBiometrics(mForBiometrics)
                            .setUserId(mUserId)
                            .setRequestGatekeeperPasswordHandle(mRequestGatekeeperPasswordHandle);
            if (mUserPassword != null) {
                builder.setPattern(mUserPassword);
            }
            if (mUnificationProfileId != UserHandle.USER_NULL) {
                builder.setProfileToUnify(mUnificationProfileId, mUnificationProfileCredential);
            }
            return builder.build();
        }
```
2.








## Análise do arquivo [ChooseLockGeneric.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockGeneric.java?q=lock_settings_picker_update_lock_title%20%2B%20%22screen%20lock%22%20%2B%20java)

O processo de seleção da atividade que será selecionada é uma combinação de métodos internos que inicia-se pelo método de tratamento de eventos de click denominado **`onPreferenceTreeClick`**. O fluxo de sequência para seleção de uma Screen Lock é dado pelos seguintes métodos: <br><br>
**`onPreferenceTreeClick`** &rarr; **`setUnlockMethod`** [buscar e verificar o tipo ScreenLockType]  &rarr; **`updateUnlockMethodAndFinish`** &rarr; **`getIntentForUnlockMethod`** [seleciona o tipo atividade _ScreenLocker_ que será criado: getLockManagedPasswordIntent ou getLockPasswordIntent ou getLockPatternIntent. <br> <br>

As funções **`getLockManagedPasswordIntent`**, **`getLockPasswordIntent `** e **`getLockPatternIntent`** são usadas para instânciar as Activity de ScreenLock. Para a instância da tela de Pattern é utilizado a função **`getLockPatternIntent`** que cria a Tela pela Activity **`ChooseLockPattern`**.
<br>
A classe [ChooseLockPattern.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java) é responsável pela criação e controle da Tela Pattern.
A seguir os trechos de códigos referentes a fluxo para iniciar a configuração de ScreenLock:

### onPreferenceTreeClick

```java
        @Override
        public boolean onPreferenceTreeClick(Preference preference) {
            writePreferenceClickMetric(preference);

            final String key = preference.getKey();
            if (!isUnlockMethodSecure(key) && mLockPatternUtils.isSecure(mUserId)) {
                // Show the disabling FRP warning only when the user is switching from a secure
                // unlock method to an insecure one
                showFactoryResetProtectionWarningDialog(key, GateKeeper.getSecureUserId(mUserId));
        ...
                return true;
            } else {
                return setUnlockMethod(key);
            }
        }
```

### setUnlockMethod

```java
        private boolean setUnlockMethod(String unlockMethod) {
            EventLog.writeEvent(EventLogTags.LOCK_SCREEN_TYPE, unlockMethod);

            ScreenLockType lock = ScreenLockType.fromKey(unlockMethod);
            if (lock != null) {
                switch (lock) {
                    case NONE:
                    case SWIPE:
                    case PATTERN:
                    case PIN:
                    case PASSWORD:
                    case MANAGED:
                        updateUnlockMethodAndFinish(
                                lock.defaultQuality,
                                lock == ScreenLockType.NONE,
                                false /* chooseLockSkipped */);
                        return true;
                }
            }
            Log.e(TAG, "Encountered unknown unlock method to set: " + unlockMethod);
            return false;
        }
```

### updateUnlockMethodAndFinish

```java
        void updateUnlockMethodAndFinish(int quality, boolean disabled, boolean chooseLockSkipped) {
            // We should never get here without confirming user's existing password.
            if (!mPasswordConfirmed) {
                throw new IllegalStateException("Tried to update password without confirming it");
            }

            quality = mController.upgradeQuality(quality);
            Intent intent = getIntentForUnlockMethod(quality);
            if (intent != null) {
        ...
                }
                mLockPatternUtils.setLockScreenDisabled(disabled, mUserId);
                getActivity().setResult(Activity.RESULT_OK);
                LockScreenSafetySource.onLockScreenChange(getContext());
                finish();
            }
        }
```

### getIntentForUnlockMethod

```java
        private Intent getIntentForUnlockMethod(int quality) {
            Intent intent = null;
            if (quality >= DevicePolicyManager.PASSWORD_QUALITY_MANAGED) {
                intent = getLockManagedPasswordIntent(mUserPassword);
            } else if (quality >= DevicePolicyManager.PASSWORD_QUALITY_NUMERIC) {
                intent = getLockPasswordIntent(quality);
            } else if (quality == DevicePolicyManager.PASSWORD_QUALITY_SOMETHING) {
                intent = getLockPatternIntent();
            }
            return intent;
        }
```

### getLockPatternIntent

```java
        protected Intent getLockPatternIntent() {
            ChooseLockPattern.IntentBuilder builder =
                    new ChooseLockPattern.IntentBuilder(getContext())
                            .setForFingerprint(mForFingerprint)
                            .setForFace(mForFace)
                            .setForBiometrics(mForBiometrics)
                            .setUserId(mUserId)
                            .setRequestGatekeeperPasswordHandle(mRequestGatekeeperPasswordHandle);
            if (mUserPassword != null) {
                builder.setPattern(mUserPassword);
            }
            if (mUnificationProfileId != UserHandle.USER_NULL) {
                builder.setProfileToUnify(mUnificationProfileId, mUnificationProfileCredential);
            }
            return builder.build();
        }
```

### ChooseLockPattern

```java
public class ChooseLockPattern extends SettingsActivity {
    /**
     * Used by the choose lock pattern wizard to indicate the wizard is
     * finished, and each activity in the wizard should finish.
     * <p>
     * Previously, each activity in the wizard would finish itself after
     * starting the next activity. However, this leads to broken 'Back'
     * behavior. So, now an activity does not finish itself until it gets this
     * result.
     */
    public static final int RESULT_FINISHED = RESULT_FIRST_USER;

    private static final String TAG = "ChooseLockPattern";

    @Override
    public Intent getIntent() {
    ...
            getActivity().finish();
        }

        private boolean isPrivateProfile() {
            UserManager userManager = getContext().createContextAsUser(UserHandle.of(mUserId),
                    /*flags=*/0).getSystemService(UserManager.class);
            return userManager.isPrivateProfile();
        }
    }
}

```