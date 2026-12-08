# Ionic / Capacitor → FFCrate

Port one Ionic page and map its Capacitor plugin calls to supported device services.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ion-button, ion-input, Shadow DOM` | `Button, Field, Actions` |
| `IonRouterOutlet, ion-tabs, IonBackButton` | NavigationStack, file_routes!, tab model |
| `Capacitor plugins, registerPlugin` | Request/Reply, Platform Adapter |
| `Capacitor webDir, service worker` | FFCrate Web, Export and Offline Cash |

## Port the feature

Move one screen to the same input data.

### Ionic Components and Events

Keep the same supplied draft, valid flag and action handlers. Both views display a labeled field and enable Save only for a valid draft.

```html
<ion-input label="Quantity" labelPlacement="stacked" [value]="draft"
           (ionInput)="onAmountInput($event)"></ion-input>
<ion-button [disabled]="!valid" (click)="save()">Save</ion-button>
```

`quantity_fields.rs`

```rust
use ffcrate::{Node, view};

fn quantity(draft: &str, valid: bool, edit: u64, save: u64) -> Node {
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft}/>
            <Button action={save} label="Save" enabled={valid}/>
        </View>
    }
}
```

**Check your changes**

Type into Quantity and toggle valid from the parent. Verify field updates and whether Save can be pressed.

### IonRouterOutlet, tabs and Back

Remove the rules for saving the stack of each tab and hardware Back. External URLs disassemble regardless of the tab.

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

Go back to the previously opened tab and check that the draft and history are preserved.

[Example reference](/libraries/routing/)

### Capacitor and Native Operations

Compare the methods of the plugin to the target hosts and permissions, save your bridge as an application to the host if the operation is not in the kernel.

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

Check the launch on the browser without the native plugin and on the device with it.

### PWA, web assets and offline

Separate SSR, offline resources, and native shell configuration. The offline test should begin with successfully installing the right version of resources.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Check your changes**

Run the homepage, reopen offline, and check for authorization when you return the network.

[Example reference](/libraries/web/)

52,788 GitHub · Ionic Framework stars at 2026-12-04. [Source of indicator](https://github.com/ionic-team/ionic-framework)

## Comparison with FFCrate

### Interface on mobile hosts

#### `Ionic / Capacitor`

Ionic uses web components and CSS in a browser or hybrid application.

[Project documentation](https://ionicframework.com/docs)

#### FFCrate

FFCrate gives the browser a semantic DOM tree, and native hosts a common Rust scene for Canvas, local input and windows.

[FFCrate documentation](/libraries/core/)

### System plug-ins

#### `Ionic / Capacitor`

Capacitor gives web code access to system APIs through host plugins.

[Project documentation](https://capacitorjs.com/docs)

#### FFCrate

FFCrate provides Rust types for resolutions, media, and lifecycle events. Build systems check the required manifest entries for each OS.

[FFCrate documentation](/api/#ffcrate-system)

## Record the original behavior

Unplug plugins, routing/outlet, safe area, schema URLs, and use of CSS Shadow DOM. Note which features depend on WebView.

## Port the view

Put Ionic elements on View, fields, portals and stacks. Leave external HTML in WebView if necessary. When comparing, record scrolling nested areas and escape/back.

## Data and host

Translate queries to the platform from JS promises to the FFCrate module or adapter, checking the rights and types of results. Save origin if you migrate browser state.

## Compare both versions

On iOS/Android, check the keyboard, return from the camera, Link/Intent and permissions. On the web, SSR and visibility of the shape after cleaning the cache.

[Project documentation](https://ionicframework.com/docs)

## Libraries and tools

- [Tailwind CSS](/migrate/ionic/tailwind/index.md)
- [React Router](/migrate/ionic/react-router/index.md)
- [Capacitor](/migrate/ionic/capacitor/index.md)
- [@ionic/storage](/migrate/ionic/ionic-storage/index.md)
- [Expo FileSystem](/migrate/ionic/expo-file-system/index.md)
- [Angular Router](/migrate/ionic/angular-router/index.md)
- [Expo Camera](/migrate/ionic/expo-camera/index.md)
