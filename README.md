# ShortsGenie

Aplicativo Android para planejar Shorts: pesquisar referências, criar estruturas de roteiro e organizar projetos localmente.

## O que já funciona nesta versão
- Dashboard local com contagem de ideias, roteiros e moldes.
- Pesquisa de referências: abre uma busca de Shorts no YouTube.
- Gerador offline de estruturas de roteiro (templates, não IA generativa).
- Moldes de canal salvos no armazenamento local do app.
- Organização de roteiros no Estúdio.
- Gerador básico de título, descrição e hashtags.
- Cadastro local de canais.

## O que ainda não está implementado
- Busca automática de outliers via YouTube Data API.
- IA real para roteiros, voz ou imagens.
- Editor/renderizador MP4, legendas automáticas e biblioteca de mídia.
- OAuth do Google, analytics e upload direto ao YouTube.

Essas etapas exigem integrações, permissões e/ou serviços externos. Não coloque senhas Google no app. A versão atual não envia dados para um servidor; os dados ficam no armazenamento local do WebView.

## Compilar

Com JDK 17 e Android SDK instalados:

```sh
./gradlew assembleDebug
```

O APK fica em `app/build/outputs/apk/debug/app-debug.apk`. No GitHub Actions, o workflow `Android APK` compila e publica esse APK como artefato.

Também é possível abrir a raiz do repositório no Android Studio.

## Stack
- Kotlin + Android WebView
- HTML/CSS/JavaScript sem bibliotecas externas
- Gradle / Android Gradle Plugin
