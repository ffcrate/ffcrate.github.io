# OTA 更新

检查 HTTPS 镜像，验证包签名后安装最新的兼容版本。

平台 — macOS → Windows.

更新器校验签名发布索引、包兼容性和文件摘要。索引和包可以发布在 GitHub Releases、GitHub Pages 或其他 HTTPS 镜像。

桌面更新安装具有系统签名的完整软件包。macOS 使用 PKG，Windows 使用 MSIX。

## 快速开始

macOS 或 Windows · 从根存储

```sh
cargo run --locked --offline -p ffcrate-gallery
```

在更新中，点击查看更新，然后下载并验证。 内置测试模式将检查本地固定签名。

## JSX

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

## 使用量

```rust
use ffcrate::{Node, component, hooks::Scope, view};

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
            <Text text={status}/>
            <Button key={check} action={check} label="Check fixture"/>
        </Column>
    }
}
```

## Rust API

### 配置和检查

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App,频道,版本,镜像和固定密钥.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - 检查索引并选择版本。
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) 镜像结果和一个兼容的报价.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - 可比较版本的发布.

### 包装和安装

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) 下载软件包并检查所签名的元数据.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - 检查已安装的安装器包 。
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html)在系统安装前检查过包.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - 可以在UI中显示的安装步骤.

## 限制

- macOS 设置系统 PKG,Windows 注册 MSIX。签名 OTA 和签名的国家安装包参与了不同的检查。
