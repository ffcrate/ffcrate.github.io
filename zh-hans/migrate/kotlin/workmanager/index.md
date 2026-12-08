# 工作经理 FFCrate

· 部分报道

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Worker, WorkRequest, Constraints` | 进程规划员和工作主持人 |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | 可持续身份证、检查站和重复 |

## 移植步骤

强调一次性/周期性,独特性和约束性. 链接工作与OS任务,下载到ffcrate-transfer,重复而不附带效应到永久任务ID.

### 执行和规划

将执行保留在支持的平台上的 OS 限制。 将活动进程的任务转移到明确取消的程序 。

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**检查修改**

比较网络断开和进程停止时的行为.

[示例参考](/zh-hans/libraries/hooks/#api)

### 独特的任务和重复

写入 KEEP/ REPLACE 政策和中间状态。 对于 I/ O , 重复时保存操作ID 。

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**检查修改**

部分处理后重新启动,并检查是否为偶发性.

## 验证结果

请检查access-date=中的日期值 (帮助) 网络,电池限制,程序死后延迟启动和恢复.

## FFCrate 支持的功能

链条和可观察的工作信息需要应用程序的拥有者和存储.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://developer.android.com/develop/background-work/background-tasks/persistent)
