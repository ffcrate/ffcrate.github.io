# إعادة الملاحة ⁇ FFCrate

المكتبة؛ التغطية الجزئية

24,529 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/react-navigation/react-navigation)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `navigation.push, navigation.goBack` | `NavigationStack::push, NavigationStack::pop` |
| `linking, getStateFromPath, beforeRemove` | DeepLinks, Recognize and Back Policy |
| `BottomTabs, Drawer, nested navigator` | عارضة |

## انقل الوظيفة

تطابق اسم الشاشة ومفتاحها المميز، ووجبات الوجبات الخفيفة ووصلات عميقة، وبحرية الحزمة، وإنقاذ البيانات الخاصة بكل سجل في مسلسل الملاحة.

### Open Details and return

The official lesson uses push to create another Details entry and goBack to return one step. Load a named `NavigationStack` for the current window, then render the active entry. The app supplies the header, platform Back binding and transitions. [React Navigation · Moving between screens](https://reactnavigation.org/docs/navigating/)

```tsx
import { NavigationContainer } from "@react-navigation/native";
import { createNativeStackNavigator } from "@react-navigation/native-stack";
import type { NativeStackScreenProps } from "@react-navigation/native-stack";
import { Button, Text, View } from "react-native";

type Routes = { Home: undefined; Details: undefined };
const Stack = createNativeStackNavigator<Routes>();

function Home({ navigation }: NativeStackScreenProps<Routes, "Home">) {
  return <Button title="Open Details" onPress={() => navigation.push("Details")} />;
}

function Details({ navigation }: NativeStackScreenProps<Routes, "Details">) {
  return <View>
    <Text>Details</Text>
    <Button title="Open Details again" onPress={() => navigation.push("Details")} />
    <Button title="Go back" onPress={() => navigation.goBack()} />
  </View>;
}

export function StackTutorial() {
  return <NavigationContainer>
    <Stack.Navigator>
      <Stack.Screen name="Home" component={Home} />
      <Stack.Screen name="Details" component={Details} />
    </Stack.Navigator>
  </NavigationContainer>;
}
```

`push_details.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn routes(cx: &mut Scope<'_>) -> Node {
    let mut stack = NavigationStack::load(cx.model(), cx.window(), "tutorial", "/");
    let open = on_press(|e| {
        stack.push(e.model, "/details");
    });
    let back = on_press(|e| {
        stack.pop(e.model);
    });
    stack.render(|page| match page.route() {
        "/details" => view! {
            <View class="gap-2">
                <Heading level={1} text="Details"/>
                <Button action={open} label="Open Details again"/>
                <Button action={back} label="Go back"/>
            </View>
        },
        _ => view! { <Button action={open} label="Open Details"/> },
    })
}
```

**التحقّق من التغييرات**

Open Details twice and go back twice. Verify that the first Back reveals the previous Details entry and the second returns home.

### الوصل والحراس والخلف

تطبيق نظام ربط واحد داخلي للتحقق من البارامترات، توضيح سياسة إعادة المعدات من أجل نافذة الموديل و لوحة المفاتيح.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**التحقّق من التغييرات**

تشغيل المدخلات الباردة، ثم العودة مع لوحة المفاتيح مفتوحة.

### الأكياس والدراور والوجبات الخفيفة

حددوا من يملك تاريخ الحساب و عندما يعاد ترتيبه و تجمعوا علامة الدرج مع اللفتة المناسبة و التركيز

`bottom_sheet.rs`

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

**التحقّق من التغييرات**

Switch between two tabs at different depths of the stack.

[مرجع المثال](/ar/components/bottom-sheet/)

## تحقّق من النتيجة

افتحي بطاقة واحدة مرتين وعودي للمسودة أولاً تفقدي السكان الأصليين وربطهم بعد بداية باردة

## ما يدعمه FFCrate

وتتطلب عمليات التحاليل والتصنيفات المحلية، والتحولات التفاعلية، والحزم النظامية تنفيذ وصلات بينية منفصلة.

[توثيق FFCrate](/ar/libraries/routing/) · [المصدر الرئيسي](https://reactnavigation.org/docs/getting-started/)
