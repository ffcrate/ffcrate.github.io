# Видео_player → FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline и Source |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## Как перенести

Перенесите инициализацию контроллера и состояние источника, прогресса и ошибки. Выберите встроенную поверхность ffcrate-video и явно приостановите её при закрытии экрана.

### Контроллер и поверхность

Одному контроллеру выделите ID, поверхности отдайте тот же. Реагируйте на статус до появления кнопки play.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**Что проверить**

Проверьте отсутствующий источник, подготовку и паузу в карточке.

### Seek, loop, dispose и fullscreen

Независимо задайте позицию и цикл. Закрывайте ресурс при удалении владельца, проверяйте PiP только на нужном хосте.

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

Поверните экран во время playback и сравните позицию.

## Проверка результата

Проверьте seek при буферизации, возобновление, PiP и смену источника при активном воспроизведении.

## Что поддерживается в FFCrate

Системные декодеры, HLS и поддержка форматов зависят от хоста.

[Документация FFCrate](/ru/api/#ffcrate-video) · [Первоисточник](https://pub.dev/packages/video_player)
