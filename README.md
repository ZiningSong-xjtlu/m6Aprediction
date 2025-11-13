# m6APrediction: Machine Learning-Based Prediction of m6A RNA Modification Sites

## Overview
m6APrediction is an R package developed to identify N6-methyladenosine (m6A) RNA modification sites using a supervised machine-learning model trained on sequence-derived biological features.
The package implements a streamlined prediction workflow and provides two core functions:

- `prediction_multiple()` — predict m6A sites for multiple samples  
- `prediction_single()` — generate a probability score for a single RNA feature set

By offering a reproducible, user-friendly interface and pre-trained model, m6APrediction facilitates downstream analyses in RNA epigenetics and supports researchers in exploring m6A-related regulatory mechanisms.

## Installation
Install the package directly from GitHub:
```r
# install.packages("devtools")  # if not installed
devtools::install_github("ZiningSong-xjtlu/m6APrediction")
```

## Example Usage

Below is an example demonstrating both multi-sample and single-sample prediction using the pre-trained model and example dataset included in the package.

### Included example files
- `rf_fit.rds`: trained random forest model  
- `m6A_input_example.csv`: example feature dataset  

```r
library(m6APrediction)

# Load the pre-trained model and example feature data
mdl <- readRDS(system.file("extdata", "rf_fit.rds", package = "m6APrediction"))
df  <- read.csv(system.file("extdata", "m6A_input_example.csv", package = "m6APrediction"))

# 1. Multiple-sample prediction
result_multi <- prediction_multiple(mdl, df, positive_threshold = 0.6)
head(result_multi)

# 2. Single-sample prediction
prediction_single(
  ml_fit = mdl,
  gc_content = 0.6,
  RNA_type = "mRNA",
  RNA_region = "CDS",
  exon_length = 12,
  distance_to_junction = 5,
  evolutionary_conservation = 0.8,
  DNA_5mer = "ATCGT",
  positive_threshold = 0.5
)
```

## Model Performance

The ROC and PRC curves generated in Practical 4 are included below to illustrate the model’s predictive performance.

### ROC Curve
![ROC Curve](images/roc_curve.png)

### Precision–Recall Curve
![PRC Curve](images/prc_curve.png)

