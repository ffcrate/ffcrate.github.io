# 阿波罗客户端 — FFCrate

· 部分报道

19,781 GitHub 星等为2026-12-04. [指标来源](https://github.com/apollographql/apollo-client).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `gql, useQuery, errorPolicy` | 端口图形QL、 DTO 和结果 |
| `InMemoryCache, typePolicies, fetchPolicy` | 实体表和快照订阅 |

## 移植步骤

保存 GraphQL 操作和错误合同。 查找类型策略、 获取政策和对象ID。 通过您的传输进行查询, 如果客户端依赖它, 则输入一个常态层 。

### 图QL 操作和错误

将查询和变量留在API适配器中,GraphQL机体甚至200时也作为数据和错误处理.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**检查修改**

返回 HTTP 200 有错误,然后是部分数据。比较显示策略。

### 现金和正常化

保留稳定的对象 ID 和合并规则，在适配器中实现缓存失效和 GraphQL 订阅。

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**检查修改**

更新卡和两个列表中找到的实体.

[示例参考](/zh-hans/libraries/hooks/#api)

## 验证结果

检查 HTTP 200 上的引用实体、 页码、 缓存无效和 GraphQL 错误 。

## FFCrate 支持的功能

ffcrate-network GraphQL 特性检查端点的可用性,它不提供类似阿波罗客户端,缓存或订阅.

[FFCrate 文档](/zh-hans/api/#ffcrate-network) · [主要来源](https://www.apollographql.com/docs/react/caching/overview)
