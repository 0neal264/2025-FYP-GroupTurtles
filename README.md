# Skin Lesion Classification Using Image Processing and Machine Learning

A computer vision and machine learning project developed as part of the *Projects in Data Science* course at the IT University of Copenhagen.

## Project Overview

This project investigates how image processing and machine learning can be used to distinguish between benign and malignant skin lesions.

The objective was to extract meaningful visual characteristics from dermoscopic images and use these features to train classification models. The project explores two approaches: a baseline model based on traditional lesion characteristics and an extended approach incorporating additional image features, including texture, colour and hair-related information.

## Methodology

The project follows an image processing and machine learning pipeline, from feature extraction to classification.

### 1. Image Processing and Segmentation

Dermoscopic images and their corresponding segmentation masks were used to isolate the skin lesions and analyse their visual characteristics.

OpenCV was used for image processing operations, preparing the images for feature extraction and subsequent classification.

### 2. Hair Detection and Removal

Hair can obstruct important visual characteristics of a skin lesion. To address this, the project included a hair detection and removal component.

- Identified hair structures in dermoscopic images using image processing techniques.
- Used segmentation masks to support the analysis of hair coverage.
- Applied image inpainting to reconstruct areas affected by hair and produce cleaner lesion images.

This allowed the project to investigate how removing visual obstructions could improve the information available for classification.

### 3. Feature Extraction

The project explored two feature extraction approaches.

**Baseline Features**

The baseline approach focused on the ABC characteristics of skin lesions:

- **Asymmetry:** Differences in the shape and appearance of the lesion.
- **Border:** Irregularities and variations along the lesion boundary.
- **Colour:** Colour characteristics and variations within the lesion.

**Extended Features**

The extended approach incorporated additional visual information, including:

- **Texture:** Haralick features to describe patterns and texture within the lesion.
- **Hair-related features:** Hair detection and hair-count information.
- **Colour analysis:** Mean, median and standard deviation of colour, colour variation, diversity, entropy and other colour characteristics.
- **Additional visual characteristics:** Colour asymmetry, border contrast and the presence of different colour groups.

### 4. Machine Learning Classification

Extracted features were combined with diagnostic labels to create datasets for binary classification.

The diagnostic categories were grouped into two classes:

- **Malignant:** Melanoma (MEL), Basal Cell Carcinoma (BCC) and Squamous Cell Carcinoma (SCC).
- **Benign:** Nevus (NEV), Seborrheic Keratosis (SEB) and Actinic Keratosis (ACK).

Machine learning classifiers, including Random Forest and K-Nearest Neighbours, were explored to distinguish between the two classes.

The project investigated how different feature representations could influence classification performance.

## Technologies Used

| Area | Technologies |
|---|---|
| Programming | Python |
| Image Processing | OpenCV, NumPy |
| Data Processing | pandas |
| Machine Learning | scikit-learn |
| Feature Extraction | Haralick texture features, colour analysis, ABC features |
| Image Restoration | Image inpainting |
| Parallel Processing | Joblib |

## Repository Structure

```text
2025-FYP-GroupTurtles/
│
├── data/                   # Dataset images (not included)
│
├── util/
│   ├── img_util.py         # Image reading and writing
│   ├── inpaint_util.py     # Hair removal and inpainting
│   ├── feature_a.py        # Asymmetry feature extraction
│   ├── feature_b.py        # Border feature extraction
│   ├── feature_c.py        # Colour feature extraction
│   ├── haralick.py         # Texture feature extraction
│   ├── Haircount.py        # Hair-related feature extraction
│   └── classifier.py       # Classification utilities
│
├── result/                 # Classification results
│
├── Baseline.py             # Baseline feature pipeline
├── Extended_baseline.py    # Extended feature pipeline
├── main_demo.py            # Reference demonstration
├── metadata.csv            # Image metadata and diagnostic labels
├── requirements.txt        # Python dependencies
└── README.md
```

## Running the Project

Clone the repository:

```bash
git clone https://github.com/0neal264/2025-FYP-GroupTurtles.git
cd 2025-FYP-GroupTurtles
```

Create and activate a Python environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Before running the feature extraction scripts, configure the local dataset and output paths in the relevant scripts. The original dermoscopic image dataset is not included in this repository.

## Project Focus

This project provided practical experience in computer vision, image processing and machine learning, particularly in working with medical images.

It involved developing image preprocessing techniques, extracting visual features, handling segmentation masks, applying image inpainting and comparing machine learning approaches for binary classification.

**Note:** This project was developed for academic purposes
