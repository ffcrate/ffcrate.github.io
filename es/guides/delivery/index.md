# Comunicados y OTA

Elige un paquete de escritorio, fírmalo y prueba la actualización desde la versión anterior.

## Registra la configuración de compilación {#release-inputs}

Anota el paquete Cargo, el binario, el destino, la versión y las características habilitadas. Revisa las dependencias normales y de compilación para esa configuración. Después de probarlo localmente, firma el artefacto con la identidad de distribución de la plataforma. [Lección sobre publicación en escritorio](/es/guides/ship/desktop-release/) · [Notarización de Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)

## Elija un instalador {#formats}

| Formato | Índice | Primer cheque |
| --- | --- | --- |
| Portable | La aplicación y sus recursos | Inicia desde un directorio nuevo |
| Online | Un instalador que descarga el paquete firmado | Instala cuando un servidor espejo no esté disponible |
| Sin conexión | Un instalador con el paquete firmado incluido | Instala sin conexión |

Consulta la ayuda del empaquetador para ver los argumentos disponibles en tu copia.

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

## Prueba una actualización desde la versión anterior {#ota}

Publica el paquete firmado y su índice de versiones en cada origen HTTPS. Puedes servir ambos archivos desde un sitio estático. Con versiones distintas en los servidores espejo, verifica que el actualizador elige el paquete compatible más reciente y rechaza una firma inválida. Parte de la versión anterior instalada y comprueba que la configuración sobrevive tanto a una actualización como a un fallo de instalación. [Configuración OTA](/es/libraries/ota/) · [Embalaje](/es/libraries/pack/)

## Compruebe el sistema operativo seleccionado {#platform}

Prueba el paquete instalado en cada sistema de escritorio compatible. En móvil, usa el canal de distribución elegido y comprueba sus requisitos. En la web, prueba en el origen de despliegue y verifica que el service worker actualiza los archivos de la caché. [Exportación web](/es/guides/web/#offline) · [Mobile host](/es/guides/ship/mobile-host/)
