<div dir="rtl" lang="ar">

# مجموعة آيات القرآن الكريم برواية ورش عن نافع (`warsh-quran-ayahs`)

> [!IMPORTANT]
> **المجموعة غير متاحة للعموم بعد على Hugging Face.** لن يفتح رابطها ولن تعمل أمثلة التنزيل أدناه حتى يُعلَن نشرها. سنحدّث هذه الصفحة عند النشر.
>
> **The Hugging Face dataset is not public yet.** [Details in English](#warsh-quran-ayahs--official-documentation)

المستودع التوثيقي الرسمي لمجموعة الصوتيات القرآنية المفتوحة على Hugging Face:  
**[huggingface.co/datasets/holool-ai/warsh-quran-ayahs](https://huggingface.co/datasets/holool-ai/warsh-quran-ayahs)**

**164,819 مقطعًا صوتيًا · 549 ساعة · 68 قارئًا · 3,972,959 موضعًا لـ 45 حكمًا تجويديًا**  
بصيغة **FLAC دون فقد (16 كيلوهرتز، قناة واحدة)**، ومحاذاة دقيقة على مستوى **الكلمة والفونيم والحكم التجويدي** برواية **ورش عن نافع (من طريق الأزرق)**.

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

# بثّ المجموعة الكاملة (164,819 مقطعًا دون تقسيم مفروض)
ds = load_dataset("holool-ai/warsh-quran-ayahs", split="train", streaming=True)
ex = next(iter(ds))
print(ex["id"], ex["text_uthmani_warsh"], ex["words"][0], ex["tajweed_spans"][0])

# تنزيل البيانات الوصفية والمحاذاة فقط (~142 MB)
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

> [!IMPORTANT]
> **The dataset is not public on Hugging Face yet.** The dataset link and the download examples on this page will not work until it is released. We will update this page when it is.

Official companion documentation repository for the Hugging Face dataset **[holool-ai/warsh-quran-ayahs](https://huggingface.co/datasets/holool-ai/warsh-quran-ayahs)**.

- **Scale**: 164,819 clips · 548.9 hours · 68 reciters · 3,972,959 Tajweed spans across 45 classes.
- **Format**: 16 kHz mono lossless FLAC in 152 Parquet shards (44.23 GB total; metadata-only config ~142 MB).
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
