# 焦土 FFCrate

· 部分报道

11,969 GitHub 星等为2026-12-04. [指标来源](https://github.com/coil-kt/coil).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | 图像、 图像配置、 资源 |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache 和选项密钥 |

## 移植步骤

保存模型密钥、 大小限制、 占位符/ 错误和变换 。 请参考 ffcrate-assets / cache 进行解码和存储, 用所选的适配器使用图像 。

### 下载和内容比例

指定容器的大小和大小。在备份图片、确定占位符和错误状态之前,可能无法提供照片。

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

检查不同方面的比例和可用的资源.

[示例参考](/zh-hans/components/image/)

### 密钥和内存/磁盘缓存

在密钥中包含 URL、 大小和变换。 要缓存解码版本, 请考虑字节中的大概成本 。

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

检查一个URL的两个大小和在限制下挤压.

## 验证结果

检查缓存重现, 快速滚动, 处理取消, EXIF 和内存 。

## FFCrate 支持的功能

解码取决于主机。缓存策略、格式和 Compose 特定图像Loader 有选择地传输 。

[FFCrate 文档](/zh-hans/api/#ffcrate-cache) · [主要来源](https://coil-kt.github.io/coil/)
