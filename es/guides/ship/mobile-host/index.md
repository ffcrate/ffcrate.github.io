# Comprueba el diseño y la entrada nativa en móviles

Prueba el reproductor compacto en el navegador. Luego comprueba el teclado del sistema y la navegación en el Storybook nativo.

[Verificar y enviar una visión general](/es/guides/ship/index.md)

## Compruebe el diseño compacto {#preview}

Cambia entre los perfiles iOS y Android en la etapa final. Reproduce una mezcla, desplázate por el catálogo y abre Glass Tide. La portada queda encima del texto, el catálogo muestra filas y el reproductor sigue debajo del área de desplazamiento. [Night Signal vista previa](/es/guides/start/playback/#preview)

## Lanzamiento de la Storybook nativa {#native}

En macOS, instala Xcode y el destino Rust para la arquitectura del simulador. Inicia el simulador y confirma que está activo con `xcrun simctl list devices booted`. [Ejecutar en un simulador](https://developer.apple.com/documentation/xcode/running-your-app-in-simulator-or-on-a-device)

```sh
ios_app=$(./scripts/build-mobile-storybook.sh ios)
xcrun simctl install booted "$ios_app"
xcrun simctl launch --terminate-running-process booted local.factory.ffcrate.storybook
```

Para Android, instala un JDK, la plataforma y las herramientas del SDK y NDK 27.1.12297006. Configura `ANDROID_SDK_ROOT`. Configura también `ANDROID_NDK_HOME` si el NDK está en un directorio personalizado. Busca el identificador del emulador con `adb devices` y sustituye `ANDROID_SERIAL` en el comando de abajo. En un emulador Intel, define `FFCRATE_ANDROID_ABI=x86_64` antes de compilar. [Android Debug Bridge](https://developer.android.com/tools/adb)

```sh
android_apk=$(./scripts/build-mobile-storybook.sh android)
adb -s ANDROID_SERIAL install -r "$android_apk"
adb -s ANDROID_SERIAL shell am start -W -n local.factory.ffcrate.storybook/dev.ffcrate.MobileActivity
```

Night Signal incluye un punto de entrada de escritorio. Para las pruebas móviles, abre `Navigation` en el Storybook nativo y prueba la acción Atrás del sistema, o abre `Chat composer` y prueba el foco y el teclado en pantalla. [Guía de acogida móvil](/es/guides/web/#mobile)

## Revisar la interacción del sistema {#check}

En `Chat composer`, pon el foco en el campo inferior y gira el dispositivo con el teclado abierto. Comprueba que todavía ves lo que escribes. En Android, pulsa Atrás y observa cómo se cierra el teclado. Si portas Night Signal, comprueba también las áreas seguras, las interrupciones del audio y el lector de pantalla del sistema.
