# Storybook → FFCrate

Herramienta · Recubrimiento parcial

91,873 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/storybookjs/storybook)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `CSF, args, decorators` | escena, entradas de historia, accesorios |
| `play, viewport, addons` | FFCrate Testkit y Storybook por Host |

## Porta la función

Mueva cada historia de CSF a una escena con datos y opciones predecibles. Utilice un directorio compartido para escritorio y DOM, escriba scripts de plataforma donde los desee.

### Historias y parámetros

Sustitúyase args con entradas tipodas, decoradores con el concha de escena general, y destaque las opciones anteriores estados de carga/vacío/error.

`storybook.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

**Verifica los cambios**

Abra un enlace directo al estado de error y repita en el host nativo.

[Referencia del ejemplo](/es/libraries/storybook/)

### Interacciones, imágenes y plataformas

Enlace el script a un nodo o nombre de papel y un tamaño fijo. Para ejemplos de plataforma, documente el host compatible.

`preview.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe el enfoque, los clics y el marco de una historia en las plataformas reclamadas.

[Referencia del ejemplo](/es/libraries/preview/)

## Comprueba el resultado

Compruebe la URL de la historia, tema, teclado y disponibilidad. Enlace el marco comparativo al host y tamaño.

## Qué admite FFCrate

Los controladores, decoradores y addons de JS no se cargan. Tome la configuración de la historia y Testkit en su lugar.

[Documentación de FFCrate](/es/libraries/storybook/) · [Fuente primaria](https://storybook.js.org/docs/writing-stories)
