# JUnit → FFCrate

Library · Needs an adapter

7,065 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/junit-team/junit-framework)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | Testkit for stage, separate run of host |

## Port the feature

Move the parameter tables and fixtures to Rust, leave the contract tests of both implementations at the edge of the old API.

### Fixtures, assertions and parameterization

Transfer inputs and expectations, fix the state at the beginning of each test. Rust cases collect a table of values or individual tests.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

Compare the coverage of a successful transition and deviation.

### Integration and the system boundary

Save Java service tests next to the server. For FFCrate, check the node semantics and event, then confirm the OS.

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

Do one run with a real focus and one without a platform window.

[Example reference](/components/button/)

## Verify the result

Run an old/new set with the same data, check for teardown and general state isolation.

## What FFCrate supports

JVM test extensions and access to JDK are only used in previous modules.

[FFCrate documentation](/api/#ffcrate-testkit) · [Primary source](https://docs.junit.org/current/user-guide/)
