# قالب موشن جرافيك عربي عمودي 1080×1920

قالب جاهز لصناعة فيديو موشن جرافيك عربي عمودي (ريلز / تيك توك / ستوري)، مبني على Remotion. بتكتب المشاهد في ملف `video.json` واحد، والقالب يطلّع الفيديو بحركة ومؤثرات صوتية متزامنة وتعليق صوتي، ومعاه لوحة تحكم HTML تعدّل فيها كل حاجة وتصدّر MP4 من المتصفح.

## المحتويات

- `SKILL.md` — دليل الاستخدام الكامل: أنواع المشاهد، الحقول، الثيمات، الأصوات، ولوحة التحكم.
- `template/` — مشروع Remotion: `src/` للمشاهد والثيمات، `public/` للأصوات والخطوط، `editor/` للوحة التحكم.
- `scripts/` — سكربتات التجهيز والرندر واللوحة والتعليق الصوتي.

## التشغيل

المتطلبات: Node.js 18+، Python 3، ffmpeg.

1. التجهيز (ينزّل الحزم ويجهّز مجلد العمل `~/motion-work`):

   ```bash
   bash scripts/setup.sh
   ```

2. معاينة في Remotion Studio:

   ```bash
   cd ~/motion-work && npm run studio
   ```

3. رندر فيديو:

   ```bash
   bash scripts/render.sh template/src/video.json out.mp4
   ```

   قبل الرندر بيطلع `out/preview.png` تراجعه للتأكد إن النص مش طالع برا الشاشة.

4. لوحة التحكم:

   ```bash
   bash scripts/editor.sh template/src/video.json editor.html
   ```

   الناتج `~/motion-work/out/editor.html` — افتحه في Chrome، عدّل اللي تحبه، وصدّر MP4 من المتصفح.

5. التعليق الصوتي (اختياري):

   ```bash
   python3 scripts/voiceover.py <video.json>
   ```

   بيستخدم Gemini أو ElevenLabs لو المفاتيح موجودة في البيئة، وإلا edge-tts أو Piper.

## ملاحظات

- المقاس الافتراضي 9:16 (1080×1920)، والصيغ التانية (4:5، 1:1، 16:9) من `format` في `video.json`.
- الألوان والخطوط والهوية كلها من `theme` في `video.json`.
- المؤثرات الصوتية في `template/public/sfx` والخطوط في `template/public/fonts`.
