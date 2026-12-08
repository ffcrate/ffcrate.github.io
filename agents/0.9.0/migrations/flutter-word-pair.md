# Generate the next word pair

Port the Next button and name card from the first Flutter codelab. Inject the generator so both screens can use the same test pairs.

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

Store the current pair in a hook and ask the supplied generator for a new value on press. The original codelab uses a random generator and later shares favorites between screens. When moving the favorites step, keep them in a common model keyed by the pair.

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

## Verification {#verify}

- Use a deterministic generator. Check that each press produces exactly one next pair and a layout change keeps the current pair.

[Google Codelabs · Your first Flutter app](https://codelabs.developers.google.com/codelabs/flutter-codelab-first)
