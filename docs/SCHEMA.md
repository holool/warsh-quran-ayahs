<div dir="rtl" lang="ar">

# مخطط البيانات والحقول (`SCHEMA.md`)

تتوفّر المجموعة في ثلاثة تكوينات Parquet متطابقة الصفوف على Hugging Face (`holool-ai/warsh-quran-ayahs`):
- **`default`**: الصوت الكامل (16 كيلوهرتز FLAC دون فقد) + جميع حقول المحاذاة والأحكام (183,320 صفًا في 252 ملف Parquet، بحجم 60.1 غيغابايت).
- **`metadata`**: الصفوف والحقول نفسها دون العمود الصوتي `audio` (183,320 صفًا، بحجم ~196 ميغابايت).
- **`reciters`**: سجل واحد لكل قارئ من القرّاء الـ 68 مع إحصاءاته التفصيلية وبيانات المصدر.

## الحقول الكاملة لكل مقطع

</div>

| Field | Type | Description (EN) | الوصف (AR) |
|---|---|---|---|
| `id` | `string` | `{reciter_id}_{surah}_{ayah}` or `{reciter_id}_{surah}_{first}-{last}` for *waṣl* | معرّف فريد للمقطع (السورة والآية أو نطاق الآيات الموصولة) |
| `audio` | `Audio` | 16 kHz mono lossless FLAC (`default` config only) | ملف صوتي FLAC دون فقد بتردد 16 كيلوهرتز وقناة واحدة |
| `reciter_id` | `string` | Canonical reciter slug | المعرّف الموحّد للقارئ |
| `reciter_name_ar` | `string` | Reciter name in Arabic | اسم القارئ بالعربية |
| `reciter_name_en` | `string` | Reciter name in English | اسم القارئ بالإنجليزية |
| `country_code` | `string` | ISO country code when listed by the source | رمز بلد القارئ عند توفره في المصدر |
| `riwayah` | `string` | `warsh_an_nafi_azraq` | الرواية المعتمدة (`warsh_an_nafi_azraq`) |
| `tariq_evidence` | `string` | `explicit` (source explicitly states Ṭarīq al-Azraq) or `assumed` (source states Warsh ʿan Nāfiʿ) | توثيق الطريق في المصدر (`explicit` أو `assumed`) |
| `badal_school` | `string` | Per-reciter *madd al-badal* length class: `qasr_2`, `tawassut_4`, `ishbaa_6`, or `unknown` | تصنيف مقدار مدّ البدل للقارئ (`qasr_2` / `tawassut_4` / `ishbaa_6`) |
| `surah` | `int` | Surah number (`1`–`114`) | رقم السورة (`1`–`114`) |
| `ayah` | `int` | Starting ayah number (Kufi 6,236 count paired with KFGQPC Warsh text) | رقم الآية الأولى (وفق العدّ الكوفي 6,236 آية مع نص ورش العثماني) |
| `ayah_end` | `int` | Ending ayah number (equals `ayah` for single-ayah clips) | رقم الآية الأخيرة في المقطع |
| `surah_name_ar` | `string` | Arabic surah name | اسم السورة بالعربية |
| `surah_name_en` | `string` | English surah name | اسم السورة بالإنجليزية |
| `page` | `int` | Mushaf page number (`1`–`604`) of the first ayah | رقم صفحة المصحف (`1`–`604`) |
| `juz` | `int` | Juz number (`1`–`30`) of the first ayah | رقم الجزء (`1`–`30`) |
| `text_uthmani_warsh` | `string` | KFGQPC Warsh Uthmani text (joined with a space for *waṣl* clips) | النص العثماني لرواية ورش من مجمع الملك فهد |
| `is_wasl` | `bool` | `true` when the reciter joined two or more ayahs continuously without pausing | `true` عند وصل آيتين أو أكثر دون وقف |
| `segment_type` | `string` | `waqf` (single breath), `waqf_internal` (ayah with internal breath pause), or `wasl` (joined ayahs) | نوع المقطع (`waqf` أو `waqf_internal` أو `wasl`) |
| `has_repeat` | `bool` | `true` when the reciter paused and repeated from an earlier word, in *waṣl* or `waqf_internal` clips (`phonemes`/`words` follow spoken audio) | `true` عند تكرار كلمة أو أكثر بعد الوقف، في مقاطع الوصل أو `waqf_internal` |
| `duration_ms` | `float` | Exact clip duration in milliseconds (minimum `1,200 ms`, no maximum; the longest clip is about 208 s) | مدة المقطع بالميلي ثانية |
| `alignment_per` | `float` | Audio-only phoneme error rate against canonical Warsh phonemes (`0.0`–`0.05`) | معدل الخطأ الفونيمي بين التعرّف الصوتي والتسلسل المرجعي (≤ 5%) |
| `local_short_vowel_ms` | `float` | Median short-vowel duration in the clip (reference unit for converting ms to *ḥarakāt*) | وسيط مدة الحركة القصيرة في المقطع لتحويل الملي ثانية إلى حركات |
| `phonemes` | `list[string]` | Canonical Warsh IPA-like phoneme sequence | التسلسل الفونيمي الكامل لرواية ورش |
| `phoneme_start_ms` | `list[float]` | Start timestamp (ms, 40 ms frame grid) per phoneme | زمن بداية كل فونيم بالميلي ثانية (إطارات 40 ms) |
| `phoneme_end_ms` | `list[float]` | End timestamp (ms, 40 ms frame grid) per phoneme | زمن نهاية كل فونيم بالميلي ثانية (إطارات 40 ms) |
| `words` | `list[struct]` | `{text, ayah, start_ms, end_ms, phoneme_start, phoneme_end_exclusive}` | قائمة الكلمات وأزمنتها ومؤشرات فونيماتها |
| `tajweed_spans` | `list[struct]` | `{rule_id, start_ms, end_ms, duration_ms, sound_ids}` (`sound_ids` index into `phonemes`) | مواضع أحكام التجويد وأزمنتها ومؤشرات أصواتها |
| `split` | `string` | Optional speaker-disjoint reference tag (`train` / `validation` / `test`) preserved inside Parquet rows; dataset loads unified | وسم مرجعي اختياري لتقسيم منفصل للقرّاء (المجموعة تُحمَّل موحّدة) |

## Technical Notes

- **Ayah numbering**: Uses the 6,236-ayah Kufi numbering paired with KFGQPC Warsh Uthmani text (v05) for interoperability with standard Quran benchmarks and tooling.
- **Speaker-disjoint partitioning**: The dataset is served as one unified split (`split="train"`, 183,320 clips). Users who want a pre-validated speaker-disjoint benchmark can filter on the `split` column (56 / 6 / 6 reciters, zero speaker overlap) or define their own partition by `reciter_id`.
