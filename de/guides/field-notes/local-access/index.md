# Arbeitsbereich sperren und entsperren

Baue einen Sperrbildschirm, der den Entwurf erst nach erfolgreicher Freigabe wiederherstellt.

[Netzwerk, Dateien und lokaler Zugriff](/de/guides/field-notes/index.md)

## Einen falschen und den richtigen Code testen {#try-the-access-flow}

Gib `0000` ein und wähle `Unlock notes`. Der Arbeitsbereich bleibt gesperrt. Versuche es mit `2048` noch einmal. Speichere einen Entwurf und wähle `Lock notes`. Entsperre den Bereich erneut und wähle `Restore draft`. Nach dem Neuladen sollte die App wieder nach dem Code fragen.

## Sperre vor der Verarbeitung einer Aktion prüfen {#put-the-guard-in-the-scene}

Das JSX zeigt ein maskiertes Eingabefeld und eine Schaltfläche zum Entsperren. Solange der Arbeitsbereich gesperrt ist, bearbeitet die Szene nur Aktionen des Sperrbildschirms. Die Prüfung blockiert auch Befehle für den Entwurf, die über ein anderes Steuerelement oder einen Shortcut ankommen.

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

## Das Betriebssystem um Verifikation bitten {#use-device-verification-for-an-installed-app}

Die Vorschau verwendet einen öffentlichen Testcode. Verwende in einer installierten App `ffcrate::local_auth::Policy::DeviceOwner` auf einem unterstützten Host. Starte die Prüfung aus einer UI-Aktion und öffne den Arbeitsbereich erst nach erfolgreicher Antwort. Schütze vertrauliche Dateien zusätzlich über die Datenfunktionen des Betriebssystems. [Apple LocalAuthentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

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

## Bei einem Serverkonto anmelden {#keep-the-authentication-boundary-clear}

Die lokale Prüfung stellt fest, ob die Person am Bildschirm das Gerät entsperren kann. Braucht die App auch ein Serverkonto, starte OAuth im Browser mit AuthSession. Der Server prüft die Sitzung, bevor er Zugriff auf Kontodaten gewährt. [AuthSession](/de/api/#ffcrate-auth-session) · [OAuth für native Apps](https://datatracker.ietf.org/doc/html/rfc8252)
