# Lottie → FFCrate

Library · Partial coverage

32,786 GitHub · lottie-web stars at 2026-12-04. [Source of indicator](https://github.com/airbnb/lottie-web)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## Port the feature

Load Lottie JSON or TGS with `Lottie::parse`. For a dotLottie archive, choose a composition with `DotLottie::animation`. Enable the `lottie` feature to draw a sampled frame in the scene.

### Load and sample a composition

Parse the file once and keep the composition in the app. Use `Lottie::parse_with_assets` for JSON that references files supplied by your asset loader. Pass the current frame to the view.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**Check your changes**

Open a bundled composition and compare the first, middle and last frames with the source player.

### Keep the playhead and handle unsupported effects

Use `Playback` for the segment and elapsed time. With dotLottie 2, select a named theme with `animation_with_theme`. Keep the frame when switching themes. If `unsupported()` reports effects your app needs, supply a rendered asset for that composition.

**Check your changes**

Pause at a marker, change the theme and resume. Check that the displayed frame stays in the same segment.

## Verify the result

In the Animation story, play Orbit, pause it and use Step. Change the palette and check that the frame number stays the same. Compare your own composition at the same frames in both players.

## What FFCrate supports

The renderer supports 2D shapes, gradients, masks, mattes, PNG images and exported text glyphs. Advanced After Effects effects, expressions and dotLottie state machines require an alternative. Check Lottie::unsupported and compare the rendered frames before shipping.

[FFCrate documentation](/libraries/animation/) · [Primary source](https://lottie.github.io/lottie-spec/1.0.1/)
