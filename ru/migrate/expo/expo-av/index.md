# ЭКСПО Аудио / ЭКСПО Видео FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## Как перенести

Разведите аудио, видео и политику медиасессии. Используйте ffcrate-audio для звука и ffcrate-video для поверхности, позиции, субтитров и команд. Отдельно тестируйте фоновые режимы.

### Встроенный плеер и закрытие

Плееру нужен постоянный ID и правильный владелец поверхности. Сохраните позицию при переходах fullscreen и back.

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

Начните воспроизведение, перейдите в fullscreen и вернитесь в карточку.

### Звук, медиа-сессия и субтитры

Разнесите аудио и видео по пакетам, добавьте только нужные фичи. Media session и PiP подключайте после проверки API хоста.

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

Проверьте паузу с lock screen и отсутствие функции на неподдерживаемой ОС.

## Проверка результата

Перезапустите экран при активном аудио, проверьте media keys, PiP, субтитры, прерывание звонком и unsupported-ответы.

## Что поддерживается в FFCrate

Поддержка PiP, DRM, буферизации и форматов зависит от хоста и источника.

[Документация FFCrate](/ru/api/#ffcrate-video) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/video/)
