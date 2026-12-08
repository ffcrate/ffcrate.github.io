# Estado y efectos

Use the short hook forms inside `#[component]` for state, subscriptions and imperative access to a node or child component.

## Elige dónde guardar el estado {#ownership}

Night Signal guarda el ambiente en el modelo de la ventana porque se aplica a varias pantallas. La consulta pertenece a una instancia de Discover. Los dos valores determinan las mezclas visibles y su cantidad. [Clase de búsqueda](/es/guides/start/search/)

## Read state and handle events {#scope}

Declare the component's inputs in its signature. When it uses a short hook or JSX `<Suspense>`, `#[component]` adds the scope parameter that `ComponentScene` supplies at runtime.

Bind state with `let query = use_state(String::new)` and events with `let search = on(ActionKind::Change, handler)`. The binding names supply the keys. Read with `State::get` and call `State::set` o `State::update` with the handler's `HookEvent`.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

Uso `ComponentScene` to mount a function as the root. When embedding a component in a scene, pass the same instance key to `Scope::render` y `Scope::dispatch`.

## Suscríbete después de aplicar la vista {#effects}

Calculate labels and filtered rows during rendering. Write `use_effect(dependencies, setup)` as a statement at the top level, and return cleanup when setup opens an external subscription. For an external store, bind the result of `use_sync_external_store`. For focus, enqueue a command from the effect or event handler. Server rendering uses the initial state and generates HTML without a commit.

## Elige la referencia para cada operación {#references}

Bind `use_ref` for a mutable value whose changes should leave the view as it is. Bind `let field = use_element_ref()` and pass `field` as the input's `reference` prop for focus and selection. To let a parent clear a child editor, create the reference with `use_imperative_ref::<EditorCommands>()` and publish its operations with a `use_imperative_handle` statement in the child.

## Give a hook an explicit key {#explicit-keys}

Declare `cx: &mut Scope<'_>` when you need the named methods. Use them in ordinary helpers or when several calls in one scope need keys based on item IDs. Keep the existing name when renaming a binding whose state or action ID must remain stable. For example, after renaming `query` a `filter`, use `let filter = cx.use_state("query", String::new)`. See the named example under each applicable hook. [Todos los hooks](/es/libraries/hooks/#api)
