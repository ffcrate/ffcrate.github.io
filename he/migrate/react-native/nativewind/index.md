# FFCrate

ארכיון תגיות: Partial Cover

8,133 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/nativewind/nativewind)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | אפשרויות נוספות, Theme, ColorRole |

## הסבת התכונה

השווה את השיעורים שבהם אתה משתמש עם FFCrate כלי רכב, ותרגם את אפשרויות הצבעים כנושא. עבור כללי פלטפורמה / מדיה, להגדיר View בהתבסס על תצוגה או יכולות מארחות.

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/he/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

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

**בדיקת השינויים**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### אינטרפו, צבעים ומצב אפל

החלפת cssinterop עם העברת פרמטרים. לוחיות דינמיות באמצעות תפקידים, אסימוני כיתות מוגבלים ניתן להחליף עם קבוצה של אפשרויות.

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

**בדיקת השינויים**

לבדוק את הצבע בעת החלפת ערכת נושא ונכה.

[תיעוד הדוגמה](/he/libraries/theme/)

## בדקו את התוצאה

בדוק ⁇ , מצב אפל, מרחף / פוקוס, ו breakpoints על המארח הנייד שלך ודפדפן.

## במה FFCrate תומך

JS Runtime NativeWind וההמרות האוטומטית של CSS ל- Native props אינם תואמים עם FFCrate.

[תיעוד FFCrate](/he/guides/styling/) · [מקור ראשוני](https://www.nativewind.dev/docs)
