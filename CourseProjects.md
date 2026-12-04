# Academic Courses and Projects

This directory showcases my completed projects throughout
the Applied AI and Robotics program at Houston City College.

---

## Computer Vision (ITAI 1378)

### Course Overview

This course explores image processing, computer vision,
deep learning architectures, and the implementation of
AI models for practical visual recognition tasks.

### Featured Project: Tattoo & Street Art Visual Classifier

**Project Status:** Completed - Fall 2026

#### Project Overview

A three-class image classification system designed to
distinguish tattoos, street art, and unrelated background
imagery using ResNet50 transfer learning.

#### Technical Implementation

- ResNet50 pretrained on ImageNet
- Custom three-class classification layer
- Dataset collection and image augmentation
- CUDA-accelerated model training
- Dynamic INT8 quantization
- Interactive Gradio interface
- Grad-CAM visualization
- CPU and GPU performance benchmarking

#### Final Results

| Evaluation Metric | Result |
|---|---:|
| Total Dataset | 13,611 images |
| Test Accuracy | 97.14% |
| Best Validation Accuracy | 96.62% |
| Macro F1-Score | 0.9714 |
| Tattoo Recall | 98.68% |
| CPU Inference | 35.35 ms |
| GPU Inference | 7.49 ms |
| Quantized Model Accuracy | 97.14% |
| Quantized Model Size | 89.99 MB |

#### Technologies Used

Python, PyTorch, Torchvision, OpenCV, NumPy,
Scikit-learn, Matplotlib, Seaborn, Gradio, and CUDA.

#### Project Resources

- [Complete Project Repository](https://github.com/notjondoe/tat-street_art-none)
- [Jupyter Notebooks](https://github.com/notjondoe/tat-street_art-none/tree/main/notebooks)
- [Evaluation Results](https://github.com/notjondoe/tat-street_art-none/tree/main/results)
- [Dataset Documentation](https://github.com/notjondoe/tat-street_art-none/tree/main/data)
- [Project Documentation](https://github.com/notjondoe/tat-street_art-none/tree/main/docs)
- [Application Demonstration](https://drive.google.com/file/d/10eIx6QI1LHRUXz3tAj5fxzj1qqjBuxBG/view?usp=sharing)

#### Key Learning Outcomes

- Applying transfer learning to custom classification tasks.
- Collecting and preparing large image datasets.
- Evaluating model accuracy and classification errors.
- Optimizing models for computational efficiency.
- Interpreting model predictions through explainable AI.
- Developing interactive AI applications.
- Maintaining professional technical documentation.

---

## Additional Coursework

Additional completed courses and projects will be added
as I continue progressing through the Applied AI and
Robotics program.

---

[Return to Portfolio Homepage](README.md)
