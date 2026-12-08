# GStreamer - FFCrate

Библиотека · Нужен адаптер

3 381 звёзд GitHub · GStreamer mirror на 2026-12-04. [Источник показателя](https://github.com/GStreamer/gstreamer)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video для playback или порт GStreamer |
| `GstBus, EOS, pipeline state` | Action, результат, close и событие хоста |

## Как перенести

Выделите требования к источнику, декодированию, преобразованиям и обработке потока. Для воспроизведения используйте ffcrate-video, а сложные pipeline оставляйте в хостовом сервисе.

### Pipeline, sinks и встроенное видео

Для обычного воспроизведения укажите Source и ID. Свои pipelines c обработкой кадров оставьте в специализированном нативном адаптере.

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

Сравните открытие файла и ошибку декодера.

### Bus, EOS и cleanup

Переведите состояния loading/play/error и сигнал завершения. Обработайте сообщение по ID ресурса, который всё ещё активен.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Что проверить**

Закройте видео до обработки EOS и откройте другое.

## Проверка результата

Проверьте смену позиции, ошибки источника, освобождение ресурсов и восстановление после потери сети.

## Что поддерживается в FFCrate

FFCrate предоставляет поверхность и операции проигрывателя. Подключение пользовательских декодеров выполняйте через отдельный адаптер.

[Документация FFCrate](/ru/api/#ffcrate-video) · [Первоисточник](https://gstreamer.freedesktop.org/documentation/)
