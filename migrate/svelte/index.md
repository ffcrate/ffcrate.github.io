# Svelte / SvelteKit → FFCrate

Port state and derived values from Svelte, then check SvelteKit's route, form and load behavior.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `$state, $derived, $effect` | `use_state, use_derived, use_effect` |
| `{#if}, {#each ... (id)}, {@render}` | view!, Node::children, factory descendant |
| `bind:value, onclick, component prop` | `Field, Change, HookEvent` |
| `writable, derived, setContext` | `StoreSignal, use_context` |
| `+page, +layout, load, form actions` | file_routes!, SSR, server APIs |
| `transition:, animate:flip` | `Motion, Hero, Presence` |

## Port the feature

Move one screen to the same input data.

### Reactive state and derived

Pass the same box count to both views. The text is derived from that input.

```svelte
<script lang="ts">
  let { boxes }: { boxes: number } = $props();
  let pieces = $derived(boxes * 12);
</script>
<p>{pieces} pieces</p>
```

`pieces.rs`

```rust
fn pieces(boxes: u32) -> ffcrate::Node {
    ffcrate::view! { <Text text={format!("{} pieces", boxes * 12)}/> }
}
```

**Check your changes**

Pass 6 and then 7 boxes. Check for 72 pieces and 84 pieces.

### Terms, keyed each and snippets

Describe the branches of a regular Rust and save the key of each element. Snippet as a function when the child needs to be built later.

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

Insert and rearrange the row, check its current text and key.

### bind:value and events

Replace the two-way communication with the value from the model and the Change handler. Parent changes should result in the same text as the user input.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Check your changes**

Check the field update after the program reset.

### Stores and contexts

Describe the form and the subscription cycle. Use Context for the lexical area, external store for the general source.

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

Two consumers see one revision, the remote consumer stops receiving updates.

[Example reference](/libraries/hooks/#api)

### Load, actions and routing

Move file routes and HTTP statuses. Form actions leave the server processor, and provide the client with a result and error contract.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Check your changes**

Check the direct entry, back and repeat form after 422.

### Transitions and Local Animations

Dissolve the transition of appearance, movement between poses and rearrange the list. Save the mode of reduced motion and manageable duration.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Check your changes**

Compare the rapid unfolding, reverse and order of the elements.

[Example reference](/libraries/animation/)

90,200 GitHub · Svelte stars at 2026-12-04. [Source of indicator](https://github.com/sveltejs/svelte)

## Comparison with FFCrate

### Local reactivity

#### `Svelte / SvelteKit`

Svelte uses runes for state, computation, and component effects.

[Project documentation](https://svelte.dev/docs/svelte/what-are-runes)

#### FFCrate

FFCrate offers Rust-hooks with types and Scene mode with a clear update. The same events can be performed in Testkit and in the system window.

[FFCrate documentation](/libraries/hooks/)

### Server output

#### `Svelte / SvelteKit`

SvelteKit links layout, page data, and routes for SSR.

[Project documentation](https://svelte.dev/docs/kit/introduction)

#### FFCrate

FFCrate uses a common Rust scene for HTML, DOM/Wasm and native applications. Static web export includes offline launch.

[FFCrate documentation](/guides/web/)

## Record the original behavior

Identify props, snippets and bindings, $state/$derived/$effect, load and page actions. Measure the form when submit with and without JS.

## Port the view

Compare $state to model or use_state, derived to use_memo, effect to use_effect after commit. Slots are Node inputs, transitions are Motion.

## Data and host

Leave +page.server and form actions on the old server. Transfer typed data to SSR and router. Restore native form semantics and redirect policy.

## Compare both versions

Check double-submitting form, error skipping, focus/closing and HTML ratios before hydration.

[Project documentation](https://svelte.dev/docs/kit/introduction)

## Libraries and tools

- [Playwright](/migrate/svelte/playwright/index.md)
- [Tailwind CSS](/migrate/svelte/tailwind/index.md)
- [Vite](/migrate/svelte/vite/index.md)
- [GSAP](/migrate/svelte/gsap/index.md)
- [SvelteKit](/migrate/svelte/sveltekit/index.md)
- [Vitest](/migrate/svelte/vitest/index.md)
- [svelte-i18n](/migrate/svelte/svelte-i18n/index.md)
