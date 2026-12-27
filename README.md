# Uncovering Academic Profiles via Dimensionality Reduction

## Project Overview

An unsupervised machine learning project that explores
student academic performance using Principal Component
Analysis (PCA) and t-Distributed Stochastic Neighbor
Embedding (t-SNE).

This project is part of The Manhattan Project
Data Science Masterclass.

## Problem Statement

The objective is to reduce multidimensional academic
grade records into lower-dimensional representations
while examining variance preservation, neighborhood
relationships and potential academic profile patterns.

## Dataset

- Original dataset: student_grades.csv
- Students analyzed: 100
- Academic features: 8
- Missing grades imputed: 0

Subjects:

- Mathematics
- Science
- Computer Science
- Band
- English
- History
- Spanish
- Physical Education

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Google Colab

## Notebook 1: Principal Component Analysis

- Data understanding and preprocessing
- StandardScaler
- Scree plot
- Explained variance analysis
- Optimal component selection
- Component loading interpretation
- Two-dimensional and three-dimensional visualization
- Reconstruction error evaluation

### PCA Results

| Metric | Result |
|---|---:|
| Original Dimensions | 8 |
| Selected Components | 3 |
| Retained Variance | 96.00% |
| Dimensionality Reduction | 62.50% |

## Notebook 2: t-SNE

- Data preprocessing and standardization
- Baseline t-SNE
- Perplexity and learning rate comparison
- Random initialization stability analysis
- Trustworthiness evaluation
- PCA and t-SNE comparison
- Exploratory academic profile analysis

### t-SNE Results

| Metric | Result |
|---|---:|
| Embedding Sample Size | 100 |
| Selected Perplexity | 30 |
| Selected Learning Rate | 200.0 |
| Baseline Trustworthiness | 0.9816 |
| Selected Trustworthiness | 0.9820 |
| Neighborhood Stability | 0.8474 |

## Algorithm Comparison

| Metric | PCA | t-SNE |
|---|---:|---:|
| Trustworthiness | 0.9752 | 0.9820 |
| Neighborhood Overlap | 0.6199 | 0.6407 |

Both algorithms are compared on the same student sample.

## Academic Applications

- Academic subject relationship analysis
- Curriculum research
- Exploratory learning profile analysis
- Identification of aggregate academic support opportunities

## Limitations

The project uses unsupervised exploratory techniques.
The results do not establish individual academic ability,
future success or suitability for educational placement.

Student privacy and human review are essential.

## Repository Structure

- Original academic dataset
- Academic_Profiles_PCA.ipynb
- Academic_Profiles_TSNE.ipynb
- README.md
- visualizations/
- results/

## How to Run

1. Download or clone this repository.
2. Open either notebook in Google Colab.
3. Upload the original dataset.
4. Run all notebook cells sequentially.
5. Review the visualizations and evaluation results.

## Author

Sohely Das

B.Tech in Computer Science and Engineering

Government College of Engineering and Ceramic Technology

## Academic Project

The Manhattan Project - Data Science Masterclass
