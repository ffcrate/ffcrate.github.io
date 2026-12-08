# Lock and unlock the workspace

Build a lock screen that checks the unlock result before allowing anyone to restore a draft.

[Network, files and local access overview](/guides/field-notes/index.md)

## Try a wrong code and the right one {#try-the-access-flow}

Enter `0000` and choose `Unlock notes`. The workspace stays locked. Enter `2048` and try again. Save a draft, choose `Lock notes`, then unlock and choose `Restore draft`. Reload the page. It should ask you to unlock again.

## Check the lock before handling an action {#put-the-guard-in-the-scene}

The JSX shows a masked input and an unlock button. In the scene's update handler, accept only lock-screen actions while the workspace is locked. That check also blocks a draft action delivered through another control or shortcut.

```rust src/lib.rs
fn locker(model: &Model, window: u64) -> Node {
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Notes locker" font_size={20.0} color={INK} bold={true} />
            <Text text="Use the lesson code 2048 to open the demo locker." color={MUTED} wrap={true} />
            <PinInput key={PIN} action={PIN} label="Lesson code" length={4} masked={true}
                value={read(model, window, "pin")} />
            <Button key={UNLOCK} action={UNLOCK} label="Unlock notes" variant={ButtonVariant::Primary} />
        </View>
    }
}
```

```rust src/lib.rs
fn unlock_demo(model: &mut Model, window: u64) {
    let allowed = read(model, window, "pin") == "2048";
    set(model, window, "pin", "");
    set(model, window, "unlocked", if allowed { "yes" } else { "" });
    set(
        model,
        window,
        "message",
        if allowed {
            "Locker opened."
        } else {
            "That code did not match."
        },
    );
}

fn lock(model: &mut Model, window: u64) {
    for field in ["pin", "unlocked", "draft", "message"] {
        set(model, window, field, "");
    }
}
```

## Ask the operating system to verify the user {#use-device-verification-for-an-installed-app}

The preview uses a public test code. For an installed app, call `ffcrate::local_auth::Policy::DeviceOwner` on a supported host. Start the request from a UI action and wait for the result before opening the workspace. Protect sensitive files separately with the operating system's data protection. [Apple LocalAuthentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

```sh
cargo run --locked --offline -p ffcrate-field-notes --features device-auth --example device-access
```

```rust src/device_access.rs
impl Workspace {
    fn verify(&self, model: &mut Model, commands: &mut Vec<WindowCommand>) {
        // The native prompt must be started by the UI thread.
        match local_auth::authenticate("Open your Field Notes workspace", Policy::DeviceOwner) {
            Ok(request) => {
                *self.0.lock().unwrap() = Some(request);
                model.set(ACCESS, "waiting");
                commands.push(WindowCommand::RunTask(ANSWER));
            }
            Err(error) => model.set(ACCESS, error.to_string()),
        }
    }
}

fn main() -> Result<(), String> {
    let pending = Pending::default();
    Application::new(Workspace(pending.clone()))
        .task(ANSWER, move || {
            let request = pending
                .lock()
                .unwrap()
                .take()
                .ok_or("Verification did not start")?;
            request.wait().map_err(|error| error.to_string())?;
            Ok(String::new())
        })
        .run(WindowSpec::new(
            "Field Notes · Device access",
            "/",
            430,
            225,
        ))
}
```

## Sign in to a server account {#keep-the-authentication-boundary-clear}

Device verification checks whether the person at the screen can unlock the device. If the app also needs a server account, use AuthSession to start OAuth in the browser. The server verifies that session before it grants access to account data. [AuthSession](/api/#ffcrate-auth-session) · [OAuth for native apps](https://datatracker.ietf.org/doc/html/rfc8252)
