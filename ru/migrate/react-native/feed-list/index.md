# Выбор заявки в виртуальном списке

Перенесите очередь поддержки с FlatList на FlashList. Сохраните выбранную заявку при сортировке и фильтрации.

## React Native {#react-native}

Обе версии получают заявки с положительными числовыми ID и измеренную высоту области прокрутки. Высота строки фиксирована и равна 56 пунктам. Экран хранит ID выбранной заявки, а под списком показывает её текущее название.

```tsx TicketList.tsx
import { useState } from "react";
import { FlatList, Pressable, Text, View } from "react-native";

type Ticket = { id: number; title: string; status: string };
type Props = { tickets: Ticket[]; height: number };

export function TicketList({ tickets, height }: Props) {
  const [selected, setSelected] = useState<number>();
  const title = tickets.find((ticket) => ticket.id === selected)?.title;

  return (
    <View style={{ gap: 8 }}>
      <FlatList
        data={tickets}
        style={{ height, flexGrow: 0 }}
        keyExtractor={(ticket) => String(ticket.id)}
        renderItem={({ item }) => (
          <Pressable style={{ height: 56 }} onPress={() => setSelected(item.id)}>
            <Text numberOfLines={1}>{item.title}</Text>
            <Text numberOfLines={1}>{item.status}</Text>
          </Pressable>
        )}
      />
      <Text>{title ?? "No ticket selected"}</Text>
    </View>
  );
}
```

## FFCrate {#ffcrate}

Передайте записи как значения `FlashItem`. При `ItemPress` в поле события `item` приходит ID записи. Если в строках нужны собственные JSX-контролы, используйте [VirtualRows](/ru/components/virtual-rows/). Задайте ключи контролов на основе ID записи.

```rust react_native_ticket_list.rs
use ffcrate::{ActionKind, FlashItem, Node, component, hooks::Scope, view};

#[component]
fn ticket_list(cx: &mut Scope<'_>, tickets: &[FlashItem], height: f32) -> Node {
    let selected = use_state(|| 0u64);
    let select = on(ActionKind::ItemPress, |e| {
        if let Some(id) = e.action.item {
            selected.set(e, id);
        }
    });
    let title = tickets
        .iter()
        .find(|ticket| ticket.key == *selected.get())
        .map_or("No ticket selected", |ticket| ticket.title.as_str());
    view! {
        <View class="gap-2">
            <FlashList action={select} height={height} items={tickets.iter().cloned()} row_height={56.0}/>
            <Text text={title}/>
        </View>
    }
}
```

## Проверьте сортировку и прокрутку {#verify}

- Выберите заявку 42. Вставьте запись выше неё и разверните сортировку. Под списком должна остаться заявка 42.
- Прокрутите заявку 42 за пределы экрана и вернитесь. Нажмите на запись, которая теперь занимает её прежнее место. Под списком должна появиться новая выбранная заявка.
- Увеличьте системный шрифт. Если название и статус перестали помещаться, увеличьте высоту строки или измените раскладку списка.

[React Native FlatList](https://reactnative.dev/docs/flatlist) · [FFCrate FlashList](/ru/components/flash-list/)
