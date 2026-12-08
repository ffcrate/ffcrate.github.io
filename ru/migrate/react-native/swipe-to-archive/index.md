# Архивирование сообщения свайпом

Перенесите горизонтальный жест из Gesture Handler в GestureDetector. Сохраните вертикальную прокрутку и кнопку архивации.

## React Native {#react-native}

Пример для Gesture Handler 2 работает внутри `GestureHandlerRootView`. Горизонтальный жест активируется после 12 пунктов. Если сначала пройти больше 10 пунктов по вертикали, сработает прокрутка. Сообщение уходит в архив при завершённом свайпе влево минимум на 72 пункта.

```tsx MessageCard.tsx
import { useState } from "react";
import { Button, Text, View } from "react-native";
import { Gesture, GestureDetector } from "react-native-gesture-handler";

export function MessageCard() {
  const [archived, setArchived] = useState(false);
  const swipe = Gesture.Pan()
    .maxPointers(1)
    .activeOffsetX([-12, 12])
    .failOffsetY([-10, 10])
    .runOnJS(true)
    .onEnd(({ translationX }, success) => {
      if (success && translationX <= -72) setArchived(true);
    });

  if (archived) return <Text>Archived</Text>;

  return (
    <GestureDetector gesture={swipe}>
      <View style={{ padding: 12, gap: 8 }}>
        <Text>Pickup at 14:00</Text>
        <Button title="Archive" onPress={() => setArchived(true)} />
      </View>
    </GestureDetector>
  );
}
```

## FFCrate {#ffcrate}

Задайте два диапазона через `gesture_config!`. Остальные параметры берутся из стандартных значений. Обработайте завершённый свайп в `ActionKind::PanEnd`. Отмена приходит отдельным событием. Кнопка архивирует сообщение без свайпа.

```rust react_native_archive.rs
use ffcrate::{ActionKind, Gesture, Node, component, gesture_config, hooks::Scope, view};

#[component]
fn message_card(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let swipe = on(ActionKind::PanEnd, |e| {
        if e.action.delta.x <= -72.0 {
            archived.set(e, true);
        }
    });
    let archive = on_press(|e| archived.set(e, true));
    let horizontal = gesture_config!(pan_activation_x: [-12.0, 12.0], pan_failure_y: [-10.0, 10.0], max_pointers: 1);
    if *archived.get() {
        return view! { <Text text="Archived"/> };
    }
    view! {
        <GestureDetector action={swipe} gestures={Gesture::PAN} gesture_config={horizontal} class="p-3 gap-2">
            <Text text="Pickup at 14:00"/>
            <Button action={archive} label="Archive"/>
        </GestureDetector>
    }
}
```

## Проверьте жест внутри прокрутки {#verify}

- Начните вертикальный жест на карточке. Список должен прокручиваться, а карточка — остаться во входящих.
- Сделайте свайп влево на 50 пунктов, затем на 90. Карточка уйдёт в архив после длинного свайпа.
- Отмените длинный свайп, затем проверьте кнопку со скринридером. После отмены карточка останется во входящих, а кнопка отправит её в архив.

[Перетаскивание в Gesture Handler 2](https://docs.swmansion.com/react-native-gesture-handler/docs/2.x/gestures/pan-gesture/) · [Жесты в FFCrate](/ru/libraries/gestures/)
