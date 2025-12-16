# Results

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Baseline (10 epochs) | 72.93% | 73.34% | 72.93% | 72.89% |
| Optimized (12 epochs) | 76.93% | - | - | 76.62% |
| Extended (50 epochs) | 78.54% | - | - | 78.41% |

## Ablation Study Findings

### Learning Rate
- Best at 0.001
- Higher rates (0.01, 0.1) cause training instability
- Lower rates (1e-5, 1e-4) converge too slowly

### Batch Size
- 128 offers best balance of speed and accuracy
- Smaller batches (8, 16) train slower but can generalize better
- Larger batches are faster but may need learning rate adjustment

### Base Filters
- 32 filters optimal for CIFAR-10
- Too few filters (8, 16) underfit
- Too many filters (64, 128) increase computation without accuracy gains

### Number of Layers
- 3-4 layers improve accuracy over 2 layers
- 8 layers causes spatial dimension issues for 32x32 images

## Per-Class Performance (Baseline)

| Class | Precision | Recall | F1-Score |
|-------|-----------|--------|----------|
| airplane | 78.97% | 75.50% | 77.20% |
| automobile | 86.23% | 78.90% | 82.40% |
| bird | 69.79% | 52.90% | 60.18% |
| cat | 52.68% | 58.00% | 55.21% |
| deer | 64.36% | 75.50% | 69.49% |
| dog | 63.41% | 62.40% | 62.90% |
| frog | 81.65% | 76.10% | 78.78% |
| horse | 79.86% | 78.50% | 79.17% |
| ship | 82.02% | 85.30% | 83.63% |
| truck | 75.03% | 86.00% | 80.14% |
