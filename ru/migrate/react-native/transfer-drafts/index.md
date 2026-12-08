# Импорт черновиков из AsyncStorage

Сохраните черновики заказов при обновлении приложения. При повторном импорте оставьте правки, сделанные в FFCrate.

## Прочитайте данные исходного приложения {#react-native}

Выгружайте данные через экземпляр AsyncStorage из установленной версии. В этом приложении по ключу `order-draft:<id>` хранится обычный текст. Передайте положительные ID заказов текущего аккаунта. Пустая строка считается сохранённым черновиком.

```tsx exportDrafts.ts
import AsyncStorage from "@react-native-async-storage/async-storage";

const prefix = "order-draft:";

export async function exportDrafts(orderIds: number[]) {
  const entries = await AsyncStorage.multiGet(orderIds.map((id) => prefix + id));
  const drafts = entries.flatMap(([key, body]) =>
    body === null ? [] : [{ orderId: Number(key.slice(prefix.length)), body }],
  );
  return { version: 1, drafts };
}
```

## Импортируйте данные в FFCrate {#ffcrate}

Включите фичу `db` и откройте нативную базу текущего аккаунта. Передайте выгрузку файлом или через мост хоста. До вызова импорта разберите формат версии 1 на пары ID заказа и текста.

Запишите пакет одной транзакцией. Сохраните черновики, которые уже есть в FFCrate. Оставьте исходную выгрузку до проверки импорта и перезапуска.

```rust react_native_drafts.rs
use ffcrate::db::{Connection, Error, Migration, Param};

fn import_drafts(db: &mut Connection, drafts: &[(i64, &str)]) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE drafts (
            order_id INTEGER PRIMARY KEY CHECK (order_id > 0),
            body TEXT NOT NULL
        );",
    }])?;
    db.transaction(|db| {
        for &(id, body) in drafts {
            db.execute(
                "INSERT INTO drafts (order_id, body) VALUES (?1, ?2)
                 ON CONFLICT(order_id) DO NOTHING",
                &[Param::Integer(id), Param::Text(body)],
            )?;
        }
        Ok(())
    })
}
```

## Проверьте обновление и повторный импорт {#verify}

- В старой сборке сохраните многострочный и пустой черновики. Установите поверх неё новую сборку с прежним идентификатором и совместимой подписью. Убедитесь, что оба черновика доступны после перезапуска.
- Измените черновик заказа 42 в FFCrate и снова импортируйте старую выгрузку. Правка сохранится.
- Добавьте в пакет недопустимый ID заказа. Операция завершится ошибкой, а база останется в прежнем состоянии.

[Использование AsyncStorage](https://github.com/react-native-async-storage/async-storage/blob/main/docs/api/usage.md) · [Хранение данных в FFCrate](/ru/libraries/storage-options/#ffcrate-db)
