# Flower classification

I compared convolutional neural networks and a Vision Transformer on photographs of five types of flowers.

[View the notebook](flower-classification.ipynb) · [Open the original on Kaggle](https://www.kaggle.com/code/kshitijdesai/public-image-classification-au-pytorch)

## How it works

The dataset covers chamomile, dandelions, roses, sunflowers and tulips. Some flowers appear more often than others, so I used weighted sampling during training and evaluated the models on a separate test set.

## Run on Kaggle

Import [the notebook](flower-classification.ipynb) into Kaggle. Attach the flower images under `/kaggle/input/flowers`. Enable internet access for the package installation cells and the sample image.
