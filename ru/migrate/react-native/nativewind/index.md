# NativeWind — FFCrate

Библиотека · Частичное покрытие

8 133 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/nativewind/nativewind)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | варианты компонента, Theme, ColorRole |

## Как перенести

Сопоставьте используемые классы с утилитами FFCrate, а цветовые варианты переведите в роли темы. Для platform/media rules задайте View на основе viewport или возможностей хоста.

### Текст по центру с классами

Возьмите центрирование из примера установки NativeWind. Эти утилиты переходят с теми же именами. Перед переносом остальных стилей сверьтесь с [картой совместимости классов Tailwind](/ru/migrate/react-native/tailwind-classes/). [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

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

**Что проверить**

Измените размер родителя и проверьте центрирование текста по обеим осям. Если нужен точный визуальный перенос, сравните гарнитуру, кегль и цвет.

### Interop, цвета и dark mode

Замените cssInterop передачей параметров. Динамические палитры задайте через роли, ограниченные токены классов можно менять набором вариантов.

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

**Что проверить**

Проверьте цвет при переключении темы и disabled.

[Документация к примеру](/ru/libraries/theme/)

## Проверка результата

Сверьте padding, dark mode, hover/focus и breakpoints на мобильном хосте и в браузере.

## Что поддерживается в FFCrate

JS runtime NativeWind и автоматическое преобразование CSS в native props несовместимы с FFCrate.

[Документация FFCrate](/ru/guides/styling/) · [Первоисточник](https://www.nativewind.dev/docs)
