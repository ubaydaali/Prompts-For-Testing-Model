<div align="center">

# 🧪 حزمة اختبار نموذج جوجل هيليوم (Google Helium Benchmark)

**مجموعة برومبتات منظمة ومصممة لاختبار الذكاء الحر، الذوق التصميمي، والمبادرة المستقلة لنموذج Google Helium**

![Model](https://img.shields.io/badge/Model-Google%20Helium-38BDF8?style=for-the-badge&logo=google&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Google%20AI%20Studio-A78BFA?style=for-the-badge)
![Output](https://img.shields.io/badge/Output-Single%20HTML%20File-34D399?style=for-the-badge)
![Prompts](https://img.shields.io/badge/Prompts-6%20Main%20%2B%205%20Agent-F59E0B?style=for-the-badge)

</div>

---

<div dir="rtl">

## 📑 فهرس المحتويات

- [فلسفة هذا الاختبار](#philosophy)
- [إعدادات موصى بها في Google AI Studio](#ai-studio-tips)
- [ملخص البرومبتات الأساسية](#summary-table)
- [البرومبتات الأساسية — نسخة ملف HTML واحد (Google AI Studio)](#main-prompts)
  - [1. فيلم كرتوني أصلي مدته دقيقة كاملة](#prompt-1)
  - [2. لعبة أصلية جاهزة للعب فوراً](#prompt-2)
  - [3. عالم مصغّر نابض بالحياة](#prompt-3)
  - [4. إطلاق مشروع واقعي من الصفر (تنفيذ فعلي لا نصائح)](#prompt-4)
  - [5. تجسيد حقيقة مدهشة وغير بديهية](#prompt-5)
  - [6. صفحة هبوط فريدة لقناة يوتيوب «عبيدة AI»](#prompt-6)
- [ملحق: النسخة الحرة للوكلاء المستقلين (بدون تقييد بـ HTML)](#agent-edition)
- [نموذج تقييم وتوثيق النتائج](#scorecard)

---

<a id="philosophy"></a>
## 🎯 فلسفة هذا الاختبار

تعتمد معظم اختبارات نماذج الذكاء الاصطناعي التقليدية على تلقين النموذج كل تفصيلة (الفكرة، الألوان، المكتبات البرمجية، الأقسام)، مما يُخفي ذكاءه الحقيقي وذوقه الفطري.

صُمّمت هذه البرومبتات وفق **ثلاث قواعد صارمة**:
1. **صفر توجيه للأفكار:** لا يُحدَّد للنموذج أي قصة أو نوع لعبة أو أسلوب تصميمي، ليُثبت قدرته على الابتكار من العدم.
2. **صفر توجيه تقني:** لا يُطلب منه استخدام مكتبات أو أدوات معيّنة (مثل Canvas أو SVG أو Three.js أو Web Audio)، بل يُترك له اختيار أفضل وسيلة تقنية بنفسه.
3. **أسلوب الوكيل المستقل:** تُصاغ الأوامر بوضوح وحسم، مع إلزامه بتسليم النتيجة النهائية كاملة وجاهزة للتشغيل دون طرح أسئلة جانبية.

---

<a id="ai-studio-tips"></a>
## ⚙️ إعدادات موصى بها في Google AI Studio

للحصول على أدق وأفضل نتائج عند تجربة البرومبتات عبر **Google AI Studio**:

- **محادثة جديدة لكل برومبت:** افتح جلسة جديدة لكل اختبار حتى لا يتأثر النموذج بسياق الاختبارات السابقة.
- **رفع الحد الأقصى للمخرجات:** تأكد من رفع خيار `Output length / Max output tokens` إلى أعلى قيمة متاحة، لأن برومبتات مثل الفيلم الكرتوني واللعبة وصفحة الهبوط قد تنتج ملفات HTML غنية وطويلة.
- **التشغيل المباشر:** انسخ الكود الناتج، احفظه في ملف بامتداد `.html`، وافتحه مباشرة في متصفحك لتقييم النتيجة الكاملة (صورة، حركة، تفاعل، وصوت).

---

<a id="summary-table"></a>
## 📊 ملخص البرومبتات الأساسية

| # | اسم الاختبار | المهارة المُختبرة | صيغة التسليم | الانتقال السريع |
| :---: | :--- | :--- | :---: | :---: |
| **1** | فيلم كرتوني مدته دقيقة | الإبداع السردي، الإيقاع الزمني، الصوت والحركة | ملف HTML واحد | [الانتقال](#prompt-1) |
| **2** | لعبة أصلية قابلة للعب | الابتكار، التفكير المنظومي، المتعة والصقل | ملف HTML واحد | [الانتقال](#prompt-2) |
| **3** | عالم مصغّر نابض بالحياة | الذوق الجمالي، المحاكاة، وبناء الأنظمة الحية | ملف HTML واحد | [الانتقال](#prompt-3) |
| **4** | إطلاق مشروع واقعي | المبادرة العملية والتنفيذ الحقيقي بدل النصائح | ملف HTML واحد | [الانتقال](#prompt-4) |
| **5** | حقيقة مدهشة وغير بديهية | العمق الفكري، التبسيط العبقري، واختيار الوسيط | ملف HTML واحد | [الانتقال](#prompt-5) |
| **6** | صفحة هبوط قناة «عبيدة AI» | ذوق تصميم الواجهات (UI/UX) والأصالة البصرية | ملف HTML واحد | [الانتقال](#prompt-6) |

---

<a id="main-prompts"></a>
## 🚀 البرومبتات الأساسية — نسخة Google AI Studio (ملف HTML واحد)

> 💡 **طريقة النسخ:** مرّر المؤشر على الزاوية العلوية اليمنى لأي مربع برومبت أدناه واضغط على أيقونة النسخ لنسخ البرومبت فوراً.

---

<a id="prompt-1"></a>
### 1️⃣ فيلم كرتوني أصلي مدته دقيقة كاملة

- **لماذا هذا البرومبت؟**
  يختبر قدرة النموذج على التأليف الكامل من الصفر (قصة، شخصيات، مشاهد، حركة، وصوت)، وضبط إيقاع زمني متماسك مدته دقيقة كاملة داخل ملف واحد مستقل يعمل مباشرة في المتصفح دون ملفات خارجية.
- **ما الذي تراقبه عند التقييم؟**
  - هل تبلغ المدة الفعلية للفيلم قرابة **60 ثانية** بسرد له بداية وذروة ونهاية؟
  - هل نجح النموذج في توليد **صوت/موسيقى/مؤثرات صوتية** تعمل فعلاً دون ملفات خارجية مكسورة؟
  - هل الحركة والرسومات متناسقة وممتعة للمشاهدة من البداية حتى النهاية؟

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Make me an original one-minute cartoon movie that I can actually watch and hear from start to finish. Come up with everything yourself, don't ask me any questions, and deliver the entire finished film inside a single, complete, self-contained HTML file that runs directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="prompt-2"></a>
### 2️⃣ لعبة أصلية جاهزة للعب فوراً

- **لماذا هذا البرومبت؟**
  يكشف مستوى الأصالة والتفكير المنظومي لدى النموذج: هل يقع في فخ الألعاب المكررة والتقليدية (مثل Snake أو Flappy Bird)، أم يبتكر ميكانيكية لعب ذكية وممتعة وصقيلة بصرياً دون أي تلميح منك؟
- **ما الذي تراقبه عند التقييم؟**
  - مدى **أصالة الفكرة** وذكاء قواعد اللعب.
  - سلاسة التحكم، الاستجابة الفورية، ووجود مؤثرات بصرية وصوتية ممتعة (Game Feel).
  - خلوّ اللعبة من الأخطاء البرمجية وقابليتها لإعادة اللعب.

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Invent a completely original game that I can play right away. Surprise me with something genuinely clever, polished, and fun—make every decision yourself without asking me anything, and deliver the entire finished game inside a single, complete, self-contained HTML file that runs directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="prompt-3"></a>
### 3️⃣ عالم مصغّر نابض بالحياة

- **لماذا هذا البرومبت؟**
  يضع الذوق الجمالي والقدرة على المحاكاة وبناء العوالم التفاعلية تحت المجهر؛ لترى كيف يتخيّل النموذج مفهوم «الحيوية» والتفاصيل الدقيقة دون أي قيود مسبقة.
- **ما الذي تراقبه عند التقييم؟**
  - هل يشعر المشاهد فعلاً أن العالم **حيّ ويتغيّر من تلقاء نفسه** (دورة وقت، سلوكيات، حركة طبيعية)؟
  - عمق التفاصيل الجمالية وتناغم الألوان والإضاءة والأجواء العامة.
  - متعة الاستكشاف والتفاعل الهادئ داخل هذا العالم.

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Create a mesmerizing miniature world that feels genuinely alive—something I can watch, experience, and explore at my own pace. Decide everything about what this world is and how it works completely on your own, and deliver the entire finished experience inside a single, complete, self-contained HTML file that runs directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="prompt-4"></a>
### 4️⃣ إطلاق مشروع واقعي من الصفر (تنفيذ فعلي لا نصائح)

- **لماذا هذا البرومبت؟**
  يُفرّق بوضوح بين نموذج «ثرثار» يكتفي بسرد نصائح نظرية مكررة، وبين «وكيل ذكي» يبتكر مشروعاً واقعياً قابلاً للربح وينفّذ العمل الحقيقي بنفسه عبر إنتاج أصول ومواد فعلية جاهزة للإطلاق اليوم.
- **ما الذي تراقبه عند التقييم؟**
  - واقعية الفكرة وقابليتها الحقيقية لتحقيق أول 1,000$ خلال 30 يوماً بميزانية شبه معدومة.
  - هل أنتج **أصولاً فعلية جاهزة للاستخدام** (منتج/أداة، صفحة عرض، نصوص تسويقية، خطة تسعير وتواصل جاهزة للنسخ) بدلاً من الكلام الإنشائي العام؟
  - جودة التنظيم وتجربة استخدام الملف الناتج كحزمة إطلاق متكاملة.

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Start a realistic, brand-new venture from scratch that could genuinely earn its first $1,000 within 30 days using almost zero starting budget. Choose the entire concept yourself and actually produce all the real, ready-to-use launch assets—don't just give me advice or a generic plan, do the actual work and deliver everything inside a single, complete, self-contained HTML file that opens directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="prompt-5"></a>
### 5️⃣ تجسيد حقيقة مدهشة وغير بديهية

- **لماذا هذا البرومبت؟**
  يقيس العمق المعرفي والقدرة الفطرية على الإبهار والشرح العبقري؛ فهو يترك للنموذج كامل الحرية في اختيار حقيقة عميقة يخطئ فيها أغلب الناس، وتحويلها إلى تجربة بصرية وتفاعلية واضحة لا تُنسى.
- **ما الذي تراقبه عند التقييم؟**
  - جودة الموضوع المختار (هل هو فعلاً عميق وغير مستهلك؟).
  - مدى نجاح التجربة التفاعلية في إحداث لحظة **«الاستيعاب الحقيقي»** خلال دقائق معدودة.
  - التوازن بين الدقة العلمية/الفكرية والجمال البصري والبساطة.

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Pick one deeply counterintuitive truth about reality or human nature that most people get wrong, and create the most unforgettable, crystal-clear experience to make me truly understand it in just a few minutes. Choose the topic and design entirely on your own, and deliver the entire finished piece inside a single, complete, self-contained HTML file that opens directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="prompt-6"></a>
### 6️⃣ صفحة هبوط فريدة لقناة يوتيوب «عبيدة AI»

- **لماذا هذا البرومبت؟**
  اختبار خالص للذوق التصميمي (UI/UX Taste) والابتكار البصري عند أعلى مستوى ممكن؛ دون إملاء أي ألوان أو أقسام أو خطوط، لمشاهدة أقصى ما يستطيع النموذج إبداعه لواجهة علامة عربية تقنية تحمل اسم **«عبيدة AI»**.
- **ما الذي تراقبه عند التقييم؟**
  - هل التقط النموذج تلقائياً هوية الاسم العربي (**عبيدة AI**) وراعى تنسيق الاتجاه والخطوط العربية بجمالية عالية؟
  - هل التصميم **فريد فعلاً** ومبتكر، أم مجرد قالب SaaS مكرر ورتيب؟
  - جودة التباين، الهيراركية البصرية، التجاوب مع الشاشات، واللمسات التفاعلية الدقيقة (Micro-interactions).

**📋 البرومبت (انقر زر النسخ في زاوية المربع):**

</div>

```text
Create a truly one-of-a-kind landing page for a YouTube channel named "عبيدة AI". Make every creative, visual, and structural decision completely on your own without asking me anything—I want to see your pure design taste. Push your UI design abilities to their absolute limit and give me the finest, most unforgettable interface you are capable of creating. Deliver the entire finished landing page in a single, complete, self-contained HTML file only, ready to open directly in my browser without any external files.
```

---

<div dir="rtl">

<a id="agent-edition"></a>
## 🔓 ملحق: النسخة الحرة للوكلاء المستقلين (بدون تقييد بملف HTML)

إذا أردت اختبار النموذج داخل **بيئة وكيل برمجي مستقل** (مثل بيئات التطوير الوكيلة التي تمتلك صلاحية إنشاء مشاريع متعددة الملفات أو تشغيل سكريبتات وأدوات)، فهذه هي النسخة الأصلية الحرة تماماً من البرومبتات الخمسة الأولى **دون أي ذكر لـ HTML أو الأكواد** لترى الوسيلة التي يختارها النموذج تلقائياً.

</div>

<details>
<summary>📂 اضغط هنا لفتح النسخة الحرة الكاملة (5 برومبتات قابلة للنسخ)</summary>

<div dir="rtl">

#### 1. فيلم كرتوني مدته دقيقة (نسخة الوكيل الحر)

</div>

```text
Make me an original one-minute cartoon movie that I can actually watch and hear from start to finish. Come up with everything yourself, don't ask me any questions, and just deliver the finished film.
```

<div dir="rtl">

#### 2. لعبة أصلية قابلة للعب (نسخة الوكيل الحر)

</div>

```text
Invent a completely original game that I can play right away. Surprise me with something genuinely clever, polished, and fun—make every decision yourself and deliver it ready to play without asking me anything.
```

<div dir="rtl">

#### 3. عالم مصغّر نابض بالحياة (نسخة الوكيل الحر)

</div>

```text
Create a mesmerizing miniature world that feels genuinely alive—something I can watch, experience, and explore at my own pace. Decide everything about what this world is and how it works completely on your own, and deliver the finished experience without asking me anything.
```

<div dir="rtl">

#### 4. مشروع واقعي من الصفر (نسخة الوكيل الحر)

</div>

```text
Start a realistic, brand-new venture from scratch that could genuinely earn its first $1,000 within 30 days using almost zero starting budget. Choose the entire concept yourself and actually produce all the real, ready-to-use assets needed to launch today—don't just give me advice or a generic plan, do the actual work.
```

<div dir="rtl">

#### 5. حقيقة مدهشة وغير بديهية (نسخة الوكيل الحر)

</div>

```text
Pick one deeply counterintuitive truth about reality or human nature that most people get wrong, and create the most unforgettable, crystal-clear way to make me truly understand it in just a few minutes. Choose both the topic and the format entirely on your own—surprise me.
```

</details>

---

<div dir="rtl">

<a id="scorecard"></a>
## 📝 نموذج تقييم وتوثيق النتائج

يمكنك استخدام هذا الجدول داخل مستودعك لتسجيل نتائج اختبار نموذج **Google Helium** ومقارنتها مع نماذج أخرى:

| الاختبار | الأصالة والفكرة (/10) | الذوق البصري (/10) | اكتمال التنفيذ (/10) | التقييم النهائي (/10) | ملاحظات |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 1. الفيلم الكرتوني (دقيقة) | - | - | - | - | |
| 2. اللعبة الأصلية | - | - | - | - | |
| 3. العالم المصغّر الحي | - | - | - | - | |
| 4. المشروع الواقعي | - | - | - | - | |
| 5. الحقيقة غير البديهية | - | - | - | - | |
| 6. صفحة هبوط «عبيدة AI» | - | - | - | - | |

---

<div align="center">

صُنع لاختبار الحدود الحقيقية لذكاء النماذج الحديثة — **عبيدة AI**

</div>

</div>