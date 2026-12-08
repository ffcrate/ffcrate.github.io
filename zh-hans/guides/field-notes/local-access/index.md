# 锁定和解锁工作区

添加锁屏，只有确认解锁成功后才允许恢复草稿。

[网络、文件和本地访问概况](/zh-hans/guides/field-notes/index.md)

## 试用错误和正确的解锁码 {#try-the-access-flow}

输入 `0000` 并选择 `Unlock notes`，工作区会保持锁定。再输入 `2048` 重试。保存草稿，选择 `Lock notes`，然后解锁并选择 `Restore draft`。重新加载页面时应要求再次解锁。

## 处理操作前检查锁定状态 {#put-the-guard-in-the-scene}

JSX 界面显示掩码输入框和解锁按钮。工作区锁定期间，场景的更新处理函数只接受锁屏操作。这样即使草稿操作由其他控件或快捷键发出，也会被拦截。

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

## 让操作系统验证用户 {#use-device-verification-for-an-installed-app}

预览使用公开的测试码。已安装的应用可以在受支持的宿主上调用 `ffcrate::local_auth::Policy::DeviceOwner`。由界面操作发起验证，收到成功结果后再打开工作区。敏感文件需要另用操作系统的数据保护功能。[苹果本地认证](https://developer.apple.com/documentation/localauthentication/lapolicy/deviceownerauthentication)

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

## 登录服务器账号 {#keep-the-authentication-boundary-clear}

设备验证检查当前用户能否解锁设备。如果应用还需要服务器账号，通过 AuthSession 在浏览器中启动 OAuth。服务器验证会话后才允许访问账号数据。[AuthSession](/zh-hans/api/#ffcrate-auth-session) · [原生应用的 OAuth](https://datatracker.ietf.org/doc/html/rfc8252)
