# Avalonia → FFCrate

Translate XAML bindings and resource styles for a screen, then check the result on each desktop target.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `.axaml, DataTemplate, UserControl` | Node, view!, assembly function |
| `ReactiveCommand, WhenAnyValue` | `use_effect, State, StoreSignal` |
| `Styles, :pointerover, Grid` | View, classes!, color roles |
| `ApplicationLifetime, TopLevel` | WindowSpec, platform adapters |

## Port the feature

Move one screen to the same input data.

### AXAML, Templates and Controls

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="https://github.com/avaloniaui" ItemsSource="{Binding Orders}">
  <ItemsControl.ItemTemplate>
    <DataTemplate><TextBlock Text="{Binding Title}"/></DataTemplate>
  </ItemsControl.ItemTemplate>
</ItemsControl>
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Check your changes**

Reorder two records with the same title and check that their identities stay distinct.

### ReactiveUI and teams

Determine the image you're seeing, the eligibility of the command, and the time of cleaning. Push the update only after you change the source.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Check your changes**

Check two subscriptions and release one when leaving.

[Example reference](/libraries/hooks/#api)

### Styles, pseudoclasses and indentations

Replace selectors with explicit options and classes. For colors, use semantic roles to preserve themes.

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

Check hover, focus and system change light theme.

[Example reference](/libraries/theme/)

### Window hosts and platform matrix

Deploy the launch to valid FFCrate hosts. Before switching, check system features, DPI, and accessibility support on the target OS.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Check your changes**

Check the closure of the child window and the remaining active main instance.

[Example reference](/libraries/desktop/)

31,912 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/AvaloniaUI/Avalonia)

## Comparison with FFCrate

### Markup on different hosts

#### `Avalonia`

Avalonia uses XAML, anchors and templates for cross-platform UI.

[Project documentation](https://docs.avaloniaui.net/)

#### FFCrate

FFCrate describes the presentation of Rust functions and macros view!, separating the model and host. Web host outputs semantic DOM elements for the same Node.

[FFCrate documentation](/libraries/core/)

### Opening and relocation status

#### `Avalonia`

Avalonia links the state of the screen and child views through templates and properties.

[Project documentation](https://docs.avaloniaui.net/docs/basics/data/data-binding/)

#### FFCrate

In FFCrate, you can store the state by route instance, and a separate editor with GlobalId can be moved between the layer and inline markup.

[FFCrate documentation](/components/portal/)

## Record the original behavior

Mark Styles/TemplatedControl, IDataTemplate, Dispatcher and the Linux, macOS, Windows, iOS, Android, Web platforms.

## Port the view

Turn ViewModel into snapshots and actions, resource dictionaries into tokens. Translate lists/menu into Node. Select a pilot host for the actual project platforms.

## Data and host

Make the boundaries of ReactiveUI and system services clear, leave the C# code behind the protocol if necessary, and agree on Skia extensions and their test standards.

## Compare both versions

Compare focus traversal and clipboard, text input and UI shot separately on native and web hosts.

[Project documentation](https://docs.avaloniaui.net/)

## Libraries and tools

- [ReactiveUI](/migrate/avalonia/reactiveui/index.md)
- [SkiaSharp](/migrate/avalonia/skia-sharp/index.md)
- [CommunityToolkit.Mvvm / Maui](/migrate/avalonia/community-toolkit/index.md)
- [FluentAvalonia](/migrate/avalonia/fluentavalonia/index.md)
- [Microsoft Edge WebView2](/migrate/avalonia/webview2/index.md)
- [Wayland / Linux desktop](/migrate/avalonia/wayland/index.md)
