# Изображение: FFCrate

Библиотека · Частичное покрытие

7 683 290 загрузок npm · expo-image за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets и ffcrate-cache |

## Как перенести

Разведите source, placeholder, contentFit, recyclingKey и cachePolicy. Сохраняйте ресурсы с ключом версии, ограничивайте размер декодирования, показывайте свой placeholder до готовности.

### Контейнер, размеры и fit

Сохраните контейнер, fit и опорную точку. Placeholder строится до доступности декодированного ресурса.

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

Испытайте cover, contain и недоступный URI.

[Документация к примеру](/ru/components/image/)

### Кеш, prefetch и смена источника

Ключ декодированного изображения зависит от ресурса и преобразования. Для переиспользуемой строки снимайте состояние предыдущей загрузки.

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

Быстро прокрутите карточки и убедитесь, что не мигает чужое фото.

## Проверка результата

Проверьте замену источника при прокрутке, cached/offline загрузку, прозрачность и масштабирование.

## Что поддерживается в FFCrate

BlurHash и форматы декодирования доступны по-разному. Сверьте нужные возможности на каждом хосте.

[Документация FFCrate](/ru/api/#ffcrate-assets) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/image/)
