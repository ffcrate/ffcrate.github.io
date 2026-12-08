# 打包工具

将应用打包为便携归档、小型在线安装程序或完整的离线安装程序。

平台 — macOS → Windows.

便携归档包含应用和资源。在线安装程序下载签名包，离线安装程序则自带该包。

安装界面显示选中的来源、下载、验证和安装状态。需要时可以附加许可文本。

## 快速开始

根源的仓库

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

该报告显示集装目标、交付格式和签名参数. 下面的示例显示无网络的移动集装。

## JSX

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

## 使用量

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
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### 格式

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) 在线下载准备的软件包,离线包含在内部.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) 配置安装器,镜像和签名.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - 从包的内容中拆解配置.

### 安装准备

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - 读取许可证的可选文本.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html)在安装前检查内置的软件包.

## 限制

- 使用工具 macOS 或 Windows 签名，携带收集，而不将索引放在服务器上。
