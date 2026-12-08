# flutter_test / integration_test → FFCrate

Tool · Partial coating

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, Tick, Tap and Semantics |
| `integration_test, golden, Semantics` | Storybook, Testkit and Real Hosts |

## Port the feature

Collect the scene and semantics in Testkit, determine the explicit Tick time and state/route tests. System surfaces, keyboard and notifications check on simulators or devices.

### Pumping and touching

Create a scene with a fixture and a fixed time. Search for the element by role/name and transmit the action to the usual test host.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Check your changes**

After pressing, the available text of the button should change.

[Example reference](/components/button/)

### Navigation, images and semantics

Perform one scenario on headless, then confirm native focus and Back on the device. For gold frames, capture sizes and theme.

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

Check the return to the draft and read by the screen reader.

[Example reference](/libraries/routing/)

## Verify the result

Play the test via tap/input/scroll and compare images with the same sizes, fonts and platform.

## What FFCrate supports

Golden Flutter doesn't match bytes with any other renderer. You need an FFCrate benchmark.

[FFCrate documentation](/api/#ffcrate-testkit) · [Primary source](https://docs.flutter.dev/testing)
