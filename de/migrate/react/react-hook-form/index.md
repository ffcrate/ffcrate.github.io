# React Hook Form → FFCrate

Bibliothek · Teilabdeckung

44.933 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/react-hook-form/react-hook-form)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | Feld, ActionKind:::Change, Formularmodell |
| `resolver, formState.errors, handleSubmit` | Rust -Prüfung und Rückgabe von Fehlern in den Feldern |
| `useFieldArray, setFocus` | Stable Key Line, ElementRef |

## Funktion portieren

Felder mit Feld/Eingabe und Formularzustand abgleichen, schmutzige/berührte, synchrone und asynchrone Fehler verschieben und Zeichenfolgen-ID-Schlüssel der Liste zuweisen.

### Registrierung und verwaltete Felder

Pass the same save callback. Both fields accept a positive decimal integer and enable Save only when the value is valid.

```tsx
import { useForm } from "react-hook-form";

export function Quantity({ save }: { save: (value: number) => void }) {
  const form = useForm<{ draft: string }>({ mode: "onChange", defaultValues: { draft: "" } });
  const valid = (draft: string) => /^\+?\d+$/.test(draft) && +draft > 0 && +draft <= 4_294_967_295;
  return <>
    <label>Quantity <input {...form.register("draft", { validate: valid })} /></label>
    <button disabled={!form.formState.isValid} onClick={form.handleSubmit(values => save(+values.draft))}>
      Save
    </button>
  </>;
}
```

`quantity_submit.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};
#[component]
fn quantity_form(cx: &mut Scope<'_>, save: impl Fn(u32)) -> Node {
    let draft = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let value = draft.get().parse::<u32>().ok().filter(|value| *value > 0);
    let submit = on_press(|_| value.into_iter().for_each(save));
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft.get()}/>
            <Button action={submit} label="Save" enabled={value.is_some()}/>
        </View>
    }
}
```

**Änderungen überprüfen**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### Regeln, Resolver und Fehler

Synchrone Fehler, Fernvalidierung und Reaktion auf Übermittlung auflösen; bei asynchroner Übertragung den Entwurf überprüfen.

`form.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Führen Sie zwei Prüfungen hintereinander aus. Eine veraltete Antwort sollte keinen neuen Wert markieren.

[Referenz zum Beispiel](/de/components/form/)

### Feldfelder und Fokus

Wählen Sie die Identität der Linie, die sich von ihrer Position unterscheidet. Speichern Sie ihren Wert und ihre Fehler zusammen mit dem Schlüssel, wenden Sie den Fokus nach der Konstruktion an.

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

Entfernen Sie die erste Zeile und prüfen Sie auf nachfolgende Fehler und Fokus.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Senden Sie leere Werte, löschen Sie die mittlere Zeile des Arrays und suchen Sie nach einer veralteten Antwort zur async-Validierung.

## Was FFCrate unterstützt

Steuerungen und Semantik sind bereit, Schaltungs-Engine, verschachtelte Felder und automatische Fehler-Mapping benötigen einen eigenen Code.

[FFCrate-Dokumentation](/de/components/form/) · [Primärquelle](https://react-hook-form.com/)
