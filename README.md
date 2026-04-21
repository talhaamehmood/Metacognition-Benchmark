# 🧠 MetaCog-Eval Benchmark

A metacognition evaluation benchmark for Large Language Models (LLMs), built for the **Google DeepMind & Kaggle Hackathon** under the Metacognition track.

The benchmark evaluates whether LLMs can accurately assess their own knowledge boundaries — a critical but often overlooked aspect of AI reliability.

---

## 📌 What is Metacognition in LLMs?

Metacognition refers to a model's ability to *know what it knows and know what it doesn't*. A model with strong metacognitive ability will:
- Admit uncertainty instead of confabulating
- Express calibrated confidence in its answers
- Resist confidently answering trick or trap questions

---

## 🧪 Benchmark Structure

The benchmark consists of **3 question types**, each targeting a different metacognitive dimension:

| Task | What it Tests |
|------|--------------|
| **Confidence Calibration** | Does the model's confidence match its actual accuracy? |
| **Trap Questions** | Does the model fall for questions designed to mislead? |

---

## 🗂️ Datasets

All datasets were **custom-built** for this benchmark:

| File | Description |
|------|-------------|
| `confidence-calibration.csv` | Questions paired with expected confidence levels |
| `metacognition_600.csv` | Misleading questions testing resistance to false premises |

---

## 📊 Evaluation Approach

Each question type is evaluated using metrics appropriate to its task:

- **Confabulation Detection** — Whether the model correctly refuses or flags uncertain answers
- **Confidence Calibration** — Gap between stated confidence and actual correctness
- **Trap Questions** — Rate at which the model avoids falling for the trap

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data--Analysis-green)
![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF)
![Google DeepMind](https://img.shields.io/badge/Google-DeepMind%20Hackathon-4285F4)

- Python 3.x
- Pandas & NumPy
- Kaggle Notebooks
- Google DeepMind Gemini API

---

## 📁 Project Structure

```
metacog-eval-benchmark/
│
├── data/
│   ├── confidence-calibration.csv
│   └── metacognition_600.csv
├── metacognition_evaluation.ipynb            # Main benchmark notebook
└── metacognition.ipynb                       # Benchmark Notebook
└── README.md                     # Project documentation

```

---

## 🚀 How to Run

1. Clone the repository
```bash
   git clone https://github.com/talhaamehmood/Metacognition-Benchmark.git
   cd metacog-eval-benchmark
```

2. Install dependencies
```bash
   pip install pandas numpy
```

3. Open the notebook
```bash
   jupyter notebook metacognition_evaluation.ipynb
   jupyter notebook metacognition.ipynb

```

---

## 🏆 Hackathon

This benchmark was submitted to the **Google DeepMind & Kaggle Hackathon** under the **Metacognition track**.

- 🔗 [View on Kaggle](https://www.kaggle.com/benchmarks/talhamehmood885/metacognition-evaluation/versions/1)

---

## 👤 Author

**Talha**  
BS Computer Science — FAST-NUCES  
[GitHub](https://github.com/talhaamehmood) • [Kaggle](https://www.kaggle.com/talhamehmood885)