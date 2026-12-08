# Expo taskManager / 背景任务 → FFCrate

· 部分报道

3,134,578 npm ^ Expo-task-manger下载2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager) 互联网档案馆的存檔,存档日期2013-07-02.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | 工人和东道国登记 |
| `task payload, unregisterTaskAsync` | 交易日志 |

## 移植步骤

设定进程开始时的任务类型并登录。 使用 OS 进行周期性工作, 在暂停时下载 - OS 交接 ffcrate-transfer, 用于进程任务 - 工作表 。

### 登记和实施

进程内根据 ID 进行计算。 定期按照有限规则将 OS 提醒调度, 保存到平台适配器 。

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

区分进程暂停,屏幕关闭和应用程序终止.

[示例参考](/zh-hans/libraries/hooks/#api)

### 递延数据和回收

向 OS 传输前记录任务的版本、 ID 和检查点。 重新启动时, 只恢复当前记录 。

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

在操作期间重新启动,并确保没有双重录音.

## 验证结果

请检查access-date=中的日期值 (帮助) 重开,取消,重开或重新启动,背景启动和调试在真设备上进行.

## FFCrate 支持的功能

发射决定由OS作出,强制终止后间隔或运行没有普遍保障.

[FFCrate 文档](/zh-hans/libraries/worklets/) · [主要来源](https://docs.expo.dev/versions/latest/sdk/background-task/)
