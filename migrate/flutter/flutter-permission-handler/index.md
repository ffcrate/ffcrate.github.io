# permission_handler → FFCrate

Library · Partial coverage

2,174 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/Baseflow/flutter-permission-handler)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | Typed results and capabilities |
| `openAppSettings, manifest keys` | BuildProperties and Host Status Update |

## Port the feature

Compare permission types with images and requests through the FFCrate system package. Put the justification and declaration texts in the settings of each application.

### Status, verification and inquiry

Distinguish between resolution, operation availability and the need for action in the OS settings. Host status is matched with the interface.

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

Simulate denied, unavailable, and repeated requests.

### Manifesto and return from settings

Check the mandatory declarations and re-read the status when you return. Remove the observation when you delete the screen.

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

Change the resolution in the settings and go back to the form.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the first request, opt-out, restricted access and re-entry after changing the permission in the settings.

## What FFCrate supports

Rights depend on the host and OS version. Check the system manifests you need.

[FFCrate documentation](/api/#ffcrate-system) · [Primary source](https://pub.dev/packages/permission_handler)
