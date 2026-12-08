# Vuetify → FFCrate

Библиотека · Частичное покрытие

41 048 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vuetifyjs/vuetify)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `v-container, v-row, v-col, useDisplay` | View, grid, ColorRole и viewport |
| `v-text-field, v-dialog, v-menu` | `Field, Dialog, Popup/Popover` |

## Как перенести

Перекодируйте theme roles и размеры, v-model — в значение и Action, v-data-table — в ffcrate-table. Составные popover и меню пересоберите с Layer и управлением фокусом.

### Сетка, темы и breakpoint

Перенесите spans и breakpoints по рабочей области. Токены вынесите в семантические роли.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Что проверить**

Проверьте переход с одной на две колонки и смену темы.

[Документация к примеру](/ru/libraries/layout/)

### Поля, Dialog и VMenu

Открытие слоя и значение поля задаются состоянием. Сохраните явные labels, disabled и Escape.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Что проверить**

Сравните фокус и закрытие кликом снаружи.

[Документация к примеру](/ru/components/dialog/)

## Проверка результата

Сверьте ошибки поля, keyboard navigation, сортировку и responsive density.

## Что поддерживается в FFCrate

Theme generator и компоненты Material ведут себя по-разному. Снимки нужны для каждого варианта темы.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://vuetifyjs.com/en/)
