# Flutter Fire / Firebase → FFCrate 风力火箭发射场(FDOC0X) 风力火箭发射场(FDOC0X) 风力火箭发射场(FDOC0X) 风力火箭发射场(FDOC0X)

SDK 需要适配器

9,282 GitHub 星等为2026-12-04. [指标来源](https://github.com/firebase/flutterfire).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `FirebaseAuth, authStateChanges` | 授权端口和外部图像 |
| `FirebaseFirestore, FirebaseStorage, rules` | 后端或服务适配器 |

## 移植步骤

分离 Firebase Auth, Firestore, 存储, 分析, 和Messageing 。 将 Cloud 合同保存到服务和适配器中。 将每个子服务和数据独立移动 。

### 加入和续订会话

保存提供者和检查/更新协议。 UI 端口不会改变服务的授权 。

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

检查过期的符号并更新两个观察者.

[示例参考](/zh-hans/libraries/hooks/#api)

### 火炉、存储和后端

离线规则,交易,SDK事件和数据保护被保存为单独的测试要求.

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

检查读取失败,写写冲突,以及延迟扩散.

## 验证结果

重新启动后检查令牌,在背景中签名,在测试项目上按下权限和安全规则.

## FFCrate 支持的功能

在FFCrate中没有专用的Firebase SDK,对特定服务的支持取决于其官方接口.

[FFCrate 文档](/zh-hans/api/#ffcrate-auth-session) · [主要来源](https://firebase.google.com/docs/flutter/setup)
