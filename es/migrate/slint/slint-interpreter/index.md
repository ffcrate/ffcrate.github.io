# Intérprete de Slint → FFCrate

Biblioteca · Necesidad de añadir

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ComponentCompiler, ComponentInstance` | vista!, Escena y diseño compilado |
| `Slint live preview, runtime source load` | `FFCrate preview, debug scene replacement` |

## Porta la función

Capture la capacidad de descargar archivos personalizados .slint. Compilar la interfaz en Rust y utilizar los reemplazos de escena Fast Refresh cuando se desarrolla. En escenarios de tiempo de ejecución, limite las entradas al esquema subjetivo.

### Carga UI y propiedades vinculantes

Estructura de extracción, unión y callback de .slint a Rust tipo. Las pantallas cargadas dinámicamente se clasifican por separado bajo contrato.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Compare la propiedad de entrada y el callback de la escena original.

### Edición del ciclo de trabajo

Mueva la vista previa en vivo al ciclo dev en las mismas características. Para la configuración de tiempo de ejecución, elija un modelo de datos compatible en lugar de texto del programa.

`fast_refresh.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let revision = use_state(|| 1_u32);
    let draft = use_state(|| String::from("Project Atlas"));
    let replace = on_press(|e| {
        revision.update(e, |value| if *value == 1 { 2 } else { 1 })
    });
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let caption = if *revision.get() == 1 {
        "Comment · v1"
    } else {
        "Project note · v2"
    };

    view! {
        <Column gap={9.0}>
            <Field key={41} action={edit} label={caption} value={draft.get().as_str()}/>
            <Button key={replace} action={replace} label="Switch view version"/>
            <Text wrap={true} text="The draft keeps its state under key 41."/>
        </Column>
    }
}
```

**Verifica los cambios**

Cambiar la firma y comprobar si la fortuna sigue en la escena de depuración.

[Referencia del ejemplo](/es/libraries/fast-refresh/)

## Comprueba el resultado

Compruebe si no hay una opción desconocida, ahorro de estado cuando se refresca, y permite formas de datos dinámicos.

## Qué admite FFCrate

FFCrate no contiene un intérprete declarativo de interfaz de usuario para archivos de usuario.

[Documentación de FFCrate](/es/libraries/fast-refresh/) · [Fuente primaria](https://docs.slint.dev/latest/docs/rust/slint_interpreter/)
