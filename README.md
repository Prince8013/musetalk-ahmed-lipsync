# MuseTalk 1.5 — تحريك شفايف على Colab (مجانًا)

نوتبوك جاهز يشغّل MuseTalk 1.5 على GPU مجاني من Colab، يقرا الكليب والصوت من Google Drive،
ويحفظ الفيديو الناتج بدقة 1080×1920 في نفس الفولدر.

## الخطوات (5 دوسات)
1. افتح لينك Colab من الريبو ده.
2. اضغط **Connect** (فوق على اليمين).
3. **Runtime** ← **Change runtime type** ← اختار **T4 GPU** ← **Save**.
4. **Runtime** ← **Run all**.
5. لما يطلب إذن Google Drive اضغط **Allow** واستنى.

مفيش أي تعديل في الكود، ومفيش مفاتيح API.

## الملفات المطلوبة في Drive
فولدر اسمه `MuseTalk_Ahmed` فيه:
- `ahmed_clip.mp4` (فيديو الوش)
- `speech.wav` (الصوت)

## الناتج
`ahmed_lipsync_1080x1920.mp4` + `sync_metrics.json` (قياس التزامن) + `contact.jpg` (لقطات للمراجعة)
كلهم في نفس فولدر `MuseTalk_Ahmed`.

## ملاحظة
الموديل: https://github.com/TMElyralab/MuseTalk (رخصة MIT).
