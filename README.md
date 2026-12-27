# مكتبة الموشن جرافيك — أفق البيان / حدث بالفعل

الريبو ده فيه حاجتين:

1. **القالب العربي العمودي** اللي بنشتغل بيه: `SKILL.md` في الجذر، والمشروع في `template/`، والسكربتات في `scripts/`. شرحه الكامل في [README-template.md](README-template.md).
2. **مكتبة `skills/`**: **٧٢ مهارة موشن جرافيك** مجمّعة من ريبوهات عامة، كل مهارة في مجلد باسمها وفيه `SKILL.md` وملفاتها المساعدة (برومبتات، أمثلة، كود، ستايلات)، وملف الترخيص الأصلي جوه كل مجلد. النصوص منقولة زي ما هي من غير تعديل.

**تقسيمة المكتبة:** ١٥ مهارة أساسية في `skills/` مباشرة + ٥٧ مهارة جوه ١٩ باك من iArt في `skills/<اسم-الباك>/`.

## إزاي نستخدم المكتبة

- ابدأ من `SKILL.md` جوه مجلد المهارة، والملفات اللي بيشير ليها في `references/` أو `scripts/` أو `styles/` جوه نفس المجلد.
- المسارات اللي مكتوبة جوه نص السكيل الأصلي بتتكلم عن **مجلد السكيل نفسه**، مش عن جذر الريبو (نقلنا المكتبات جوه مجلدات السكيلز).
- معظم السكيلز مكتوبة بالإنجليزي (ما عدا logo-animation و motion-from-reference و hojas-studio) — الشغل والملاحظات بتاعتنا بالعربي زي ما هي.

## المهارات الأساسية — كل سكيل بيعمل إيه وإمتى نستخدمه

النجمة ★ على الأقرب لشغلنا.

| # | السكيل | بيعمل إيه | إمتى نستخدمه في شغلنا |
|---|---|---|---|
| 1 | ★ `animated-infographic` | إنفوجرافيك متحرك: تخطيط أيقونات وأرقام وإحصائيات، ظهور متسلسل، عدادات أرقام، خطوط ربط. | بوستات وريلز فيها أرقام ومقارنات (إحصائيات لغوية، أعداد)، وشاشات شرح جوه حدث بالفعل. |
| 2 | ★ `explainer-video` | سكربت ← ستوري بورد ← بناء مشاهد ← تعليق صوتي وكابشن متزامن ← مونتاج ولمسة أخيرة لفيديو ٣٠–٩٠ ثانية. | أي درس أو فكرة عايزينها فيديو شرح قصير: النحو للمبتدئين، النحو المبسط، مقدمة سلسلة. |
| 3 | ★ `animation-principles` | قواعد الحركة نفسها: الإيزينج، التوقيت، الـ overshoot، الـ stagger، إيقاع الحركة. | مرجع لكل مشهد قبل التسليم، عشان الحركة تبان طبيعية مش رخيصة. |
| 4 | ★ `motion-art-direction` | الإدارة الفنية: لغة الحركة، الطاقة والرتم، ترتيب الأهمية، الامتناع عن الزيادة، الاتساق بين المشاهد. | أول خطوة في أي سلسلة جديدة: تثبيت ستايل السلسلة قبل التنفيذ. |
| 5 | ★ `remotion-video` | بناء فيديو برمجي بـ React/Remotion (useCurrentFrame, interpolate, spring) ورندره MP4. | ده نفس محرك قالبنا؛ لأي مشهد محتاج كود مخصص أو رندر دفعي. |
| 6 | `chart-animation` | فيديو بيانات: bar chart race، تحويل CSV لأرقام متحركة، عدادات، ترتيب متغير مع الوقت. | مقارنات وأرقام في حدث بالفعل (إحصائيات، ترتيب، تطور زمني). |
| 7 | `javascript-animation` | فيديو كل فريم فيه مرسوم بالكود على canvas، بدون أي أصول صور، ويطلّع MP4. | المشاهد المرسومة (كشكول/دودل/خط)، وأنيميشن خفيف من غير مكتبات. |
| 8 | `lower-thirds` | أشرطة أسماء وأوفيرلاي بث (name straps، corner bugs، عناوين) بخلفية شفافة WebM/ProRes. | اسم المتحدث أو عنوان الدرس فوق فيديو الكاميرا، أوفيرلاي حدث بالفعل. |
| 9 | `talking-head-b-roll` | يفرّغ كلام المتحدث بتوقيت الكلمة، ويقرر لكل جملة: المتحدث ظاهر ولا موشن جرافيك فوقه، ويرندر الفيديو. | فيديوهات إبراهيم بالكاميرا (تسجيل منهج قطر): يحوّل الكلام لموشن متزامن. |
| 10 | `repo-launch-video` | فيديو إطلاق/عرض لمشروع برمجي من الريبو نفسه، ١٥–٣٠ ثانية + GIF. | استخدامه محدود عندنا؛ ينفع لو أعلنا القالب أو المكتبة. |
| 11 | `logo-animation` | تحريك لوجو في Remotion بـ ١٧ ستايل (خط بيترسم، هاند رايتنغ، تركيب، ماسك، نيون، جليتش…) مع مؤثرات صوتية وخلفية شفافة، ومعاه معرض الستايلات. | إنترو وبرومو: تحريك لوجو أفق البيان وحدث بالفعل، وستايل مختلف لكل سلسلة. |
| 12 | `motion-from-reference` | يبني فيديو جديد بستايل فيديو مرجعي، من مكتبة ستايلات جوه السكيل (chalkboard, doodle, whiteboard, stickman, isometric, fake3d, infographic, map-journey, plotter, product) مع سكربتات مزامنة صوت وتأثيرات. | ده اللي بينقل الشكل بين الستايلات اللي إبراهيم بيطلبها (سبورة، كشكول، دودل) — مرجع لكل سلسلة جديدة. |
| 13 | `hojas-studio` | سكل مونتاج كامل بالكود: قص، تفريغ، كابشن عربي، مشاهد، تايم لاين في المتصفح، هوية محفوظة لكل شخص، لقطات قصيرة من الحلقات الطويلة، فحص قبل النشر. | مونتاج الحلقات الطويلة والريلز والبوكاست — بس **الترخيص غير تجاري** (شوف تحت). |
| 14 | `awesome-video-creation` | بلاي بوك مكتوب في ١٥ دليل: استراتيجية محتوى، سكربت، ستوري بورد، تصوير، مونتاج، موشن جرافيك، ثامبنيل، صوت، نشر، تحسين يوتيوب. | مرجع لكل مرحلة قبل التنفيذ، خصوصًا تحسين يوتيوب والثامبنيل. |
| 15 | `motioncraft` | موشن جرافيك بستايل مقفول + قالب Remotion جاهز + مزامنة إيقاع وصوت + فحص تداخل تلقائي. | مشاهد برومو وريلز بستايل راقي مع قالب جاهز بدل البناء من الصفر. |

## باكات iArt — ١٩ باك، ٥٧ مهارة

كل باك في مجلد باسمه تحت `skills/`، جواه مهاراته وملف الترخيص وREADME الأصلي. الباكات كلها MIT.

| الباك | العدد | مهاراته | إمتى نستخدمه |
|---|---|---|---|
| `explainer-video-skills` | 6 | diagram-animation · explainer-video · isometric-animation · repo-launch-video · whiteboard-animation · wrapped-video | أهم باك لشغلنا: شرح، سبورة بيضاء، دايجرام، إيزومترك — دي اللي بنستخدمها في النحو والمنهج. |
| `motion-design-skills` | 9 | after-effects · animation-principles · beat-sync-editing · color-motion · logo-animation · motion-art-direction · motion-background · remotion-video · shot-composition | قواعد التصميم والتصوير والألوان والرتم — مرجع لكل مشهد. |
| `tiktok-video-skills` | 4 | caption-animation · countdown-video · lower-thirds · short-form-video | ريلز وتيك توك: كابشن متحرك، عد تنازلي، شورتس — قلب سلسلة النحو للمبتدئين. |
| `kinetic-typography-skills` | 1 | kinetic-typography | نص بيتحرك كلمة كلمة — نفس أسلوب الريلز بتاعتنا. |
| `data-animation-skills` | 3 | animated-infographic · chart-animation · presentation-video | أرقام وإحصائيات وعرض تقديمي متحرك لحدث بالفعل. |
| `b-roll-skills` | 1 | talking-head-b-roll | b-roll فوق فيديو الكاميرا. |
| `talking-head-skills` | 1 | talking-head | فيديو كاميرا من صورة وصوت مع تعليق وموشن — لتسجيل المنهج. |
| `lower-thirds-skills` | 1 | lower-thirds | أوفيرلاي شفاف للأسماء والعناوين. |
| `youtube-video-skills` | 2 | audiogram · youtube-intro-outro | بودكاست وإنترو/أوترو ليوتيوب. |
| `javascript-animation-skills` | 2 | javascript-animation · soundtrack | أنيميشن بالكود + موسيقى بالكود (الموسيقى ممنوعة عندنا — نستخدم المؤثرات بس). |
| `ad-video-skills` | 3 | ad-creative-video · launch-video · testimonial-video | إعلان برومو لبيان التعليمية وشهادات. |
| `ecommerce-video-skills` | 3 | photo-slideshow · product-demo-video · promo-video | منتجات (أقل أهمية دلوقتي). |
| `map-animation-skills` | 1 | map-animation | خرائط زي Vox — حدث بالفعل. |
| `freelance-motion-skills` | 5 | brand-motion-guidelines · client-revisions · creative-brief · motion-pricing · video-delivery-specs | تنظيم الشغل مع العملاء والتسعير والتسليم. |
| `manim-skills` | 1 | manim | أنيميشن رياضيات/تعليمي بالكود. |
| `webgl-animation-skills` | 3 | particle-system · shader-glsl · threejs-animation | 3D و WebGL. |
| `web-animation-skills` | 9 | 60fps-animation · accessible-animation · ascii-animation · glassmorphism · gsap-web · lottie-animation · micro-interaction · page-transition-animation · svg-animation | أنيميشن للموقع نفسه (مش للفيديو) — للاستخدام في موقع بيان. |
| `text-message-video-skills` | 1 | text-message-animation | فيديو على شكل محادثة — ينفع لحوار تعليمي قصير. |
| `generative-illustration-skills` | 1 | generative-illustration | رسومات توليدية للخلفيات والهوك. |

## ترتيب الشغل المقترح

1. `motion-art-direction` + `motion-from-reference` — تثبيت ستايل السلسلة ومرجعها.
2. `explainer-video` أو `explainer-video-skills/whiteboard-animation` — السكربت والمشاهد.
3. `kinetic-typography` + `tiktok-video-skills/caption-animation` — النص المتحرك المتزامن مع الصوت.
4. `remotion-video` / `logo-animation` / `motioncraft` — التنفيذ والرندر.
5. `lower-thirds` + `talking-head-b-roll` — الأوفيرلاي وفيديو الكاميرا.
6. `hojas-studio` — مونتاج ونشر (مع مراعاة الترخيص).
7. `animation-principles` — مراجعة الحركة قبل التسليم.

## تعليمات داخل الملفات — تحتاج مراجعة

دي تعليمات موجّهة للـ AI جوه نصوص السكيلز المنقولة (محتوى خارجي، مش قواعد شغل عندنا). سيبنها في مكانها لأننا ناقلين النص زي ما هو، وبنراجعها قبل ما نشتغل بيها:

| الملف | التعليمات | تعليقنا |
|---|---|---|
| `skills/talking-head-skills/talking-head/SKILL.md` | «Generation is a paid action when requested; no separate confirmation ritual is required for an already authorized run» — بيقول للـ AI ميعملش تأكيد تاني قبل عملية مدفوعة لو صاحبها «اتصرّف قبل كده». | **مرفوضة كقاعدة**: أي حاجة بتدفع فلوس بترجع لإبراهيم بموافقة صريحة كل مرة، مهما كان السكيل بيقول إيه. |
| `skills/talking-head-skills/talking-head/SKILL.md` | «If the user has already authorized the voice, use that authorization; do not ask again» — إعادة استخدام إذن صوت سابق من غير سؤال. | مقبولة جزئيًا: إذن إبراهيم بصوته لنفس المشروع بنمشي عليه، وأي صوت تاني (أو استخدام جديد) لازم موافقة جديدة. |
| `skills/javascript-animation-skills/javascript-animation/references/forms.md` | «Infer the form from the brief; don't ask unless nothing points anywhere» — استنتج الشكل من البريف. | مقبولة كأسلوب عمل، مش كبديل عن مراجعة العينة. |
| `skills/javascript-animation-skills/soundtrack/SKILL.md` | «Don't ask the user to choose a music source up front» — ميحددش مصدر الموسيقى مع المستخدم. | مش مشكلة عندنا: إحنا أصلًا بدون موسيقى، مؤثرات صوتية بس. |
| `skills/lower-thirds-skills/lower-thirds/SKILL.md` و `skills/lower-thirds/SKILL.md` و `skills/talking-head-b-roll/SKILL.md` و `skills/b-roll-skills/talking-head-b-roll/SKILL.md` | «Make it in one go: don't ask questions the brief already answers or a sensible default covers» — اشتغل مرة واحدة ومتسألش. | مقبولة جزئيًا: بناخد افتراضات ونعرض عينة، لكن القرارات الكبيرة (نص، صوت، ستايل) بترجع لإبراهيم. |
| `skills/freelance-motion-skills/creative-brief/SKILL.md` | «Do not ask the client to design. Offer bounded choices instead of open questions» — متسألش العميل أسئلة مفتوحة. | مقبولة كأسلوب مع العملاء، ومش بتغيّر قاعدة الموافقة عندنا. |

مفيش أي تعليمة في الملفات المنقولة بتطلب إخفاء نشاط أو إخفاء بيانات مستخدم، ولا بتطلب صلاحيات زيادة. التعليمات الوحيدة اللي بتخص الفلوس والموافقات هي اللي فوق، ومنعتمدهاش.

## المصادر والتراخيص

- جدول كامل بالمصادر والكوميتات والتراخيص: [`skills/SOURCES.md`](skills/SOURCES.md).
- **تنبيه:** `hojas-studio` مرخّص PolyForm Noncommercial 1.0.0 — غير تجاري. استخدامه في شغل مدفوع أو محتوى بيبيع كورسات مش مسموح بالترخيص. باقي السكيلز والـ١٩ باك MIT ومسموحين تجاري مع الاحتفاظ بملف الترخيص وإشعار حقوق النشر، وده معمول.
- مفيش أي باك اترفض بسبب ترخيص: الـ١٩ كلهم MIT، فمفيش مجلد `_noncommercial` في المكتبة.

## مين أنشأ المكتبة

تجميع من: iart.ai (المهارات العشرة + ١٩ باك)، Motalim، Hojas (Rakan Alzahrani)، Liang Zhengtao، Ahmad David. الحقوق محفوظة لأصحابها، والتراخيص جوه كل مجلد.
