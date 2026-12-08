# Следующая пара слов

Перенесите карточку имени и кнопку Next из первого урока Flutter. Передайте генератор снаружи, чтобы обе версии могли использовать одни и те же тестовые пары.

## Flutter {#upstream}

```dart word_pair.dart
import 'package:flutter/material.dart';

class WordPairCard extends StatefulWidget {
  const WordPairCard({super.key, required this.initial, required this.nextPair});

  final String initial;
  final String Function() nextPair;

  @override
  State<WordPairCard> createState() => _WordPairCardState();
}

class _WordPairCardState extends State<WordPairCard> {
  late String name = widget.initial;

  @override
  Widget build(BuildContext context) {
    return Column(children: [
      Card(child: Padding(padding: const EdgeInsets.all(16), child: Text(name))),
      FilledButton(
        onPressed: () => setState(() => name = widget.nextPair()),
        child: const Text('Next'),
      ),
    ]);
  }
}
```

## FFCrate {#ffcrate}

Храните текущую пару в хуке и вызывайте переданный генератор по нажатию. Исходный урок генерирует случайные пары, а в следующих шагах добавляет общее избранное для нескольких экранов. Для переноса избранного храните пары по ключу в общей модели.

```rust word_pair.rs
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn word_pair(cx: &mut Scope<'_>, initial: &str, next_pair: impl Fn() -> String) -> Node {
    let name = use_state(|| initial.to_owned());
    let next = on_press(|e| name.set(e, next_pair()));
    view! {
        <View class="items-center gap-3">
            <Text class="rounded-lg p-4 bg-accent text-on-accent text-xl"
                  text={name.get()}/>
            <Button action={next} label="Next"/>
        </View>
    }
}
```

## Проверка {#verify}

- Возьмите генератор с заранее заданной последовательностью. Проверьте, что каждое нажатие выдаёт ровно одну следующую пару, а изменение размеров не сбрасывает текущую.

[Google Codelabs · Your first Flutter app](https://codelabs.developers.google.com/codelabs/flutter-codelab-first)
