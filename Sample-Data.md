# Data Format
Pyramid uses its own dataset format. This page describes how to prepare your own data to work with Pyramid. Some sample datasets are also listed.

In Pyramid, each dataset is stored as a folder with two files in it, `feature_matrix.txt` and `config.txt`. `feature_matrix.txt` contains feature values and labels. `config.txt` contains meta information about the dataset such as number of data points and number of features.

## Feature Matrix
Each line in `feature_matrix.txt` represents a single instance. Here's an example:
```
5 0:0.3 2:0.87
```
The first number `5` is the label for this instance. For binary classification, labels are in the range {0, 1}; for k-class multi-class or multi-label classification, labels are in the range {0, 1, 2, ..., k-1}. For regression, labels can be any numbers.

The rest of the line are `feature index:feature value` pairs. The feature index starts from 0. Only non-zero feature values need to be provided. The example above has value 0.3 for the first feature and value 0.87 for the third feature. All other feature values will be assumed to be 0. Assuming it has a total of 4 features, this is equivalent to writing
```
5 0:0.3 1:0 2:0.87 3:0
```
It's not mandatory to skip zero feature values -- listing them is also ok; but when the matrix is very sparse (i.e. has many zeros), skipping them will save a lot of space. 

The order in which different features are listed also does not matter. So you can also write 
```
5 2:0.87 0:0.3
```
In mulit-label datasets, each instance can have multiple labels, and we list all labels at the beginning of the line:
```
0,5,6 0:0.3 2:0.87
```
Some datasets may have missing feature values and missing values as represented as `NaN`. The example below has the first feature and the sixth feature values missing.
```
1 0:NaN 4:0.63 5:NaN 6:0.31 7:0.63 
```
Note that one should not confuse missing values with the feature value `0`. `0` means the feature value is known to be 0 (e.g. the medical test result is negative for the patient) while a missing value means that the value is unknown (e.g. the medical test is not conducted for the patient).  

In Pyramid, some algorithms such as gradient boosted trees can automatically handle missing values while others cannot.

## Meta Information

The `config.txt` file should contain these three lines:
```
numDataPoints=7077
numFeatures=49060
missingValue=false
```
Here `7077` and `49060` are the number of data points and number of features respectively. `missingValue=false` indicates that the dataset does not contain missing feature values. 

For all classification (binary, multi-class or multi-label) datasets, we need another line to specify the number of classes:
```
numClasses=10
```
That's it. Here we list some sample datasets for you to play with in Pyramid. Also you can easily transform you own data into this format. 

_(Occasionally, You may find some other auxiliary files such as `feature_list.ser` or `label_translator.txt` in the given sample dataset or something like `pyramid.version=0.3.0` in the given `config.txt` files. These are generated sometimes by the program for additional analysis. You don't need to worry about them.)_

# Sample Datasets
These datasets are taken from the [LibSVM] (http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multilabel.html), [UCI](https://archive.ics.uci.edu/ml/datasets.html), [Mulan] (http://mulan.sourceforge.net/datasets-mlc.html) and [Meka] (http://meka.sourceforge.net/#datasets), and reformatted to work with Pyramid.

## Binary and multi-class classification datasets
| Dataset  | Pyramid format | Data Source |
| ------------- | ------------- |------------- |
| MNIST  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mnist.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multiclass.html#mnist)  |
| letter  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/letter.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multiclass.html#letter)  |
| Spam  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/spam.zip) |[UCI](https://archive.ics.uci.edu/ml/datasets/Spambase)  |

## Regression datasets
| Dataset  | Pyramid format | Data Source |
| ------------- | ------------- |------------- |
| Housing  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/housing.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#housing)  |
| Abalone  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/abalone.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#abalone)  |


## Multi-label classification datasets

Note: Please use the Pyramid format when running our code. The Arff format is provided to facilitate comparison, as several multi-label packages work with Arff format. 

We provides two different ways of splitting each dataset: 

train-test split: the training set is used for training; the test set is used for testing. Hyper parameter tuning shall be performed within the train set (e.g., through cross-validation). We follow the original split provided by authors whenever possible.

train-valid-test split: the test data is the same as above; the rest of the data is further divided in to 80% training data (for model training) and 20% validation data (for hyper parameter tuning). 

Datasets in Pyramid format and Arff format have exactly the same splits and are comparable.

| Dataset  | Pyramid format | Arff format |
| ------------- | ------------- |------------- |
| SCENE  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/scene.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/scene.zip)  |
| RCV1  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/rcv1subset_topics_1.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/rcv1subset_topics_1.zip)  |
| TMC2007  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/tmc2007.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/tmc2007.zip)  |
| MEDIAMILL | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/mediamill.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/mediamill.zip)  |
| NUSWIDE  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/nuswide.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/nuswide.zip)  |
| YEAST  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/yeast.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/yeast.zip)  |
| EMOTIONS  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/emotions.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/emotions.zip)  |
| MEDICAL  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/medical.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/medical.zip)  |
| ENRON  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/enron.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/enron.zip)  |
| BIBTEX  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/bibtex.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/bibtex.zip)  |
| SLASHDOT  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/slashdot.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/slashdot.zip)  |
| OHSUMED  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/ohsumed.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/ohsumed.zip)  |
| WISE  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid/wise.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff/wise.zip)  |
| **ALL DATASETS**  | [download all](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_pyramid.zip) |[download all](https://dl.dropboxusercontent.com/u/93275826/pyramid/mlc_data_arff.zip)  |
### Known issues with some public multi-label datasets
We find that some publicly available multi-label datasets have serious issues and therefore we do not recommend testing algorithms on them:

*  **The shorter version of the tmc2007 dataset:** Mulan provides two different versions of [tmc2007 dataset](http://mulan.sourceforge.net/datasets-mlc.html). The full version has 49,060 features. The shorter version is described as a simplified version of the full version with only the top 500 features. However, we find that the train-test split is not maintained properly in the shorter version: **all test instances also appear in the training set!** This makes testing meaningless. Therefore only the full version with 49,060 features should be used.
* **The IMDB dataset**: the task is to assign multiple genres to a movie description. The dataset is created by [Meka](http://meka.sourceforge.net/#datasets) based on some source data released by [IMDB](http://www.imdb.com/interfaces#plain). However, we find that the Meka dataset did not process the source data correctly -- **there are many mismatches between movie descriptions and genres**, such as

    doc0: movie title and genres are from  _O Fantasma da _pera_ (1991) but the description is from The Clone (2001–2002)

    doc2: movie title and genres are from _Easy to Assemble_ (2008) but the description is from Easy Money (TV Series) 

    doc3: movie title and genres are from Jeffery & Cole Casserole but the description is from Jeeves and Wooster

    doc4: movie title and genres are from  Jennifer Slept Here (1983–1984)  but the description is from  Jennie: Lady Randolph Churchill (1974) 

    ...

    Therefore we believe this dataset cannot be used to produce reliable results until these mismatches get fixed.