# Блокировка рабочего пространства

Добавьте экран блокировки. Восстанавливать черновик можно только после успешной разблокировки.

[Сеть, файлы и обзор локального доступа](/ru/guides/field-notes/index.md)

## Проверьте неверный и верный код {#try-the-access-flow}

Введите `0000` и нажмите `Unlock notes`. Рабочее пространство останется заблокированным. Введите `2048` и повторите. Сохраните черновик и нажмите `Lock notes`. Разблокируйте экран и выберите `Restore draft`. После перезагрузки страницы приложение должно снова запросить код.

## Проверяйте блокировку перед обработкой действия {#put-the-guard-in-the-scene}

В JSX выведите поле со скрытым вводом и кнопку разблокировки. Пока рабочее пространство закрыто, обработчик сцены должен принимать только действия экрана блокировки. Проверка также остановит действие над черновиком, если оно пришло с другого элемента или сочетания клавиш.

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

## Проверка пользователя средствами ОС {#use-device-verification-for-an-installed-app}

В превью используется открытый тестовый код. В установленном приложении на поддерживаемой платформе вызовите `ffcrate::local_auth::Policy::DeviceOwner`. Запускайте проверку из действия интерфейса и открывайте рабочее пространство после успешного ответа. Чувствительные файлы защищайте средствами ОС. [Apple LocalAuthentication](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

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

## Вход в учётную запись на сервере {#keep-the-authentication-boundary-clear}

Проверка на устройстве подтверждает, что человек у экрана может его разблокировать. Если приложению нужна учётная запись на сервере, запустите OAuth в браузере через AuthSession. Сервер проверит сессию перед выдачей доступа к данным аккаунта. [AuthSession](/ru/api/#ffcrate-auth-session) · [OAuth для нативных приложений](https://datatracker.ietf.org/doc/html/rfc8252)
