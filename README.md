#  Mental Health Detection via Social Media Posts  
**NLP | Transformers | BERT | RoBERTa | Machine Learning**

This project classifies **mental-health conditions** from social-media posts using both traditional ML models and advanced Transformer-based architectures.  
The dataset consists of **168,000+ Reddit posts** across **8 psychological categories**, making the task highly imbalanced and challenging.

---

## Project Highlights

- Developed and compared **four models**:  
  - Logistic Regression  
  - XGBoost  
  - MiniLM  
  - **Polished Mental-RoBERTa (best performer)**  

- Achieved strong performance:  
  - **0.85 Accuracy**  
  - **0.84 Macro F1**  
  - **0.85 Weighted F1**

- Improved macro F1 from **0.81 → 0.84** using:
  - Domain-specific fine-tuning  
  - Class-weighting  
  - Focal Loss  
  - Balanced sampling

- Complete NLP pipeline implemented:
  ✔ Preprocessing   
  ✔ TF-IDF Vectorization  
  ✔ Sentiment Analysis (VADER/TextBlob)  
  ✔ Transformer Tokenization  
  ✔ Custom PyTorch Training Loop  
  ✔ Confusion Matrix & Error Analysis  

---

##  Mental Health Labels

The dataset includes 8 classes:

- OCD  
- Addiction  
- ADHD  
- Anxiety  
- Autism  
- BPD  
- Depression  
- PTSD  

---

##  Model Comparison

Macro F1 is the **primary metric** because it weighs all classes equally and reflects model performance on minority disorders such as Autism or BPD.  
Our best Transformer model—**Polished Mental-RoBERTa**—achieved the highest and most balanced results.

| Model                     | Accuracy | Macro F1 | Weighted F1 |
|---------------------------|----------|----------|--------------|
| Logistic Regression       | 0.82     | 0.81     | 0.82         |
| XGBoost                   | 0.82     | 0.81     | 0.82         |
| MiniLM                    | 0.85     | 0.83     | 0.85         |
| **Polished Mental-RoBERTa** | **0.85** | **0.84** | **0.85**     |

---


