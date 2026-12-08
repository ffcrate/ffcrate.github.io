# Image

Fit an image into its frame and choose which region to show.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/image/) · [Built-in example](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## Example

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

## Methods

- `src` (`impl Into<String>`) — Path to image.
- `fit` (`ImageFit`) — Rule for fitting to the allocated size.
- `width / height` (`f32`) — The boundaries within which the image is drawn.

### Enroll or fill in

Compare `Contain` and `Cover` in the interactive example. The first shows the entire image. The second fills the area and crops if needed. `Stretch` scales width and height independently.

### Resources and alternative text

To add a content image, add `accessible_name`, so that DOM receives the value alt. The visible area of the inline image is set by `InlineImage::crop`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
