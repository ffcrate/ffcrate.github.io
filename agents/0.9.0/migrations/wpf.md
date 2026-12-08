# WPF → FFCrate

Port one XAML view and verify bindings, commands and validation against it.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `UserControl, DataTemplate, ItemsControl` | Node, view!, line function |
| `DataContext, ICommand, INotifyPropertyChanged` | `Scene::update, StoreSignal, Context` |
| `ResourceDictionary, Grid, Adorner` | `View, grid, ColorRole, Layer` |
| `Window, Dispatcher, AutomationPeer` | WindowSpec, Events and Node Semantics |

## Port the feature

Move one screen to the same input data.

### XAML and Datatemplate

Receive the same short list of records with id and title. Give each row its record ID where the UI API takes a key.

```xaml
<ItemsControl xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
              ItemsSource="{Binding Orders}">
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

### Binding, ICommand and ViewModel

Select ViewModel values in the model, CanExecute in the availability calculation, and PropertyChanged in the subscription.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Check your changes**

For the same model, check for visual enabled and action with the same rule.

### Resources, Grid and Adorners

Move resources into tokens and layout rules. Adorner, which is measured relative to the item, express the positioned layer.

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

Check the two themes, the DPI and the visibility of the layer above the frame.

[Example reference](/libraries/layout/)

### Windows, Dispatcher and UI Automation

Send windows and commands through the host provided. Separately check roles and focus with Windows UI Automation.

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

Test Cold Start, Modal Owner, Tab and Signature Reading.

[Example reference](/libraries/desktop/)

7,773 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/dotnet/wpf)

## Comparison with FFCrate

### Model and interface

#### `WPF`

WPF links XAML templates to commands and binding on Windows.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

#### FFCrate

FFCrate describes the state and actions in Rust, then uses a common tree for Windows and other hosts. At the scene, you can check the response to commands in Testkit.

[FFCrate documentation](/libraries/core/)

### Windows and documents

#### `WPF`

WPF integrates native window, print, and Windows desktop interactions.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/windows/)

#### FFCrate

FFCrate adds its own window commands, title bar and event control.The shared screen can use system documents, print and incoming Share Target via FFCrate packages.

[FFCrate documentation](/libraries/desktop/)

## Record the original behavior

Remove IDataErrorInfo, ICommand, ObservableCollection, virtualizing panels, Dispatcher and custom UI Automation provider.

## Port the view

Translate ControlTemplate to Node functions, table to ffcrate-table with stable ID, commands to Action. Leave the window with HWND to the old host until you check the port.

## Data and host

Reuse the HTTP/IPC domain contract. Match ViewModel subscriptions to the scene model. The interprocess libraries connect on the application side.

## Compare both versions

Check the Automation UI, multiple screen DPI, tab order, localized number input, and large table sorting.

[Project documentation](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/)

## Libraries and tools

- [SQLite](/migrate/wpf/sqlite/index.md)
- [MahApps.Metro](/migrate/wpf/mahapps/index.md)
- [WinUI / Windows App SDK](/migrate/wpf/winui/index.md)
- [SkiaSharp](/migrate/wpf/skia-sharp/index.md)
- [sqlite-net-pcl](/migrate/wpf/sqlite-net/index.md)
- [CommunityToolkit.Mvvm / Maui](/migrate/wpf/community-toolkit/index.md)
- [Microsoft Edge WebView2](/migrate/wpf/webview2/index.md)
