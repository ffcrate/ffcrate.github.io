# Riverpod — FFCrate (英语).

· 部分报道

7,437 GitHub 星等为2026-12-04. [指标来源](https://github.com/rrousselGit/riverpod).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | 服务,use_service,订阅 |
| `FutureProvider.family, AsyncValue, autoDispose` | 资源<Result>, 密钥ID和取消 |

## 移植步骤

将提供者移动到输入的服务和寄存器。 AsyncValue 保存为 enum 状态, 家族为 映射 参数, 自动处理为清理中关闭任务的所有者 。

### 提供者、范围和覆盖

将服务工厂转移到根部和巢部区域. read/watch 区分为需要更新视图.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**检查修改**

在一个区域中替换API,并查看邻居的状态.

[示例参考](/zh-hans/libraries/hooks/#api)

### AsyncValue, 家庭和自动处理

将装入/ 数据/ 错误作为单独的状态移动。 正在更改的参数将创建一个新的查询键; 卸载时配置清理 。

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**检查修改**

未来离开, 登录到另一个带有新设置的实例 。

## 验证结果

检查测试中的覆盖, 取消护理, 两种设置的快照, 返回时更新提供者 。

## FFCrate 支持的功能

提供方图和Riverpod联产并非自动构建.

[FFCrate 文档](/zh-hans/libraries/hooks/) · [主要来源](https://riverpod.dev/docs/introduction/getting_started)
