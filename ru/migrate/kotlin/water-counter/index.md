# Счётчик выпитой воды

Перенесите счётчик из урока State in Jetpack Compose. Проверьте показ текста, блокировку кнопки и восстановление после поворота.

## Jetpack Compose {#upstream}

```kotlin WaterCounter.kt
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.runtime.saveable.rememberSaveable

@Composable
fun WaterCounter() {
    var glasses by rememberSaveable { mutableIntStateOf(0) }
    Column {
        if (glasses > 0) Text("$glasses glasses")
        Button(onClick = { glasses++ }, enabled = glasses < 10) {
            Text("Add glass")
        }
    }
}
```

## FFCrate {#ffcrate}

Хук хранит счётчик, а `State::update` читает актуальное значение при обработке действия. Если состояние нужно родителю, передавайте дочерней функции число и ID действия.

Счётчик хранится в модели сцены. Для восстановления после пересоздания Activity или процесса восстановите модель либо храните число в данных приложения. Проверьте сценарии, которые поддерживает ваше приложение.

```rust water_counter.rs
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn water_counter(cx: &mut Scope<'_>) -> Node {
    let glasses = use_state(|| 0u32);
    let add = on_press(|e| glasses.update(e, |count| (count + 1).min(10)));
    let count = *glasses.get();
    view! {
        <View class="gap-3">
            {if count > 0 { <Text text={format!("{count} glasses")}/> }}
            <Button action={add} enabled={count < 10} label="Add glass"/>
        </View>
    }
}
```

## Проверка {#verify}

- Начните с нуля, быстро добавьте два стакана и дойдите до десяти. На десяти кнопка должна стать недоступной.
- Поверните устройство с ненулевым счётчиком. Если перенос включает восстановление, повторите проверку с пересозданием Activity.

[Android Developers · State in Jetpack Compose](https://developer.android.com/codelabs/jetpack-compose-state)
