# SUPERBRYT QUIZ

Aplicativo Android de quiz offline, feito com Java + WebView e HTML/CSS/JavaScript local.

## Categorias incluídas
- Conhecimentos gerais
- Ciências
- Matemática
- Geografia
- História
- Tecnologia
- Games
- Português

## Como gerar o APK pelo GitHub (celular ou computador)

1. Baixe e extraia `SUPERBRYT_QUIZ_GITHUB.zip`.
2. Crie um repositório no GitHub chamado `SUPERBRYT-QUIZ`.
3. Envie **todos os arquivos e pastas** extraídos para a raiz do repositório. A pasta `.github/workflows` também precisa ser enviada.
4. Abra a aba **Actions** do repositório.
5. Se necessário, confirme a permissão para executar workflows.
6. Selecione **Compilar SUPERBRYT QUIZ APK** e toque em **Run workflow**. Também compila automaticamente quando você enviar alterações para `main` ou `master`.
7. Quando terminar com o ícone verde, abra a execução e procure **Artifacts**.
8. Baixe `SUPERBRYT-QUIZ-APK`, extraia o ZIP do artifact e instale `app-debug.apk` no Android.

## Estrutura principal

```text
.
├── .github/workflows/build.yml
├── app/
│   ├── build.gradle
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── assets/index.html
│       └── java/br/com/superbryt/quiz/MainActivity.java
├── build.gradle
├── gradle.properties
└── settings.gradle
```

## Observações
- O quiz funciona sem internet; as perguntas ficam no próprio aplicativo.
- O workflow gera um APK de depuração (`app-debug.apk`), adequado para testes e instalação manual.
- O GitHub Actions fará a compilação real. Não é possível garantir ausência absoluta de erros em todos os aparelhos; se a execução falhar, consulte o log da etapa vermelha.
- Para publicar na Play Store, será necessário configurar assinatura e gerar uma versão release.
