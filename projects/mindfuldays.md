# MindfulDays

Desenvolvi esta versão com auxílio de agentes de programação a partir do [workshop de Angélica Oliveira no DevFest Campinas 2026](https://github.com/angelica-oliv/mindfuldays-workshop/tree/ae7e0e19ebc883ccc089e62ea9d6b6357dd61a7a). O conceito, o desenho das três telas e a rotação das nove atitudes de mindfulness vêm do workshop. Compilei e testei o aplicativo em um emulador Android 15.

## Uma prática de dez minutos

O app apresenta uma atitude por dia, permite iniciar ou pausar a meditação e agenda notificações para a leitura e a prática. O APK usa reflexões locais e funciona offline em português, inglês e espanhol.

## Implementação e validação

A interface usa Kotlin, Jetpack Compose e Material 3. Na arquitetura MVVM, os ViewModels expõem o estado com StateFlow, e as coroutines coordenam a leitura e o temporizador. O GitHub Actions executa testes, lint e build e guarda o APK como artefato. A publicação da release é manual.

O relatório registra 17 testes aprovados (6 JVM, 7 instrumentados e 4 em Python). O backend Python oferece integração opcional com Gemini. Esse caminho foi testado apenas com mocks e transporte controlado. [Relatório de validação](https://github.com/yguioliveira/MindfulDays/blob/main/docs/VALIDACAO.md)

[Release v1.0.0-demo](https://github.com/yguioliveira/MindfulDays/releases/tag/v1.0.0-demo) · [Baixar APK](https://github.com/yguioliveira/MindfulDays/releases/download/v1.0.0-demo/MindfulDays-demo.apk) · [Voltar aos projetos](../README.md#projetos-em-destaque)
