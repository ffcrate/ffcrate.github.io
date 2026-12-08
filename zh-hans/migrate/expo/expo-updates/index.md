# Expo 更新/ EAS 更新 – FFCrate

· 部分报道

7,826,952 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)的下载前期更新.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `updates.url, runtimeVersion, channel` | 签名软件包、索引和兼容性 |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | 检查和交付渠道 |

## 移植步骤

为 macOS 和 Windows 发布已签名桌面包以及版本索引。原生移动构建通过受支持的分发渠道发布。

### 频道、版本和索引

对每个主机, 定义一个版本的软件包和一个镜像。 单独存储正在更新的数据合同 。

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

提交无法使用的镜像和他人的签名.

[示例参考](/zh-hans/libraries/ota/)

### 出版、安装和回滚

分离桌面包和移动发布。 准备一个版本、 文物、 恢复和检查回滚时的电路 。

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

返回上一个发布时必须打开之前创建的数据.

## 验证结果

安装旧版，关闭一个镜像，验证无效签名的包被拒绝，并确认安装失败后旧应用和数据仍可用。

## FFCrate 支持的功能

EAS Update 选择与运行时版本兼容的更新。FFCrate 桌面 OTA 安装已签名包，应按包版本制定发布策略。

[FFCrate 文档](/zh-hans/libraries/ota/) · [主要来源](https://docs.expo.dev/eas-update/introduction/)
