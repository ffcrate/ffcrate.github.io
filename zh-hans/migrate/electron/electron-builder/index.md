# 电子建构器 FFCrate

· 部分涂层

14,733 GitHub 星等为2026-12-04. [指标来源](https://github.com/electron-userland/electron-builder).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | 包装ID, 签名包, OTA |

## 移植步骤

匹配 appId, 签名身份, 协议, 资源, 安装器钩, 自动更新 。 用您的便携式/ 在线/ 离线包机和签名系统来收集 。

### 安装和便携式

比较架构, 让用户有一个清晰的安装方法。 收集UI以外的平台签名组件 。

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

检查离线文件并运行在干净的机器上.

[示例参考](/zh-hans/libraries/pack/)

### 签名、应用程序 ID 和更新

保存更新或提供数据转换的特性。 请在文物上检查匹配的版本/ 平台 。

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

安装上一个构建,并用相同的ID进行更新.

## 验证结果

检查所支持的商店/桌面包,先安装,更新并移除.

## FFCrate 支持的功能

电子目标食谱,Linux和安装的钩子不导入.

[FFCrate 文档](/zh-hans/libraries/pack/) · [主要来源](https://www.electron.build/)
