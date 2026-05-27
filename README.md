# Galaxy Color-Magnitude Diagram Analysis

This notebook is a small astrophysical data analysis project that studies the color-magnitude diagram for galaxies, dividing them into the **Red Sequence** and the **Blue Cloud**, and defining the **Green Valley** area.

To divide galaxies into the Red Sequence and Blue Cloud, we use the **KMeans** and **GaussianMixture** algorithms. To define the Green Valley area, we use the **GaussianMixture** algorithm to predict the probabilities of a galaxy belonging to either the Red Sequence or the Blue Cloud.

## Dependencies

This pipeline uses the following libraries:
* `pandas`
* `seaborn`
* `matplotlib`
* `numpy`
* `sklearn`

## Dataset

The dataset (**Stellar Classification Dataset - SDSS17**) was taken from:  
[Stellar Classification Dataset on Kaggle](https://www.kaggle.com/datasets/fedesoriano/stellar-classification-dataset-sdss17/versions/1)