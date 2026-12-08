# Swift 软件包管理器 → FFCrate

工具 − 需要一个适配器

10,258 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/swiftlang/swift-package-manager) (中文(中国大陆) ).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Package.swift, targets, products` | 货物包、特性和配置 |
| `binaryTarget, resources, swift build` | ffcrate-pack 和可核查释放 |

## 移植步骤

分离Swift目标,资源和平台旗. 共享的Rust模块被放置在货物工作空间,Swift主机被权益所有者留下并构建其Xcode目标.

### 目标、产品和特点

用于每个目的, 决定原生Swift主机是停留还是移动到 Rust 。 移动资源范围和输出文物类型 。

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**检查修改**

检查目标包,版本和可用的资源.

### 艺术品和签名

CI 应释放一个 Cargo 二进制, 必要时释放一个平台 shell。 请在输出文件中保存应用程序的签名和版本 。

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

从新工艺品中进行清洁安装.

[示例参考](/zh-hans/libraries/pack/)

## 验证结果

检查 Xcode 的归档, 包含正确的架构, 字符, 构建数字和资源路径 。

## FFCrate 支持的功能

Swift 包在项目的主机带宽中连接。 FFCrate 发布图中没有外部运行时间依赖性 。

[FFCrate 文档](/zh-hans/guides/project-structure/) · [主要来源](https://www.swift.org/package-manager/)
