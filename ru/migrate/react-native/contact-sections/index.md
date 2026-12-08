# Список контактов с секциями

Обе версии получают одни и те же секции. Каждая выводит доступный заголовок и строки контактов в общей области прокрутки.

## Input {#input}

В обеих версиях используются одинаковые поля. Добавьте в Dispatch (ID 1) контакты Sam (11) и Lee (12), а в Returns (ID 2) другого Sam (21).

## React Native {#upstream}

```tsx Contacts.tsx
import { ScrollView, Text, View } from "react-native";

interface Contact {
  id: number;
  name: string;
}

interface Section {
  id: number;
  title: string;
  contacts: Contact[];
}

export function Contacts({ sections }: { sections: Section[] }) {
  return (
    <ScrollView style={{ flex: 1 }}>
      {sections.map(section => (
        <View key={section.id}>
          <Text accessibilityRole="header">{section.title}</Text>
          {section.contacts.map(contact => (
            <Text key={contact.id}>{contact.name}</Text>
          ))}
        </View>
      ))}
    </ScrollView>
  );
}
```

## FFCrate {#ffcrate}

```rust contact_sections.rs
use ffcrate::{Node, view};

struct Contact {
    id: u64,
    name: String,
}

struct Section {
    id: u64,
    title: String,
    contacts: Vec<Contact>,
}

fn contacts(sections: &[Section]) -> Node {
    view! {
        <ScrollView class="flex-1">
            {sections.iter().map(|section| view! {
                <View key={section.id}>
                    <Heading level={2}>{section.title}</Heading>
                    {section.contacts.iter().map(|contact| view! {
                        <Text key={contact.id}>{contact.name}</Text>
                    })}
                </View>
            })}
        </ScrollView>
    }
}
```

## Проверка {#verify}

- Передайте обеим версиям две одинаковые секции. Переместите Lee выше Sam и проверьте, что ID обеих строк сохранились.
- Прокрутите список через границу секций и проверьте, как скринридер озвучивает заголовки.
- Если исходный экран использует виртуализацию SectionList или закреплённые заголовки, проверьте их отдельно при переносе списка.

[React Native · Using List Views](https://reactnative.dev/docs/using-a-listview) · [Компонент VirtualRows](/ru/components/virtual-rows/)
