# Text Sentence Similarity Model Selection using TOPSIS

**Author:** Mahim Katiyar  
**Institute:** Thapar Institute of Engineering and Technology, Patiala  
**Roll Number:** 1012303958  

---

## Project Overview

Text Sentence Similarity is a fundamental task in Natural Language Processing (NLP) that measures how semantically similar two sentences are. It plays a crucial role in applications such as semantic search, plagiarism detection, question answering, and information retrieval.

In this project, multiple pre-trained language models are evaluated for the task of text sentence similarity, and the best model is selected using the TOPSIS (Technique for Order Preference by Similarity to Ideal Solution) multi-criteria decision-making method.

---

## Objective

- Evaluate multiple pre-trained models for sentence similarity  
- Compare models using multiple criteria  
- Apply the TOPSIS method to rank models objectively  
- Identify the most suitable model for real-world deployment  

---

## Dataset

### STS Benchmark (Semantic Textual Similarity)

- Source: Hugging Face (MTEB – STS Benchmark)
- Split used: Test set only
- Reason: Models are pre-trained; no training or fine-tuning is performed

Each data point consists of:
- `sentence1`
- `sentence2`
- `score` (0–5, normalized to 0–1)

---

## Pre-trained Models Evaluated

1. sentence-transformers/all-MiniLM-L6-v2  
2. sentence-transformers/paraphrase-MiniLM-L12-v2  
3. sentence-transformers/all-mpnet-base-v2  
4. distilbert-base-uncased  
5. roberta-base  

---

## Evaluation Criteria (TOPSIS Parameters)

| Criterion | Type |
|---------|------|
| Pearson Correlation | Benefit (+) |
| Inference Time (s/sample) | Cost (−) |
| Model Size (MB) | Cost (−) |
| Computational Cost | Cost (−) |
| Deployment Ease | Benefit (+) |

---

## Evaluation Methodology

- Sentence embeddings were generated using pre-trained models  
- Cosine similarity was computed for each sentence pair  
- Pearson correlation was calculated against ground truth similarity  
- Inference time and model size were measured  
- All evaluation metrics were stored in CSV files  

---

## Model Performance Comparison

### Pearson Correlation Comparison

![Correlation Comparison](correlation_comparison.png)

---

### Inference Time Comparison

![Inference Time Comparison](inference_time_comparison.png)

---

### Model Size Comparison

![Model Size Comparison](model_size_comparison.png)

---

## TOPSIS Analysis

The TOPSIS method was applied using normalized and weighted evaluation parameters to identify the model closest to the ideal solution.

### TOPSIS Score Comparison

![TOPSIS Score Comparison](topsis_score_comparison.png)

---

## Final TOPSIS Ranking

| Rank | Model | TOPSIS Score |
|----|------|-------------|
| 1 | sentence-transformers/all-MiniLM-L6-v2 | 0.999 |
| 2 | sentence-transformers/paraphrase-MiniLM-L12-v2 | 0.919 |
| 3 | distilbert-base-uncased | 0.573 |
| 4 | sentence-transformers/all-mpnet-base-v2 | 0.496 |
| 5 | roberta-base | 0.000 |

---

## Generated Files

- `Topsis_for_pretrained_models.ipynb` – Complete implementation notebook  
- `model_evaluation_metrics.csv` – Model-wise evaluation metrics  
- `topsis_model_ranking.csv` – Final TOPSIS scores and ranks  
- `correlation_comparison.png`  
- `inference_time_comparison.png`  
- `model_size_comparison.png`  
- `topsis_score_comparison.png`  

---

## Key Findings

- sentence-transformers/all-MiniLM-L6-v2 provides the best balance between accuracy, speed, and efficiency  
- Larger models with high accuracy are penalized due to higher computational and deployment costs  
- TOPSIS enables objective, multi-criteria model selection  

---

## Conclusion

This project demonstrates that selecting a pre-trained NLP model solely based on accuracy is insufficient. By applying TOPSIS, a balanced evaluation considering performance and practicality is achieved. The results confirm sentence-transformers/all-MiniLM-L6-v2 as the most suitable model for text sentence similarity tasks.

---

## Future Work

- Extend analysis to multilingual datasets  
- Include energy consumption as an evaluation criterion  
- Evaluate fine-tuned variants of the models  

---

## Technologies Used

- Python  
- Pandas, NumPy  
- Sentence-Transformers  
- PyTorch  
- Matplotlib, Seaborn  

---

## Acknowledgements

- Hugging Face  
- Sentence-Transformers Library  
- Thapar Institute of Engineering and Technology  
