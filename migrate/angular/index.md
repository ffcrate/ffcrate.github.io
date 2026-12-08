# Angular → FFCrate

Port a route with its forms and preserve the lifetime of the services supplied by its injector.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Component, @if, @for, ng-content` | view!, Rust-types, children Node |
| `signal, computed, effect` | `use_state, use_memo, use_effect` |
| `@Injectable, inject, providers` | `Services, use_service, provide_services` |
| `HttpClient, switchMap, AsyncPipe` | HTTP port, request ID, external images |
| `FormControl, FormGroup, ControlValueAccessor` | Field, Rust Form Model, ActionKind:::Change |
| `RouterOutlet, CanActivate, Resolve` | file_routes!, LayoutMatch, check at the border |
| `Overlay, MatDialog, MAT_DIALOG_DATA` | `Dialog, Portal, Context` |

## Port the feature

Move one screen to the same input data.

### Components, template and projected content

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "order-row",
  template: `
    <div style="display: flex; align-items: center; gap: 8px">
      <span>{{ title() }}</span>
      @if (urgent()) { <span>Urgent</span> }
    </div>`,
})
export class OrderRow {
  readonly title = input.required<string>();
  readonly urgent = input.required<boolean>();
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

### Signals and computing

Angular tracks the readings of the signal. For the FFCrate cache, specify the dependencies explicitly; synchronize with the resource in the effect after commit.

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

Replace one input and check only the count you need.

[Example reference](/libraries/hooks/#api)

### Services, Injection and Areas

Match the injection token to a Rust type or a treit. Make the app dependencies once, redefine the test ones in the scene area.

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

Open two areas with different order sources and compare the results.

[Example reference](/libraries/hooks/#api)

### Observable, HTTP and Answers

Transfer dependence on the last request separately from the cancellation of transport. Model accepts only the matching ID. Subscriptions and Dispose remain the responsibility of the adapter.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Check your changes**

The answer to the old query should come last and leave a new result.

### Reactive forms and validators

Keep dirty, touched, and server errors in the model if they change the behavior of the form. Disassemble the numerical value when checking, saving the typed text.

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

Error input should not be sent, reset reset resets draft and errors.

### Outlet, guards, resolve

Link the general layout to the file route branch, save data protection on the server and separately configure the display of the public and private pages.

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

Compare direct request without session, return after login and 404.

### CDK Overlay and Focus

Replace the configuration of the layer with the data and the focus of the scene. Transmit the dependencies of a particular dialog through props or context.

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

Close Escape and return focus to the opening button.

[Example reference](/libraries/layers/)

101,717 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/angular/angular)

## Comparison with FFCrate

### Dependency management

#### `Angular`

Angular uses hierarchical injectors and providers for application dependencies and component trees.

[Project documentation](https://angular.dev/guide/di/hierarchical-dependency-injection)

#### FFCrate

Services creates typed areas with override. One repository interface can be replaced with a test implementation and used on different hosts.

[FFCrate documentation](/guides/architecture/)

### Markings and developments

#### `Angular`

Angular templates link inputs, outputs and signals to the DOM.

[Project documentation](https://angular.dev/guide/templates)

#### FFCrate

view! builds Node from compiler-testable properties. Events go through a single Scene contract that can be run in Testkit.

[FFCrate documentation](/libraries/macros/)

## Record the original behavior

Inventory standalone components, dependencies in Injector, route guards, validators and RxJS operators for a single route.

## Port the view

Transfer the template and host listeners to view!, type the forms, and general widgets or functions to directives. Use Scene or ComponentScene for your lifecycle.

## Data and host

Connect your Rust services via Services::scope or arguments. Describe the cancel/merge semantics for streams and feed the images into the scene. Take the server's SSR injections out of wood.

## Compare both versions

Check the two nested scope, subscription destruction, async validation, route security, and keyboard semantic order.

[Project documentation](https://angular.dev/guide/di)

## Libraries and tools

- [Playwright](/migrate/angular/playwright/index.md)
- [Tailwind CSS](/migrate/angular/tailwind/index.md)
- [Zod](/migrate/angular/zod/index.md)
- [RxJS](/migrate/angular/rxjs/index.md)
- [Angular Material / CDK](/migrate/angular/angular-material/index.md)
- [NgRx](/migrate/angular/ngrx/index.md)
- [ngx-translate](/migrate/angular/ngx-translate/index.md)
- [Angular Router](/migrate/angular/angular-router/index.md)
