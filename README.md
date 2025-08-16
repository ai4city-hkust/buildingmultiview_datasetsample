# BuildingView Dataset (Sample)

A **publishable subset** of the BuildingView training data for **transparency and reproducibility**.  
This repository provides per-task image–label pairs, the **verbatim prompts** used in our experiments, and a few **supervision examples** to help others replicate our pipeline on a small scale.

> This is a *lightweight sample* (not the full dataset). It exposes our data design, label schema, and prompting strategy so others can quickly browse and reproduce the pipeline in miniature.

---

## Contents

```
dataset_sample_v1/
├─ data/
│  ├─ architecturetype/
│  │  ├─ images/                 # sample images
│  │  └─ labels.csv              # Filename, Label
│  ├─ exteriortype/              # same layout
│  ├─ floorcount/
│  ├─ propertyType/
│  ├─ green/
│  ├─ landuse/                   # multi-label: Labels e.g. "3;4;6"
│  ├─ swimmingpool/
│  ├─ wwr/
│  ├─ rooftype/
│  ├─ road/                      # multi-attribute: RCR, FD
│  └─ footprint/                 # multi-attribute: BD, LB, BDP
│
├─ PROMPTS.md                    # verbatim prompts extracted from the code
├─ TRAIN_EXAMPLES.jsonl          # a few supervision examples per task
├─ DATA_CARD.md                  # data card / datasheet
└─ LICENSE.txt                   # license and usage notes
```

- Every task has an `images/` directory and a `labels.csv`.  
- `PROMPTS.md` contains the **exact System Prompts** used in our runs.  
- `TRAIN_EXAMPLES.jsonl` shows several `(task, image path, expected_output)` examples.  
- `DATA_CARD.md` describes sources, labeling criteria, preprocessing, and compliance.  
- Replace `LICENSE.txt` with the appropriate license for your release.

---

## Tasks & Label Schema

### Single-label classification
| Task              | CSV Columns         | Notes                       |
|-------------------|---------------------|-----------------------------|
| `architecturetype`| `Filename, Label`   | Street-view                 |
| `exteriortype`    | `Filename, Label`   | Street-view                 |
| `floorcount`      | `Filename, Label`   | Integer floor count         |
| `propertyType`    | `Filename, Label`   | Street-view                 |
| `green`           | `Filename, Label`   | Vegetation cover class      |
| `swimmingpool`    | `Filename, Label`   | Binary (0/1)                |
| `wwr`             | `Filename, Label`   | Window-to-Wall Ratio class  |
| `rooftype`        | `Filename, Label`   | Remote sensing              |

### Multi-label classification
| Task      | CSV Columns         | Notes                                        |
|-----------|---------------------|----------------------------------------------|
| `landuse` | `Filename, Labels`  | `Labels` is semicolon-separated, e.g. `3;4;6` |

### Multi-attribute prediction
| Task        | CSV Columns             | Notes                                                  |
|-------------|-------------------------|--------------------------------------------------------|
| `road`      | `Filename, RCR, FD`     | Road Coverage Ratio & Functional Density               |
| `footprint` | `Filename, BD, LB, BDP` | Building Density / Large Building Count / Pattern      |

> For class definitions and exact output formats, refer to **PROMPTS.md** (verbatim, code-accurate).

---

## Quick Start

### 1) Clone
```bash
git clone https://github.com/<your-org>/<your-repo>.git
cd <your-repo>
```

### 2) Peek a task with Python
```python
import pandas as pd
from pathlib import Path
from PIL import Image

root = Path("dataset_sample_v1/data/architecturetype")
df = pd.read_csv(root / "labels.csv")
print(df.head())

img = Image.open(root / "images" / df.iloc[0]["Filename"])
img.show()
```

### 3) Read prompts and examples
- **Prompts**: `dataset_sample_v1/PROMPTS.md`
- **Supervision examples**: `dataset_sample_v1/TRAIN_EXAMPLES.jsonl`, e.g.:
```json
{"task":"propertyType","image":"data/propertyType/images/21.312505_-157.860033.jpeg","expected_output":"3"}
```

---

## How this sample was created

- **Stratified/coverage sampling** from the full dataset:  
  - Single-label tasks: ≤ *k* per class (default 10), ≤ 100 per task;  
  - Multi-label / multi-attribute tasks: coverage-oriented sampling over label/attribute combinations.  
- Images and their corresponding label rows were exported together.  
- Prompts were extracted **verbatim** from the production code.  
- JSONL examples illustrate the input/output shape only (not the full training set).

If you want to export a new sample yourself, follow the script/process described in `DATA_CARD.md` (or the accompanying code in the paper repo).

---

## Reproducibility Notes

- The paper reports **multi-seed evaluation**, **bootstrap 95% CIs**, and **one-sided significance tests vs. baseline**.  
- This sample includes **real prompts** and **label definitions**, enabling small-scale, end-to-end reproduction of training/inference and inspection of design choices.  
- Full data and training scripts: *(replace with link if public, otherwise describe access policy)*.

---

## License

This sample subset is provided for **academic, non-commercial** use.  
See `LICENSE.txt` for exact terms and attributions.  
For data ownership concerns, please contact the maintainers.

---

### Acknowledgments
We thank the data providers and the open-source community. See `DATA_CARD.md` and `LICENSE.txt` for attributions and usage terms.
