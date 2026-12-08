# Загрузка списка фильмов

Перенесите загрузку списка фильмов из урока по сетевым запросам. В обеих версиях надпись загрузки задаёт JSX-граница Suspense, а её дочерний компонент показывает список или ошибку запроса.

## React Native {#upstream}

```tsx MovieList.tsx
import { Suspense, use } from "react";
import { ScrollView, Text } from "react-native";

type Movies = { movies: [number, string][] } | { error: string };

export function MovieList({ request }: { request: Promise<Movies> }) {
  return (
    <Suspense fallback={<Text>Loading films...</Text>}>
      <MovieRows request={request} />
    </Suspense>
  );
}

function MovieRows({ request }: { request: Promise<Movies> }) {
  const result = use(request);
  if ("error" in result) return <Text>{result.error}</Text>;
  return (
    <ScrollView>
      {result.movies.map(([id, title]) => <Text key={id}>{title}</Text>)}
    </ScrollView>
  );
}
```

## FFCrate {#ffcrate}

```rust movie_list.rs
use ffcrate::{Node, Resource, component, view};

type Movies = Result<Vec<(u64, String)>, String>;

#[component]
fn movie_list(request: &Resource<Movies>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading films...</Text>}>
            {movie_rows(request.read()?.as_ref())}
        </Suspense>
    }
}

fn movie_rows(result: &Movies) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text>{error}</Text> },
        |movies| {
            view! {
                <ScrollView>
                    {movies.iter().map(|(id, title)| view! { <Text key={*id}>{title}</Text> })}
                </ScrollView>
            }
        },
    )
}
```

## Подключение запроса {#request}

Создавайте запрос для каждого экземпляра экрана вне рендера. В React Native сохраняйте тот же Promise между рендерами и завершайте его списком или ошибкой. В FFCrate сохраните `Resource` из `Resource::pending()` и вызовите `Resolve::complete(result)` в UI-потоке.

Запрашивайте один и тот же [адрес списка фильмов](https://reactnative.dev/movies.json) через `fetch` в React Native и через HTTP-клиент приложения в FFCrate. Проверьте HTTP-статус, декодируйте массив и преобразуйте строковые ID в стабильные числовые ключи.

## Проверка {#verify}

- Задержите результат и проверьте надпись загрузки. Затем подайте обычный список, пустой список, ошибку HTTP и ошибку декодирования.
- Выйдите с экрана и вернитесь до получения первого ответа. Результат должен попасть только в ресурс исходного запроса.

[React Native · Networking](https://reactnative.dev/docs/network) · [React · use](https://react.dev/reference/react/use) · [Хуки FFCrate](/ru/libraries/hooks/)
