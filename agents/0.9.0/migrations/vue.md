# Vue → FFCrate

Move a Vue component's template, computed values and watchers into a scene and its subscriptions.

## Migration examples

- [Render a filtered list](/migrate/vue/filtered-list/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `SFC, defineProps, v-if, v-for, slot` | Rust function, view!, Node::children |
| `ref(), reactive(), computed()` | `use_state, use_derived, use_memo` |
| `watch, watchEffect, onMounted` | use_effect, processor of action |
| `v-model, defineEmits` | `Field, Change, State::set` |
| `provide/inject, Pinia` | Context<T>, Services, External Store |
| `Vue Router, RouterView, route.params` | `file_routes!, render_layouts, recognize` |
| `Transition, Teleport, template refs` | `Transition, Portal, ElementRef` |

## Port the feature

Move one screen to the same input data.

### Templates, props and slots

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```vue
<script setup lang="ts">
defineProps<{ title: string; urgent: boolean }>();
</script>
<template>
  <div style="display: flex; align-items: center; gap: 8px">
    <span>{{ title }}</span>
    <span v-if="urgent">Urgent</span>
  </div>
</template>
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

### ref, reactive and computed

Disassemble the proxy objects by explicit values. Derivatives are recalculated by the observed inputs, for memoization, pass the compared dependencies.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Check your changes**

Change the query and external list separately to check the relevance of the result.

[Example reference](/libraries/hooks/#api)

### Observers and lifecycle

Separate the observations needed for synchronization from the change of the model by the event. Specify the dependencies and cleanup explicitly. Vue flush timing is transferred to the corresponding commit boundary of the host.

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

Switch the sign-in twice and make sure the previous subscription is withdrawn.

[Example reference](/libraries/hooks/#api)

### Bilateral input and emits

Set a value from a state and write Change to the same source, express your child's public event with an action ID or a typed handler input.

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

Type text, update the value from the model, check for reset and error.

### Status areas and implementation

For a reactive view, use Context or a snapshot subscription. Implement services across a typed area and keep the same boundary when rendering and sending.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Check your changes**

Open two nested areas and compare which one matters.

[Example reference](/libraries/hooks/#api)

### RouterView and parameters

Remove names and dynamic segments before transfer. Guards and asynchronous downloads transfer as transitions, each with its own verifiable state.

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

Check for direct login, invalid ID, Back and redirect.

### Transition, Teleport and DOM refs

Designate the layers and transitions of appearance. The transfer of one node requires a GlobalId match, and the focus is directed to ElementRef.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Check your changes**

Open the form through the Teleport equivalent and check the focus and draft.

[Example reference](/libraries/layers/)

55,275 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vuejs/core)

## Comparison with FFCrate

### Patterns and status

#### `Vue`

SFC Vue collects the template, script and component styles.Reactive links are involved in computation and subscriptions.

[Project documentation](https://vuejs.org/guide/scaling-up/sfc.html)

#### FFCrate

FFCrate collects markup and events in a Rust function, which can be expressed by hooks or an explicit scene with typed input for desktop and Web.

[FFCrate documentation](/libraries/hooks/)

### Theme and layout

#### `Vue`

Vue uses attributes, class, and scoped CSS within the SFC.

[Project documentation](https://vuejs.org/guide/essentials/class-and-style.html)

#### FFCrate

Semantic roles and verifiable FFCrate Rust classes set a common palette and layout. Native and browser hosts read the same project tokens.

[FFCrate documentation](/guides/styling/)

## Record the original behavior

Select a component with v-model, slots, computed and watcher. Remove the order of calls and check where the watcher performs I/O.

## Port the view

Replace the SFC markup with view! or Node. Slots become named arguments or Node, v-model becomes event and model value, computed becomes Rust function or use_memo.

## Data and host

Secure possession of the fortune in the model, move subscriptions to use_effect with cleanup. Replace scoped CSS with the theme and explicit styles. Separate Vue Router and Pinia by their contracts.

## Compare both versions

Check re-mounting, destroying subscriptions, editing through IME, route guards, and going directly to the nested URL.

[Project documentation](https://vuejs.org/guide/introduction.html)

## Libraries and tools

- [Axios](/migrate/vue/axios/index.md)
- [Vite](/migrate/vue/vite/index.md)
- [Nuxt and Nitro](/migrate/vue/nuxt/index.md)
- [TanStack Query](/migrate/vue/tanstack-query/index.md)
- [Vuetify](/migrate/vue/vuetify/index.md)
- [GSAP](/migrate/vue/gsap/index.md)
- [TanStack Table](/migrate/vue/tanstack-table/index.md)
- [VueUse](/migrate/vue/vueuse/index.md)
- [Vitest](/migrate/vue/vitest/index.md)
- [Pinia](/migrate/vue/pinia/index.md)
- [PrimeVue](/migrate/vue/primevue/index.md)
- [VeeValidate](/migrate/vue/vee-validate/index.md)
- [TanStack Virtual](/migrate/vue/tanstack-virtual/index.md)
- [Vue Router](/migrate/vue/vue-router/index.md)
- [Vue I18n](/migrate/vue/vue-i18n/index.md)
