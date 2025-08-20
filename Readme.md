# Image Captcha Solver

![Captcha Example](https://images.fastcompany.com/image/upload/f_webp,c_fit,w_1920,q_auto/fc/captcha-internet-translate.jpg)

<p align="center">
<img src="https://img.shields.io/badge/Code-Python-informational?style=flat&logo=python&logoColor=white&color=3776AB" />
<img src="https://img.shields.io/badge/Notebook-Jupyter-informational?style=flat&logo=jupyter&logoColor=white&color=F37626" />
<img src="https://img.shields.io/badge/Web-Django-informational?style=flat&logo=django&logoColor=white&color=092E20" />
<img src="https://img.shields.io/badge/API-Django%20REST-informational?style=flat&logo=django&logoColor=white&color=5C1C87" />
<img src="https://img.shields.io/badge/Model-CNN--LSTM-informational?style=flat&logo=pytorch&logoColor=white&color=EE4C2C" />
<img src="https://img.shields.io/badge/Cloud-Google%20Colab-informational?style=flat&logo=googlecolab&logoColor=white&color=F9AB00" />
</p>

## Overview

**Image Captcha Solver** is a deep learning application built with **PyTorch** and served via a **Django-based interface**. It decodes captcha images containing lowercase letters and digits.

- **CNN-RNN model** for captcha recognition
- **Django UI** to upload and predict captcha images
- Continuous updates with new experiments and improvements

---

## Features

- Accurate captcha recognition using CNN + GRU
- Simple Django interface for testing and visualization
- Integration-ready prediction class for backend or CLI usage
- Trained on synthetic captcha datasets with data augmentation.

---

## Interface Preview

![Captcha Interface](interface-images/django_interface.png)

## Repository Structure
```
Captcha-Solver/
├── captcha/
│ └── pyvenv.cfg, Scripts/
├── captcha_project/
│ ├── manage.py
│ ├── captcha_project/ (Django settings)
│ └── solver/ (app with views, models, forms, templates)
├── interface-images/ (sample UI screenshots)
├── model/ (trained models: best_model.pth, captcha_model.pth)
├── notebooks/ (training and prediction notebooks)
├── requirements.txt
└── Readme.md
```

## Quickstart

1. Clone the repository:

```bash
git clone https://github.com/arushahmd/Captcha-Solver.git
cd Captcha-Solver
```
## Create a virtual environment and install dependencies:
```
python -m venv captcha
source captcha/Scripts/activate  # Windows: captcha\Scripts\activate.bat
pip install -r requirements.txt
```

Run Django server:
```
python manage.py runserver
```
**Open in browser:** ```http://localhost:8000/``` and upload a captcha image to test predictions.

## Using Notebooks
- Open any notebook in notebooks/ for:
- Model training (training_notebook.ipynb)
- Testing predictions (prediction_notebook.ipynb)
- Experimenting with captcha reconstruction (reconstruct_experiment.ipynb)

## Model Architecture
- CNN Layers for feature extraction
- Linear + Dropout
- Bidirectional GRU for sequence modeling
- Linear output for CTC decoding

## Dataset
- Synthetic captcha images with lowercase letters and digits.
- Data augmentation applied via Albumentations for robustness.

## Contribution
- Contributions are welcome. You can:
- Open issues for bugs or feature requests.
- Submit pull requests to add improvements.
- Follow the existing coding style and structure.
---
<br>

**Author:** Aroosh Ahmad — AI Engineer (NLP, LLMs, ML Systems) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[GitHub](https://github.com/arushahmd) • [LinkedIn](https://www.linkedin.com/in/arooshahmad-data/)