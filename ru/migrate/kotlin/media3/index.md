# AndroidX Media3 — FFCrate

Библиотека · Частичное покрытие

3 104 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/androidx/media)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_language и PiP |

## Как перенести

Разведите Player, ExoPlayer datasource и MediaSession. Перенесите поверхность, состояние воспроизведения и внешние команды ffcrate-video, а DRM и особые источники оставьте Media3-хосту.

### ExoPlayer и surface

Один экземпляр Player привяжите к одной поверхности по ключу. Разведите playWhenReady, готовность и ошибку сети.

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

Сперва воспроизведите, затем закройте и повторите открытие.

### MediaSession, subtitles и PiP

Проверьте доступность системной сессии у хоста. Кеширование и выбор дорожек перенесите отдельно, если сценарий ими пользуется.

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

Проверьте lock screen, смену дорожки и возврат из PiP.

## Проверка результата

Проверьте BT/lock-screen commands, изменение track, позицию и воспроизведение при закрытии окна.

## Что поддерживается в FFCrate

FFCrate использует системный плеер хоста. Media3 datasource/DRM/offline pipeline нужно интегрировать отдельно.

[Документация FFCrate](/ru/api/#ffcrate-video) · [Первоисточник](https://developer.android.com/media/media3)
