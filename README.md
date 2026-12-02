# Lightweight-Medical-Classifier
Development of a resource-efficient Natural Language Processing (NLP) model (under 1 million parameters) designed for the classification and analysis of oncology-related medical texts. The model aims to extract key insights from unstructured medical abstracts (e.g., PubMed dataset) while maintaining a low computational footprint to run on standard hardware.

Dataset: PubMed abstracts (oncology subset) / TCGA text data.
· Tech Stack: Python, Scikit-learn (TF-IDF + SVM) или Hugging Face (TinyBERT/DistilBERT).
· Features: Multi-class classification (cancer types, treatment methods), entity extraction.