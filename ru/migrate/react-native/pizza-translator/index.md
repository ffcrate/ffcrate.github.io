# Переводчик на лету

Перенесите переводчик из урока React Native о вводе текста. Он заменяет слова на 🍕 и сохраняет пробелы.

## React Native {#upstream}

```tsx Pizza.tsx
import { useState } from "react";
import { Text, TextInput, View } from "react-native";

export function Pizza() {
  const [phrase, setPhrase] = useState("");
  const translation = phrase.split(" ").map(word => word ? "🍕" : "").join(" ");

  return (
    <View>
      <Text>Phrase</Text>
      <TextInput accessibilityLabel="Phrase" value={phrase} onChangeText={setPhrase} />
      <Text>{translation}</Text>
    </View>
  );
}
```

## FFCrate {#ffcrate}

Храните только введённую фразу. Перевод вычисляется при отрисовке. `Field` добавляет подпись и при вводе отправляет `ActionKind::Change`.

```rust pizza_translator.rs
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn pizza_translator(cx: &mut Scope<'_>) -> Node {
    let phrase = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        phrase.set(e, e.action.value.clone())
    });
    let pizza = phrase
        .get()
        .split(' ')
        .map(|word| if word.is_empty() { "" } else { "🍕" });
    view! {
        <View>
            <Field action={edit} label="Phrase" value={phrase.get()}/>
            <Text text={pizza.collect::<Vec<_>>().join(" ")}/>
        </View>
    }
}
```

## Проверка {#verify}

- Наберите два слова через два пробела. В результате должны быть два эмодзи с двумя пробелами между ними.
- Очистите поле, затем проверьте вставку и IME на каждой мобильной платформе. Перевод обновляется после подтверждения ввода.

[React Native · Handling Text Input](https://reactnative.dev/docs/handling-text-input) · [Компонент Field](/ru/components/field/)
