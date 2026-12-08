# EAS 构建/提交/工作流程 → FFCrate

· 部分覆盖率

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `eas.json, Build Profiles` | 货物简介、 构建Properties、 系统签名 |
| `EAS Submit, Workflows` | ffcrate-pack和CI小组 |

## 移植步骤

将每个eas.json profile 的变量和文物转移给 CI. 收集Gocar 的释放,在宣言中设定移动主机参数,并与平台一起签名.

### 概况和依附关系

将建筑配置文件转移到明确的平台/签名/地物套件中。安装文物将分别检查主机 。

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

使用所选平台和版本检查软件包.

### 产出包和CI

单独收集 dev/放行,签名并发送到平台频道. 在线/离线/便携式清洁机检查.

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

比较文物的大小和组成以及没有网络的安装.

[示例参考](/zh-hans/libraries/pack/)

## 验证结果

将文物安装在清洁机上,检查第一台机顶部的第二部,并比较下线/上线/便携式物品。

## FFCrate 支持的功能

包装和厂房工具可供使用,农庄服务、库存饲料和放行工作流程是单独定制的。

[FFCrate 文档](/zh-hans/libraries/pack/) · [主要来源](https://docs.expo.dev/build/introduction/)
