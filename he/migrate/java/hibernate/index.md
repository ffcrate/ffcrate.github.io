# Hibernate ORM - FFCrate

הספרייה צריכה מתאם

6,493 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/hibernate/hibernate-orm)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL schema, DTO ויחסים מפורשים |
| `Lazy proxy, dirty checking, flush` | תמונה משותפת להורדה ועסקאות |

## הסבת התכונה

השאירו את אחסון השרת מאחורי API הישן, עבור הלקוח, בחר DTO ורק את הטבלאות המקומיות הדרושות, לשכתב מחדש בשם שאילתות עם קישורים ועסקאות ברורות.

### Entities, cascades ומערכות יחסים

העבר את המזהה, את ה-Cscade ואת הכללים היתומים בנפרד מ-SQL.Don't use a Industrial Database for Trialייבואs.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**בדיקת השינויים**

בדוק כדי למחוק את הרשומות והשלמות התלויה.

### טעינה Lazy ויחידה של עבודה

עיצוב הדגימה הרצויה עבור המסך מראש, החל את ההקלטה במפורש להתעלם הורדות מיושנות לאחר שינוי המסנן.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

פתח את הנוף עם מערכת היחסים ולבדוק את מספר הבקשות והרלוונטיות.

## בדקו את התוצאה

השוואת מנעול אופטימי, טעינה עצלה, קדמיות, וסנכרון לקוחות במהלך סכסוך.

## במה FFCrate תומך

FFCrate אין מיפוי Hibernate, אוRM אנטנות, או ישיבה מתמשכת.

[תיעוד FFCrate](/he/api/#ffcrate-db) · [מקור ראשוני](https://hibernate.org/orm/documentation/)
