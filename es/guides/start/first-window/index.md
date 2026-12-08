# Abre la primera ventana

Abre Night Signal y observa cómo una escena de Rust proporciona el contenido de una ventana nativa.

[Resumen de inicio rápido](/es/guides/start/index.md)

## Ejecuta esta etapa {#run}

Ejecuta el comando desde el repositorio de FFCrate con Rust estable. En macOS, instala las herramientas de línea de comandos de Xcode. En Windows, instala la cadena de herramientas de Rust para MSVC y las herramientas de compilación de C++. [Instalar Rust](https://www.rust-lang.org/tools/install)

```sh
cargo run --locked --offline -p ffcrate-night-signal -- first-window
```

Se abre una ventana con Relay at Dusk junto a la foto de un radiotelescopio. Estrecha la ventana hasta que la foto quede encima del título. El argumento después de `--` selecciona esta etapa del ejemplo.

## Conecta la escena con la ventana {#entry}

`Application` inicia el entorno nativo con tu escena. `WindowSpec` establece el tamaño inicial y el título. Al procesar los eventos, el entorno pasa a `Scene::view` la ventana y la ruta que debe dibujar.

```rust src/main.rs
fn start(lesson: Lesson, path: &str) -> Result<(), String> {
    let scene = NightSignal::new(lesson, path).poll_on_native();
    Application::new(scene)
        .task(POLL_PLAYHEAD, || {
            std::thread::sleep(Duration::from_millis(330));
            Ok(String::new())
        })
        .run(WindowSpec::new("Night Signal", "/", 870, 670))
}
```

## Ajusta el tamaño del área de desplazamiento {#tree}

En `artwork.rs`, la cabecera, el área de desplazamiento y el reproductor opcional forman una columna. Con `flex(1.0)`, el área ocupa la altura restante. Si el catálogo crece, sus tarjetas se desplazan dentro del área y el reproductor sigue visible debajo.

```rust src/artwork.rs
pub(crate) fn shell(
    lesson: Lesson,
    route: &str,
    page: Node,
    dock: Option<Node>,
    wide: bool,
) -> Node {
    let bottom = (!wide && lesson >= Lesson::Navigation)
        .then(|| crate::panel::bottom_navigation(route, lesson));
    view! {
        <View class="flex-1" theme={Theme::Dark} background={PAGE}>
            {header(lesson, route, wide)}
            <ScrollView class="flex-1" key={if route == "discover" { 10 } else { 11 }} padding_xy={(16.0, 10.0)}>
                {page}
            </ScrollView>
            <View padding_xy={(if wide { 14.0 } else { 12.0 }, 6.0)} gap={7.0}>
                {dock}
                {bottom}
            </View>
        </View>
    }
}
```

Cambia el relleno en los bordes del área de desplazamiento de `16.0` a `24.0` y ejecuta de nuevo el ejemplo. La tarjeta destacada dejará más espacio a ambos lados. La cabecera seguirá en su sitio.

## Crea un proyecto independiente {#own-project}

Para crear otra aplicación, ejecuta el generador de proyectos. Crea una aplicación y un Storybook que comparten una biblioteca de interfaz local. Puedes continuar el curso en el ejemplo Night Signal.

```sh
tools/agent/ffcrate-agent new listening-app --directory ../listening-app
cd ../listening-app
cargo run --locked --offline
```

En PowerShell, invoca el generador con `python tools/agent/ffcrate-agent new listening-app --directory ../listening-app`. [Estructura del proyecto](/es/guides/project-structure/)
