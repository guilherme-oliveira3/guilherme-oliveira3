# MindfulDays

I developed this version with help from coding agents, building on [Angélica Oliveira’s workshop at DevFest Campinas 2026](https://github.com/angelica-oliv/mindfuldays-workshop/tree/ae7e0e19ebc883ccc089e62ea9d6b6357dd61a7a). The concept, three screen designs and rotation of nine mindfulness attitudes come from the workshop. I compiled the app and tested it on an Android 15 emulator.

## A ten-minute practice

The app introduces one attitude each day, lets you start or pause a meditation and schedules separate notifications for reading and practice. The APK uses local reflections and works offline in Portuguese, English and Spanish.

## Implementation and validation

The UI uses Kotlin, Jetpack Compose and Material 3. In the MVVM architecture, ViewModels expose state through StateFlow, and coroutines coordinate reading and timing. GitHub Actions runs tests, lint and builds and stores the APK as an artifact. Releases are published manually.

The validation report records 17 passing tests (6 JVM, 7 instrumented and 4 Python). An optional Python backend supports Gemini. This path was tested only with mocks and controlled transport. [Validation report](https://github.com/yguioliveira/MindfulDays/blob/main/docs/VALIDACAO.md)

[Release v1.0.0-demo](https://github.com/yguioliveira/MindfulDays/releases/tag/v1.0.0-demo) · [Download APK](https://github.com/yguioliveira/MindfulDays/releases/download/v1.0.0-demo/MindfulDays-demo.apk) · [Back to projects](../README.en.md#selected-projects)
