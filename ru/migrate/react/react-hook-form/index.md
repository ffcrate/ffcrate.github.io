# Форма React Hook FFCrate

Библиотека · Частичное покрытие

44 933 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/react-hook-form/react-hook-form)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | Field, ActionKind::Change, модель формы |
| `resolver, formState.errors, handleSubmit` | Rust-проверка и возврат ошибок в поля |
| `useFieldArray, setFocus` | стабильный key строки, ElementRef |

## Как перенести

Сопоставьте поля с Field/Input и состоянием формы. Перенесите dirty/touched, синхронные и асинхронные ошибки, а для списка назначьте ключи по ID строк.

### Регистрация и управляемые поля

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

**Что проверить**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### Правила, resolver и ошибки

Разведите синхронные ошибки, удалённую проверку и реакцию на submit. При асинхронном ответе сверяйте версию черновика.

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

**Что проверить**

Запустите две проверки подряд. Устаревший ответ не должен пометить новое значение.

[Документация к примеру](/ru/components/form/)

### Массивы полей и фокус

Выберите идентичность строки, отличную от её позиции. Храните её значение и ошибки вместе с ключом, фокус применяйте после построения.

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

**Что проверить**

Удалите первую строку и проверьте последующие ошибки и фокус.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Отправьте пустые значения, удалите среднюю строку массива и проверьте устаревший ответ async-валидации.

## Что поддерживается в FFCrate

Контролы и семантика готовы. Движок схем, вложённых полей и автоматическое сопоставление ошибок потребуют собственного кода.

[Документация FFCrate](/ru/components/form/) · [Первоисточник](https://react-hook-form.com/)
