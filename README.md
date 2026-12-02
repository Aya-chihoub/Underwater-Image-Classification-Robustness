# Underwater Image Classification Robustness

A Master 2 Vision and Intelligent Machines (VMI) computer vision project studying the effect of underwater image degradations on fish classification with a pretrained ResNet18.

## Objective

Fine-tune a classifier on underwater fish images and measure its robustness under color attenuation, haze, Gaussian blur and Gaussian noise. Each degradation is applied independently at five severity levels to the same test images without updating model weights.

## Dataset and methodology

- [Fish4Knowledge recognition dataset](https://homepages.inf.ed.ac.uk/rbf/Fish4Knowledge/GROUNDTRUTH/RECOG/), classes 01–05.
- 300 randomly sampled images per class (1,500 total).
- Images resized to 224 × 224; stratified train/validation/test split: 1,050 / 225 / 225.
- ImageNet-pretrained ResNet18 with five output classes, fine-tuned for 10 epochs using Adam (learning rate 0.0001), batch size 32 and cross-entropy loss.
- Best checkpoint selected by validation accuracy; seed 42.
- Evaluation: accuracy, confusion matrices, PSNR and SSIM.

![Dataset samples](figures/dataset_samples.png)

## Results

Baseline test accuracy: **97.78%** (220/225 correct). Best validation accuracy: **99.11%**.

| Degradation | Maximum level | Accuracy | Drop (pp) | PSNR (dB) | SSIM |
|---|---:|---:|---:|---:|---:|
| Color attenuation | 8 | 64.00% | 33.78 | 8.05 | 0.4204 |
| Haze | 8 | 53.33% | 44.44 | 10.30 | 0.4987 |
| Blur | 5 | 92.44% | 5.33 | 24.57 | 0.7317 |
| Noise | 0.20 | 30.22% | 67.56 | 14.99 | 0.1450 |

![Accuracy curves](figures/degradation_accuracy.png)

At the selected severity levels, noise has the largest effect on classification, while blur has the smallest. PSNR and SSIM measure distortion relative to the original underwater images, not absolute image quality. The degradation parameters are not physically equivalent between types.

### Further results

- [Training curves](figures/training_curves.png)
- [Baseline confusion matrix](figures/baseline_confusion_matrix.png)
- [Degradation examples](figures/degradation_examples.png)
- [Degraded confusion matrices](figures/degradation_confusion_matrices.png)
- [PSNR and SSIM curves](figures/image_quality_curves.png)
- [Classification results (CSV)](results/degradation_results.csv)
- [Image quality results (CSV)](results/image_quality_results.csv)

## Reproduction

Open [underwater_classification.ipynb](underwater_classification.ipynb) in Kaggle, enable a GPU and internet access, and run the cells in order. The notebook downloads the required archives and generates the results under /kaggle/working. Dependencies are listed in requirements.txt. Dataset archives and model weights are not included.

## Limitations

The image-level random split may place frames from the same fish trajectory in different subsets, potentially inflating measured accuracy. The study uses one sampled dataset and synthetic degradations only; results should not be generalized to all underwater conditions.

Academic project — Université Paris Cité, Master 2 VMI.
