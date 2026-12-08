# Скачайте файл и проверьте содержимое

Запустите загрузку по HTTP нажатием кнопки и покажите файл после проверки хеша.

[Сеть, файлы и обзор локального доступа](/ru/guides/field-notes/index.md)

## Попробуйте скачать файл {#try-the-request}

Нажмите `Fetch field brief`. При первом запуске превью загружает текстовый файл с этого сайта. Во вкладке Network инструментов разработчика найдите запрос, путь которого заканчивается на `field-brief.txt`. Текст появится после загрузки и проверки хеша. При повторном визите тот же профиль браузера может прочитать уже проверенный файл.

## Отправьте запрос и дождитесь ответа {#send-a-command-from-a-press}

`action` кнопки определяет, как обработать нажатие в `Scene::update`. Отметьте запрос как выполняющийся и добавьте `WindowCommand::System`. Хост скачает файл асинхронно и вернёт действие с результатом. Отключите кнопку на время загрузки, чтобы избежать повторного запроса.

```rust src/lib.rs
fn network(model: &Model, window: u64, busy: bool) -> Node {
    let brief = read(model, window, "brief");
    view! {
        <View padding={14.0} gap={10.0} radius={12.0} background={CARD} border={LINE}>
            <Heading level={2} text="Latest field brief" font_size={20.0} color={INK} bold={true} />
            <Text text={if brief.is_empty() { "Download the brief for the next crossing." } else { brief }}
                wrap={true} font_size={14.0} color={MUTED} />
            <Button key={FETCH} action={FETCH} enabled={!busy} variant={ButtonVariant::Primary}
                label={if busy { "Fetching…" } else { "Fetch field brief" }} />
        </View>
    }
}
```

## Прочитайте проверенный файл {#read-the-verified-result}

Поставьте загрузку в очередь с идентификатором, ожидаемым хешем SHA-256 и лимитом байтов. Когда хост сообщает `Queued`, попросите его продолжить загрузку. Ответ `Complete` указывает на сохранённый файл. Прочитайте его как Blob и покажите текст UTF-8 после проверки, что получены все байты. При замене файла примера обновите хеш и назначьте новый идентификатор загрузки.

```rust src/lib.rs
fn start_download() -> Request {
    let download = Download::new(
        BRIEF_ID,
        "/assets/field-notes/field-brief.txt",
        "field-brief.txt",
        BRIEF_SHA256,
        BRIEF_LIMIT as u64,
    )
    .expect("valid course download");
    queue().enqueue(QUEUED, &download)
}

fn queue() -> Client {
    Client::new("ffcrate-field-brief-v1").expect("valid course namespace")
}

fn next_download(reply: &Reply) -> Option<Request> {
    let progress = Progress::from_reply(reply)?;
    match progress.state {
        State::Queued => Some(queue().control(ADVANCED, BRIEF_ID, Control::Advance)),
        State::Complete => BrowserBlob::read(BRIEF_READ, &progress.locator?, 0, BRIEF_LIMIT),
        _ => None,
    }
}
```

## Обработайте ошибку {#handle-failure}

Снимите отметку о загрузке и покажите ошибку, если соединение разорвалось, сервер отклонил запрос или хеш не совпал. Состояние сети помогает понять причину. Готовность файла определяйте по ответу на запрос. [Сеть API](/ru/api/#ffcrate-network) · [Варианты хранения](/ru/libraries/storage-options/)
