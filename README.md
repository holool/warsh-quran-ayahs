<div dir="rtl" lang="ar">

# مجموعة آيات القرآن الكريم برواية ورش عن نافع (`warsh-quran-ayahs`)

المستودع التوثيقي الرسمي لمجموعة الصوتيات القرآنية المفتوحة على Hugging Face:  
**[huggingface.co/datasets/holool-ai/warsh-quran-ayahs](https://huggingface.co/datasets/holool-ai/warsh-quran-ayahs)**

**183,320 مقطعًا صوتيًا · 749 ساعة · 68 قارئًا · 5,239,748 موضعًا لـ 45 حكمًا تجويديًا**  
بصيغة **FLAC دون فقد (16 كيلوهرتز، قناة واحدة)**، ومحاذاة دقيقة على مستوى **الكلمة والفونيم والحكم التجويدي** برواية **ورش عن نافع (من طريق الأزرق)**.

- **تغطية المصحف**: لكل آية من الآيات الـ 6,236 مقطع واحد على الأقل. لا حدّ أقصى لمدة المقطع (أطول مقطع نحو 208 ثوانٍ)؛ استخدم `duration_ms` لاختيار المقاطع القصيرة.

## محتويات التوثيق

- [مخطط البيانات والحقول الكامل (`docs/SCHEMA.md`)](docs/SCHEMA.md)
- [منهجية التقطيع والمحاذاة القسرية ومعايير الجودة (`docs/PIPELINE.md`)](docs/PIPELINE.md)
- [دليل القرّاء الـ 68 (`docs/RECITERS.md`)](docs/RECITERS.md)
- [التوزيع الكامل لأحكام التجويد الـ 45 (`docs/TAJWEED_RULES.md`)](docs/TAJWEED_RULES.md)

## الاستخدام السريع

</div>

```python
from datasets import load_dataset
import torch
from torch.utils.data import DataLoader

# بثّ المجموعة الكاملة (183,320 مقطعًا دون تقسيم مفروض)
ds = load_dataset("holool-ai/warsh-quran-ayahs", split="train", streaming=True)
ex = next(iter(ds))
print(ex["id"], ex["text_uthmani_warsh"], ex["words"][0], ex["tajweed_spans"][0])

# تنزيل البيانات الوصفية والمحاذاة فقط (~196 MB)
meta = load_dataset("holool-ai/warsh-quran-ayahs", "metadata", split="train")
reciters = load_dataset("holool-ai/warsh-quran-ayahs", "reciters", split="train")

# مثال تصفية حسب أحكام التجويد أو الوصل أو مدّ البدل
long_badal = meta.filter(lambda r: r["badal_school"] == "ishbaa_6" and not r["is_wasl"])
with_iqlab = meta.filter(lambda r: any(s["rule_id"] == "iqlab" for s in r["tajweed_spans"]))
wasl_only = meta.filter(lambda r: r["is_wasl"] and not r["has_repeat"])

# مثال PyTorch DataLoader
stream = ds.shuffle(seed=0, buffer_size=2_000)

def collate(batch):
    wavs = [torch.as_tensor(b["audio"]["array"], dtype=torch.float32) for b in batch]
    return {
        "audio": torch.nn.utils.rnn.pad_sequence(wavs, batch_first=True),
        "lengths": torch.tensor([len(w) for w in wavs]),
        "phonemes": [b["phonemes"] for b in batch],
    }

loader = DataLoader(stream, batch_size=8, collate_fn=collate)
```

---

# Warsh Quran Ayahs — Official Documentation

Official companion documentation repository for the Hugging Face dataset **[holool-ai/warsh-quran-ayahs](https://huggingface.co/datasets/holool-ai/warsh-quran-ayahs)**.

- **Scale**: 183,320 clips · 748.8 hours · 68 reciters · 5,239,748 Tajweed spans across 45 classes.
- **Coverage**: every one of the 6,236 ayahs has at least one clip. There is no maximum clip length (the longest is about 208 s); filter on `duration_ms` if you need short clips.
- **Format**: 16 kHz mono lossless FLAC in 252 Parquet shards (60.1 GB total; metadata-only config ~196 MB).
- **Unified release**: Published as a single unsplit corpus (`split="train"`) so downstream users define their own speaker or passage partitions.
- **Reference docs**:
  - [Full Schema Reference (`docs/SCHEMA.md`)](docs/SCHEMA.md)
  - [Segmentation & Alignment Pipeline (`docs/PIPELINE.md`)](docs/PIPELINE.md)
  - [Complete 68-Reciter Catalog (`docs/RECITERS.md`)](docs/RECITERS.md)
  - [45-Class Tajweed Rule Distribution (`docs/TAJWEED_RULES.md`)](docs/TAJWEED_RULES.md)

## License & Citation

- **Annotations & metadata**: CC BY 4.0.
- **Audio**: Copyright remains with respective reciters and publishers (Way2Quran, MP3Quran); distributed for research and educational use with per-row reciter attribution.
- **Text**: KFGQPC Warsh Uthmani script (v05).

```bibtex
@misc{holool_warsh_quran_ayahs_2026,
  title        = {Warsh Quran Ayahs: An Ayah-Segmented, Word-, Phoneme-, and Tajweed-Aligned Recitation Corpus},
  author       = {Holool AI},
  year         = {2026},
  howpublished = {\url{https://huggingface.co/datasets/holool-ai/warsh-quran-ayahs}}
}
```
