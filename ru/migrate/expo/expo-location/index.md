# Место проведения выставки FFCrate

Библиотека · Частичное покрытие

4 307 222 загрузок npm · expo-location за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | LocationOptions и права хоста |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## Как перенести

Разделите getCurrentPosition, foreground watch, permissions, background location и geocoding. Используйте ffcrate-system для снимка и наблюдения на переднем плане, остальное оставьте нативному адаптеру.

### Разрешения и одно измерение

Укажите разрешение перед вызовом locate. Отличайте отказ пользователя от недоступного сервиса.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Что проверить**

Проверьте точную и ограниченную геопозицию.

### Наблюдение и фон

Привяжите watcher к сроку экрана. Фоновый режим явно планируйте через поддерживаемый нативный механизм и его разрешения.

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

Уйдите с экрана и убедитесь, что foreground watcher завершён.

## Проверка результата

Отзовите разрешение, проверьте приблизительные координаты и точность, восстановление после холодного старта и остановку подписки.

## Что поддерживается в FFCrate

Фоновая геопозиция, geofencing и геокодирование пока требуют отдельного модуля.

[Документация FFCrate](/ru/api/#ffcrate-system) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/location/)
