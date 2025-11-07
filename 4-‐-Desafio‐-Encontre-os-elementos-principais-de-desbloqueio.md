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
                intent = getLockPatternIntent(); // <-- Aqui é chamado a intent para instânciar a Tela.
            }
            return intent;
        }

        ...

        protected Intent getLockPatternIntent() {
            ChooseLockPattern.IntentBuilder builder = // <-- Construção da Tela para configurar a senha.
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
### 2. [ChooseLockPattern.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:packages/apps/Settings/src/com/android/settings/password/ChooseLockPattern.java)
É o _controller_ principal da tela de configuração do padrão.
Dentro dela é criada a classe interna (fragmento): `ChooseLockPatternFragment`.
Ela é responsável por gerenciar a lógica da interface e o estado do processo de criação e validação do padrão.
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        if (ThemeHelper.shouldApplyGlifExpressiveStyle(getApplicationContext())) {
            if (!ThemeHelper.trySetSuwTheme(this)) {
                setTheme(ThemeHelper.getSuwDefaultTheme(getApplicationContext()));
                ThemeHelper.trySetDynamicColor(this);
            }
        } else {

            setTheme(SetupWizardUtils.getTheme(this, getIntent())); // <-- Informa qual Atividade deve ser instâncias por meio do getIntent.
            ThemeHelper.trySetDynamicColor(this);
        }
        super.onCreate(savedInstanceState);
        findViewById(R.id.content_parent).setFitsSystemWindows(false);
        getWindow().addFlags(WindowManager.LayoutParams.FLAG_SECURE);
    }

    @Override
    public Intent getIntent() {
        Intent modIntent = new Intent(super.getIntent());
        modIntent.putExtra(EXTRA_SHOW_FRAGMENT, getFragmentClass().getName()); // <-- Informa a Activity receptora qual Fragment (tela secundária) ela deve carregar e exibir imediatamente.
        return modIntent;
    }

    /* package */ Class<? extends Fragment> getFragmentClass() {
        return ChooseLockPatternFragment.class; // <-- retorna o objeto Class real que representa o ChooseLockPatternFragment
    }
```
### 3. `ChooseLockPatternFragment`
É a lógica principal que contém a view da tela de criação do **Pattern**.
Por meio dela, tem-se:
+ A View `LockPatternView` (o grid $3 \times 3$) responsável por construir a tela (desenhar) e definir seu comportamento,
+ As mensagens de estado (TextView),
+ E o fluxo de estágios (Stage.Introduction, Stage.NeedToConfirm, etc.).

A fragment é quem instancia e observa o componente de desenho (Padrão de Senha criado pelo usuário): <br>
`mLockPatternView.setOnPatternListener(mChooseNewLockPatternListener);`

```java
   ...
        @Override
        public void onViewCreated(View view, Bundle savedInstanceState) {
            super.onViewCreated(view, savedInstanceState);
            final GlifLayout layout = getActivity().findViewById(R.id.setup_wizard_layout);
            mHeaderText = layout.getDescriptionTextView();
            mHeaderText.setMinLines(2);
            mDefaultHeaderColorList = mHeaderText.getTextColors();
            mLockPatternView = (LockPatternView) view.findViewById(R.id.lockPattern);
            mLockPatternView.setOnPatternListener(mChooseNewLockPatternListener); <-- Configura o objeto que "ouve" as interações do usuário com a tela (o desenho do padrão de desbloqueio).
            mLockPatternView.setFadePattern(false);
            mLockPatternView.setClickable(false);
            ...
        }

        ...

        // Gerencia todo o fluxo de interação para definir um novo padrão de bloqueio, lidando com o início do desenho, a validação do comprimento, 
        // a comparação entre a primeira e a segunda tentativa e a atualização da interface do usuário em cada etapa.
        protected LockPatternView.OnPatternListener mChooseNewLockPatternListener =
                new LockPatternView.OnPatternListener() {

                public void onPatternStart() {
                    mLockPatternView.removeCallbacks(mClearPatternRunnable);
                    patternInProgress();
                }

                public void onPatternCleared() {
                    mLockPatternView.removeCallbacks(mClearPatternRunnable);
                }

                public void onPatternDetected(List<LockPatternView.Cell> pattern) {
                    if (mUiStage == Stage.NeedToConfirm || mUiStage == Stage.ConfirmWrong) {
                        if (mChosenPattern == null) throw new IllegalStateException(
                                "null chosen pattern in stage 'need to confirm");
                        try (LockscreenCredential confirmPattern =
                                LockscreenCredential.createPattern(pattern)) {
                            if (mChosenPattern.equals(confirmPattern)) {
                                updateStage(Stage.ChoiceConfirmed);
                            } else {
                                updateStage(Stage.ConfirmWrong);
                            }
                        }
                    } else if (mUiStage == Stage.Introduction || mUiStage == Stage.ChoiceTooShort){
                        if (pattern.size() < LockPatternUtils.MIN_LOCK_PATTERN_SIZE) {
                            updateStage(Stage.ChoiceTooShort);
                        } else {
                            mChosenPattern = LockscreenCredential.createPattern(pattern);
                            updateStage(Stage.FirstChoiceValid);
                        }
                    } else {
                        throw new IllegalStateException("Unexpected stage " + mUiStage + " when "
                                + "entering the pattern.");
                    }
                }

                public void onPatternCellAdded(List<Cell> pattern) {

                }

                private void patternInProgress() {
                    mHeaderText.setText(R.string.lockpattern_recording_inprogress);
                    if (mDefaultHeaderColorList != null) {
                        mHeaderText.setTextColor(mDefaultHeaderColorList);
                    }
                    mFooterText.setText("");
                    mNextButton.setEnabled(false);
                }
        };

```

### 4. [LockPatternView.java](https://cs.android.com/android/platform/superproject/+/android-latest-release:frameworks/base/core/java/com/android/internal/widget/LockPatternView.java)
**View** responsável por desenhar o grid $3 \times 3$ na tela. 
Sua atribuições são:
+ Renderizar os **nove pontos** (células),
+ Detectar o **toque e o arrasto** do dedo,
+ Converter os movimentos em uma **lista de células**: `List<LockPatternView.Cell> pattern`,
+ E quando o usuário termina de desenhar, a `LockPatternView` chama o callback **onPatternDetected(pattern)** por meio do metódo `handleActionUp`.

```java
public class LockPatternView extends View {
    // Aspect to use when rendering this view
    private static final int ASPECT_SQUARE = 0; // View will be the minimum of width/height
    private static final int ASPECT_LOCK_WIDTH = 1; // Fixed width; height will be minimum of (w,h)
    private static final int ASPECT_LOCK_HEIGHT = 2; // Fixed height; width will be minimum of (w,h)

    private static final boolean PROFILE_DRAWING = false;
    ...

    private OnPatternListener mOnPatternListener;
    private ExternalHapticsPlayer mExternalHapticsPlayer;
    @UnsupportedAppUsage
    private final ArrayList<Cell> mPattern = new ArrayList<Cell>(9); // <-- Array (lista) que armazena a sequência de células (pontos) que o usuário desenhou ou está desenhando na tela.
    ...

    @Override
    public boolean onTouchEvent(MotionEvent event) { // <-- Controla o evento de toque na tela (desenho do padrão)
        if (!mInputEnabled || !isEnabled()) {
            return false;
        }

        switch(event.getAction()) {
            case MotionEvent.ACTION_DOWN:
                handleActionDown(event);
                return true;
            case MotionEvent.ACTION_UP: // <-- Inicia a sequência que leva ao callback de detecção do padrão por meio do método handleActionUp.
                handleActionUp();
                return true;
            case MotionEvent.ACTION_MOVE:
                handleActionMove(event);
                return true;
            case MotionEvent.ACTION_CANCEL:
                if (mPatternInProgress) {
                    setPatternInProgress(false);
                    resetPattern();
                    notifyPatternCleared();
                }
                if (PROFILE_DRAWING) {
                    if (mDrawingProfilingStarted) {
                        Debug.stopMethodTracing();
                        mDrawingProfilingStarted = false;
                    }
                }
                return true;
        }
        return false;
    }

    private void handleActionUp() { // <-- Fluxo de controle após o usuário terminar de desenhar o padrão da senha deixando de tocar na tela
        // report pattern detected
        if (!mPattern.isEmpty()) {
            setPatternInProgress(false);
            if (mKeepDotActivated) {
                // When mKeepDotActivated is true, cancelling dot animations and resetting dot radii
                // are handled in #resetPattern(), since we want to keep the dots activated until
                // the pattern are reset.
                deactivateLastCell();
            } else {
                // When mKeepDotActivated is false, cancelling animations and resetting dot radii
                // are handled here.
                cancelLineAnimations();
            }
            notifyPatternDetected(); // <-- Método para aciona o callback (retorno de chamada). 
            // Also clear pattern if fading is enabled
            if (mFadePattern) {
                clearPatternDrawLookup();
                mPatternDisplayMode = DisplayMode.Correct;
            }
            invalidate();
        }
        if (PROFILE_DRAWING) {
            if (mDrawingProfilingStarted) {
                Debug.stopMethodTracing();
                mDrawingProfilingStarted = false;
            }
        }
    }

    ...

    @UnsupportedAppUsage
    private void notifyPatternDetected() {
        if (mOnPatternListener != null) {
            mOnPatternListener.onPatternDetected(mPattern); // <-- Notifica o mChooseNewLockPatternListener (o ouvinte) de que um padrão completo foi desenhado.
        }
    }

    ...

```

### 5. 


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