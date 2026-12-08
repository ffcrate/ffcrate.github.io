# Exporta la primera pantalla a HTML

Renderiza la misma escena de Rust a HTML y compara el archivo con la versión interactiva en el navegador.

[Verificar y enviar una visión general](/es/guides/ship/index.md)

## Exportar la vista inicial {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

Abre `target/night-signal-web/index.html`. El directorio exportado incluye las portadas en `media/` y muestra el diseño inicial de escritorio. Para probar la búsqueda y la reproducción, abre la etapa del navegador, donde la escena de Rust se ejecuta en Wasm y el audio usa Web Audio. [Night Signal en vivo](/es/guides/start/playback/#preview)

## Render la escena compartida {#scene}

`Dom::new` recibe el mismo árbol de nodos que el entorno nativo. El HTML exportado ya incluye encabezados, campos identificados, imágenes y botones. En una sesión en vivo, el entorno vuelve a evaluar la escena cuando llegan acciones.

```rust src/html.rs
let scene = NightSignal::new(Lesson::Playback, "media");
let mut model = Model::default();
let view = View {
    window: 1,
    route: "/".into(),
};
model.publish_viewport(
    view.window,
    ViewportSample::new(
        Dimensions::new(Extent::new(870.0, 670.0), 1.0),
        Orientation::default(),
    ),
);
let document = Dom::new(&scene.view(&model, &view));
```

## Compara con la versión interactiva {#hydrate}

Busca `glass` en el ejemplo interactivo y reproduce una mezcla. La escena de Rust se encarga de la consulta y la navegación. El navegador inicia el audio cuando pulsas.

En una aplicación DOM interactiva, utiliza los mismos datos iniciales, ruta y claves al renderizar HTML y al hidratarlo. En el Storybook web puedes probar un entorno DOM con páginas prerenderizadas y un service worker. [Exportación web y estática](/es/guides/web/) · [Web Storybook](/playground/)
