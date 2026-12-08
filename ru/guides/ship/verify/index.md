# Тесты поиска, навигации и воспроизведения

Запустите сцену в Testkit, затем проверьте звук и клавиатуру в открытом приложении.

[Проверка и обзор судна](/ru/guides/ship/index.md)

## Запуск поведенческих тестов {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

Тесты ищут по исполнителю, сохраняют микс и проверяют, что при возврате запрос остаётся в поле. Тест с размером экрана телефона проверяет, что плеер доступен. Тест воспроизведения отправляет старый ответ после переключения и проверяет, что выбран новый трек.

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## Используйте клавиатуру {#keyboard}

В готовом приложении с помощью Tab и Enter перейдите к `Search tracks`, отфильтруйте список, откройте и сохраните микс. Нажмите `Back` и проверьте, что запрос остался, а следующий элемент с фокусом виден. Из `Saved` дойдите клавишей Tab до кнопок плеера. [Тестовый набор](/ru/api/#ffcrate-testkit) · [Рекомендации WCAG по вводу с клавиатуры](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## Прослушайте запись на целевом устройстве {#audio}

Включите Relay at Dusk в настольном приложении или браузерном превью. Убедитесь, что звук пошёл и счётчик времени движется. Поставьте на паузу, проверьте, что стало тихо, и переключитесь на следующий микс. Здесь проверяются сцена, декодирование и вывод звука на устройстве. [DevTools](/ru/libraries/devtools/)
