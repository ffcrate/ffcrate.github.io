# Миграция из React

Перенесите список с поиском из React в FFCrate и сравните оба экрана на одинаковых записях и действиях.

## Зафиксируйте поведение маршрута {#start-with-the-route-behavior}

Запустите `ffcrate-agent migrate`, чтобы собрать список исходных зависимостей и создать отдельный прототип из поддерживаемого JSX. Прочитайте отчёт перед переносом написанных вручную обработчиков и сервисов. [Миграция CLI](/ru/migrate/tool/)

Выберите один маршрут. Запишите его URL, исходный компонент, запрос к API и куда возвращается пользователь. Подготовьте данные для загрузки, результатов, пустого списка и ошибки. Зафиксируйте, когда экран открывается без фильтра и когда восстанавливает прежний.

| рекорд | Пример списка заказов |
| --- | --- |
| Вступление | Откройте `/orders/` через ссылку меню и непосредственно по URL |
| Данные | Тот же список контрактов и приспособлений, включая пустой ответ и ошибку. |
| государство | Храните текущий фильтр при возврате от деталей. Откройте новый экземпляр списка с пустым фильтром. |
| Проверка | Введите `summary`, откройте единственный матч и вернитесь. Проверьте клавиатуру, фокус и пустые результаты. |
| раскатывать | Отправьте один маршрут на новый хост с резервным копированием к оригинальному приложению. |

В прототипе сохраните прежний API и правила входа. На вебе переключите только выбранный URL на новый хост. Оставьте для React и FFCrate отдельные корневые элементы. [Постепенная миграция в Next.js](https://nextjs.org/docs/app/guides/migrating/from-vite)

В React Native запустите отдельный прототип или встройте сцену через `ffcrate-brownfield::Embedded`. Хост предоставляет поверхность, передаёт ввод и выполняет команды сцены. Проверьте клавиатуру, касания и жизненный цикл на обеих платформах. [FFCrate Браунфилд](/ru/api/#ffcrate-brownfield)

## Соответствия API React {#map-the-code}

Храните запрос и исходный список. Во время отрисовки рассчитывайте по ним видимые строки и их число. [Мышление в действии](https://react.dev/learn/thinking-in-react) · [Производные значения в React](https://react.dev/learn/you-might-not-need-an-effect)

| React | FFCrate |
| --- | --- |
| JSX и реквизит | Используйте `view!`, а выражения Rust пишите в фигурных скобках. |
| `useState` и `useReducer` | Используйте `let value = use_state(initializer)` в `#[component]` для локального значения и `Scene::update` для переходов состояния экрана. |
| `useMemo` и `useEffect` | Кэшируйте дорогие вычисления с помощью `let result = use_memo(dependencies, compute)`. Оформляйте подписку через выражение `use_effect(dependencies, setup)` и возвращайте функцию очистки. |
| `useContext` и внешние магазины | Используйте `Context<T>` в дереве, `Services` для адаптеров и `use_sync_external_store` для снимков хранилища. |
| Ссылки и `useImperativeHandle` | Используйте `use_ref` для изменяемых данных, `ElementRef` для команд узла и `ImperativeRef` для API дочернего компонента. |
| React Router, Next.js и Expo Router | Соберите таблицу маршрутов через `file_routes!`. Храните состояние каждого посещения в `NavigationStack`. Загрузчики данных и вход перенесите отдельно. |
| `Suspense` и загрузка данных | Задайте экран загрузки в `<Suspense fallback={…}>` и вызовите `resource.read()?` в дочернем узле. Передавайте каждый ответ в ресурс его запроса. |
| CSS, Tailwind и нативные представления | Используйте типизированные свойства и проверяемые классы. Проверьте фокус и системную интеграцию на каждом хосте. |

Строке назначьте ключ по идентификатору записи, а посещению экрана — отдельный ключ. При возврате к существующему экземпляру этот ключ позволяет восстановить его черновик. [Сохранение состоянияact](https://react.dev/learn/preserving-and-resetting-state) · [Состояние и эффекты FFCrate](/ru/guides/hooks/)

## Портировать фильтр заказа

В React записи заказов приходят в компонент, а запрос хранится в его состоянии. Ключ каждой строки — идентификатор записи.

```tsx
import { useState } from "react";

type Order = { id: number; title: string };

export function Orders({ orders }: { orders: Order[] }) {
  const [query, setQuery] = useState("");
  const needle = query.trim().toLowerCase();
  const visible = orders.filter(({ title }) => title.toLowerCase().includes(needle));

  return (
    <section>
      <label>
        Find orders
        <input value={query} onChange={(event) => setQuery(event.target.value)} />
      </label>
      <p>{visible.length} of {orders.length} orders</p>
      {visible.length === 0 ? (
        <p>No matching orders</p>
      ) : (
        <ul>{visible.map((order) => <li key={order.id}>{order.title}</li>)}</ul>
      )}
    </section>
  );
}
```

В версии на Rust поле отправляет `ActionKind::Change`. `Scene::update` сохраняет запрос, а `Scene::view` фильтрует строки. Ключ поля при вводе не меняется.

```rust
use ffcrate::{
    Action, ActionKind, Model, Node, Scene, View, WindowCommand, WindowSpec,
    desktop::Application, view,
};

const QUERY: &str = "orders.query";
const QUERY_FIELD: u64 = 20;
const QUERY_CHANGED: u64 = 21;

struct Order {
    id: u64,
    title: &'static str,
}

const ORDERS: &[Order] = &[
    Order { id: 501, title: "Review the design" },
    Order { id: 502, title: "Check the draft" },
    Order { id: 503, title: "Prepare the summary" },
];

struct OrderList;

impl Scene for OrderList {
    fn view(&self, model: &Model, _: &View) -> Node {
        let query = model.get(QUERY);
        let needle = query.trim().to_lowercase();
        let visible: Vec<_> = ORDERS.iter()
            .filter(|order| order.title.to_lowercase().contains(&needle))
            .collect();
        let summary = format!("{} of {} orders", visible.len(), ORDERS.len());
        let rows = if visible.is_empty() {
            view! { <Text text="No matching orders" /> }
        } else {
            let items: Vec<_> = visible.into_iter().map(|order| {
                view! { <Text key={order.id} text={order.title} /> }
            }).collect();
            view! { <View gap={6.0}>{items}</View> }
        };

        view! {
            <View class="p-6 gap-3 bg-canvas">
                <Field key={QUERY_FIELD} action={QUERY_CHANGED} label="Find orders" value={query} />
                <Text text={summary}/>
                {rows}
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        if action.id == QUERY_CHANGED && action.kind == ActionKind::Change {
            model.set(QUERY, action.value.as_str());
        }
    }
}

fn main() -> Result<(), String> {
    Application::new(OrderList).run(WindowSpec::new("Orders", "orders", 480, 320))
}
```

Пример из репозитория запускается на macOS и Windows с настройками Cargo по умолчанию. Выполните команду из репозитория FFCrate.

```sh
cargo run --locked --offline --example order_filter
```

С пустым запросом видны три заказа. Введите `summary`, чтобы найти Prepare the summary, и `123`, чтобы открыть пустой список. Если можно открыть несколько списков, храните запрос под ключом окна и посещения. Если он должен восстанавливаться по ссылке, храните его в URL.

## Проверьте новый маршрут перед развертыванием

Запустите обе версии с одинаковыми ответами. Через клавиатуру введите текст, сохраните черновик, откройте детали и вернитесь. Повторите шаги сцены с `ffcrate-testkit` и проверьте доступные имена и действия. Затем повторите сценарий в живом окне. [FFCrate Testkit](/ru/api/#ffcrate-testkit) · [Проверьте UI из CLI](/ru/agents/#verify)

В браузере откройте URL страницы SSR напрямую. У первой отрисовки Wasm должны быть те же данные и ключи, что в HTML. Проверьте перезагрузку, возврат назад и офлайн-маршрут. Если адрес сайта меняется, проверьте вход и черновики по новому адресу. [Веб и статический экспорт](/ru/guides/web/) · [Реакция гидратации](https://react.dev/reference/react-dom/client/hydrateRoot)

На мобильных устройствах проверьте клавиатуру, запросы разрешений и запуск по глубокой ссылке. На Android проверьте «Назад». На компьютере — фокус, сочетания клавиш и действия окна.

Переключайте маршрут после проверки прямого входа и основного сценария на каждой платформе. Перед откатом убедитесь, что старая сборка читает данные, записанные новой. [Структура проекта](/ru/guides/project-structure/)
