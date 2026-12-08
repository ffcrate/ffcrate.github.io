# flutter_hooks → FFCrate

Bibliothek · Teilabdeckung

3.327 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/rrousselGit/flutter_hooks)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `HookWidget, useState, useMemoized` | `Scope, use_state, use_memo` |
| `useEffect, useTextEditingController` | use_effect, ElementRef und Cleanup |

## Funktion portieren

Verschieben Sie useState/useMemoized/useEffect/useRef wie vorgesehen. AnimationController, ScrollController und Focus Owner werden durch FFCrate-Plattformschnittstellen ersetzt.

### HookWidget, useState und useMemoized

Ersetzen Sie den Anrufauftragsspeicher durch benannte Slots, je nachdem, ob Sie ändernde Eingaben einschalten.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Änderungen überprüfen**

Fügen Sie einen neuen visuellen Knoten hinzu und überprüfen Sie den alten Zustand.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### useEffect, Controller und Entsorgen

Teilen Sie den Eingabecontroller nach Feldwert und imperativen Hostbefehlen, verknüpfen Sie die externe Abonnementbereinigung mit dem Effekt.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den Fokus und kein Abonnement nach dem Verlassen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die Sequenz der Effekte, Bereinigung und Verwendung von ref nach dem Abheben.

## Was FFCrate unterstützt

Es ist nicht kompatibel mit Dart-Hooks und vorgefertigten Controller-Hooks.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://pub.dev/packages/flutter_hooks)
