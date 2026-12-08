# Vitest → FFCrate

Tool · Need an adapter

17,633 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vitest-dev/vitest)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `test, expect, vi.mock` | Cargo tests, trait and test implementation |
| `jsdom, fake timers, render` | FFCrate Testkit and Scene Time |

## Port the feature

Behavior tests transfer to Rust unit tests and scene tests with ffcrate-testkit. Save fixture, controlled clock and original order sequence of actions.

### Clean tests and dependencies

Rewrite the business rule tests in Rust. Substitute the external source for the obvious trait, saving the original inputs and answers.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Check your changes**

The same fixtures should produce the same results and errors.

[Example reference](/libraries/hooks/#api)

### DOM, timers and UI effects

For UI, separate scenes from the network. Browser parts continue to check E2E, and Rust scene run with controlled time.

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

Compare tapping, transitioning and waiting without manual delays.

## Verify the result

Compare the test results in both versions and check the picture on the same size and font set.

## What FFCrate supports

Fake timers and JS mock APIs are being replaced by fake Rust services. Browser E2E is being removed separately.

[FFCrate documentation](/api/#ffcrate-testkit) · [Primary source](https://vitest.dev/guide/)
