# Render a grouped contact list

Both implementations receive the same sections and render an accessible heading followed by its contacts in one scroll view.

## Input {#input}

Both versions use the same named fields. Give Dispatch (ID 1) the contacts Sam (11) and Lee (12), and give Returns (ID 2) a different Sam (21).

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

## Verificación {#verify}

- Pass the same two sections to both versions. Move Lee above Sam and verify that both rows retain their IDs.
- Scroll across a section boundary and check heading announcements with a screen reader.
- For a source app that depends on SectionList virtualization or sticky headers, carry those requirements into a separate list migration.

[React Native · Using List Views](https://reactnative.dev/docs/using-a-listview) · [FFCrate VirtualRows](/es/components/virtual-rows/)
