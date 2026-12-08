# 样式和主题

用经过检查的工具类设置间距和颜色，通过 Rust 属性传入宽度或选中状态等值。

## 查看计数器示例 {#counter}

下面的计数器接收当前计数和操作 ID。用工具类控制间距和主题色，把格式化后的计数和操作 ID 放进花括号，由 Rust 提供其值。[试用计数器](/playground/counter/)

```rust counter.rs
use ffcrate::{Node, view};

fn counter_view(count: u32, increment: u64) -> Node {
    let label = format!("Count {count}");
    view! {
        <View class="p-6 gap-4 bg-canvas">
            <Text class="text-2xl text-primary">{label}</Text>
            <Pressable class="p-3 bg-accent rounded-lg" action={increment}>
                <Text class="text-on-accent">Increment</Text>
            </Pressable>
        </View>
    }
}
```

Put plain text between `Text` 或 减 减 `Heading` tags. Insert a value with `<Text>{label}</Text>`. Use a quoted Rust string in braces for characters such as emoji or the typographic ellipsis.

Inside a `View`, insert an optional node with `{child}` or a list or iterator with `{rows}`使用时 `{if error { <Text>Try again</Text> }}` for a conditional child. Interactive tags use their `action` as the key when you omit `key`. Give each control its own key when several controls share an action. If a class and a prop set the same property, the explicit prop wins.

使用( U) `sm:` 财务报告和已审计财务报表 `md:` for viewport thresholds. Mark a parent with `@container` and use `@sm:` on its children for a width threshold inside the parent. See the [Tailwind utility map](/zh-hans/migrate/react-native/tailwind-classes/) for supported classes and host differences.

## 排列一行或一列 {#layout}

Night Signal 在宽窗口中使用等宽三列，在手机上使用封面和标题并排的行。给容器设置间距，让子节点之间留出相等的空隙。[艺术和布局课](/zh-hans/guides/start/components/)

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

在 `View` 上通过属性或工具类设置方向、交叉轴对齐、换行和初始尺寸。根据宽度切换布局时，在作出布局选择的位置读取视口。[视图和布局](/zh-hans/libraries/layout/) · [视图端口钩子](/zh-hans/libraries/hooks/#hook-window) · [CSS Flexbox 轴向](https://www.w3.org/TR/css-flexbox-1/#box-model)

## 给颜色一个角色 {#theme}

需要随主题变化的颜色，使用 `ColorRole`。给面板和页面背景分配不同的角色，次要状态使用弱化文本色。某个图表系列需要在两种主题下保持同色时，指定固定颜色。[主题](/zh-hans/libraries/theme/) · [Palette](/zh-hans/components/palette/)

## 应用变体 {#variants}

根据模型选择选中或禁用样式。Night Signal 改变当前氛围按钮的填充色，还会向辅助技术报告选中状态。字段出错时，除了改变外观，还应显示错误消息。[自定义可按键](/zh-hans/guides/start/actions/)

## 在边界测试 {#check}

在窄窗口中试一个较长的标题。检查两种主题下文字是否换行、焦点是否可见、触摸区域是否好用。对于动画过渡，试着在中途更改终点，再启用减少动态效果设置复测。[动画](/zh-hans/libraries/animation/)
