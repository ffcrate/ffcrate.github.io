# SDWBIMage → FFCrate (英语).

· 部分报道

2026-12-04. [指标来源](https://github.com/SDWebImage/SDWebImage)时的GitHub星等为25,611等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `sd_setImage, placeholderImage` | 图像、 图像配置、 资源 |
| `SDImageCache, SDImageTransformer` | ffcrate-cache 和转换密钥 |

## 移植步骤

匹配 URL、 占位符、 缓存密钥和取消合同。 显示到图像, 资源发送和缓存到 ffcrate-assets 和 ffcrate-cache 。

### 下载、占位符和表面

指定复用线时过时响应的大小、倒置和行为。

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

快速两次更改源并比较最终图片.

[示例参考](/zh-hans/components/image/)

### 现金和变换

在密钥中包含缩放/ 更改大小和转换 ID。 将您的内存缓存预算设置为已解码大小 。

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

推出时检查同一URL的两个变体.

## 验证结果

滚动快速时检查单元格再利用,图像大小验证,并更新损坏的缓存.

## FFCrate 支持的功能

解码格式,进步图像和动画图像检查目标OS.

[FFCrate 文档](/zh-hans/api/#ffcrate-cache) · [主要来源](https://github.com/SDWebImage/SDWebImage)
