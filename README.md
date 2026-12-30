# LAB 70 — Water Distribution & Wastewater Collection Networks Engineering Lab
# مختبر هندسة شبكات توزيع المياه وشبكات الصرف الصحي

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · Developer: MURTAZA · **المطور مرتضى / Developer Mortada**

- Preview / المعاينة: https://murtaza-omr.github.io/lab-water-distribution-sewer-networks/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-water-distribution-sewer-networks
- Contact / تواصل: Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## English

An interactive bilingual (Arabic RTL / English LTR) university lab with a live
14-KPI dashboard, two live dashboard charts and eight real-calculation modules.
Every value is computed in the browser from your inputs — no external
libraries, a single `index.html`.

**Educational only.** This is not network design, not a substitute for
EPANET/SWMM, not code compliance and not construction. Simplified models are
labelled in the page; the built-in CSV sample is **SYNTHETIC**.

### Modules
1. **Demand & storage** — geometric population growth, average / max-day /
   peak-hour demand, user-entered fire flow (educational, not a code value),
   simplified equalization/fire/emergency storage (not a design standard).
2. **Pipe hydraulics** — Hazen–Williams and Darcy–Weisbach with iterative
   Colebrook friction (roughness/viscosity inputs), velocity, both head
   losses, downstream pressure from upstream HGL and ground elevation.
3. **Hardy–Cross single loop** — 4 pipes (L, D, C, initial flows satisfying
   continuity), documented sign convention, iteration table until |Σh| is
   small, zero-flow derivative guard.
4. **Pump & elevated tank** — pump curve H=H₀−aQ² vs system curve
   H=Hstatic+KQ², analytic operating point with an honest no-intersection
   state, hydraulic/shaft power, simplified NPSHa, tank fill/drain time with
   a never-fills state.
5. **Chlorine decay & flushing** — first-order decay with educational
   θ^(T−20) temperature correction, residence time, CT product labelled
   **NOT disinfection credit**, flushing volume/time at a target velocity.
6. **Gravity sewer partial flow** — Manning full flow plus exact
   circular-segment partial-flow geometry; depth ratio for a target Q/Qfull
   by bisection (max Q/Qfull≈1.076 at d/D≈0.938; two-root region handled by
   choosing and stating the lower root; no-solution state above the max);
   educational self-cleansing velocity check.
7. **I/I & lift-station wet well** — dry-weather flow, infiltration per km,
   inflow peak factor, peak wet-weather flow; wet-well cycle time and pump
   starts/hour with an honest pump ≤ inflow state.
8. **Strict CSV** — exact columns `time_h,demand_m3h,pressure_kpa`; BOM and
   quoted fields accepted; exact header, finite numbers, monotonic time,
   2–5000 rows; any bad row rejects the whole file with a bilingual reason.
   Average/peak demand, peak factor, min/average pressure, trapezoidal
   volume. Built-in sample is **SYNTHETIC** and labelled wherever shown or
   exported.

Plus: Sabouna AI assistant (local answers from live values; general questions
go to the Sabouna endpoint; no API-key field ever), CSV/JSON export,
equations/references/model-limits section, mobile-responsive animated design
(living hero, reduced-motion support).

### How to use
1. Open the preview link (Arabic by default; use the language button for English).
2. Read the 14 live KPIs, then edit any input in sections 1–7 — dashboard,
   charts, tables and warnings update immediately; invalid inputs clear
   stale results and show a bilingual error.
3. In section 8, paste or choose a CSV with the exact header, or restore the
   SYNTHETIC sample, then press **Analyse CSV**.
4. Export results as CSV or JSON from the dashboard.
5. Ask Sabouna AI (red sphere, corner) about any module or live KPI.

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR) بلوحة تحكم حية من
14 مؤشراً ورسمين حيين وثمانية أقسام حسابية حقيقية. كل قيمة محسوبة في
المتصفح من مدخلاتك — بلا مكتبات خارجية، ملف `index.html` واحد.

**تعليمي فقط.** ليس تصميم شبكة ولا بديلاً عن EPANET/SWMM ولا مطابقة كود
ولا إنشاء. النماذج المبسّطة موسومة داخل الصفحة، وعيّنة CSV المدمجة
**اصطناعية SYNTHETIC**.

### الأقسام
1. **الطلب والخزن** — نمو سكاني هندسي، طلب متوسط/أقصى يوم/ذروة ساعة،
   تدفق حريق بإدخال المستخدم (تعليمي لا قيمة كود)، خزن موازنة/حريق/طوارئ
   مبسّط (ليس معيار تصميم).
2. **هيدروليك أنبوب** — Hazen–Williams وDarcy–Weisbach باحتكاك Colebrook
   تكراري (خشونة/لزوجة بإدخالك)، سرعة وفقدا رأس وضغط أسفل الأنبوب.
3. **حلقة Hardy–Cross واحدة** — 4 أنابيب بتدفقات ابتدائية تحقق
   الاستمرارية، اتفاق إشارة موثق، جدول تكرارات حتى يصغر |Σh|.
4. **مضخة وخزان مرتفع** — نقطة تشغيل تحليلية مع حالة لا تقاطع صريحة،
   قدرة هيدروليكية/عمود، NPSHa مبسّط، زمن ملء/تفريغ مع حالة لن يمتلئ أبداً.
5. **اضمحلال كلور وغسل** — درجة أولى بتصحيح حرارة تعليمي، زمن بقاء،
   حاصل CT موسوم **ليس اعتماد تطهير**، حجم/زمن غسل.
6. **جريان جزئي بمجاري الجاذبية** — Manning كامل وهندسة مقطع دائري
   بالضبط؛ حل d/D لهدف Q/Qfull بالتنصيف (أقصى ≈1.076 عند 0.938؛
   جذران بين 1 و1.076 فنختار الأدنى ونقول ذلك؛ لا حل فوق الأقصى).
7. **تسرّب/دخول I/I وبئر رطب** — ذروة طقس ماطر، زمن دورة وبدايات
   مضخة/ساعة مع حالة مضخة ≤ دخول الصريحة.
8. **CSV صارم** — أعمدة دقيقة `time_h,demand_m3h,pressure_kpa`، يقبل BOM
   وحقولاً مقتبسة، أي صف فاسد يرفض الملف كله بسبب ثنائي اللغة. العيّنة
   المدمجة **اصطناعية SYNTHETIC** وموسومة أينما ظهرت أو صُدّرت.

إضافة إلى مساعدة صابونة AI (إجابات محلية من القيم الحية، وأسئلة عامة عبر
نقطة صابونة، بلا حقل مفتاح API أبداً)، وتصدير CSV/JSON، وقسم
معادلات/مراجع/حدود نموذج، وتصميم متحرك متجاوب للهاتف.

### طريقة الاستخدام
1. افتح رابط المعاينة (العربية افتراضياً؛ زر اللغة للإنجليزية).
2. اقرأ المؤشرات الأربعة عشر الحية، ثم عدّل أي مدخل في الأقسام 1–7 —
   تتحدث اللوحة والرسوم والجداول والتحذيرات فوراً؛ المدخلات غير الصالحة
   تمسح النتائج القديمة وتظهر خطأ ثنائي اللغة.
3. في القسم 8 الصق CSV بالترويسة الدقيقة أو اختر ملفاً، أو استعد العيّنة
   الاصطناعية SYNTHETIC، ثم اضغط **حلّل CSV**.
4. صدّر النتائج CSV أو JSON من لوحة التحكم.
5. اسأل صابونة AI (الكرة الحمراء بالزاوية) عن أي قسم أو مؤشر حي.

## Model limits / حدود النموذج
Educational only — not network design, not EPANET/SWMM, not code compliance,
not construction. See `docs/MODEL_NOTES.md`.
تعليمي فقط — ليس تصميم شبكة ولا EPANET/SWMM ولا مطابقة كود ولا إنشاء.
راجع `docs/MODEL_NOTES.md`.

## Credit / الاعتماد
المطور مرتضى / Developer Mortada · Developer: MURTAZA ·
Instagram [@hd34](https://instagram.com/hd34) · [+17633422732](tel:+17633422732) ·
[+447576061496](tel:+447576061496) · MIT License.
