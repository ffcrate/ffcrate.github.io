# React Native Render HTML → FFCrate

Library · Partial coverage

3,653 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/meliorence/react-native-render-html)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html and link policy |
| `custom HTMLElementModel, renderers, images` | RichDocument, Image and Adapter nodes |

## Port the feature

Separate HTML sources, allowed attributes, links, and custom renderers. Move supported HTML through ffcrate-html. For a complex page, use WebView or explicit Node.

### HTML and secure links

Set aside a subset of markup and an adapter for external links. HTML styles result in a supported look with host in mind.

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

**Check your changes**

Check the title, list, and handling of an unknown item.

[Example reference](/components/rich-editor/)

### Built-in images and custom renderers

Select the image resource from the markup and adjust the size and fit. For custom renderer, describe the semantics and fallback.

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

**Check your changes**

Check the unavailable resource and long text around the image.

[Example reference](/components/image/)

## Verify the result

Check out long text, lists, link processing, unexpected attributes, and RTL.

## What FFCrate supports

The browser CSS model and custom renderers React Native registration are not automatically recreated.

[FFCrate documentation](/api/#ffcrate-html) · [Primary source](https://meliorence.github.io/react-native-render-html/)
