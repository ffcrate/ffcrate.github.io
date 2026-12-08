# Compila una versión de escritorio

Compila Night Signal con sus portadas y archivos de audio, y comprueba las dependencias del destino de publicación.

[Verificar y enviar una visión general](/es/guides/ship/index.md)

## Construcción y lanzamiento {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

Ejecuta `target/release/night-signal` en macOS o `target\release\night-signal.exe` en Windows. Sin argumentos se abre la aplicación terminada. El ejecutable contiene las portadas y el audio. Al iniciar, los extrae a un directorio temporal para las API multimedia del sistema. Una salida normal elimina ese directorio.

## Comprueba las dependencias de publicación {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

Tanto las dependencias normales como las de compilación deben apuntar a paquetes del espacio de trabajo. Testkit es una dependencia de desarrollo. Pasa `--target` para indicar el destino en el que instalarás la versión. [Grafos de dependencias de Cargo](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## Prepara el paquete para distribuirlo {#package}

Prueba primero el ejecutable local. Después asigna a la aplicación un identificador de paquete estable, elige un instalador o paquete portátil y firma lo que vas a distribuir. En un equipo limpio, verifica que se instala, reproduce audio, se cierra y se actualiza. [Comunicados y OTA](/es/guides/delivery/) · [Embalaje](/es/libraries/pack/)
