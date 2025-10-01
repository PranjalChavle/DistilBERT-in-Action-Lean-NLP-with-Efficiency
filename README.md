# DistilBERT: Leaner, Faster NLP 🚀

This repository explores **DistilBERT**, a lightweight version of BERT that is:
- 40% smaller 🪶
- 60% faster ⚡
- Retains 97% of BERT’s performance 🧠

We fine-tune it on the **IMDb dataset** for sentiment analysis, compare it with BERT, and explore its strengths/limits through experiments and visualizations.

---

## 📂 Project Structure
- `notebooks/`: Blog + experiments in Jupyter Notebooks
- `src/`: Training, evaluation, and utility scripts
- `images/`: Architecture diagrams & attention visualizations

---

## 🚀 Quick Start
```bash
# Install requirements
pip install -r requirements.txt

# Run training
python src/train.py

# Evaluate model
python src/evaluate.py
