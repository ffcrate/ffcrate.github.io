# Markup macros

Write a JSX tree in Rust. Check utility classes and route declarations at compile time.

Platforms — macOS · Windows · Web.

`view!` expands JSX tags and props to Rust calls. Expressions inside braces are ordinary Rust.

`classes!` checks utility names at compile time. `#[component]` names hook slots from their bindings. `file_routes!` builds a route table from files.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate --example counter
```

The ready example from examples/counter.rs collects a JSX-like mark and shows a live state.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## Usage

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### Mark and Style

- [`view!`](/api/rust/ffcrate/macro.view.html) Collects containers, built-in controls and layers from typed JSX tags.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - Checks the utilities and returns a set of rules.

### Components and routes

- [`component`](/api/rust/ffcrate_macros/attr.component.html) – Links hooks to slot names and registers the name for DevTools.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) Creates a route table from files at the assembly stage.

## Limitations

- The dependence on macros comes through ffcrate. Properties and classes are verified when compiling the source.
