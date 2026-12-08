# 权限_ handler — FFCrate

· 部分报道

2,174 GitHub 恒星,位于2026-12-04. [指标来源](https://github.com/Baseflow/flutter-permission-handler) 星等为2026-12-04.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | 类型结果和能力 |
| `openAppSettings, manifest keys` | 构建Propertys 和主机状态更新 |

## 移植步骤

通过 FFCrate 系统包将权限类型与图像和请求进行比较。将理由和声明文本放在每个应用程序的设置中。

### 现况、核查和调查

在 OS 设置中区分解析度,操作可用性和行动需要。主机状态与接口匹配 。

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

模拟拒绝,不可用,并重复请求.

### 宣言和从设置返回

检查强制声明,然后在返回时重新读取状态。删除屏幕时删除观察。

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**检查修改**

在设置中更改分辨率并返回窗体.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

在设置中更改权限后, 请检查第一个请求、 选择退出、 限制访问和重入 。

## FFCrate 支持的功能

权利取决于主机和OS版本。请检查您需要的系统表 。

[FFCrate 文档](/zh-hans/api/#ffcrate-system) · [主要来源](https://pub.dev/packages/permission_handler)
