# Flower classification

I compared six models across five flower species. A pretrained Vision Transformer achieved 98.15% test accuracy, compared with 74.91% for my best convolutional model.

[View the project on my website](https://www.kshitijdesai.com/projects/flower-classification)

## Approach

I split 4,317 images of daisies, dandelions, roses, sunflowers and tulips into 2,758 training, 694 validation and 865 test images. I used weighted sampling to account for differences in class size.

I trained five convolutional neural networks, then froze the pretrained Vision Transformer (ViT-H/14) and trained a new classification head for one epoch.

## Results on the 865 test images

| Model | Accuracy | Weighted F1 score |
| --- | ---: | ---: |
| Baseline convolutional network | 58.27% | 0.5775 |
| Baseline with weight decay | 63.58% | 0.6280 |
| Network with batch normalisation | 62.08% | 0.6115 |
| Network with adaptive average pooling | 71.91% | 0.7195 |
| Convolutional network with residual blocks | 74.91% | 0.7470 |
| ViT-H/14 | 98.15% | 0.9816 |

## Run on Kaggle

Import the notebook into Kaggle. Attach the flower images under `/kaggle/input/flowers`. Enable internet access for the package installation cells and the sample image.
