# FFCrate 0.9.0

## Develop with the local FFCrate agent

ويستخدم مركز مراقبة الممتلكات في بيتون 3-9 أو بعد ذلك، والمكتبة الموحدة، ويتوفر جسر التطبيقات المحلية في ديباغ، ويستفيد من سمة كارغو `agent`، ويستخدم خادم برنامج المقارنات المتعددة الكلور جهازاً استديوياً، ويستمع جسور التطبيق إلى حلقة التردّد ويقبل الدورة التي أنشئت عندما تبدأ هيئة الجمارك في تطبيقه، ولا يوجد جسر لإطلاق المواد.

### بدء مشروع مع شركة Storybook

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

The generated project builds the app and Storybook as separate executables. Both share the same JSX screens and Rust state. Follow the generated counter for the short hook forms in `#[component]`. Nest children in `view!` and keep fixed styles in literal classes. Pass `--no-storybook` when the app owner has chosen to skip Storybook. An existing project can remove `storybook` من سمات الكارجو الخاسر لتعطيل التخلف Storybook البناء.

### إطلاق هدف تطهير

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

الاستخدام `launch windows` من أجل التنفيذ المبنية على Windows بنفس المميزة في تطبيقك المحلي اتصل `Application::agent_from_launcher()` خلفك `#[cfg(all(debug_assertions, feature = "agent"))]` و وضع تطبيقك `agent` السمة إلى `ffcrate/agent`قبول الإطلاق المتنقل `--app-id` ومؤهلة بالكامل Android `--activity`. Android الإطلاق يحتاج إلى تنبيه قابل للتلف لذا `adb run-as` يمكن أن يسلم التوكيد إلى التطبيق.

على الشبكة العالمية، استخدام `FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh`فتح الخدمة المحلية Storybook في صورة كروميوم منفصلة مع ثغرة DevTools الميناء، ثم تشغيل `launch web --device PORT --artifact URL`- استخدامات المكيف Node.js 22 أو لاحقاً، تستخدم الأهداف الأصلية FFCrate شجرات ساكنة ومدخلات مضيفة مكيف الشبكة يستخدم مدخل كروميوم و بروتوكول المدخلات

### Connect and inspect

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

الاستخدام `config claude`, `config cursor` أو `config vscode` لتشكيل (جوسون) `tools` يطبع كيميائيات المدخلات لـ CLI و MCP. `sessions` قوائم حفظ الدورات، ويتفاوض الخادم بشأن برنامج MCP 2026-07-28، والتنقيحات المصاحبة للمصافحة.

استخدموا أجهزة الانتقاء السيمانية `role`, `name` أو خيط فاضح `id`تستخدم الأطر الوطنية إحداثيات النافذة المنطقية، وتشمل عمليات التفتيش على الشبكة عناصر أدنى من العنوان مع `presented: false`(ب) تمزّق على شبكة الإنترنت إلى الهدف وتفحص أي عنصر سيتلقى المؤشر، وتفتيش ضوابط العودة، والتركيز، وضبط لوحة المفاتيح المقيسة، والهويات المكوّنة، ومفتوحات الخطاف المطبعية، وإدخال التغييرات، ومعدلات الاسترجاع في الخيوط، ومواقع المصادر. `ffcrate_edit_hook` يطبق نظام تحرير نوعي من خلال DevTools رمز الخطاف. `ffcrate_reload` وتفيد التقارير بأنه تم تطبيق نموذج مسرحي للسكان الأصليين، وتعيد قيادة الشبكة تحميل الوثيقة.

المفتش المحلي والمفتش على الشبكة يمكن أن ينسخوا سياق مكون منتقى بما في ذلك مصدره وقيم الخطاف وطريقه الحالي وخطاباته الأخيرة `ffcrate_element_context`. `ffcrate_preview` يفتح قصة من الفهرس المركب ويعيد صورة وشجرة صاعدة بعد ظهور القصة

الإختيار **Inspect** في موقع (ديبغ) على شبكة (كانفاس) **ديف menu ⁇ Open DevTools** في الطلب: اختيار وجهة نظر أو عنصر أساسي لتجربة خلفية، أو لون نصي، أو نطاق، أو تمهيد، أو ثغرة، أو حجم أو قذارة، وتطبيقها في قسم التلميح، واستخدام مظهر إعادة تحديد الهوية لاستعادة القيم من موقع الحادث، والتجاوز يعود إلى نافذة وطريق الغوغاء الحاليين، ويطبقه المفتش قبل أن يقوم الصانع بضبط الشجرة.

### :: جمع أدلة متكررة

`ffcrate_test` يقرأ سيناريو من مكان العمل، ويفتح نموذج &quot; الشات &quot; القصّة، ويدقق في التركيز والأطر حول لوحة مفاتيح البرامجيات الحقيقية، وأنواع عدة خطوط، ويرسل المشروع، ويلتقط طلقات الشاشة وملف لتعقب الكروم. `target/ffcrate-agent/artifacts/`. `counter` إن السيناريو المركب الأولي للسلسلة هو سيناريو أقصر بالنسبة للسكان الأصليين أو الشبكة، ويفترض عملية جديدة، إذ أن إعادة تنظيم دورة برسالة متطابقة قائمة يمكن أن تؤدي إلى اختيار غامض.

(ج) استخدام تقارير `ffcrate_evaluate` بشأن تقارير سيناريوهات متعددة في حالات الفشل الجماعي والزمن المتقارب حسب المنهاج والقصة، وإصدار تقارير `baseline` لمقارنة الركضات مع مختلف تعليمات أو أدوات العوامل، والحفاظ على السيناريو، والهدف، والبدء في نفس الاتجاه، واستخدام `ffcrate_trace_summary` للوساطة على مستوى المرحلة، و p95، والحد الأقصى للمدة، والارتداد، والذاكرة، ومواجهة.

(ب) استخدام الـ (`ffcrate_accessibility`) للعثور على الأسماء الميسورة، وازدواجية تحديد الهوية السيمانية، والتركيز غير الصحيح، وتوضع علامات على المناطق الصغيرة المضربة للاستعراض اليدوي، وتتحقق من أمر قراءة الشاشة والتفاعل بشأن نظام التشغيل المستهدف عند قبول التغيير.

### المؤلف والبناء والتشخيص

- `ffcrate_catalog` يفتش القصص API عناصر ومكتبات وأدلة. `ffcrate_docs` يُقرأ `ffcrate_tokens` يُظهرُ القيمَ المواضيعيةَ SDK استخدامات `scripts/build-docs.sh` والاحتفاظ بالمولدات `agents/<version>/` دليل لكل منشور SDKالاستخدام `--project PATH` لكشف الطلب SDK أو `--version VERSION --docs PATH` لرسم فهرس محفوظات
- `ffcrate_scaffold` البصمات JSX الشاشة أو القصة أو الشكل `ffcrate_map_design` ويقرأ وثيقة فيغما المحلية والبيانات المتغيرة بالإضافة إلى رسم خرائط واضحة. JSX النظرة والهوية تتطلب رسم الخرائط يدوياً.
- `ffcrate_check` Returns compilationr diagnostics and a local log. `ffcrate_migrations` extracts deprecations from the actual SDK. `ffcrate_release_dependencies` checks the locked normal and build graph.
- :: حجم تقارير `ffcrate_build_artifact` و SHA-256 لبناء أو توقيع أحدث القطع الأثرية. ويجمع `ffcrate_verify` بين اختبارات الرزمة، والتحقق من التبعية، والثبات الأثرية، والأدلة على السيناريوهات.
- `ffcrate_crash_report` تقبل آبل `.ips` تقارير Android القبور الأصلية ولعب الفلاحين `reportText`"حدث دخول يا "جون FFCrate"تصدير الإطار المحلي" "التكافل يستخدم هوية البناء وملف رمزي محلي متحقق منه" "عمليات "جافا"/سويفت" بدون عناوين محلية" "وعمليات دعم البائعين لا تزال خارج هذه القيادة"
- `ffcrate_skills` يكتشف وصفات مكان العمل أو يقرأ حزمة أعلن صراحة `[package.metadata.ffcrate]` `skills`

### Hook keys in generated code

Use the short forms in examples for readers. When editing app code, preserve any existing explicit key. Use the named `cx` methods in helpers without `#[component]` and where a key is part of the component's contract. Derive keys for repeated calls in one scope from stable item IDs.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

`use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` و `use_viewport` have no slot-name parameter. `on_worklet` takes the existing worklet handle. See short and named examples in the [hook reference](/ar/libraries/hooks/#api).

### التصميم المحلي والإفراج

تمرير مفتاح عنصر فيغما أو تحديد الهوية كمفتاح في `components`التحكم المجهز يحتاج إلى تحديد هوية عمل `tokens` لتحديد هوية متغيرة أو اسم أو مفتاح FFCrate تقارير وحدة مكافحة الإرهاب لا يمكنها أن تستنتج، رسم حد أدنى لرسم الخرائط يبدو كذلك

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

ملفات رمزية المحفوظات إلى جانب الإفراج وتسجيل الصنف الواحد SHA-256 باستخدام `ffcrate_build_artifact`-المحفوظات التي تملكها (الشيوعيون) `schema: 1` و(أ) `builds` تم تحويلها بواسطة بطاقة تعريفية `path`, `sha256` و `format` (`macho`, `elf`, `pe`() يمكن أيضاً وضع قيود على ماك - أو. `arch`نقطة `path` في ملف دي إس إم دي أ. آر إف، غير مقصود ELF، أو صورة PE مع بيانات ديباغ المقابلة لها. `xcrun atos`ELF and PE use an installed `llvm-symbolizer`لا يوجد تطابق في البناء يبقى بدون حل

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### المراجع

Next.js (ب) تقديم المراجع المتعلقة بالوثائق المطابقة للنسخة؛ Storybook ويوفر الدليل المرجعي للتفاعل فيما بين العناصر. [Next.js AI tooling](https://nextjs.org/docs/app/guides/ai-agents), [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server).

(سلينت) و(فلاتر) يُظهران كيف يُفصلان عن اختبارات الدمج السريع FFCrate السيناريو يُمارسُ تطبيقَ التشغيلَ مَع لوحةِ مفاتيحِ نظامِه. [Slint testing backend](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md), [Flutter Widget testinger](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html), [دارت MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md).

ويتبع مكيفو المدخلات والتصادم عقود البيانات المنشورة. [أنواع العقيدة فيغما](https://developers.figma.com/docs/rest-api/file-node-types/), [رمزية التطبيق](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report), [ملفات خلع الملابس](https://docs.sentry.io/platforms/native/data-management/debug-files/).

وتستخدم أجهزة الكشف والمكالمات استخدام عقود الفينول الخماسي الكلور المستنسخة. [اكتشاف الفينول الخماسي الكلور](https://modelcontextprotocol.io/specification/2026-07-28/server/discover), [MCP versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).
