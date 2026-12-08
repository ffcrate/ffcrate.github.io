# 本地窗口 FFCrate

· 部分报道

8,133 GitHub 星等为2026-12-04. [指标来源](https://github.com/nativewind/nativewind) 星等为1等.

## API 对照

| 在原草案中 | 在 FFCrate 中 |
| --- | --- |
| `className, flex, text-xl` | `class, view!` |
| `cssInterop, vars, dark:` | 组件选项、主题、 色彩乐 |

## 移植步骤

比较您使用的类和 FFCrate 工具, 并将颜色选项翻译为主题。 对于平台/ 媒体规则, 请根据视图或主机能力设置视图 。

### Center a styled label

Try the centered layout from the NativeWind installation guide. This set of utilities carries over with the same spelling. Check the [Tailwind class compatibility map](/zh-hans/migrate/react-native/tailwind-classes/) before porting other styles. [NativeWind · Installation](https://www.nativewind.dev/docs/getting-started/installation)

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

**检查修改**

Resize the parent and check that the label remains centered on both axes. Compare the rendered type and color if the app requires pixel parity.

### 插件、 颜色和暗模式

将 cssInterop 替换为参数传输 。 动态调色板通过角色, 有限的类符号可以被一组选项互换 。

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

**检查修改**

切换主题并禁用时检查颜色.

[示例参考](/zh-hans/libraries/theme/)

## 验证结果

检查您的移动主机和浏览器上的粘贴、 暗模式、 悬浮/ 聚焦和断点 。

## FFCrate 支持的功能

JS运行时的土著Wind和CSS自动转换为本土道具与FFCrate不兼容.

[FFCrate 文档](/zh-hans/guides/styling/) · [主要来源](https://www.nativewind.dev/docs)
