# 博览会地点 – FFCrate

· 部分报道

4,307,222 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)的expo-location下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | 可选位置和主机权利 |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## 移植步骤

单独获取 CurrentPosition, 前景表, 权限, 背景位置和地理编码 。 使用 ffcrate-system 进行前景摄影和观测, 剩下的留给本地适配器 。

### 权限和一个维度

在拨打地址前指定权限。 区分用户拒绝与不可用的服务 。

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

检查精确和有限的地理位置.

### 二. 意见和背景

将监视器绑在屏幕时间. Background模式明确通过支持的本地机制及其分辨率进行规划.

`location.rs`

```rust
use ffcrate::system::{Location, LocationOptions, Reply, Request, stop_location};

fn start_tracking() -> Request {
    LocationOptions::default().watch(51, 2_000)
}

fn coordinates(reply: &Reply) -> Option<(f64, f64)> {
    let location = Location::from_reply(reply)?;
    Some((location.latitude, location.longitude))
}

fn stop_tracking() -> Request {
    stop_location(52)
}
```

**检查修改**

远离屏幕,确保前方监视器完成.

## 验证结果

撤销权限,检查大致坐标和准确度,冷起后恢复,停止订阅.

## FFCrate 支持的功能

背景地理定位,地理区划和地理编码需要单独的模块.

[FFCrate 文档](/zh-hans/api/#ffcrate-system) · [主要来源](https://docs.expo.dev/versions/latest/sdk/location/)
