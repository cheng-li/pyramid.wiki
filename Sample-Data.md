## Data Format
Pyramid uses its own dataset format, which is quite similar to the one used in LIBSVM. 

In Pyramid, each dataset is stored as a folder with two files in it, `feature_matrix.txt` and `config.txt`. `feature_matrix.txt` contains feature values and labels. `config.txt` contains meta information about the dataset such as number of data points and number of features.

### Feature Matrix
Each line in `feature_matrix.txt` represents a single instance. Here's an example:
```
5 0:0.3 2:0.87
```
The first number `5` is the label for this instance. For binary classification, labels are in the range {0, 1}; for k-class multi-class or multi-label classification, labels are in the range {0, 1, 2, ..., k-1}. For regression, labels can be any numbers.

The rest of the line are `feature index:feature value` pairs. The feature index starts from 0. Only non-zero feature values need to be provided. This sample instance above has value 0.3 for the first feature and value 0.87 for the third feature. All other feature values will be assumed to be 0. Assuming it has a total of 4 features, this is equivalent to writing
```
5 0:0.3 1:0 2:0.87 3:0
```
It's not mandatory to skip zero feature values -- listing them is also ok; but when the matrix is very sparse (i.e. has many zeros), skipping them will save a lot of space.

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

### Meta Information

All `config.txt` files must contain these three lines:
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

## Binary and multi-class classification datasets
| Dataset  | Pyramid format | Data Source |
| ------------- | ------------- |------------- |
| MNIST  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mnist.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multiclass.html#mnist)  |
| letter  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/letter.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multiclass.html#letter)  |
| Spam  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/spam.zip) |[UCI](https://archive.ics.uci.edu/ml/datasets/Spambase)  |


# Sample Datasets
These datasets are taken from the [LibSVM] (http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multilabel.html), [Mulan] (http://mulan.sourceforge.net/datasets-mlc.html) and [Meka] (http://meka.sourceforge.net/#datasets) packages, and reformatted to work with Pyramid.

### Regression datasets
| Dataset  | Pyramid format | Data Source |
| ------------- | ------------- |------------- |
| Housing  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/housing.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#housing)  |
| Abalone  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/abalone.zip) |[LIBSVM](https://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/regression.html#abalone)  |


## Multi-label classification datasets

Some commonly used multi-label classification datasets can be downloaded here. These datasets are taken from the [LibSVM] (http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multilabel.html), [Mulan] (http://mulan.sourceforge.net/datasets-mlc.html) and [Meka] (http://meka.sourceforge.net/#datasets) packages, and reformatted to work with Pyramid. Please use the Pyramid format when running our code. The Arff format is also provided to facilitate comparison.  

| Dataset  | Pyramid format | Arff format |
| ------------- | ------------- |------------- |
| SCENE  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/scene.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/scene.zip)  |
| RCV1  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/rcv1.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/rcv1.zip)  |
| TMC2007  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/tmc2007.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/tmc2007.zip)  |
| MEDIAMILL | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/mediamill.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/mediamill.zip)  |
| NUSWIDE  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/nuswide.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/nuswide.zip)  |
| YEAST  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/yeast.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/yeast.zip)  |
| EMOTIONS  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/emotions.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/emotions.zip)  |
| MEDICAL  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/medical.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/medical.zip)  |
| ENRON  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/enron.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/enron.zip)  |
| BIBTEX  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/bibtex.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/bibtex.zip)  |
| SLASHDOT  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/slashdot.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/slashdot.zip)  |
| OHSUMED  | [download](https://dl.dropboxusercontent.com/u/93275826/pyramid/ohsumed.zip) |[download](https://dl.dropboxusercontent.com/u/93275826/pyramid/arff/ohsumed.zip)  |

