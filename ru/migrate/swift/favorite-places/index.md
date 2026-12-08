# Фильтр избранных мест

Перенесите переключатель показа избранного из урока Apple по SwiftUI. Возьмите собственный набор мест.

## SwiftUI {#upstream}

```swift Places.swift
import SwiftUI

struct Place: Identifiable {
    let id: UInt64
    let name: String
    let favorite: Bool
}

struct Places: View {
    let places: [Place]
    @State private var onlyFavorites = false

    var body: some View {
        VStack {
            Toggle("Favorites only", isOn: $onlyFavorites)
            List(places.filter { !onlyFavorites || $0.favorite }) {
                Text($0.name)
            }
        }
    }
}
```

## FFCrate {#ffcrate}

Передайте переключателю логическое значение и обновляйте его в обработчике. Список вычисляется из входных данных. Для короткого списка подойдёт область прокрутки. На больших наборах возьмите `VirtualRows` и отдельно проверьте жесты на строках.

```rust favorite_places.rs
use ffcrate::{Node, component, hooks::Scope, view};

type Place<'a> = (u64, &'a str, bool);

#[component]
fn favorite_places(cx: &mut Scope<'_>, places: &[Place<'_>]) -> Node {
    let only = use_state(|| false);
    let toggle = on_press(|e| only.update(e, |checked| !checked));
    let rows = places
        .iter()
        .filter(|(_, _, favorite)| !*only.get() || *favorite)
        .map(|&(id, name, _)| view! { <Text key={id} text={name}/> });
    view! {
        <View class="flex-1 gap-2">
            <Switch action={toggle} label="Favorites only" checked={*only.get()}/>
            <ScrollView class="flex-1">{rows}</ScrollView>
        </View>
    }
}
```

## Проверка {#verify}

- Включите и выключите фильтр касанием и действием скринридера. Поменяйте у одного места признак избранного при активном фильтре. Проверьте строку по ID.

[Apple · Handling user input](https://developer.apple.com/tutorials/swiftui/handling-user-input)
