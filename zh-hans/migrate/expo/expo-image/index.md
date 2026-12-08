# 曝光图像 ^ FFCrate

· 部分报道

7,683,290 npm ^ 2026-11-26 – 2026-12-02. [指标来源](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)的expo-image下载.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets 和 ffcrate-cache 双双双双 |

## 移植步骤

稀释源、 占位符、 内容Fit、 循环键和缓存政策 。 用版本密钥保存资源, 限制解码大小, 显示您的占位符直到准备好 。

### 集装箱、尺寸和尺寸

保存容器、 合适和参考点。 占位符是根据解码资源的可用性构建的 。

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**检查修改**

经验封面,包含,和无法获取的URI.

[示例参考](/zh-hans/components/image/)

### 现金、预留金和源头变化

解码图像的密钥取决于资源和转换。对于重复使用的行,请删除上次下载的状态。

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

快速滚动卡片,确保别人的照片不会闪烁.

## 验证结果

在滚动、缓存/离线加载、透明度和缩放时检查源重置。

## FFCrate 支持的功能

BlurHash和解码格式以不同的方式提供.

[FFCrate 文档](/zh-hans/api/#ffcrate-assets) · [主要来源](https://docs.expo.dev/versions/latest/sdk/image/)
