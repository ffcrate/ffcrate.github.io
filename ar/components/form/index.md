# Form

اجمع الحقول وأرسل قيمها في إجراء إرسال واحد.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/form/) · [مثال على البناء](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## مثال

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

## الطرائق

- `Node::form` (`() → Node`) - عمود دبلوماسي بنموذج HTML.
- `action` (`u64`) - Web form submission identifier.
- `Semantic::Submit` (`Semantic`) - The role of the blue that sends the HTML form.

### إرسال

أدخل حاوية `action` واكتب زر `Semantic::Submit` في نموذج الويب إرسال `ActionKind::Submit`.في Canvas والمشهد الأصلي معالجة `Press` الزر والحقول `Submit` واحد مع نفس سيناريو التخزين.

### بيانات وأخطاء

اكتب خطوط الحقول من `ActionKind::Change` إلى النموذج.عند إرسال، تحقق من النموذج، ونقل الخطأ إلى محدد Field وحفظ النص المقدم.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
