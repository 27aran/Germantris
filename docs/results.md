# Evaluation Results

## Dataset
| Property | Value |
|---|---|
| Total Pairs | ~700 |
| Split | 80 / 10 / 10 |
| Score Range | 0.15 – 0.95 |

## Training Configuration
| Parameter | Value                   |
|---|-------------------------|
| Base Model | sentence-transformers/all-MiniLM-L6-v2|
| Epochs | 50                      |
| Learning Rate | 2e-5                    |
| Batch Size | 16                      |
| Loss | CosineSimilarityLoss    |

## Results
| Model | Spearman Correlation |
|---|---|
| Base Model | 0.09 |
| Fine-Tuned | 0.27 |
| Improvement | +200% |

## Observations
- Base model showed inconsistent word-level similarities
- Score rescaling from [0.15, 0.95] to [-1, 1] improved training stability
- Learning rate 2e-5 outperformed default settings

## Limitations
- 700 pairs is a relatively small dataset
- Further improvement possible with larger annotated dataset