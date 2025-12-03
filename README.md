# Amazon Fake Reviews Analysis

**Project Status:** In Progress

This project analyzes Amazon product reviews to identify patterns and features that distinguish fake reviews from genuine ones. The goal is to build a machine learning model that can classify reviews as fake or authentic.

## Overview

Fake reviews are a growing problem in e-commerce, misleading consumers and affecting purchase decisions. This project explores various features and machine learning techniques to detect suspicious review patterns.

## Dataset

The dataset contains Amazon product reviews with the following features:
- Review text (title and body)
- Reviewer information
- Product ratings
- Review dates
- Product IDs

## Approach

### Data Preprocessing
- Removed missing values
- Filtered reviewers with more than 3 reviews
- Removed duplicate entries
- Cleaned and normalized text data

### Feature Engineering
- **Text Features**: TF-IDF vectorization on review titles and bodies, followed by PCA dimensionality reduction
- **Reviewer Behavior**: 
  - Time between reviews
  - Rating patterns (min/max ratings per reviewer)
  - Extreme rating indicators
- **Text Length**: Combined length of review title and body

### Model
- Using Random Forest Classifier for binary classification (fake vs. genuine)
- Currently experimenting with different feature combinations

## Current Progress

- Data cleaning and preprocessing  
- Feature engineering  
- Initial model training  
- Model evaluation and refinement (in progress)
- Feature importance analysis (in progress)
- Final model optimization (pending)  

## Files

- `Project_2_Gleb_Romanov (1).ipynb` - Main analysis notebook
- `reviews (1).csv` - Dataset (not included in repo due to file size limits)

## Requirements

```
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
```

## Usage

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Open the Jupyter notebook:
```bash
jupyter notebook "Project_2_Gleb_Romanov (1).ipynb"
```

Note: The notebook was originally created in Google Colab, so some paths may need to be adjusted for local execution.

## Next Steps

- [ ] Improve model accuracy
- [ ] Analyze feature importance in more detail
- [ ] Try different classification algorithms
- [ ] Cross-validation and hyperparameter tuning
- [ ] Finalize results and write conclusions

## Notes

This is a work in progress. Some sections of the analysis are still being refined, and results may change as the project develops.

