# Flutter → FFCrate

Port a widget flow and check layout, focus and route state against the original Flutter app.

## Migration examples

- [Generate the next word pair](/migrate/flutter/word-pair/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `StatelessWidget, Widget build, child` | `view!, Node` |
| `BoxConstraints, Flexible, Expanded, GridView` | `View, Basis, flex, grid` |
| `StatefulWidget, setState, initState, dispose` | `Scope, use_state, use_effect` |
| `TextEditingController, FocusNode, Form` | `Field, ElementRef` |
| `ListView.builder, SliverList, ScrollController` | `ScrollView, FlashList, VirtualRows` |
| `Navigator.push, PopScope, go_router` | `NavigationStack, file_routes!, DeepLinks` |
| `FutureBuilder, StreamBuilder` | `Resource, Suspense, StoreSignal` |
| `MethodChannel, Semantics, plugin` | `Request, Reply, AccessibleRole` |

## Port the feature

Move one screen to the same input data.

### Widget inputs and children

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```dart
import 'package:flutter/widgets.dart';

class OrderRow extends StatelessWidget {
  const OrderRow({super.key, required this.title, required this.urgent});
  final String title;
  final bool urgent;

  @override
  Widget build(BuildContext context) => Row(
    children: [Text(title), if (urgent) const Text('Urgent')],
  );
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Check your changes**

Toggle the flag and keep the enclosing row identity unchanged.

### Constraints, flex and grid

Measure the layouts you rely on in Flutter. Express the needed bounds, flex growth, shrink and wrapping on `View`, then compare how the children fit.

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

Compare a long label inside a row at widths of 320 and 1024 logical pixels.

[Example reference](/libraries/layout/)

### Component state and cleanup

Keep state in a named slot with `use_state`. Set up subscriptions in `use_effect` and return the cleanup for work that Flutter would release in `dispose`.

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

Open two instances. Change one value and close both. Verify that their states stay separate and both subscriptions are removed.

[Example reference](/libraries/hooks/#api)

### Text editing and focus

Keep the text draft separate from the saved model value. Send focus and selection commands to the field through `ElementRef`.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Check your changes**

Move focus with a button, select text and try the host's editing commands.

[Example reference](/libraries/hooks/#api)

### Scrolling and long lists

Choose a scroll container and a row-height strategy. Preserve the visible record when adding data. Port each custom sliver behavior explicitly if the screen depends on it.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Check your changes**

Load another page, leave the list and return. Verify that the list restores the correct record and offset.

[Example reference](/components/virtual-rows/)

### Navigation and state restoration

Give each stack entry its own state. Handle the system Back action, unsaved drafts and results from a closed screen in the navigation model.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Check your changes**

Open the same item twice and edit both drafts. Close the top screen and confirm that the first keeps its draft.

[Example reference](/libraries/routing/)

### Async results and streams

Represent a pending request, success and failure explicitly. For a stream of changes, expose a current snapshot and a subscription the component can cancel.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Check your changes**

Render loading, success and error. Navigate away before a response arrives and verify that it cannot update the next screen.

### Plugins and accessibility

List each plugin's requests, replies and permissions. Expose accessible names, roles and actions on the scene nodes and verify the host bridge on the target device.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Check your changes**

Deny a permission and inspect the resulting UI. With a screen reader, find and activate the relevant control.

181,582 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/flutter/flutter)

## Comparison with FFCrate

### Screen and output

#### `Flutter`

Flutter builds screens from Dart widgets. Its element and render-object trees drive layout and painting in Flutter's renderer.

[Project documentation](https://docs.flutter.dev/resources/architectural-overview)

#### FFCrate

FFCrate builds a node tree in Rust. Native hosts draw it through Canvas. The web host renders semantic HTML and updates the DOM from Wasm.

[FFCrate documentation](/libraries/web/)

### Working with the platform

#### `Flutter`

The Flutter plugin transmits calls to the host via platform channels or FFI.

[Project documentation](https://docs.flutter.dev/platform-integration/platform-channels)

#### FFCrate

FFCrate delivers platform Rust-APIs for files, windows, media and system events in the first-party Cargo graph.

[FFCrate documentation](/api/)

### Screen restoration

#### `Flutter`

Flutter uses keys and restoration mechanisms to store the UI state.

[Project documentation](https://docs.flutter.dev/platform-integration/android/restore-state-android)

#### FFCrate

In NavigationStack FFCrate, each record has its own key, draft, input history, and scroll position.

[FFCrate documentation](/components/navigation-stack/)

## Record the original behavior

Select a screen with StatefulWidget, list, form and plugin. Lock WidgetKey, restoration ID, Navigator and Platform Channels.

## Port the view

Deploy build() to Node, View, and Pressable. Leave a state in Scene/ComponentScene. Measure constraints, flex, safe area, semantics, and focus on each host.

## Data and host

Extract rules from Dart and transfer inputs and results to Rust.Agree on the data owner and platform adapter boundaries before removing MethodChannel.

## Compare both versions

Compare the first frame, scrolling and text with the enlarged font scale, return to the screen and restore the draft after the restart.

[Project documentation](https://docs.flutter.dev/resources/architectural-overview)

## Libraries and tools

- [Lottie](/migrate/flutter/lottie/index.md)
- [Dio](/migrate/flutter/dio/index.md)
- [Bloc / flutter_bloc](/migrate/flutter/flutter-bloc/index.md)
- [FlutterFire / Firebase](/migrate/flutter/flutter-firebase/index.md)
- [Riverpod](/migrate/flutter/riverpod/index.md)
- [Provider / ChangeNotifier](/migrate/flutter/flutter-provider/index.md)
- [flutter_hooks](/migrate/flutter/flutter-hooks/index.md)
- [Drift](/migrate/flutter/drift/index.md)
- [Freezed](/migrate/flutter/freezed/index.md)
- [permission_handler](/migrate/flutter/flutter-permission-handler/index.md)
- [Rive](/migrate/flutter/rive/index.md)
- [flutter_test / integration_test](/migrate/flutter/flutter-test/index.md)
- [go_router](/migrate/flutter/go-router/index.md)
- [shared_preferences](/migrate/flutter/shared-preferences/index.md)
- [video_player](/migrate/flutter/flutter-video/index.md)
