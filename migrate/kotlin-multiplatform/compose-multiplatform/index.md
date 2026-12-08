# Compose Multiplatform → FFCrate

UI-tulkit · Partial coating

19,513 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/JetBrains/compose-multiplatform)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## Port the feature

Move composables, Modifier, remember and CompositionLocal to the scheme, separately run availability. Complex common releases break down by target hosts.

### Composable, Modifier and theme

Move the layout settings and order of the measurement modifiers. Use semantic colors as application tokens on all hosts.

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

Compare sizes and font on Android and desktop.

[Example reference](/libraries/layout/)

### State and side effects

Make the status keys explicit. In effect, free up resources when you change dependencies.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Check your changes**

Remodel the card, then delete it and check the cleanup.

[Example reference](/libraries/hooks/#api)

## Verify the result

Contrast constraints, layout direction, animation, and lifecycle model of Android, iOS, and the Web.

## What FFCrate supports

Compose runtime, Skiko and Kotlin Native do not automatically integrate into Rust wood.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://www.jetbrains.com/compose-multiplatform/)
