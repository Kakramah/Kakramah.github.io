# kakramah.github.io

البوابة الرئيسية لأعمال خلدون عكرمة المنشورة: https://kakramah.github.io/

## إضافة عمل

1. أضف العمل بالكاتب الواحد `python3 ~/studio/scripts/بوابة-المشاريع.py` (يكتب `projects.json` في `works` أو `clients` أو `tools`، ولا يُعدَّل باليد)، ولقطةً له في `images/thumb-<repo>.webp` بمقاس 640×360.
2. شغّل `python3 build.py`. يبني `index.html` ويحسب العدد والشهور بنفسه.
3. شغّل بوابة الويب من جذر المستودع: `bash ~/khaldoun-projects/khaldoun-web-starter/scripts/بوابة-الويب.sh`.

لا تعدّل `index.html` يدوياً؛ التعديل مكانه `index.template.html` أو `projects.json`.

## المرجعية

المشروع مبني وفق قواعد الويب (بُني أول مرة على الإصدار 4.1؛ نسختها الوحيدة اليوم `~/khaldoun-projects/khaldoun-web-starter/docs/قواعد-الويب.md`)، والبوابة الآلية `~/khaldoun-projects/khaldoun-web-starter/scripts/بوابة-الويب.sh`. الهوية والتوكنات في `DESIGN.md`.

## الخطوط

| الخط | الترخيص | المصدر |
|---|---|---|
| Tajawal (400 · 500 · 700) | SIL Open Font License 1.1، `fonts/OFL-Tajawal.txt` | `google/fonts/ofl/tajawal` |
| Noto Naskh Arabic (متغيّر 400 إلى 700) | SIL Open Font License 1.1، `fonts/OFL-NotoNaskhArabic.txt` | `google/fonts/ofl/notonaskharabic` |

الخطوط مقلّمة على العربية واللاتينية الأساسية والأرقام والترقيم، ومستضافة محلياً.

## النموذج

يرسل إلى Web3Forms بمفتاح علني بطبعه (دستور الويب §4.10.3)، مع حقل مصيدة ومهلة 30 ثانية بين إرسالين.
