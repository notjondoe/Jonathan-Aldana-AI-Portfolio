# Jonathan S. Aldana | Applied AI Portfolio

**Applied AI and Robotics Student | Houston City College**

## About Me

I am an Applied AI and Robotics student at Houston City College with an interest in machine learning, computer vision, natural language processing, and the practical applications of artificial intelligence.

My goal is to develop AI-driven solutions that address real-world challenges while continuing to strengthen my technical knowledge in model development, data analysis, and software implementation.

This portfolio represents my academic journey, technical competencies, and hands-on experience developing artificial intelligence systems. It will continue to evolve as I complete additional coursework and professional projects.

---

## Technical Skills

### Programming and Development

- Python
- SQL and relational database fundamentals
- Linux and Unix operating systems
- Jupyter Notebook
- Google Colab
- Git and GitHub

### Artificial Intelligence and Machine Learning

- Supervised Machine Learning
- Binary and Multi-Class Classification
- Ensemble Learning
- Convolutional Neural Networks (CNNs)
- Transfer Learning
- Feature Engineering
- Model Training and Validation
- Model Evaluation and Optimization
- Dynamic INT8 Quantization
- Explainable AI (Grad-CAM)

### Natural Language Processing

- Text Cleaning and Preprocessing
- Tokenization and Lemmatization
- TF-IDF Feature Extraction
- Sentiment Analysis
- Named Entity Recognition (NER)
- Text Classification
- Part-of-Speech Tagging
- Dependency Parsing

### Frameworks and Libraries

- PyTorch
- Torchvision
- Scikit-learn
- OpenCV
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- spaCy
- Gradio

### Data Preparation and Evaluation

- Exploratory Data Analysis
- Dataset Collection and Organization
- Data Labeling and Preprocessing
- Image Augmentation
- Missing-Value Imputation
- Categorical Encoding
- Feature Standardization
- Class Imbalance Handling
- Confusion Matrix Analysis
- Precision, Recall, and F1-Score
- ROC-AUC Evaluation
- CPU and GPU Performance Benchmarking

### Computing and Infrastructure

- Artificial Intelligence in Cybersecurity
- Database Theory and Design
- Computer Virtualization
- Unix Operating Systems
- CUDA-Accelerated Computing

---

## Academic Coursework

### Completed Technical Coursework

| Course | Description |
|---|---|
| ITAI 1370 - Artificial Intelligence History | Foundations, history, and evolution of artificial intelligence. |
| ITAI 1371 - Introduction to Machine Learning | Supervised learning, predictive modeling, and model evaluation. |
| ITAI 1372 - AI in Cybersecurity | Applications of artificial intelligence in cybersecurity. |
| COSC 1436 - Programming Fundamentals I (Python) | Python programming, computational logic, and problem-solving. |
| ITSE 1346 - Database Theory and Design | Relational database concepts, organization, and design. |
| ITSC 1307 - Unix Operating Systems I | Unix environments and command-line fundamentals. |

### Current Coursework - Fall 2026

| Course | Description |
|---|---|
| ITAI 1378 - Computer Vision | Image processing, visual recognition, and deep learning applications. |
| ITAI 2373 - Natural Language Processing | Text analysis, linguistic processing, and language intelligence systems. |
| ITNW 1313 - Computer Virtualization | Virtualized computing environments and infrastructure. |

### Upcoming Coursework - Spring 2027

| Course | Subject |
|---|---|
| ITAI 2277 | Artificial Intelligence Resource Reference |
| ITAI 2372 | Artificial Intelligence Applications |
| ITAI 2374 | Robot Operating Systems and Platforms |
| ITAI 2376 | Deep Learning |
| ITAI 2377 | Data Science for Artificial Intelligence |

---

## Featured Courses and Projects

[View Detailed Academic Course and Project Directory](CourseProjects.md)

### Tattoo & Street Art Visual Classifier

**Course:** ITAI 1378 - Computer Vision

**Status:** Completed - Fall 2026

A transfer-learning computer vision system utilizing ResNet50 to distinguish tattoos, street art, and unrelated background imagery.

The project explores the potential application of automated visual triage in forensic image review, missing persons investigations, and humanitarian identification workflows.

#### Project Highlights

| Metric | Final Result |
|---|---:|
| Dataset Size | 13,611 images |
| Test Accuracy | 97.14% |
| Best Validation Accuracy | 96.62% |
| Tattoo Recall | 98.68% |
| Macro F1-Score | 0.9714 |
| CPU Inference Latency | 35.35 ms |
| GPU Inference Latency | 7.49 ms |
| Quantized Model Size | 89.99 MB |

Additional capabilities include an interactive Gradio application, Grad-CAM visualizations, and dynamic INT8 quantization of the final classification layer.

**Technologies:** Python, PyTorch, Torchvision, ResNet50, OpenCV, Gradio, Scikit-learn, and CUDA.

[View Project Repository](https://github.com/notjondoe/tat-street_art-none)

[View Application Demonstration](https://drive.google.com/file/d/10eIx6QI1LHRUXz3tAj5fxzj1qqjBuxBG/view?usp=sharing)

---

### Telco Customer Churn Prediction

**Course:** ITAI 1371 - Introduction to Machine Learning

**Status:** Completed - Summer 2026

A supervised machine learning project focused on identifying telecommunications customers at risk of discontinuing their services.

The project compared six base classification models, a Soft Voting Classifier, and Gaussian Naive Bayes. Recall was prioritized to minimize missed opportunities to identify customers at risk of leaving.

#### Project Highlights

| Metric | Original Reported Result |
|---|---:|
| Original Dataset | 7,043 customer records |
| Selected Model | Random Forest |
| Test Accuracy | 87.72% |
| Test Precision | 83.74% |
| Test Recall | 93.58% |
| Test F1-Score | 88.39% |
| Test ROC-AUC | 0.9626 |

The project incorporated feature engineering, missing-value imputation, categorical encoding, class rebalancing, and comparative model evaluation.

These metrics reflect the original academic submission. Future improvements include addressing potential preprocessing data leakage and reevaluating performance on an untouched test set.

**Technologies:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, and Seaborn.

[View Project Repository](https://github.com/notjondoe/JONATHAN_ALDANA_ML_ITAI1371_12321_FINAL)

---

### NewsBot Intelligence System 1.0

**Course:** ITAI 2373 - Natural Language Processing

**Status:** Completed Midterm - Fall 2026

An NLP-based news analysis system designed to classify news articles, analyze sentiment, and extract meaningful linguistic information from unstructured text.

#### Project Highlights

- BBC News dataset
- Five news classification categories
- TF-IDF feature extraction
- Logistic Regression classification
- Multinomial Naive Bayes classification
- Random Forest classification
- VADER sentiment analysis
- Named entity recognition
- Part-of-speech tagging
- Dependency parsing

| Model | Original Reported Accuracy |
|---|---:|
| Logistic Regression | 70.00% |
| Multinomial Naive Bayes | 69.25% |
| Random Forest | 68.75% |

**Technologies:** Python, Scikit-learn, NLTK, spaCy, Pandas, NumPy, and Google Colab.

Project repository and supporting documentation will be added.

---

### NewsBot Intelligence System 2.0

**Course:** ITAI 2373 - Natural Language Processing

**Status:** In Development

An extension of the original NewsBot system designed to incorporate advanced natural language processing capabilities into a comprehensive news intelligence platform.

#### Planned Capabilities

- Advanced Content Analysis
- Enhanced News Classification
- Topic Modeling
- Text Summarization
- Semantic Search
- Content Enhancement
- Multilingual Analysis and Translation
- Conversational AI Interface

The completed implementation, evaluation results, and project documentation will be published following final project completion.

---

## Professional Development

Through my academic coursework and independent project development, I have gained experience implementing machine learning models, evaluating predictive performance, troubleshooting technical challenges, and documenting artificial intelligence systems.

My coursework has also provided a multidisciplinary foundation in cybersecurity, programming, database management, operating systems, and computing infrastructure.

I aim to continue developing practical, efficient, explainable, and responsible AI solutions.

## Future Learning Goals

- Expand my knowledge of advanced deep learning architectures.
- Develop object detection and image segmentation applications.
- Explore advanced natural language processing and large language models.
- Develop experience with robotics and robot operating systems.
- Strengthen my knowledge of data science and predictive analytics.
- Explore AI deployment and model optimization.
- Continue developing my professional AI portfolio.

---

## Contact

- **Name:** Jonathan S. Aldana
- **Institution:** Houston City College
- **Program:** Applied AI and Robotics
- **LinkedIn:** https://www.linkedin.com/in/jonathannotjondoe
- **Email:** jontufyesac@gmail.com
- **GitHub:** [notjondoe](https://github.com/notjondoe)

---

*This portfolio is continuously updated as I progress through my academic and professional development in artificial intelligence.*

