# Select

ابحث في مجموعات الخيارات واختر عنصرًا أو أكثر عبر عنصر فتح قابل للتخصيص.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/select/) · [مثال على البناء](/playground/embed/components/select/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, options: &[SelectOption]) -> Node {
    let key = cx.action("projects");
    let picker = Select::new(key, cx.action("choose"), "The car", options).multiple(true);
    // All event kinds use the picker's action ID.
    for kind in [ActionKind::Press, ActionKind::Change, ActionKind::ItemPress, ActionKind::Key] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## مثال

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

## الطرائق

- `new` (`(key, action, label, &[SelectOption])`) - Key, action, signature and options available.
- `multiple / searchable` (`bool`) - Multiple entries selection mode and filter field.
- `clearable / counter` (`bool`) - تدقيق قيم ومواجهة مختارة.
- `popup_width / max_list_height` (`f32`) - The width of the panel and the altitude of the list inside it.
- `trigger / search_field / selected_content` (`impl Into<Node>`) - محتويات كل مكان واستبدال زر.
- `render / update` (`SelectState / Action and window commands`- توقعات الحالة وتجهيز الأحداث للمختار.

### خيار واحد أو أكثر

امنح كل `SelectOption` معرّفًا رقميًا ثابتًا. اجمع الخيارات المتجاورة باستخدام `group` وأضف مرادفات إلى `keywords`. فعّل العدّاد لإظهار عدد الخيارات المحدّدة.

### الحالة والأحداث

تحميل `SelectState` باستخدام النافذة و Select مفاتيح. في `Scene::update`، انتقل الحدث والقيادة إلى `Select::update` وحفظ الحالة الجديدة. اقرأ `selected()` لفحص القائمة أو حفظ النموذج.

### زر البحث والخطوط

`trigger` يوفر خصيصًا Pressable ، `search_field` يحدد إدخال الخط الواحد ، و `selected_content` يحل محل محتوى الزر الافتراضي. `SelectOption::content` و `height` يمكن أن تظهر أيقونة ، علامة ، وخط ثانوي.

### الكمبيوتر اللوحي والنتيجة الفارغة

عند تحريك الشرائح، حدد Enter وإغلاق Escape. يتم إغلاق النقاط المغلقة.للبحث الفارغ، يمكنك نقل علامة منفصلة من خلال `empty_content`.

[Rust API](/api/rust/ffcrate/struct.Select.html)
