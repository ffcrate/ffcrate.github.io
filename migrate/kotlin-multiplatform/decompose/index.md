# Decompose → FFCrate

Library · Partial coverage

2,887 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/arkivanov/Decompose)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | Public snapshot and transition model |

## Port the feature

Match child stack, instance keeper, and state keeper. Transfer each child's ID to NavigationStack and write serialized recovery data.

### Destination and child contexts

Configuration of the child object translates into view and parameters, and identity into the instance key.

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

Open the same goal twice and compare the condition.

[Example reference](/libraries/routing/)

### Recovery and reverse transition

Write down the serialized fields and version. Recover and build runtime handles separately.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Check your changes**

Simulate the death of the process and the opening of a previously active child.

## Verify the result

Check the process death stack, save a draft of an inactive child, and cancel remote child tasks.

## What FFCrate supports

You need your own persistence model and lifecycle adapter. Decompose library doesn't run on FFCrate.

[FFCrate documentation](/libraries/routing/) · [Primary source](https://arkivanov.github.io/Decompose/)
