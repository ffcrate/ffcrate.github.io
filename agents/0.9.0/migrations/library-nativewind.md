# NativeWind → FFCrate

Library · Partial coverage

8,133 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/nativewind/nativewind)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | Component options, Theme, ColorRole |

## Port the feature

Compare the classes you use with FFCrate utilities, and translate the color options as a theme. For platform/media rules, set View based on viewport or host capabilities.

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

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

**Check your changes**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### Interop, Colors and Dark Mode

Replace cssInterop with parameter transfer. Dynamic palettes through roles, limited class tokens can be swapped with a set of options.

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

**Check your changes**

Check the color when switching theme and disabled.

[Example reference](/libraries/theme/)

## Verify the result

Check padding, dark mode, hover/focus, and breakpoints on your mobile host and browser.

## What FFCrate supports

JS runtime NativeWind and automatic conversion of CSS to native props are not compatible with FFCrate.

[FFCrate documentation](/guides/styling/) · [Primary source](https://www.nativewind.dev/docs)
