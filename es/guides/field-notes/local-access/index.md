# Bloquea y desbloquea el espacio de trabajo

Crea una pantalla de bloqueo que compruebe el desbloqueo antes de permitir recuperar un borrador.

[Red, archivos y visión general del acceso local](/es/guides/field-notes/index.md)

## Prueba un código incorrecto y el correcto {#try-the-access-flow}

Escribe `0000` y elige `Unlock notes`. El espacio sigue bloqueado. Escribe `2048` e inténtalo otra vez. Guarda un borrador, elige `Lock notes`, desbloquea y elige `Restore draft`. Recarga la página. Debe volver a pedirte que desbloquees el espacio.

## Comprueba el bloqueo antes de procesar una acción {#put-the-guard-in-the-scene}

El JSX muestra un campo con caracteres ocultos y un botón de desbloqueo. Mientras el espacio esté bloqueado, acepta en el controlador de la escena solo las acciones de la pantalla de bloqueo. La misma comprobación bloquea las acciones sobre el borrador que lleguen desde otro control o atajo.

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

## Pide al sistema operativo que compruebe al usuario {#use-device-verification-for-an-installed-app}

La vista previa usa un código de prueba público. En una aplicación instalada, usa `ffcrate::local_auth::Policy::DeviceOwner` en un entorno compatible. Inicia la comprobación desde una acción de la interfaz y espera a que termine antes de abrir el espacio. Protege los archivos sensibles por separado con los mecanismos del sistema operativo. [Apple LocalAuthentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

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

## Inicia sesión en una cuenta del servidor {#keep-the-authentication-boundary-clear}

La verificación local comprueba si la persona ante la pantalla puede desbloquear el dispositivo. Si la aplicación también necesita una cuenta en el servidor, inicia OAuth en el navegador con AuthSession. El servidor comprueba la sesión antes de dar acceso a los datos de la cuenta. [AuthSession](/es/api/#ffcrate-auth-session) · [OAuth en aplicaciones nativas](https://datatracker.ietf.org/doc/html/rfc8252)
