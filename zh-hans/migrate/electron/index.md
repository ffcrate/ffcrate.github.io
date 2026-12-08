# 电 → FFCrate

移植第一个窗口前，梳理渲染进程经 preload 和 IPC 发出的请求。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | 窗口设置、 阶段和网络视图 |
| `main, renderer, preload, ipcMain.handle` | 已键入动作和 WebView 边界 |
| 渲染器中的反射, Vue 或 DOM | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files, Store, 计划检查 |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 浏览器Window 和应用程序窗口

强调窗口、 状态和菜单。 内容取决于 Chromium , 先放在一个孤立的 WebView 中 。

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**检查修改**

打开第二个窗口并检查主题,大小,以及焦点领域.

[示例参考](/zh-hans/libraries/desktop/)

### IPC, 预装和命令

Compare the operation after the host has verified the sender and decoded the payload. Pass a nonnegative integer to each implementation.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**检查修改**

Invoke the operation with 42 and 0. Check the resulting label and the error.

### 变形器组件的转移

选择一个原始 UI 的向导,移动一条路由,保存权限和工作主进程处理器,直到合适的边界被替换.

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

**检查修改**

以键盘和主题检查 macOS / Windows上相同的屏幕.

### 文件、权利和设置的划分

通过版本格式复制应用程序数据,以不同的适配器传输用户的秘密和设置.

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

**检查修改**

在不设置文件,不兼容版本和用户迁移的情况下检查启动.

### 软件包、安装器和自动更新器

收集便携式和安装器,检查系统签名和用户数据路径。安装测试后自动更新。

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**检查修改**

执行干净的安装,然后从旧版升级.

[示例参考](/zh-hans/libraries/pack/)

124,287 GitHub星等为2026-12-04. [指标来源](https://github.com/electron/electron)等.

## 与 FFCrate 的比较

### 应用程序主机

#### `Electron`

电能将主,预装和渲染器分离,为铬环境提供补给.

[项目文档](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

本土的FFCrate窗口通过主机绘制了Rust树,场景逻辑和平台命令可以直接或通过一个打字界面链接.

[FFCrate 文档](/zh-hans/libraries/desktop/)

### 提供桌面版本

#### `Electron`

Electron将其包装工具包用于文物和安装器.

[项目文档](https://www.electron.build/)

#### FFCrate

FFCrate从一个单一项目组装可移植,在线和离线变体: 包装器和安装屏幕是建在自己的SDK上.

[FFCrate 文档](/zh-hans/libraries/pack/)

## 记录原有行为

盘点主/预装/卸载器,浏览器Window, IPC, 菜单, 推, 和文件权限。 请保证存储和现有更新通道的安全 。

## 移植视图

将浏览器Window 替换为本地 FFCrate 窗口中,从外部保存文件选择/系统事件。移动一条路由。将内容留给 DOM API 在孤立的WebView中。

## 数据与宿主

选择一个严格输入的命令边界。 将用户存储转换到您配置文件的副本下。 签名和自动更新会以回滚方式在单独的发布中迁移 。

## 比较两个版本

检查第二例,OS打开文件,链接,并重新启动,安装,保存您的用户配置文件.

[项目文档](https://www.electronjs.org/docs/latest/tutorial/process-model)

## 库与工具

- [剧作家](/zh-hans/migrate/electron/playwright/index.md)
- [electron-builder](/zh-hans/migrate/electron/electron-builder/index.md)
- [electron-store](/zh-hans/migrate/electron/electron-store/index.md)
- [electron-log](/zh-hans/migrate/electron/electron-log/index.md)
- [Tauri 更新器](/zh-hans/migrate/electron/tauri-updater/index.md)
