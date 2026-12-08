# FFCrate / React-native-maps

Библиотека · Частичное покрытие

16 017 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/react-native-maps/react-native-maps)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `MapView, Region, Marker` | модель камеры, ffcrate-maps, ID маркера |
| `urlTile, providers, overlay` | растровый источник и кеш |

## Как перенести

Выделите координаты, состояние камеры и маркеры. Для тайлов используйте ffcrate-maps, маршруты и подписи получайте от выбранного провайдера через согласованный API.

### Координаты, region и маркеры

Отделите геопозицию устройства от области карты. Преобразуйте координаты, сохранив широту, долготу и правила центрирования.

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

**Что проверить**

Отдельно проверьте запрещённую геолокацию и отсутствие сети при уже известной позиции.

### Тайлы, кеш и провайдер

Укажите ключ (provider, z, x, y) и бюджет. Если исходный сценарий зависит от кластеризации, маршрута или векторов, сохраните его на стороне провайдера до порта.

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

Сравните масштаб, атрибуцию и поведение у антимеридиана.

## Проверка результата

Сверьте отображение на границе долготы, кеширование тайлов, жесты, разрешение геопозиции и авторство карты.

## Что поддерживается в FFCrate

Есть растровая карта. Нативные MapKit/Google Maps объекты, векторные стили, маршрутизация и кластеризация проверяются отдельно.

[Документация FFCrate](/ru/api/#ffcrate-maps) · [Первоисточник](https://github.com/react-native-maps/react-native-maps)
