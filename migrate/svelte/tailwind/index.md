# Tailwind CSS → FFCrate

Tool · Partial coating

99,118 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/tailwindlabs/tailwindcss)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | View and classes! |
| `dark:, hover:, sm:, arbitrary values` | role of colors, state of UI, window metrics |

## Port the feature

Move the palette and intervals to semantic classes. Replace flex/grid and hover/focus states with supported FFCrate utilities. Screen size options, put it in a layout.

### Utilities and layout

Rewrite supported utilities to compatible FFCrate classes. CSS-specific values are represented by View fields.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Check direction, gap, wrap and min-size in a narrow container.

[Example reference](/libraries/layout/)

### Themes and modalities

Transfer the meaning of the topic as a role. Breakpoint compute from the measurement, and drop-down selectors from the state of the particular component.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Check your changes**

Change the subject and repeat the test on a narrow and wide screen.

[Example reference](/libraries/theme/)

## Verify the result

Compare the order of overdefinitions, row transfers, sizes at 320 and 1440 px, RTL and high contrast.

## What FFCrate supports

The framework does not disassemble Tailwind config and arbitrary CSS on native canvas.

[FFCrate documentation](/guides/styling/) · [Primary source](https://tailwindcss.com/docs/styling-with-utility-classes)
