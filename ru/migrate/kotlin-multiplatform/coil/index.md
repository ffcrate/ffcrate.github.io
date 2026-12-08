# Катушка FFCrate

Библиотека · Частичное покрытие

11 969 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/coil-kt/coil)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | Image, ImageFit, ресурсы |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache и ключ варианта |

## Как перенести

Сохраните model keys, ограничение размеров, placeholder/error и transform. Обратитесь к ffcrate-assets/cache для декодирования и хранения, используйте Image с выбранным fit.

### Загрузка и content scale

Укажите размер и fit контейнера. Фото может быть недоступно до резервной картинки, определите placeholder и состояние ошибки.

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

Проверьте разные aspect ratio и недоступный ресурс.

[Документация к примеру](/ru/components/image/)

### Ключи и memory/disk cache

Включите URL, размер и трансформацию в ключ. Для кэширования decoded-версий учитывайте приблизительную стоимость в байтах.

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

Проверьте два размера одного URL и вытеснение у лимита.

## Проверка результата

Проверьте повторное появление из кеша, быстрый скролл, отмену при dispose, EXIF и память.

## Что поддерживается в FFCrate

Декодирование зависит от хоста. Кеш-политики, форматы и Compose-specific ImageLoader переносите выборочно.

[Документация FFCrate](/ru/api/#ffcrate-cache) · [Первоисточник](https://coil-kt.github.io/coil/)
