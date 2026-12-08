# 博览会 — FFCrate

保留路由名称，逐个核对 Expo 模块所需的宿主能力和权限。

## Migration examples

- [Choose and preview a photo](/zh-hans/migrate/expo/pick-photo/index.md)

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### 文件路由、参数与布局

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**检查修改**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### 迁移单个页面

迁移 React Native 视图和页面状态。保留入口路由，以便逐个页面切换实现。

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

对照 Android、iOS 和 Web 上的文字、按钮与可用操作。

### 权限与原生配置

列出各配置插件写入的清单项、授权和 plist 键。在原生构建中验证它们。界面根据运行时返回的权限状态更新。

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

**检查修改**

测试全新安装、权限拒绝和宿主不支持的操作。再次请求权限并检查界面。

### 相机预览与条码扫描

让页面拥有相机会话，并保持预览键稳定。将扫码结果作为页面操作处理，离开时关闭会话。

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**检查修改**

扫描二维码。在第二次扫描完成前离开页面，确认相机已释放。

### 文件、SQLite 与安全存储

分别规划用户文件、SQLite 记录和密钥的迁移。在应用切换到新存储前检查结构版本并测试数据导入。

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**检查修改**

将上一版本的数据副本导入两次。对照记录 ID，并确认第二次导入未产生重复项。

### 后台任务与应用挂起

应用运行时的后台计算可用 `Worklet`。挂起后仍需执行的任务应使用系统支持的调度器或传输 API，并持久保存任务状态。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

在应用活跃时取消任务。分别在支持的系统上将应用切到后台，检查由系统执行的操作能否恢复。

[示例参考](/zh-hans/libraries/hooks/#api)

### 构建配置与安装包

为每个配置指定平台、签名身份和安装包内容。用 Cargo 构建，再将桌面打包或商店提交作为独立发布步骤。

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

断网安装离线包。启动后核对版本是否与所选发布一致。

[示例参考](/zh-hans/libraries/pack/)

### 更新渠道与软件包签名

发布签名的 macOS 和 Windows 软件包，为应用配置该渠道的镜像。移动端可执行代码通过平台的发布渠道交付。

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**检查修改**

下线一个镜像，尝试签名无效的软件包并中断一次安装。确认应用仍能启动。

[示例参考](/zh-hans/libraries/ota/)

53,983 GitHub 星等为2026-12-04. [指标来源](https://github.com/expo/expo).

## 与 FFCrate 的比较

### 路线

#### `Expo`

Expo Router从文件建立页面和导航,支持深层链接和移动和网络主机共享的路由.

[项目文档](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate将文件路由链接到Rust类型,并将状态存储在屏幕实例中。可以为不同的主机在Storybook中打开一条路由 。

[FFCrate 文档](/zh-hans/libraries/routing/)

### 交付桌面

#### `Expo`

EAS Build 构建应用二进制文件。EAS Update 将 JavaScript 和资源交付给运行时版本兼容的构建。

[项目文档](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

在 macOS 和 Windows 上，FFCrate OTA 下载并验证整个签名桌面包。可选择便携、在线或离线打包。

[FFCrate 文档](/zh-hans/libraries/ota/)

### OS 模块

#### `Expo`

Expo模块为设备,分辨率,和媒体提供JavaScript API.

[项目文档](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate提供了 Rust - 本地主机的方法和输入的响应. BuildProperties 检查列表中的条目,Web目标可以选择可用的浏览器能力.

[FFCrate 文档](/zh-hans/api/#ffcrate-build-properties)

## 记录原有行为

列出 expo* 模块、 app. config 、 配置插件、 关联域、 和 EAS 配置文件。 单独写出在开发构建中真正有效的内容 。

## 移植视图

移动一个 Expo 路由器布局和屏幕以备文件路由、 NavigationStack 和 Scene。 运行在附近时, 旧的链接打开方案必须为当前主机服务 。

## 数据与宿主

在 BuildProperties 和 平台 列表中分配权限并构建密钥。 匹配 Expo 模块 API 到一个打字合同和系统主机。 用您的 CI 步骤替换 EAS 任务 。

## 比较两个版本

收集签名的测试文物,检查现有数据的升级,冷启动后的深层链接,以及许可拒绝方案.

[项目文档](https://docs.expo.dev/versions/latest/)

## 库与工具

- [反应原生再激活](/zh-hans/migrate/expo/reanimated/index.md)
- [FlashList](/zh-hans/migrate/expo/flashlist/index.md)
- [反弹原创手势](/zh-hans/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/zh-hans/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/zh-hans/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/zh-hans/migrate/expo/expo-router/index.md)
- [博览会通知](/zh-hans/migrate/expo/expo-notifications/index.md)
- [Expo 更新 / EAS 更新](/zh-hans/migrate/expo/expo-updates/index.md)
- [Expo Image](/zh-hans/migrate/expo/expo-image/index.md)
- [曝光相机](/zh-hans/migrate/expo/expo-camera/index.md)
- [博览地点](/zh-hans/migrate/expo/expo-location/index.md)
- [博览 SQLite](/zh-hans/migrate/expo/expo-sqlite/index.md)
- [Expo 任务管理器/ 背景任务](/zh-hans/migrate/expo/expo-task-manager/index.md)
- [A. 开幕会议](/zh-hans/migrate/expo/expo-auth-session/index.md)
- [博览打印](/zh-hans/migrate/expo/expo-print/index.md)
- [EAS 构建/提交/工作流程](/zh-hans/migrate/expo/expo-build/index.md)
- [博览音频/博览视频](/zh-hans/migrate/expo/expo-av/index.md)
