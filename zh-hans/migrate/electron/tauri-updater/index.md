# Tauri 更新器 — FFCrate

· 部分报道

1,521,216次下载 npm ^ @tauri-apps/plugin-updater 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota、镜像和签名软件包 |
| `check, downloadAndInstall` | 释放准备、安装和恢复 |

## 移植步骤

将公钥,发布通道,版本政策和镜像可用性转移给一个签名的FFCrate索引. 使用从Tauri到新包的单独的第一开关链.

### 元数据、URL和校验

为所选频道组成新的索引和密钥,版本名称和平台必须匹配可用的文物.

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

检查在两个镜像和不良签名之间选择.

[示例参考](/zh-hans/libraries/ota/)

### 安装、进展和后退

配置回滚政策和方案转换与包装分开。 如果您无法应用新版本, 请显示错误 。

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

在下载中停止并检查打开旧版本.

## 验证结果

执行正常的升级, 注册失败, 网络错误, 重启时回滚 。

## FFCrate 支持的功能

宣言和签名方案不同。 更新 Linux 需要已有的主机 。

[FFCrate 文档](/zh-hans/libraries/ota/) · [主要来源](https://v2.tauri.app/plugin/updater/)
