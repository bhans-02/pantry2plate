# Pantry2Plate 🥘
**Find recipes you can cook with what's already in your kitchen, and see *why* each one was recommended.**

Most recipe search starts with a dish name. Pantry2Plate starts with your pantry: type the ingredients you have, and it ranks recipes by how well they fit, then shows exactly which ingredients match and which you're missing.

> M.S. Computer Science project, University of South Dakota (Advanced AI)

<!-- Add a screenshot or GIF of the Gradio app here, e.g. ![Pantry2Plate demo](images/demo.png) -->

---

## ✨ Features
- **Ingredient-first search:** enter comma-separated ingredients
- **Explainable results:** each recipe shows coverage, matched ingredients, missing ingredients and cooking steps
- **Optional filters:** cuisine and region
- **Hybrid ranking:** combines AI semantic similarity with how much of your pantry the recipe uses

## 🧠 How it works
1. **Data:** 9,482 cleaned recipes from the Hugging Face *Food Recipes* dataset (parsed, normalized, deduplicated)
2. **Representations:** TF-IDF vectors and 384-dimensional Sentence-BERT embeddings (`all-MiniLM-L6-v2`, pretrained, not fine-tuned)
3. **Ranking:**
   `score = 0.30 × semantic similarity + 0.70 × pantry coverage − 0.15 × missing-ingredient penalty`
4. **Interface:** Gradio

## 📊 Results
Evaluated on 20 fixed-seed queries in which 35% of a recipe's ingredients were hidden:

| Method | Hit@5 | Hit@10 | MRR@10 |
|---|---|---|---|
| Jaccard | 1.000 | 1.000 | 0.975 |
| TF-IDF | 0.950 | 0.950 | 0.925 |
| Sentence-BERT | 1.000 | 1.000 | 0.900 |
| **Hybrid** | **1.000** | **1.000** | **1.000** |

- The ablation showed that combining semantic similarity and coverage beats using either one alone.
- The ranking stayed stable across semantic weights from 0.0 to 0.8.

**Limitations:** small, controlled benchmark (20 queries, target recipe kept in the corpus). No user study yet, and quantities, substitutions and dietary needs aren't modeled.

## 🎨 Design thinking
Recommendation systems often feel like a black box. Showing **matched vs. missing ingredients** next to every result lets users judge a recommendation for themselves, which builds trust in the AI.

## 🚀 Run it
1. Open `Pantry2Plate.ipynb` in **Google Colab** or Jupyter.
2. Click **Run all**. The notebook installs its packages, downloads the dataset, and launches the Gradio app.
3. Or install locally first with `pip install -r requirements.txt`.

## 📄 Paper
[Pantry2Plate paper (PDF)](Pantry2Plate_Paper.pdf)

## 🛠 Tech
Python · Sentence-Transformers · scikit-learn · pandas · Gradio
