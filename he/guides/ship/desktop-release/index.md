# בנו גרסה להפצה במחשב

בנו את Night Signal עם התמונות וקטעי השמע, ואז בדקו את התלויות של יעד ההפצה.

[בדיקת וסקירה של הספינה](/he/guides/ship/index.md)

## לבנות ולהשקה {#build}

```sh
cargo build --locked --offline --release -p ffcrate-night-signal --no-default-features --features desktop --bin night-signal
```

הריצו `target/release/night-signal` ב־macOS או `target\release\night-signal.exe` ב־Windows. ללא ארגומנטים תיפתח האפליקציה המלאה. התמונות והשמע כלולים בקובץ ההפעלה, שמחלץ אותם לתיקייה זמנית עבור ממשקי המדיה של המערכת. יציאה רגילה מוחקת את התיקייה.

## בדקו את תלויות ההפצה {#graph}

```sh
cargo tree --locked --offline -p ffcrate-night-signal --no-default-features --features desktop -e normal,build
```

כל התלויות הרגילות ותלויות הבנייה אמורות להגיע מחבילות בסביבת העבודה. Testkit הוא תלות פיתוח. העבירו `--target` עם יעד ההתקנה. [עצי התלויות של Cargo](https://doc.rust-lang.org/cargo/commands/cargo-tree.html)

## הכינו את החבילה להפצה {#package}

בדקו קודם את קובץ ההפעלה המקומי. לאחר מכן קבעו מזהה חבילה יציב, בחרו מתקין או חבילה ניידת וחתמו על הקובץ להפצה. במחשב נקי בדקו התקנה, נגינה, יציאה ועדכון. [שוחרר ו- OTA](/he/guides/delivery/) · [אריזה](/he/libraries/pack/)
