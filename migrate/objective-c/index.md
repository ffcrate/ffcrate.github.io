# Objective-C → FFCrate

Port one UIKit controller's presentation and keep lifecycle callbacks with the native host.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `UIView, NSView, IBOutlet` | Node, Scene, Action IDs |
| `delegate, target/action, KVO` | `Action, Host adapter, StoreSignal` |
| `NSLayoutConstraint, intrinsicContentSize` | View, accommodation properties, viewport |
| `UIViewController, NSViewController, NSObject` | Embedded, window commands, typed payload |
| `NSManagedObjectContext, NSUserDefaults` | ffcrate-db or store, versioned imports |

## Port the feature

Move one screen to the same input data.

### Hierarchy of windows, view and controls

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```objective-c
#import <UIKit/UIKit.h>

static UIView *OrderRow(NSString *title, BOOL urgent) {
    UILabel *label = [UILabel new];
    label.text = title;
    UIStackView *row = [[UIStackView alloc] initWithArrangedSubviews:@[label]];
    if (urgent) {
        UILabel *badge = [UILabel new];
        badge.text = @"Urgent";
        [row addArrangedSubview:badge];
    }
    return row;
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

### Delegates, KVO and Host Calls

Remove known target/actions to scene events, external KVOs to revisions and clean shots. Remove surveillance when disconnected.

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

Remove the container twice and check one update for notification.

[Example reference](/libraries/hooks/#api)

### Auto Layout and measurement points

Remove the set of constraints on multiple window sizes. Express the main axis, minimum size, and overflow rule.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Check the two locales, the long signature and the changed scale.

[Example reference](/libraries/layout/)

### Embedding, delegates and native data

Save the ObjC container above the embedded scene, record ownership of the pointers and data translation at the border, and allow commands to a known set.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Send a correct and unknown callback, check the owner's closure.

### NSManagedObject and File Export

Decode the old type on the ObjC side and prepare a neutral export of values and versions.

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

Check for an unfamiliar version, missing key, and re-import after a crash.

## Comparison with FFCrate

### Scene inside the app

#### `Objective-C`

UIKit and AppKit own native windows, submissions and delegates.

[Project documentation](https://developer.apple.com/documentation/uikit)

#### FFCrate

Embedded allows you to place a Rust scene on a surface controlled by an existing application.The delegate continues to own the window, and the events inside the scene are typed.

[FFCrate documentation](/api/#ffcrate-brownfield)

### Data and system APIs

#### `Objective-C`

Objective-C objects transmit results through delegates and completion blocks.

[Project documentation](https://developer.apple.com/documentation/foundation/urlsession)

#### FFCrate

FFCrate can leave system requests to the native layer and send ready-made values to the common model, the same domain code is used in other hosts.

[FFCrate documentation](/api/#ffcrate-system)

## Record the original behavior

Find owners of UIViewController/NSWindow, ARC balance, delegates, selector/KVO chains and background completion blocks.

## Port the view

Leave the host navigation on the pilot and connect the Embedded to the controlled surface after checking the FFI. Delegates of the pressed elements imagine as Action, the screen as Scene.

## Data and host

Convert NSString/NSData to UTF-8 and clear-life buffers. Any callbacks from NSURLSession and Core Data backgrounds return queues to the owner.

## Compare both versions

Check for NSNotification after closing, system input interception, VoiceOver, controller re-creation, and no bridging leaks.

[Project documentation](https://developer.apple.com/documentation/uikit)

## Libraries and tools

- [Alamofire](/migrate/objective-c/alamofire/index.md)
- [AFNetworking](/migrate/objective-c/afnetworking/index.md)
- [SDWebImage](/migrate/objective-c/sdwebimage/index.md)
- [AppKit](/migrate/objective-c/appkit/index.md)
- [AVFoundation](/migrate/objective-c/avfoundation/index.md)
- [Core Data](/migrate/objective-c/core-data/index.md)
- [Metal](/migrate/objective-c/metal/index.md)
- [UIKit](/migrate/objective-c/uikit/index.md)
- [URLSession](/migrate/objective-c/urlsession/index.md)
