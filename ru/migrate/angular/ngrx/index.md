# NgRx - FFCrate

Библиотека · Частичное покрытие

8 339 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/ngrx/platform)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | тип Message, reduce и мемоизация |
| `createEffect, EntityAdapter, ofType` | команда, актуальность запроса и индекс |

## Как перенести

Выделите Action → Reducer → Selector и effect side effects. Сохраните replay действий, перенесите подписки на вычисляемые снимки, выполнение IO разместите за сервисом.

### Store, actions и select

Перенесите переходы и нормализацию состояния. Селекторы оставьте чистыми и мемоизируйте только дорогие.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Что проверить**

Прогоните транскрипт входных actions и сравните итог.

### Effects, Entity и обработка ошибок

Привяжите IO к конкретному событию и ID. Держите коллекцию по ключу, а ошибку сетевой операции — отдельной веткой модели.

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

Проверьте отмену предыдущей загрузки и отсутствие дубликатов коллекции.

## Проверка результата

Воспроизведите журналы действий, отмену effect и обновление одного из вложенных scope.

## Что поддерживается в FFCrate

NgRx code generation, integration effects и store devtools не переносятся. Используйте DevTools FFCrate для состояния сцены.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://ngrx.io/guide/store)
