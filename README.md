# Напоминалка Ok.. (Android Kotlin / Jetpack Compose)

Полный исходный проект Android-приложения для **Samsung Galaxy S24 Ultra / S26** (Android 8–16, `minSdk 26`, `targetSdk 35`).

## Как получить файл `.apk` для установки на телефон

### Способ 1: Через GitHub (без установки Android Studio)
1. Создайте бесплатный репозиторий на GitHub и загрузите туда содержимое этой папки (включая скрытую папку `.github`).
2. Перейдите во вкладку **Actions** -> **Build Android APK** -> **Run workflow**.
3. Через ~2 минуты скачайте готовый артефакт `Napominalka-debug-apk` (`app-debug.apk`) прямо на телефон и установите.

### Способ 2: Через Android Studio на ПК/Mac
1. Откройте эту папку в **Android Studio**.
2. Дождитесь синхронизации Gradle.
3. Нажмите **Build -> Build App Bundle(s) / APK(s) -> Build APK(s)**.
4. Скопируйте полученный `app/build/outputs/apk/debug/app-debug.apk` на телефон и установите.
