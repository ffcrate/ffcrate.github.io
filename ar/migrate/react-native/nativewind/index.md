# NativeWind ⁇ FFCrate

المكتبة؛ التغطية الجزئية

"133 8 نجوم "جيت هوب في 2026-1204 [مصدر المؤشر](https://github.com/nativewind/nativewind)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | خيارات المكونات، الموضوع، كولورو |

## انقل الوظيفة

مقارنة بين الفصول التي تستخدمها FFCrate المرافق وترجمة خيارات الألوان كموضوع، بالنسبة لقواعد المنبر/الوسائط، وضع فيو على أساس المناظر أو القدرات المضيفة.

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/ar/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

```tsx
import { Text, View } from "react-native";

export function StatusScreen() {
  return (
    <View className="flex flex-1 items-center justify-center bg-white">
      <Text className="text-xl font-bold text-blue-500">Ready to ship</Text>
    </View>
  );
}
```

`centered_label.rs`

```rust
use ffcrate::{Node, view};

fn centered_label() -> Node {
    view! {
        <View class="flex flex-1 items-center justify-center bg-white">
            <Text class="text-xl font-bold text-blue-500" text="Ready to ship"/>
        </View>
    }
}
```

**التحقّق من التغييرات**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### Interop, Colors and Dark Mode

يستعاض عن نظام &quot; cssInterop &quot; بنقل البارامترات.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

تحقق من اللون عند تغيير الموضوع و معاق

[مرجع المثال](/ar/libraries/theme/)

## تحقّق من النتيجة

تحقق من الرصيف، والوضع المظلم، والهواء/الركاز، ونقاط الانفصال على مضيفكم المتنقل والمصفوفين.

## ما يدعمه FFCrate

JS runtime NativeWind and automatic conversion of CSS to native props are not compatible with FFCrate.

[توثيق FFCrate](/ar/guides/styling/) · [المصدر الرئيسي](https://www.nativewind.dev/docs)
