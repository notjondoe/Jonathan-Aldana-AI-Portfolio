# Academic Courses and Projects

**Jonathan S. Aldana**

**Applied AI and Robotics | Houston City College**

This directory documents my completed academic projects, technical implementations, evaluation results, and learning outcomes throughout the Applied AI and Robotics program.

## Project Directory

| Course | Project | Status |
|---|---|---|
| ITAI 1371 - Machine Learning | [Telco Customer Churn Prediction](#telco-customer-churn-prediction) | Completed |
| ITAI 1378 - Computer Vision | [Tattoo & Street Art Visual Classifier](#tattoo--street-art-visual-classifier) | Completed |
| ITAI 2373 - Natural Language Processing | [NewsBot Intelligence System 1.0](#newsbot-intelligence-system-10) | Completed Midterm |
| ITAI 2373 - Natural Language Processing | [NewsBot Intelligence System 2.0](#newsbot-intelligence-system-20) | In Development |

---

## Introduction to Machine Learning (ITAI 1371)

### Telco Customer Churn Prediction

**Semester:** Summer 2026

**Project Status:** Completed

#### Problem Statement

Telecommunications companies face financial challenges when existing customers discontinue their services. This project explores how supervised machine learning can identify customers at risk of leaving and support targeted customer retention strategies.

#### Dataset

- Telco Customer Churn dataset
- Original dataset size: 7,043 customer records
- Binary classification task
- Target variable: Customer Churn

#### Technical Approach

- Exploratory data analysis
- Missing-value imputation
- Feature engineering
- One-hot categorical encoding
- Minority-class oversampling
- Z-score feature standardization
- Training, validation, and testing
- Comparative model evaluation
- Soft voting classification

#### Models Evaluated

1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting
5. K-Nearest Neighbors
6. Support Vector Classifier
7. Soft Voting Classifier
8. Gaussian Naive Bayes

#### Original Academic Results

| Model | Reported Test Recall |
|---|---:|
| Random Forest | 93.58% |
| Decision Tree | 93.39% |
| Soft Voting Classifier | 90.09% |
| Gaussian Naive Bayes | 87.34% |
| K-Nearest Neighbors | 84.04% |
| Gradient Boosting | 83.49% |
| Support Vector Classifier | 80.18% |
| Logistic Regression | 80.00% |

#### Selected Model Performance

| Metric | Original Reported Result |
|---|---:|
| Selected Model | Random Forest |
| Accuracy | 87.72% |
| Precision | 83.74% |
| Recall | 93.58% |
| F1-Score | 88.39% |
| ROC-AUC | 0.9626 |

#### Key Findings

Random Forest achieved the highest reported recall among the evaluated models. The project demonstrated the value of nonlinear classification methods for identifying complex relationships between customer characteristics and churn behavior.

Recall was prioritized because failing to identify customers at risk of leaving can result in missed opportunities for customer retention.

#### Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

#### Learning Outcomes

- Developing supervised machine learning pipelines.
- Preparing structured datasets for predictive modeling.
- Comparing multiple classification algorithms.
- Addressing class imbalance.
- Performing feature engineering.
- Selecting evaluation metrics based on business objectives.
- Interpreting model performance.

#### Limitations and Future Improvements

The results presented above reflect the original academic submission. Potential data leakage introduced during preprocessing requires additional evaluation.

Future improvements include:

- Applying oversampling exclusively to training data.
- Fitting preprocessing transformations on training data.
- Evaluating performance on an untouched test set.
- Improving notebook documentation and reproducibility.

#### Project Resources

- [Complete Machine Learning Repository](https://github.com/notjondoe/JONATHAN_ALDANA_ML_ITAI1371_12321_FINAL)

---

## Computer Vision (ITAI 1378)

### Tattoo & Street Art Visual Classifier

**Semester:** Fall 2026

**Project Status:** Completed

#### Problem Statement

Visual similarities between tattoos, graffiti, murals, and unrelated imagery can complicate the classification of physical identification markers.

This project explores the use of automated image classification to distinguish these visual categories and support potential forensic image triage and humanitarian identification workflows.

#### Dataset

- Original Blueprint: 2,661 images
- Final dataset: 13,611 images
- Training images: 10,887
- Validation images: 1,362
- Testing images: 1,362
- External dataset sources: 22
- Supplemental personally captured imagery

#### Classification Categories

- `none` - Unrelated background imagery
- `street_art` - Graffiti, murals, and street artwork
- `tats` - Tattoos and permanent body ink

#### Technical Implementation

- ImageNet-pretrained ResNet50 backbone
- Transfer learning with frozen feature extraction layers
- Custom three-class linear classification head
- Image preprocessing and augmentation
- CUDA-accelerated training
- Eight training epochs
- Model checkpoint selection based on validation accuracy
- CPU and GPU inference benchmarking
- Dynamic INT8 quantization of the classification head
- Interactive Gradio interface
- Grad-CAM visualization

#### Final Evaluation Results

| Evaluation Metric | Final Result |
|---|---:|
| Total Dataset | 13,611 images |
| Test Accuracy | 97.14% |
| Best Validation Accuracy | 96.62% |
| Macro F1-Score | 0.9714 |
| Tattoo Recall | 98.68% |
| Training Duration | 29m 19s |
| CPU Inference | 35.35 ms |
| GPU Inference | 7.49 ms |
| Original Model Size | 90.01 MB |
| Quantized Model Size | 89.99 MB |
| Quantized Model Accuracy | 97.14% |
| Quantized CPU Inference | 34.59 ms |

#### Test Classification Report

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| none | 0.9527 | 0.9758 | 0.9641 |
| street_art | 0.9730 | 0.9515 | 0.9621 |
| tats | 0.9890 | 0.9868 | 0.9879 |

#### Key Findings

The final classifier exceeded the original Blueprint accuracy target of 80%, achieving 97.14% on the test dataset.

Dynamic INT8 quantization of the final classification layer preserved test accuracy while slightly reducing model size and observed CPU inference latency.

Grad-CAM visualization provided additional insight into the image regions influencing classification decisions.

#### Technologies Used

- Python
- PyTorch
- Torchvision
- ResNet50
- OpenCV
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Gradio
- CUDA

#### Learning Outcomes

- Applying transfer learning to custom image classification.
- Collecting and organizing large image datasets.
- Implementing image augmentation techniques.
- Training and evaluating convolutional neural networks.
- Analyzing classification errors and confusion matrices.
- Optimizing model efficiency.
- Interpreting predictions through explainable AI.
- Developing interactive AI applications.
- Maintaining professional technical documentation.

#### Limitations and Future Improvements

- Improve classification of small or partially visible tattoos.
- Introduce more challenging negative examples.
- Expand real-world environmental diversity.
- Explore object detection and image segmentation.
- Investigate broader model quantization techniques.
- Evaluate performance on independent real-world datasets.

The system is an academic prototype and has not been validated for operational forensic identification.

#### Project Resources

- [Complete Project Repository](https://github.com/notjondoe/tat-street_art-none)
- [Jupyter Notebooks](https://github.com/notjondoe/tat-street_art-none/tree/main/notebooks)
- [Evaluation Results](https://github.com/notjondoe/tat-street_art-none/tree/main/results)
- [Dataset Sources and Documentation](https://github.com/notjondoe/tat-street_art-none/tree/main/data)
- [Project Documentation](https://github.com/notjondoe/tat-street_art-none/tree/main/docs)
- [Application Demonstration](https://drive.google.com/file/d/10eIx6QI1LHRUXz3tAj5fxzj1qqjBuxBG/view?usp=sharing)

---

## Natural Language Processing (ITAI 2373)

### NewsBot Intelligence System 1.0

**Semester:** Fall 2026

**Project Status:** Completed Midterm

#### Problem Statement

Large volumes of unstructured news articles create challenges for manual categorization, sentiment analysis, and information extraction.

NewsBot was developed to explore how natural language processing and machine learning can transform unstructured news articles into structured and meaningful information.

#### Dataset

- BBC News dataset
- 2,000 articles reported in the midterm documentation

#### Classification Categories

- Business
- Entertainment
- Politics
- Sport
- Technology

#### Technical Approach

- Data collection and consolidation
- Text cleaning and preprocessing
- Tokenization and lemmatization
- TF-IDF feature extraction
- Multi-class text classification
- VADER sentiment analysis
- Named entity recognition
- Part-of-speech tagging
- Dependency parsing

#### Original Academic Results

| Model | Reported Accuracy |
|---|---:|
| Logistic Regression | 70.00% |
| Multinomial Naive Bayes | 69.25% |
| Random Forest | 68.75% |

#### Key Findings

Logistic Regression achieved the highest reported classification accuracy among the three evaluated models.

The project demonstrated how natural language processing techniques can support automated news classification, sentiment analysis, linguistic interpretation, and information extraction.

#### Technologies Used

- Python
- Scikit-learn
- Pandas
- NumPy
- NLTK
- spaCy
- Matplotlib
- Seaborn
- Google Colab

#### Learning Outcomes

- Processing and analyzing unstructured text.
- Applying NLP preprocessing techniques.
- Implementing TF-IDF feature extraction.
- Comparing text classification algorithms.
- Evaluating sentiment across news categories.
- Extracting named entities and linguistic information.

#### Future Improvements

- Improve preprocessing and evaluation consistency.
- Prevent potential data leakage.
- Enhance classification performance.
- Introduce advanced language models.
- Expand system capabilities through NewsBot 2.0.

#### Project Resources

Repository and supporting documentation will be added.

---

### NewsBot Intelligence System 2.0

**Semester:** Fall 2026

**Project Status:** In Development

#### Project Overview

NewsBot Intelligence System 2.0 is an extension of the original midterm NewsBot project.

The final system aims to integrate advanced natural language processing techniques into a comprehensive news analysis platform.

#### Planned System Modules

| Module | Planned Capabilities |
|---|---|
| Advanced Content Analysis | Enhanced classification, topic modeling, and sentiment analysis |
| Language Understanding and Generation | Text summarization, semantic search, and content enhancement |
| Multilingual Intelligence | Language detection, cross-language analysis, and translation |
| Conversational Interface | Natural language queries and interactive exploration |

#### Project Objectives

- Improve the original NewsBot architecture.
- Expand natural language processing capabilities.
- Implement advanced content analysis.
- Support multilingual news intelligence.
- Develop an interactive conversational interface.
- Evaluate and document system performance.

Final implementation details, technical documentation, evaluation results, and project resources will be published following completion.

---

## Additional Technical Coursework

The following courses contributed to my technical foundation through academic coursework, practical exercises, and laboratory assignments rather than standalone portfolio projects.

| Course | Subject |
|---|---|
| ITAI 1370 | Artificial Intelligence History |
| ITAI 1372 | Artificial Intelligence in Cybersecurity |
| COSC 1436 | Programming Fundamentals I (Python) |
| ITSE 1346 | Database Theory and Design |
| ITSC 1307 | Unix Operating Systems I |
| ITNW 1313 | Computer Virtualization - In Progress |

---

## Future Academic Projects

Additional projects will be incorporated as I progress through the Applied AI and Robotics program, including coursework in:

- Artificial Intelligence Applications
- Robot Operating Systems and Platforms
- Deep Learning
- Data Science for Artificial Intelligence

---

[Return to Portfolio Homepage](README.md)
