# Kingfisher — FFCrate

Библиотека · Частичное покрытие

24 422 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/onevcat/Kingfisher)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | Image, ImageFit и transform варианта |
| `ImageCache, cacheOriginalImage` | ffcrate-cache и ключ варианта |

## Как перенести

Согласуйте cache key, processor, память, диск и download priority. Сопоставьте загрузку с ffcrate-assets, отображение с Image, а преобразование пикселей с ffcrate-image.

### Загрузка и обработка

Перенесите размеры ресурса и способ обработки. GPU- или CPU-преобразование проверьте на выбранном хосте.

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

**Что проверить**

Сравните обрезку миниатюры и подстановку изображения.

[Документация к примеру](/ru/components/image/)

### Cache key и лимиты

Разведите исходные байты и обработанный растр. Кеш учитывает бюджет, приложение задаёт уникальный ключ трансформации.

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

**Что проверить**

Один URL с двумя размерами не должен отдавать одинаковый растр.

## Проверка результата

Проверьте 2×/3× DPR, EXIF, повторное появление из кеша и отмену при выходе из viewport.

## Что поддерживается в FFCrate

Пайплайны ImageProcessor и prefetch настраиваются отдельно.

[Документация FFCrate](/ru/api/#ffcrate-cache) · [Первоисточник](https://github.com/onevcat/Kingfisher)
