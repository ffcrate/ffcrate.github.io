# Kingfisher – FFCrate (法语).

· 部分报道

24,422 GitHub星等为2026-12-04. [指标来源](https://github.com/onevcat/Kingfisher).

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | 图像、 图像配置和变换选项 |
| `ImageCache, cacheOriginalImage` | ffcrate-cache 和选项密钥 |

## 移植步骤

与缓存键,处理器,内存,磁盘,和下载优先级相配合. Match 下载与 ffcrate-assets 匹配,显示与 Image 匹配,像素转换与 ffcrate-image 匹配.

### 下载和处理

传输资源大小和处理方法. GPU 或 CPU-转换检查所选主机.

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

比较缩略图修饰和图像替换.

[示例参考](/zh-hans/components/image/)

### 缓存密钥和限制

稀释源字节和已处理的光栅。缓存会考虑到预算,应用程序设置一个独特的变换键。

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

一个具有两个大小的单一URL不应该给出相同的光栅.

## 验证结果

请检查access-date=中的日期值 (帮助) 2×/3×DPR, EXIF, 退出查看端口时从缓存中重新出现并取消.

## FFCrate 支持的功能

图像处理器和预缩写分别设置.

[FFCrate 文档](/zh-hans/api/#ffcrate-cache) · [主要来源](https://github.com/onevcat/Kingfisher)
