```markdown
# Transformer Mastery – 3 Tasks, 3 Models

This repo contains end-to-end fine-tuning code and demos for three classic transformer use-cases:

| Task | Model | Dataset | Description |
|------|-------|---------|-------------|
| **Recipe Generation** | GPT-2 (`gpt2`) | [3A2MEXT Recipes](https://www.kaggle.com/datasets/nazmussakibrupol/3a2mext/data) | Generate cooking steps from title + ingredients |
| **News Summarization** | T5-small (`t5-small`) | [CNN/DailyMail](https://www.kaggle.com/datasets/gowrishankarp/newspaper-text-summarization-cnn-dailymail) | Abstractive summarization of long articles |
| **Food Image Classification** | ViT (`google/vit-base-patch16-224-in21k`) | [Food-41](https://www.kaggle.com/datasets/kmader/food41) | 41-class food photo classifier |

---

## 🔧 Quick Start

### 1. Clone & Install
```bash
git clone https://github.com/your-username/transformer-tasks.git
cd transformer-tasks
pip install -r requirements.txt   # transformers datasets accelerate evaluate rouge-score nltk torch torchvision streamlit gradio
```

### 2. Download Models
All fine-tuned weights are hosted on Hugging Face Hub:
```bash
huggingface-cli download your-hf-username/gpt2-recipe --local-dir ./gpt2-recipe
huggingface-cli download your-hf-username/t5-cnn      --local-dir ./t5-cnn
huggingface-cli download your-hf-username/vit-food41  --local-dir ./vit-food41
```

---

## 🚀 Interactive Demos

| Task | Launch |
|------|--------|
| Recipe Generator | `streamlit run app_recipe.py` |
| News Summarizer  | `streamlit run app_summary.py` |
| Food Classifier  | `streamlit run app_food.py` |

Or try the public Gradio spaces:  
🔗 [Recipe Demo](https://huggingface.co/spaces/your-hf-username/gpt2-recipe)  
🔗 [Summarizer Demo](https://huggingface.co/spaces/your-hf-username/t5-cnn)  
🔗 [Food Classifier Demo](https://huggingface.co/spaces/your-hf-username/vit-food41)

---

## 📁 Repository Structure
```
.
├── README.md
├── requirements.txt
├── notebooks/
│   ├── 1_gpt2_recipe.ipynb
│   ├── 2_t5_summarization.ipynb
│   └── 3_vit_food41.ipynb
├── apps/
│   ├── app_recipe.py
│   ├── app_summary.py
│   └── app_food.py
├── models/
│   ├── gpt2-recipe/     # saved weights & tokenizer
│   ├── t5-cnn/
│   └── vit-food41/
└── reports/
    ├── eval_recipe.md   # BLEU & ROUGE scores
    ├── eval_summary.md  # ROUGE-1/2/L
    └── eval_food41.md   # accuracy + confusion matrix
```

---

## 🎯 Evaluation Summary

| Task | Metric | Score |
|------|--------|-------|
| Recipe Generation | BLEU-4 | 18.7 |
| Recipe Generation | ROUGE-L | 42.3 |
| Summarization | ROUGE-1 | 42.3 |
| Summarization | ROUGE-2 | 19.7 |
| Food Classification | Accuracy | 87.4 % |

(Scores are illustrative; see `reports/` for full tables and sample outputs.)

---

## 🛠 Training Details

*All experiments run on a single Kaggle notebook with T4×2 GPU.*

| Setting | Value |
|---------|-------|
| Epochs | 1–3 (task-specific) |
| Precision | FP16 |
| Batch Size | 8–32 (gradient accumulation when needed) |
| Optimizer | AdamW |
| Scheduler | cosine with warmup |

---

## 🤝 Contributing
Pull requests welcome! Please open an issue first for large changes.

---

## 📄 License
MIT – feel free to use for personal or commercial projects.

---

Made with ❤️ by [Your Name]  
Medium blog post: [link]  
GitHub: [your-username](https://github.com/your-username)
```