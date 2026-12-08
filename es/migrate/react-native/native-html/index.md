# Reaccionar Render nativo HTML → FFCrate

Biblioteca · Cobertura parcial

3,653 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/meliorence/react-native-render-html)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html y política de enlace |
| `custom HTMLElementModel, renderers, images` | Nodos RichDocument, Image y Adaptador |

## Porta la función

Fuentes HTML separadas, atributos permitidos, enlaces y renderizadores personalizados. Mover HTML compatible a través de ffcrate-html. Para una página compleja, utilice WebView o Nodo explícito.

### Enlaces HTML y seguros

Guardar un subconjunto de marcado y un adaptador para enlaces externos. Los estilos HTML resultan en un aspecto compatible con el host en mente.

`rich_editor.rs`

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

**Verifica los cambios**

Compruebe el título, la lista y el manejo de un artículo desconocido.

[Referencia del ejemplo](/es/components/rich-editor/)

### Imágenes incorporadas y renderizadores personalizados

Seleccione el recurso de imagen del marcado y ajuste el tamaño y el ajuste. Para el renderizado personalizado, describa la semántica y el retroceso.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe el recurso no disponible y el texto largo alrededor de la imagen.

[Referencia del ejemplo](/es/components/image/)

## Comprueba el resultado

Echa un vistazo a texto largo, listas, procesamiento de enlaces, atributos inesperados, y RTL.

## Qué admite FFCrate

El modelo CSS del navegador y los renderizadores personalizados Realizar el registro nativo no se recrean automáticamente.

[Documentación de FFCrate](/es/api/#ffcrate-html) · [Fuente primaria](https://meliorence.github.io/react-native-render-html/)
