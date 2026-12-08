# Фильтрация списка

Повторите упражнение из руководства Vue по спискам. Передайте задачи, отфильтруйте выполненные и сохраните ключи строк.

## Vue {#upstream}

```vue CompletedTasks.vue
<script setup lang="ts">
import { computed } from "vue";

type Task = [id: number, label: string, done: boolean];
const props = defineProps<{ tasks: Task[] }>();
const completed = computed(() => props.tasks.filter(([, , done]) => done));
</script>

<template>
  <ul>
    <li v-for="[id, label] in completed" :key="id">{{ label }}</li>
  </ul>
</template>
```

## FFCrate {#ffcrate}

Вычислите подмножество при построении дерева из текущих входных данных. Для дорогого вычисления используйте `use_memo` с ревизией списка в зависимостях.

```rust filtered_rows.rs
use ffcrate::{Node, view};

type Task<'a> = (u64, &'a str, bool);

fn completed_tasks(tasks: &[Task<'_>]) -> Node {
    let rows = tasks
        .iter()
        .filter(|(_, _, done)| *done)
        .map(|&(id, label, _)| view! { <Text key={id} text={label}/> });
    view! { <View>{rows}</View> }
}
```

## Проверка {#verify}

- Отметьте задачу выполненной и обновите представление. Добавьте ещё одну задачу с таким же названием и проверьте, что ключи строк различаются.

[Vue · Displaying Filtered/Sorted Results](https://vuejs.org/guide/essentials/list.html#displaying-filtered-sorted-results)
