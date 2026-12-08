# 反应-内在-映射 → FFCrate

· 部分报道

16,017 GitHub星等为2026-12-04. [指标来源](https://github.com/react-native-maps/react-native-maps).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `MapView, Region, Marker` | ffcrate-maps,标记标识标识的相机型号 |
| `urlTile, providers, overlay` | 光栅源和缓存 |

## 移植步骤

突出显示坐标、相机状态和标记。对于牌类,请使用 ffcrate-maps ,并通过一致的 API 获取您所选择的提供者的路线和签名。

### 坐标、区域和标记

将设备的位置从地图区域中分离出来。转换坐标,维持纬度、经度和中心规则。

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

单独检查被禁止的地理定位, 并且没有在已知位置的网络 。

### 纹章、缓存和提供者

指定密钥( 提供者、 z、 x、 y) 和预算。 如果初始方案依赖于集群、 路由或向量, 请将其保存到 ISP 端口 。

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**检查修改**

比较尺度,归属,和行为在一个时空.

## 验证结果

请检查date=中的日期值 (帮助) 经纬度边界的绘图,瓷砖的缓存,手势,地理定位分辨率和地图的作者身份.

## FFCrate 支持的功能

有位图. 原生 MapKit/Google Maps 对象,向量样式,路由和集群分别检查.

[FFCrate 文档](/zh-hans/api/#ffcrate-maps) · [主要来源](https://github.com/react-native-maps/react-native-maps)
