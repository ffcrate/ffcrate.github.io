# Форма заметки к заказу

Замените TextInput и Pressable на Field и Button. Храните черновик отдельно от последнего сохранённого текста.

## Поведение формы {#behavior}

Поле принимает несколько строк. Пока черновик пуст, кнопка «Сохранить» недоступна. После сохранения введённый текст появляется в подтверждении. Дальнейший ввод меняет только черновик. В примере запись хранится в состоянии экрана. В приложении отправьте заметку в сервис заказа и подтверждайте сохранение после успешного ответа.

## React Native {#react-native}

```tsx OrderNote.tsx
import { useState } from "react";
import { Pressable, Text, TextInput, View } from "react-native";

export function OrderNote() {
  const [draft, setDraft] = useState("");
  const [saved, setSaved] = useState("");
  const canSave = draft.length > 0;

  return (
    <View style={{ padding: 16, gap: 12 }}>
      <Text>Note</Text>
      <TextInput
        accessibilityLabel="Note"
        multiline
        value={draft}
        onChangeText={setDraft}
      />
      <Pressable
        accessibilityRole="button"
        accessibilityState={{ disabled: !canSave }}
        disabled={!canSave}
        onPress={() => setSaved(draft)}
      >
        <Text>Save</Text>
      </Pressable>
      <Text>Saved: {saved}</Text>
    </View>
  );
}
```

## FFCrate {#ffcrate}

`Field` включает подпись и многострочное поле ввода. `Button` задаёт роль кнопки и передаёт её доступность. ID действий одновременно служат стабильными ключами поля и кнопки.

```rust react_native_order_note.rs
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn order_note(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let save = on_press(|e| saved.set(e, draft.get().clone()));
    let can_save = !draft.get().is_empty();
    let status = format!("Saved: {}", saved.get());

    view! {
        <View class="p-4 gap-3 bg-canvas">
            <Field action={edit} label="Note" value={draft.get()} multiline/>
            <Button action={save} label="Save" enabled={can_save}/>
            <Text text={status}/>
        </View>
    }
}
```

## Проверьте форму {#verify}

- Откройте экран с пустым полем. Кнопка Save должна быть недоступна.
- Вставьте две строки и нажмите Save. Добавьте третью строку. До следующего сохранения в подтверждении должны остаться две строки.
- Очистите поле. Проверьте, что кнопка Save снова недоступна, а подтверждение показывает сохранённую заметку.
- Повторите на iOS и Android с открытой клавиатурой. Проверьте фокус, выделение и озвучивание подписи поля.

[React Native TextInput](https://reactnative.dev/docs/textinput) · [Компонент Field](/ru/components/field/)
