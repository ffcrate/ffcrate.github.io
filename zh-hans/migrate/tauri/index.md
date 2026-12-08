# Tauri — FFCrate 导弹

确定哪些内容继续放在 WebView 中，并梳理调用 Rust 宿主的命令。

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | 场景和窗口Spec, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | 动作、 服务、 已验证的信件 |
| `Tauri plugin, permissions` | 系统软件包和请求/回复 |
| `Tauri Store, appDataDir` | 储存,ffcrate-files,版本进口 |
| `tauri build, updater, plugin store` | ffcrate-pack 由OTA 索引签名 |

## 移植步骤

将一个屏幕移动到相同的输入数据。

### Webview, 窗口和用户界面

选择可以以共享节点表示的脚本。对于带有重要浏览器API的HTML表面,请选择WebView.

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

检查正则窗口,可用性,以及独立的内置页面.

[示例参考](/zh-hans/libraries/desktop/)

### 团队、国家和能力

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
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

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### 插件和本地查询

标记操作、 支持的主机和权限。 选择一个脚本替换, 包括对话框取消 。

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

系统动作后检查没有可用的能力和返回.

### 存储、设置和用户数据

删除密钥导出, 在检查前将想要的值留在旧存储中。 版本新格式 。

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

检查未知的版本,用 Unicode 重新导入和值.

### 更新的包装和签名

分离应用ID,签名密钥,并定期发布,为受损文物保留常规恢复路径.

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

检查两面镜像,不正确的签名和回滚.

[示例参考](/zh-hans/libraries/ota/)

113 498 GitHub 星等为2026-12-04. [指标来源](https://github.com/tauri-apps/tauri) 星等为11.

## 与 FFCrate 的比较

### 窗口和边界 UI

#### `Tauri`

Tauri将WebView系统中的网页界面与Rust命令连接起来.

[项目文档](https://v2.tauri.app/concept/architecture/)

#### FFCrate

描述 FFCrate 界面和域模型,其中常见的 Rust 类型用于本地 Canvas. 内置的 WebView 可用于孤立的网络屏幕.

[FFCrate 文档](/zh-hans/libraries/desktop/)

### 更新附件

#### `Tauri`

Tauri更新器验证文物的签名,并使用平台包.

[项目文档](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate检查所签名的索引和包,可以从多个镜像中选择最新的版本. GitHub Releases或Pages作为文件发行版是合适的.

[FFCrate 文档](/zh-hans/libraries/ota/)

## 记录原有行为

列出引用、 能力、 窗口、 插件命令、 文件协议和 IPC。 定义您需要 Linux、 桌面和移动主机 。

## 移植视图

选择本地的 FFCrate 窗口或网络路由。 将 HTML 依赖的部分嵌入到 WebView 中, 并带有明确的 RPC 。 将剩下的窗口转到应用程序和 WindowCommand 。

## 数据与宿主

通过服务重新使用 Rust 命令并减少 IPC 边缘. 限制 API 级别的权利,保存软件包的用户文件夹,格式和签名.

## 比较两个版本

对每个窗口,检查拖放,关闭,深链接,RPC版本不匹配,以及WebView安全模型.

[项目文档](https://v2.tauri.app/concept/architecture/)

## 库与工具

- [Tauri 命令/ Web View 网络视频](/zh-hans/migrate/tauri/tauri/index.md)
- [剧作家](/zh-hans/migrate/tauri/playwright/index.md)
- [Tauri 对话框](/zh-hans/migrate/tauri/tauri-dialog/index.md)
- [Tauri 更新器](/zh-hans/migrate/tauri/tauri-updater/index.md)
- [Tauri壳/侧车](/zh-hans/migrate/tauri/tauri-plugin-shell/index.md)
- [Tauri 仓库](/zh-hans/migrate/tauri/tauri-store/index.md)
