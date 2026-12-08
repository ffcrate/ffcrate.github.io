# Descarga un archivo y verifica su contenido

Inicia una descarga HTTP desde un botón y muestra el archivo después de que el entorno verifique su huella.

[Red, archivos y visión general del acceso local](/es/guides/field-notes/index.md)

## Prueba la descarga {#try-the-request}

Elige `Fetch field brief`. En la primera ejecución, la vista previa descarga el archivo de este sitio. Busca en la pestaña de red del navegador una solicitud cuyo path termine en `field-brief.txt`. El texto aparece tras la descarga y la comprobación de la huella. En otra visita, el mismo perfil del navegador puede reutilizar el archivo verificado.

## Envía la solicitud y espera la respuesta {#send-a-command-from-a-press}

El `action` del botón identifica la pulsación en `Scene::update`. Marca la solicitud como pendiente y añade un `WindowCommand::System`. El entorno descarga el archivo de forma asíncrona y devuelve una acción con el resultado. Desactiva el botón durante la descarga para evitar duplicados.

```rust src/lib.rs
fn network(model: &Model, window: u64, busy: bool) -> Node {
    let brief = read(model, window, "brief");
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Latest field brief" font_size={20.0} color={INK} bold={true} />
            <Text text={if brief.is_empty() { "Download the brief for the next crossing." } else { brief }}
                wrap={true} font_size={14.0} color={MUTED} />
            <Button key={FETCH} action={FETCH} enabled={!busy} variant={ButtonVariant::Primary}
                label={if busy { "Fetching…" } else { "Fetch field brief" }} />
        </View>
    }
}
```

## Lee el resultado verificado {#read-the-verified-result}

Pon la descarga en cola con un identificador, la huella SHA-256 esperada y un límite de bytes. Pide al entorno que avance la descarga cuando informe `Queued`. La respuesta `Complete` identifica el archivo guardado. Léelo como un Blob del navegador y muestra el texto UTF-8 después de comprobar que han llegado todos los bytes. Si cambias el archivo de ejemplo, actualiza la huella y usa otro identificador.

```rust src/lib.rs
fn start_download() -> Request {
    let download = Download::new(
        BRIEF_ID,
        "/assets/field-notes/field-brief.txt",
        "field-brief.txt",
        BRIEF_SHA256,
        BRIEF_LIMIT as u64,
    )
    .expect("valid course download");
    queue().enqueue(QUEUED, &download)
}

fn queue() -> Client {
    Client::new("ffcrate-field-brief-v1").expect("valid course namespace")
}

fn next_download(reply: &Reply) -> Option<Request> {
    let progress = Progress::from_reply(reply)?;
    match progress.state {
        State::Queued => Some(queue().control(ADVANCED, BRIEF_ID, Control::Advance)),
        State::Complete => BrowserBlob::read(BRIEF_READ, &progress.locator?, 0, BRIEF_LIMIT),
        _ => None,
    }
}
```

## Gestiona los fallos {#handle-failure}

Quita el estado pendiente y muestra el error si se pierde la conexión, el servidor rechaza la solicitud o la huella no coincide. El estado de la red ayuda a diagnosticar el fallo. La respuesta de la solicitud indica si el archivo está listo. [Network API](/es/api/#ffcrate-network) · [Opciones de almacenamiento](/es/libraries/storage-options/)
