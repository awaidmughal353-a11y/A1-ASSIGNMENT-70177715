# Machine Learning Experiments Across Multiple Data Modalities

**The University of Lahore**  
Department of Intelligent Systems  
**Subject:** Introduction to Artificial Intelligence (AI-101)  
**Academic Session:** Fall 2026

## Student Profile

| Particulars | Information |
|---|---|
| Student Name | Awaid Mughal |
| Roll Number | 70177715 |
| Section | B |
| Program | BS Robotics and Artificial Intelligence |
| Course Instructor | Dr. Muhammad Awais |

## 1. Introduction

This repository contains a collection of Machine Learning experiments designed to investigate how algorithms learn from different forms of data. The work is divided into three major categories, covering numerical information, combined structured and textual information, and sequence-based data generation.

The project includes nine independent tasks. Each task explores a specific real-world problem through data preparation, algorithm implementation, model evaluation and performance comparison.

## 2. Numerical Data Analysis – Pool A

The first category examines prediction problems where datasets consist primarily of numerical measurements.

### A1. Breast Tumour Classification
**Dataset:** Breast Cancer Wisconsin Diagnostic

This experiment uses cell-nucleus measurements to classify breast tumours into benign and malignant categories.

- Learning Type: Supervised Binary Classification
- Algorithms: Logistic Regression, SVM, Random Forest
- Evaluation: Recall, Precision, F1-score and ROC-AUC

### A2. Concrete Strength Prediction
**Dataset:** UCI Concrete Compressive Strength

The objective is to estimate the compressive strength of concrete by studying its composition and curing duration.

- Learning Type: Regression
- Algorithms: Linear Regression, Polynomial/Ridge Regression, Random Forest
- Evaluation: MAE, RMSE and R²

### A3. Dry Bean Variety Identification
**Dataset:** UCI Dry Bean Dataset

This task investigates the classification of seven bean varieties using their geometric and shape-related properties.

- Learning Type: Multi-Class Classification
- Algorithms: Logistic Regression, SVM, Random Forest
- Evaluation: Accuracy, Macro-F1 and Weighted-F1

## 3. Hybrid Data Processing – Pool B

The second category combines numerical attributes, categorical information and natural-language text to solve predictive tasks.

### B1. Fake Employment Advertisement Recognition
**Dataset:** Real or Fake Job Postings (EMSCAD)

This experiment aims to identify suspicious job advertisements by examining their descriptions, company information and other posting characteristics.

- Learning Type: Binary Classification
- Algorithms: Logistic Regression, Linear SVM, Random Forest
- Evaluation: Precision, Recall, F1-score, PR-AUC and ROC-AUC

### B2. Wine Critic Rating Estimation
**Dataset:** Wine Reviews (WineEnthusiast)

This task predicts professional wine ratings using written tasting descriptions alongside information such as price, country and wine variety.

- Learning Type: Regression
- Algorithms: Ridge Regression, Linear SVR, Gradient Boosting
- Evaluation: MAE, RMSE and R²

### B3. E-Commerce Clothing Feedback Classification
**Dataset:** Women's E-Commerce Clothing Reviews

The purpose of this experiment is to estimate customer satisfaction ratings from written product feedback and related customer information.

- Learning Type: Five-Class Classification
- Algorithms: Logistic Regression, Linear SVM, Random Forest
- Evaluation: Accuracy, Macro-F1 and Weighted-F1

## 4. Sequence-Based Learning – Pool C

The final category focuses on neural networks that generate meaningful language outputs from textual or visual inputs.

### C1. English–Urdu Neural Translation
**Dataset:** OPUS-100 English–Urdu

This experiment develops a translation system capable of converting English sentences into Urdu while considering language structure and word relationships.

- Learning Type: Sequence-to-Sequence Learning
- Models: GRU/LSTM Encoder-Decoder with Attention, MarianMT
- Evaluation: BLEU and chrF

### C2. Automated News Digest Generation
**Dataset:** XSum BBC News

This task explores automatic generation of short and informative summaries from longer news articles.

- Learning Type: Text-to-Text Generation
- Models: LSTM/GRU Encoder-Decoder, T5
- Evaluation: ROUGE-1, ROUGE-2 and ROUGE-L

### C3. Visual Content Description
**Dataset:** Flickr8k

This experiment combines computer vision and natural language processing to generate textual descriptions of photographs.

- Learning Type: Image-to-Text Generation
- Models: CNN Encoder with LSTM Decoder
- Evaluation: BLEU-1, BLEU-2, BLEU-3 and BLEU-4

## 5. Development Environment

The following tools and libraries are used throughout the experiments:

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Model implementation |
| Pandas | Dataset manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning algorithms |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| PyTorch / TensorFlow | Deep Learning implementation |
| Hugging Face | Pretrained neural models |
| GitHub | Source code management |

## 6. Experimental Methodology

Each dataset follows an organized experimental procedure:

1. Data acquisition and initial inspection.
2. Statistical exploration and visualization.
3. Data cleaning and transformation.
4. Feature extraction and preparation.
5. Selection of suitable algorithms.
6. Model fitting and training.
7. Hyperparameter optimization.
8. Testing with reserved evaluation data.
9. Interpretation and comparison of results.

## 7. Repository Layout

The repository uses separate directories to keep all nine experiments organized.

```text
AI101-ML-Assignment-70177715/
│
├── README.md
├── AI_DISCLOSURE.md
├── requirements.txt
│
├── A1_Breast_Cancer/
├── A2_Concrete_Strength/
├── A3_Dry_Bean/
│
├── B1_Fake_Job_Postings/
├── B2_Wine_Reviews/
├── B3_Clothing_Reviews/
│
├── C1_English_Urdu_Translation/
├── C2_News_Summarisation/
└── C3_Image_Captioning/
```

Every task directory should include its corresponding executed notebook, report, visualization files and dataset access instructions.

## 8. Installation and Execution

The experiments can be reproduced using the following procedure:

**Step 1:** Clone the GitHub repository.

**Step 2:** Install the project dependencies.

```bash
pip install -r requirements.txt
```

**Step 3:** Download the required dataset by following the instructions in the relevant task directory.

**Step 4:** Open the notebook using Jupyter Notebook.

**Step 5:** Execute the notebook sequentially to perform preprocessing, training and evaluation.

## 9. Expected Learning Outcomes

The project provides practical experience in:

- Understanding different machine learning data formats.
- Applying suitable preprocessing techniques.
- Developing classification and regression systems.
- Working with text processing and feature extraction.
- Implementing encoder-decoder neural architectures.
- Evaluating models through appropriate statistical metrics.
- Maintaining reproducible experiments using GitHub.

## 10. Submission Information

**Student:** Awaid Mughal  
**Roll Number:** 70177715  
**Section:** B  
**Department:** Intelligent Systems  
**University:** The University of Lahore  
**Course:** Introduction to Artificial Intelligence (AI-101)

**GitHub Repository: https://github.com/awaidmughal353-a11y/A1-ASSIGNMENT-70177715/edit/main/README.md
