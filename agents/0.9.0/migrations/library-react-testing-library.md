# React Testing Library → FFCrate

Library · Partial coverage

19,706 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/testing-library/react-testing-library)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, Accessible Role, Actions |
| `waitFor, findBy*, act` | Harness::tick, explicit states of Resource |

## Port the feature

Rewrite the tests around the available names, roles and user actions. Do scene checks in Testkit, leave browser scripts in E2E.

### Role search and user events

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[Example reference](/components/button/)

### Expectation, cleanup and asynchrony

Make the wait reproducible with the test producer. Check the expectation, the result and the cleanup without getting attached to the details of the inner tree.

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

After leaving, you do not need to receive a new text from the completed request.

## Verify the result

Compare the initial focus, form submission, and error declaration on the same input data.

## What FFCrate supports

Testing Library DOM queries remain applicable to the web page. For a native host, use its semantic tree.

[FFCrate documentation](/api/#ffcrate-testkit) · [Primary source](https://testing-library.com/docs/react-testing-library/intro/)
