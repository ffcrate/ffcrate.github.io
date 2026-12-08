# Проверьте раскладку и ввод на телефоне

Попробуйте компактный плеер в браузере, затем проверьте системную клавиатуру и навигацию в нативном Storybook.

[Проверка и обзор судна](/ru/guides/ship/index.md)

## Проверьте компактную планировку {#preview}

В готовом примере переключитесь между профилями iOS и Android. Включите микс, прокрутите каталог и откройте Glass Tide. Обложка будет над текстом, карточки — в строках, а плеер останется под областью прокрутки. [Night Signal Предварительный просмотр](/ru/guides/start/playback/#preview)

## Запуск родного Storybook {#native}

На macOS установите Xcode и цель Rust для архитектуры симулятора. Запустите симулятор и проверьте его состояние командой `xcrun simctl list devices booted`. [Запуск в симуляторе](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

Для Android установите JDK, платформу SDK, инструменты сборки и NDK 27.1.12297006. Укажите `ANDROID_SDK_ROOT`. Если NDK находится в отдельном каталоге, задайте `ANDROID_NDK_HOME`. Найдите идентификатор эмулятора через `adb devices` и подставьте его вместо `ANDROID_SERIAL`. Для эмулятора Intel перед сборкой задайте `FFCRATE_ANDROID_ABI=x86_64`. [Android Debug Bridge](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

У Night Signal есть настольная точка входа. На телефоне откройте `Navigation` в нативном Storybook, чтобы проверить системное действие «Назад», или `Chat composer`, чтобы проверить фокус и экранную клавиатуру. [Мобильный хост-гид](/ru/guides/web/#mobile)

## Проверьте взаимодействие системы {#check}

В `Chat composer` поставьте фокус в нижнее поле и поверните устройство с раскрытой клавиатурой. Проверьте, что вводимый текст видно. На Android нажмите «Назад» и проследите, как закрывается клавиатура. Если будете переносить Night Signal на телефон, отдельно проверьте безопасную область, прерывание звука и экранный диктор.
