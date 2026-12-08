# Guarda y recupera un borrador

Guarda una nota editada en un archivo y léela después de recargar.

[Red, archivos y visión general del acceso local](/es/guides/field-notes/index.md)

## Guarda, recarga y recupera {#try-a-round-trip}

Escribe `Check the east gate` y elige `Save draft`. Recarga la página o reinicia la vista previa. El editor empieza vacío. Elige `Restore draft` y comprueba que la nota vuelve a aparecer. Pulsa `Remove draft` para borrar el archivo.

## Mantén el borrador en el modelo mientras editas {#separate-the-editor-and-the-file}

El `Field` de varias líneas muestra el borrador del modelo mediante su propiedad `value`. Una edición cambia el modelo en memoria y la restauración de un archivo reemplaza ese valor. Al guardar, envía una copia del borrador y espera a que el entorno termine de escribir antes de confirmar. El ejemplo bloquea la edición durante las operaciones de archivo para que una restauración tardía no borre lo que acabas de escribir.

```rust src/lib.rs
fn session(model: &Model, window: u64, busy: bool, can_lock: bool) -> Node {
    let lock_button = can_lock
        .then(|| view! { <Button key={LOCK} action={LOCK} label="Lock notes" enabled={!busy} /> });
    let actions = view! {
        <Row class="flex-wrap items-center gap-2">
            <Button key={SAVE} action={SAVE} label="Save draft" variant={ButtonVariant::Primary}
                enabled={!busy && !read(model, window, "draft").is_empty()} />
            <Button key={RESTORE} action={RESTORE} label="Restore draft" enabled={!busy} />
            <Button key={CLEAR} action={CLEAR} label="Remove draft" enabled={!busy} />
            {lock_button}
        </Row>
    };
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Session draft" font_size={20.0} color={INK} bold={true} />
            <Field key={EDIT} action={EDIT} label="Crossing notes" multiline={true}
                value={read(model, window, "draft")} placeholder="Note any changes on the route" enabled={!busy} />
            {actions}
        </View>
    }
}
```

## Elige dónde guardar el archivo {#choose-the-storage-scope}

El archivo pertenece al origen de este sitio y al perfil del navegador. Usa la misma dirección y el mismo perfil al comprobar la recarga. En escritorio, guarda el borrador en el directorio de datos de la aplicación con `ffcrate_files::File`. Si cambia el formato, guarda su versión para que las futuras versiones puedan leer el archivo antiguo. Mantén en memoria la decisión de desbloqueo. [Especificación del sistema de archivos](https://fs.spec.whatwg.org/) · [Archivos y almacenamiento](/es/libraries/storage-options/)

```rust src/lib.rs
fn session_file(lesson: FieldLesson) -> BrowserFile {
    let name = match lesson {
        FieldLesson::Authorization => "ffcrate-course-private-draft-v1.txt",
        _ => "ffcrate-course-draft-v1.txt",
    };
    BrowserFile::new(name).expect("a plain file name")
}

fn saved_draft(lesson: FieldLesson, action: u64, draft: &str) -> Option<Request> {
    let file = session_file(lesson);
    match action {
        SAVE => file.write(DRAFT_WRITTEN, draft.as_bytes()),
        RESTORE => Some(file.read(DRAFT_READ)),
        CLEAR => Some(file.delete(DRAFT_REMOVED)),
        _ => None,
    }
}
```

## Comprueba qué borrador se recupera {#test-recovery}

Elige `Restore draft` cuando no haya ningún archivo. Luego guarda una nota, edita el texto y elige `Restore draft` otra vez. El texto guardado debe sustituir los cambios sin guardar. Borra el archivo y comprueba que el próximo intento no encuentra un borrador.
