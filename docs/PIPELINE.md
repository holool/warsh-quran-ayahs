<div dir="rtl" lang="ar">

# منهجية البناء والتقطيع والمحاذاة (`PIPELINE.md`)

بُنيت المجموعة عبر خط إنتاج آلي متكامل ومراجَع يضمن نظافة التقطيع عند وقفات القارئ الحقيقية، ودقة المحاذاة الفونيمية برواية ورش عن نافع، ومطابقة أحكام التجويد في حالتي الوقف والوصل.

## مراحل خط الإنتاج

1. **المصادر الصوتية**: تلاوات كاملة وموثّقة للسور برواية ورش عن نافع من Way2Quran وMP3Quran، مع تحويل موحّد إلى FLAC دون فقد (16 كيلوهرتز، قناة واحدة).
2. **كشف الوقفات الطبيعية**: تحديد مواضع النَّفَس والوقف بدقة باستخدام نموذج `obadx/recitation-segmenter-v2`.
3. **المطابقة النصية مع المصحف**: تفريغ كل مقطع تنفّسي بنموذج `tarteel-ai/whisper-base-ar-quran` ومطابقته مع نص رواية ورش بالرسم العثماني الصادر عن مجمع الملك فهد (الإصدار 05).
4. **التقطيع عند حدود الآيات والوصل**: يتم التقطيع حصرًا داخل الوقفات بحيث يبدأ كل مقطع ببداية آية وينتهي بنهاية آية. عند وصل القارئ لآيتين أو أكثر في نفس واحد تُحفَظ الآيات معًا كمقطع وصل (`is_wasl = true`).
5. **المحاذاة القسرية الفونيمية (40 ميلي ثانية)**: محاذاة الصوت مع التسلسل الفونيمي لرواية ورش (`quranic-phonemizer`, `riwayah="warsh"`) باستخدام نموذج CTC المخصّص لرواية ورش (`Haitam03/warsh-ctc-v2`). في مقاطع الوصل تُولَّد صيغة الوصل الفعلية عند التقاء الآيتين (الإدغام، الإخفاء، الإقلاب، النقل، المدود، التقاء الساكنين) بدل صيغة الوقف.
6. **ضبط الجودة الصارم**:
   - معدل الخطأ الفونيمي (`alignment_per`) ≤ **5%** (الوسيط الفعلي للمجموعة المقبولة = **0.0%**، وتطابق تام بنسبة **67%**).
   - مدة المقطع بين **1.2 ثانية** و**28.0 ثانية**.
   - مستوى الإشارة (`RMS`) ≥ **0.005**.
   - نسبة التشبّع الصوتي (`clipping`) ≤ **1%**.

## إحصاءات التصفية والجودة

| البند | العدد |
|---|---|
| المقاطع المقبولة نهائيًا | **164,819** مقطعًا (**548.9 ساعة**) |
| — آية واحدة في نَفَس واحد (`waqf`) | 106,672 |
| — آية واحدة بوقف داخلي (`waqf_internal`) | 52,362 |
| — آيات موصولة دون وقف (`wasl`) | 5,785 |
| المقاطع المستبعَدة بالمدة (> 28s أو < 1.2s) | 18,824 |
| المقاطع المستبعَدة بمعدل الخطأ (`PER > 5%`) | 10,224 |
| المقاطع المستبعَدة بالتشبّع الصوتي | 6,151 |
| أخطاء محاذاة مستبعَدة | 23 |
| ملفات تالفة أو صامتة | 0 |

## تصنيف مدّ البدل (`badal_school`)

يُحتسب تصنيف `badal_school` لكل قارئ من نسبة وسيط مدة `madd_badal` إلى وسيط مدة `madd_tabii` (`badal_tabii_ratio` في تكوين `reciters`):

| التصنيف | الوصف | عدد القرّاء | عدد المقاطع |
|---|---|---:|---:|
| `qasr_2` | قصر البدل (حركتان) | 20 | 61,044 |
| `tawassut_4` | توسط البدل (4 حركات) | 1 | 300 |
| `ishbaa_6` | إشباع البدل (6 حركات) | 38 | 102,898 |
| `unknown` | عدد عينات غير كافٍ للتصنيف | 9 | 577 |

</div>

---

# Segmentation & Alignment Pipeline

1. **Source Ingestion**: Full-surah Warsh ʿan Nāfiʿ recitations from Way2Quran and MP3Quran, normalized to 16 kHz mono lossless FLAC.
2. **Breath & Pause Segmentation**: Neural pause detection via `obadx/recitation-segmenter-v2`.
3. **Mushaf Text Alignment**: Quran ASR transcription (`tarteel-ai/whisper-base-ar-quran`) matched against KFGQPC Warsh Uthmani text (v05).
4. **Ayah & *Waṣl* Boundary Slicing**: Cuts occur strictly inside natural reciter pauses at ayah boundaries; consecutive ayahs recited in a single breath remain together as `is_wasl = true`.
5. **Warsh Phoneme Forced Alignment**: 40 ms frame forced alignment using `Haitam03/warsh-ctc-v2` against canonical `quranic-phonemizer` (`riwayah="warsh"`) phonemes, applying full connected *waṣl* phonology across inter-ayah junctions.
6. **Quality Verification**: Strict acceptance criteria (`PER ≤ 5%`, `1.2–28.0 s`, `RMS ≥ 0.005`, `clipping ≤ 1%`), achieving **0.0% median PER** and **67% exact zero-error phoneme match** across all 164,819 retained clips.
