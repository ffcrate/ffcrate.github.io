# SDWebImage FFCrate

Библиотека · Частичное покрытие

25 611 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/SDWebImage/SDWebImage)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | Image, ImageFit, ресурсы |
| `SDImageCache, SDImageTransformer` | ffcrate-cache и ключ преобразования |

## Как перенести

Сопоставьте URL, placeholder, ключ кеша и контракт отмены. Отображение перенесите в Image, а доставку ресурса и кеширование в ffcrate-assets и ffcrate-cache.

### Загрузка, placeholder и surface

Укажите размер, fallback и поведение устаревшего ответа при переиспользовании строки.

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

Быстро поменяйте source дважды и сравните итоговую картинку.

[Документация к примеру](/ru/components/image/)

### Кеш и преобразования

Включите scale/resize и ID трансформации в ключ. Установите бюджет memory cache по декодированному размеру.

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

Проверьте два варианта одного URL при вытеснении.

## Проверка результата

Проверьте переиспользование ячейки при быстрой прокрутке, валидацию размера изображения и обновление повреждённого кеша.

## Что поддерживается в FFCrate

Декодирование форматов, progressive image и анимированные изображения проверяйте на целевой ОС.

[Документация FFCrate](/ru/api/#ffcrate-cache) · [Первоисточник](https://github.com/SDWebImage/SDWebImage)
