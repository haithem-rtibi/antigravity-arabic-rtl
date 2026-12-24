# 🌐 Antigravity Arabic RTL & BiDi Assistant Plugin

> **Arabic RTL, BiDi isolation, and Arabizi plugin for Google Antigravity (`App v2.43.1+`, `Mobile Android/iOS`, `Web Remote Agents`, `CLI v1.6.3+`, and `IDE`)** providing native Right-to-Left (RTL) alignment, bidirectional text isolation, contextual code translation, and clean documentation outputs.

---

## ⚡ المهارات والأوامر المتاحة (Skills & Commands)

| الأمر / المهارة | الوصف | طريقة الاستخدام |
| :--- | :--- | :--- |
| **`/grill-me`** | استجواب معماري وهندسي سقراطي باللغة العربية مع عزل تام للمصطلحات التقنية (بدون تداخل مع `/grill-me` الإنجليزي). | اكتب `/grill-me` بالعربية أو المعرب في الشات لمناقشة الخطة الهندسية قبل كتابة الكود. |
| **`/tarjem`** | ترجمة فورية وسياقية للأكواد والمصطلحات للفصحى أو الدارجة التونسية (`Arabizi`) في المحرر، الشات، والهاتف. | حدد النص واضغط <kbd>Ctrl</kbd>+<kbd>I</kbd>، أو استخدم `Quote` مع `/tarjem` في الويب والهاتف. |
| **`/arabic-rtl`** | إعادة ضبط اتجاه النصوص، تصحيح الحروف المعكوسة من الـ Terminal، والتحويل بين المعرب والعربية. | اكتب `/arabic-rtl` أو اطلب تنسيق أي نص أو تقرير عربي. |

---

## 🔗 روابط هامة (Quick Links)

* 📦 **المستودع الرسمي (Source Code):** [haithem-rtibi/antigravity-arabic-rtl](https://github.com/haithem-rtibi/antigravity-arabic-rtl)
* ⭐ **ادعم المشروع بنجمة (Give a Star):** إذا ساعدتك الإضافة، اضغط على زر Star في أعلى صفحة GitHub تشجيعاً للمشروع!
* 🐛 **الإبلاغ عن المشاكل (Report Issues):** [فتح تذكرة على GitHub](https://github.com/haithem-rtibi/antigravity-arabic-rtl/issues)
* 💡 **اقتراح ميزات جديدة (Feature Requests):** بإمكانك فتح تذكرة لاقتراح أي تحسينات في التنسيق أو اللهجات.
* 📜 **الترخيص:** [رخصة MIT مفتوحة المصدر](https://github.com/haithem-rtibi/antigravity-arabic-rtl/blob/main/LICENSE)

---

## 📖 نظرة عامة (Overview)

هذه الإضافة (Plugin) مخصصة لمنصة **Google Antigravity** لضبط وتنسيق اللغة العربية في المحادثات، الملفات، والمخرجات التقنية عبر جميع الواجهات المحلية والسحابية:

### 1. محاذاة كاملة من اليمين لليسار (RTL):
* في **`Antigravity App`** و **`Web`** و **`Antigravity Mobile` (`Android` / `iOS`)** و **`IDE`**: تظهر النصوص العربية في المحادثة منسقة طبيعياً من اليمين لليسار.
* في **ملفات الـ Markdown (`.md`) والـ Artifacts والـ HTML التفاعلي**: يتم توليد المخرجات مغلّفة بوسوم `dir="rtl"` لضمان العرض السليم في نوافذ المعاينة وعلى الهاتف.

### 2. عزل الكلمات الأجنبية والأكواد والروابط (BiDi Isolation):
* عزل المصطلحات التقنية والأكواد (`Rust`, `cargo`, `link.exe`, إلخ) وعلامات التنصيص والأقواس وروابط الملفات داخل الجمل العربية دون تداخل أو انقلاب الكلمات.
* **أمان الواجهات النصية الصرفة (`Plain-Text UI Safety`):** منع تسرب وسوم `HTML` الخام داخل قوائم الخطوات (`update_steps`)، مؤشرات الحالة (`update_focus`)، بطاقات الموافقة وإشعارات القفل في الهاتف، أو روابط `.url.json`.

### 3. توضيح هام بخصوص الـ CLI و `Agent View` (`v1.6.0+`):
* شاشات الـ Terminal في أنظمة التشغيل (`PowerShell`, `CMD`, `Bash`) وواجهة `Agent View` الجديدة (`agy agentview`) لا تدعم محرك ربط الحروف العربية (`BiDi Shaping`)، لذلك لا يمكن إظهار الحروف العربية متصلة داخل نافذة الـ Terminal نفسها.
* **حل الإضافة للـ CLI:** 
  1. يتواصل معك الـ CLI بالـ **Arabizi التونسي** أو الإنجليزية لتفادي الحروف المعكوسة في شاشة التيرمينال.
  2. عند طلب كتابة مقال أو كود أو تقرير، يقوم الـ CLI بتوليد **ملف خارجي (`.md` أو `.html` أو Artifact)** بترميز `UTF-8` منسق 100% بنظام الـ RTL لتفتحه في المتصفح أو المحرر أو الهاتف بشكل مثالي.

### 4. دعم شامل لكافة الناطقين بالعربية واللهجات (Universal Arabic Coverage):
* 🌍 **اللغة العربية الفصحى (Modern Standard Arabic):** الإضافة مصممة وموجهة لجميع المطورين العرب في مختلف أنحاء العالم (الشرق الأوسط، الخليج، وشمال إفريقيا) لضمان اتساق النصوص والأكواد الرسمية.
* 🗣️ **اللهجات المحكية وشات المعرب (Regional Dialects & Arabizi):** فهم ذكي للهجات العربية المتنوعة، مع دعم متقدم وخاص للدارجة التونسية والـ Arabizi في بيئات الـ Terminal.

### 5. مهارة الاستجواب المعماري والهندسي باللغة العربية (`/grill-me`):
* 🎯 **الاستجواب السقراطي المعماري:** مهارة تجبر الذكاء الاصطناعي على "استجواب" المطور وسؤاله 2 إلى 3 أسئلة معمارية نقدية في كل جولة قبل البدء في كتابة أي كود برمجي.
* 🚫 **بدون تعارض مع الأمر الإنجليزي (`Negative Trigger`):** إذا كنت تناقش باللغة الإنجليزية فقط دون طلب العربية أو `RTL`، يُترك المسار للأمر الرسمي المدمج `/grill-me`.
* 💬 **إدارة الاستجواب عبر الشات المباشر (`Chat-First Architecture`):** تُدار جلسات الاستجواب حصرياً داخل نافذة الشات لضمان محاذاة `RTL` عربية كاملة عبر سطح المكتب والويب و`Antigravity Mobile`، ولحفظ وتوثيق كافة القرارات الهندسية في سجل المحادثة.

> 📢 **تنبيه وإشعار رسمي لمستخدمي ميزة `/grill-me`:**
> <div dir="rtl" align="right" style="direction: rtl; text-align: right;">
> تم تحويل وتثبيت جلسات الاستجواب المعماري والهندسي (`/grill-me`) لتُدار <strong>مباشرة عبر نافذة الشات</strong> بدلاً من النوافذ المنبثقة (<code>Popup Modals</code> / <code>ask_question</code>).<br>
> <strong>السبب التقني:</strong> النوافذ المنبثقة وبطاقات الاختيار الافتراضية على سطح المكتب والهاتف تفرض محاذاة من اليسار إلى اليمين (<code>LTR</code>) ولا تعرض تنسيقات <code>HTML</code>.<br>
> <strong>الفائدة الهندسية:</strong> الانتقال إلى الشات يضمن محاذاة <code>RTL</code> كاملة على الحاسوب والهاتف، ويعزل المصطلحات التقنية بدقة، ويُنشئ سجلاً توثيقياً دائماً (<code>Architectural Audit Trail</code>).
> </div>

### 6. الترجمة الفورية والسياقية في المحرر والشات والهاتف (`/tarjem`):
* ⚡ **في المحرر (`Inline Command`):** حدد أي نص أو تعليق واضغط <kbd>Ctrl</kbd>+<kbd>I</kbd> (أو <kbd>Cmd</kbd>+<kbd>I</kbd>) واكتب `/tarjem` للحصول على ترجمة مباشرة فوق النص.
* 📱 **في الويب و`Remote Agents` و`Antigravity Mobile` (`Android` & `iOS`):** استخدم ميزة `Quote`، أو `Ask Antigravity` / `Share` على `Android`، أو اكتب `/tarjem` مع الإملاء الصوتي مباشرة في الشات.
* 🛡️ **حماية المتغيرات والأكواد:** ترجمة ذكية للمعنى مع الحفاظ بنسبة 100% على أسماء الدوال والمتغيرات والمكتبات في هيئتها الأصلية.

### 7. التوافق الشامل مع أحدث إصدارات Antigravity (`App v2.43.1` / `CLI v1.6.3` / `Mobile Android & iOS`):
* ☁️ **الوكلاء السحابيون (`Remote Agents`):** الإضافة مبنية بالكامل على قواعد ومهارات نصية (`Declarative Rules & Skills`) بدون سكربتات تنفيذية أو سيرفرات `stdio` محلية، مما يجعلها متوافقة 100% مع البيئات السحابية المعزولة ووضع `Workspace Trust` (`Restricted Mode`).
* 📱 **تحسينات أصلية لتطبيق الهاتف (`Antigravity Mobile` — `Android 14+` و`iOS/iPadOS 26+`):**
  * **حماية اتجاه الفقرات (`Unicode First-Strong`):** بدء كل سطر ونقطة عربية بكلمة عربية لتفادي انقلاب الاتجاه في عارضات `Material 3` و`iOS` الأصلية.
  * **راحة القراءة والتحديد باللمس:** تنسيق الـ `Artifacts` بفقرات قصيرة وجداول مدمجة متوافقة مع شاشات الهواتف ذات اليد الواحدة ووضع `Split-View` على `iPad` و`iPhone Duo` و`Pixel Fold` لتسهيل `Quote` و`Inline Comments`.
  * **التكامل مع مدخلات الهاتف:** استيعاب تلقائي لنصوص الإملاء الصوتي (`Voice Dictation` / `Voice run` tile)، ميزة `Ask Antigravity` و`Share` على `Android`، والردود السريعة من الإشعارات (`Inline Reply`).
* 📑 **عارض ملفات الـ Artifacts والمحادثات المتفرعة (`Conversation Forking`):** دعم كامل للتقارير الهندسية والواجهات التفاعلية (`Generative UI` و`<agent-embed>`) وفرق العملاء المتوازية (`Multi-Agent Swarms`).
* 📐 **عزل معادلات KaTeX والعملات:** منع تداخل محرك BiDi مع الرموز الرياضية وعزل علامات الدولار (`\$`).

---

## ⚡ طريقة التنصيب (Installation)

بإمكانك تنصيب الإضافة واستخدامها محلياً أو داخل بيئات `Remote Agents` السحابية وتطبيق الهاتف:

### 1. عبر الـ Agent مباشرة محلياً (Prompt & Go - الطريقة الأسهل):
انسخ هذا الأمر والصقه مباشرة في شات **Antigravity**:
```text
Install and activate the Arabic RTL & BiDi plugin from: https://github.com/haithem-rtibi/antigravity-arabic-rtl
```

### 2. عبر أمر الـ CLI في التيرمينال:
```bash
agy plugin install https://github.com/haithem-rtibi/antigravity-arabic-rtl
```

### 3. التفعيل في `Remote Agents` و `Antigravity Mobile` (`Android` و`iOS`):
ملاحظة: شاشة `Plugins` في تطبيق الهاتف تدير إضافات `Marketplace` فقط، لذلك لتفعيل مهارات الإضافة على الهاتف استخدم إحدى الطريقتين الرسميتين:
* **الطريقة الأولى (مزامنة شخصية عبر كل جلسات الهاتف والسحابة):**
  1. افتح **`Plugins > Skills`** في `Antigravity App` أو على `antigravity.google.com`.
  2. اضغط **`+` (`Add Skill`)** وارفع مجلدات المهارات (`skills/arabic-rtl`، `skills/grill-me`، `skills/tarjem`) — كل مهارة مكتفية ذاتياً وأصغر من حد `2 MiB` بكثير، وستظهر تلقائياً في قائمة `/` على `Android` و`iOS`.
* **الطريقة الثانية (تفعيل تلقائي على مستوى مستودع GitHub معين أو عبر `Remote Control`):**
  * انسخ مجلد `skills/*` إلى `.agents/skills/` داخل مستودعك، وانسخ محتوى `rules/AGENTS.md` إلى `AGENTS.md` في جذر المستودع (أو إلى `.agents/rules/arabic-rtl.md` مع `trigger: always_on`)، وسيتم تحميلها تلقائياً في كل جلسة `Remote Agents` أو `Mobile` لهذا المشروع.
  * وعند ربط الهاتف بحاسوبك عبر `Remote Control`، تعمل الإضافة المثبتة محلياً مباشرة من الهاتف.

### 4. عبر واجهة الـ CLI التفاعلية (`/plugin`):
1. اكتب الأمر: `/plugin`
2. انتقل إلى تبويب **Discover**
3. اختر **Install from local directory** أو أدخل رابط الـ GitHub.

### 5. التثبيت العالمي لبقية أدوات الذكاء الاصطناعي (`Cross-Agent Global Skills`):
ملفات المهارات (`skills/arabic-rtl`, `skills/tarjem`, `skills/grill-me`) مبنية على المعيار المفتوح **`SKILL.md`** وتعمل مباشرة كمهارات عالمية في أشهر الـ `AI Agent Harnesses`:
- **المسار العالمي المشترك (`Antigravity` / `Agent Skills`):** `~/.agents/skills/` أو `~/.gemini/config/skills/`
- **`Codex CLI`:** `~/.codex/skills/`
- **`Claude Code`:** `~/.claude/skills/`
- **`Gemini CLI`:** `~/.gemini/skills/`
- **`Cursor`:** `.cursor/skills/` (على مستوى المشروع)

### 6. التحقق الرسمي للمطورين (`Plugin Validation`):
```bash
agy plugin validate --strict ./antigravity-arabic-rtl
```

---

## 📢 الشفافية وحالة المتجر (Marketplace Status & Transparency)

<div dir="rtl" align="right">

> ℹ️ **حالة المراجعة الرسمية:**  
> تم تقديم الإضافة رسمياً إلى فريق مراجعة **Google Antigravity Marketplace** عبر استمارة اعتماد الإضافات الرسمية، وهي حالياً **قيد المراجعة والفهرسة (`Under Review`)** من قِبل مهندسي Google لإدراجها في المتجر العام بضغطة زر واحدة.  
> خلال فترة المراجعة، الإضافة **جاهزة، مستقرة 100%، ومتاحة للتنصيب المباشر** لجميع المطورين محلياً وعبر `Remote Agents` و`Antigravity Mobile`.

</div>

---

## 📁 هيكلية المشروع (Project Structure)

```text
antigravity-arabic-rtl/
├── plugin.json                # معرّف الإضافة المتوافق مع Antigravity Schema v1 (v1.5.1)
├── README.md                  # دليل الاستخدام والتنصيب المحلي والسحابي الشامل
├── CHANGELOG.md               # سجل الإصدارات والتحديثات التاريخية
├── LICENSE                    # رخصة مفتوحة المصدر (MIT)
├── assets/
│   ├── logo.png               # شعار الإضافة الرسمي المعتمد (1024x1024)
│   └── banner.jpg             # غلاف المعاينة على GitHub
├── rules/
│   └── AGENTS.md              # القواعد الشاملة: RTL, BiDi, Mobile, Remote Agents, Artifacts
└── skills/
    ├── arabic-rtl/
    │   └── SKILL.md           # مهارة معالجة وتنسيق النصوص (/arabic-rtl)
    ├── grill-me/
    │   └── SKILL.md           # مهارة الاستجواب المعماري باللغة العربية (/grill-me)
    └── tarjem/
        └── SKILL.md           # مهارة الترجمة الفورية للأكواد والشات والهاتف (/tarjem)
```

---

## 📜 الترخيص (License)
هذا المشروع مفتوح المصدر تحت رخصة [MIT License](LICENSE).
