# בדקו חיפוש, ניווט ונגינה

הריצו את הסצנה עם Testkit ובדקו אחר כך את הצליל ואת הקלט מהמקלדת באפליקציה הפועלת.

[בדיקת וסקירה של הספינה](/he/guides/ship/index.md)

## הפעל את בדיקות ההתנהגות {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

הבדיקות מחפשות לפי אמן, שומרות מיקס ובודקות שהשאילתה נשארת כשחוזרים. בדיקה במידות של טלפון מוודאת שאפשר להגיע לנגן. בדיקת הנגינה שולחת תשובת מצב ישנה אחרי החלפת קטע ומוודאת שהקטע החדש נשאר מסומן.

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## השתמש במקלדת {#keyboard}

באפליקציה המלאה, השתמשו ב־Tab וב־Enter כדי להגיע אל `Search tracks`, סננו את הרשימה, פתחו מיקס ושמרו אותו. בחרו `Back` ובדקו שהשאילתה נשארה ושיעד המיקוד הבא גלוי. מתוך `Saved`, עברו עם Tab לכפתורי הנגן. [Testkit](/he/api/#ffcrate-testkit) · [הנחיות WCAG לשימוש במקלדת](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## האזינו במכשיר היעד {#audio}

נגנו את Relay at Dusk באפליקציית המחשב או בתצוגת הדפדפן. בדקו שיש צליל והזמן מתקדם. השהו, ודאו שהצליל נעצר ועברו למיקס הבא. הבדיקה מפעילה את מפענח השמע ואת יציאת השמע של המכשיר לצד הסצנה. [DevTools](/he/libraries/devtools/)
