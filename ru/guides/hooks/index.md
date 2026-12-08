# Состояние и последствия

Используйте короткие формы хуков в `#[component]` для состояния, подписок и императивного доступа к элементу или дочернему компоненту.

## Выберите, где хранится состояние {#ownership}

Настроение относится к нескольким экранам Night Signal, поэтому хранится в модели окна. Поисковый запрос принадлежит одному экземпляру экрана Discover. Из этих двух значений вычисляются список и число видимых миксов. [Поисковый урок](/ru/guides/start/search/)

## Читайте состояние и обрабатывайте события {#scope}

В сигнатуре компонента укажите его входные данные. Если в нём есть короткий хук или JSX-граница `<Suspense>`, макрос `#[component]` добавляет параметр, который передаёт `ComponentScene` при выполнении.

Объявите состояние с помощью `let query = use_state(String::new)`, а обработчик события с помощью `let search = on(ActionKind::Change, handler)`. Имена переменных задают ключи. Читайте значение через `State::get` и вызывайте `State::set` или `State::update`, передавая `HookEvent` из обработчика.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

Используйте `ComponentScene` для монтирования корневого компонента. Если компонент встроен в сцену, передавайте один и тот же ключ экземпляра в `Scope::render` и `Scope::dispatch`.

## Подписка после применения представления {#effects}

Вычисляйте подписи и отфильтрованные строки при отрисовке. Записывайте `use_effect(dependencies, setup)` на верхнем уровне и возвращайте функцию очистки, если эффект открывает внешнюю подписку. Для внешнего хранилища объявите переменную с результатом `use_sync_external_store`. Чтобы установить фокус, поставьте команду в очередь из эффекта или обработчика. Серверная отрисовка использует начальное состояние и создаёт HTML без этапа commit.

## Ссылка для нужной операции {#references}

Используйте `use_ref` для изменяемого значения, которое само по себе не запускает отрисовку. Объявите `let field = use_element_ref()` и передайте `field` в свойство `reference` поля, чтобы работать с фокусом и выделением. Чтобы родитель мог очистить дочерний редактор, создайте ссылку с помощью `use_imperative_ref::<EditorCommands>()` и опубликуйте операции в дочернем компоненте через `use_imperative_handle`.

## Укажите ключ хука явно {#explicit-keys}

Объявите `cx: &mut Scope<'_>` для доступа к именованным методам. Используйте их во вспомогательных функциях или когда нескольким вызовам в одной области нужны ключи по ID элементов. Сохраните существующее имя при переименовании переменной, если её состояние или ID действия должны сохраниться. Например, при переименовании `query` в `filter` используйте `let filter = cx.use_state("query", String::new)`. Именованные вызовы показаны у каждого хука, который принимает имя. [Все хуки](/ru/libraries/hooks/#api)
