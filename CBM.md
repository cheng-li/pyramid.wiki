## Conditional Bernoulli Mixtures

Pyramid implements the "Conditional Bernoulli Mixtures (CBM)" algorithm described in the paper

[**Conditional Bernoulli Mixtures for Multi-label Classification**](http://www.chengli.io/publications/li2016conditional.html).  
Cheng Li, Bingyu Wang, Virgil Pavlu, and Javed Aslam.  
In Proceedings of the 33rd International Conference on Machine Learning (ICML), 2016.

CBM is designed to capture label dependencies and provide accurate predictions for multi-label classification problems.

## Usage
To run the CBM algorithm, please just type

`./pyramid cbm config/cbm.properties`

where the `cbm.properties` file specifies all the algorithm parameters, as explained below.

## Program Properties

The properties file (a plain text file with each line being a key value pair) specifies all input, output and hyper parameters required by the program. A sample properties file is shown below. The same file can also be found in the `config` folder associated with the code release. You can modify this file to set up the the correct dataset paths on your computer and experiment with different model parameters.

```
# path to input train data
input.trainData=/scratch/wang.bin/trec.data/scene/data_sets/train

# path to input test data
input.testData=/scratch/wang.bin/trec.data/scene/data_sets/test

# matrix format; can be dense, sparse_random or sparse_sequential
# use sparse format for text data with large number of sparse features to save memory
# use dense or sparse_random for boosting
# use dense or sparse_sequential for logistic regression
input.matrixType=dense

# folder for the program output
output=/scratch/li.che/projects/pyramid/archives/exp211/scene/101

# train the model on the training set
train=true

# test the model on the test set
test=true

# number of clusters in the CBM
mixture.numClusters=20

# type of the multi-class classifier in CBM; supported type: lr (for Logistic Regression) or boost (for Gradient Boosting)
mixture.multiClassClassifierType=lr

# type of the binary classifier in CBM; supported type: lr or boost
mixture.binaryClassifierType=lr

# whether to start training CBM from an existing model, if such model exists in the output folder
# true, or false, or auto
# false = alway start from scratch
# true = first load back an existing model, and then continue training
# auto = detect whether there is an existing model in the output folder, if yes, load it back and keep training; if not, start from scratch
train.warmStart=false

# whether to initialize CBM with BM; if true, 10 BM models with be trained and the best one will be kept as the initialization of CBM
train.initialize=true

# whether to allow empty subset to be predicted; 
# true = allow empty prediction
# false = do not allow empty prediction
# auto = allow empty prediction only if the training set contains empty label sets
predict.allowEmpty=auto

# to achieve optimal prediction under which target measure 
# subsetAccuracy or instanceFMeasure
predict.target=subsetAccuracy

########## EM ###########
em.numIterations=10

####### logistic regression #####
# Gaussian prior variance for LR weights. Small values indicate strong regularizations
lr.multiClassVariance=1.0
lr.binaryVariance=1.0

############# boosting #########
# how many boosting iterations to run (i.e., number of trees to add) in each M step of the EM loop
boost.numIterationsBinary=20
boost.numIterationsMultiClass=20
# number of leaves in the regression tree
boost.numLeavesBinary=5
boost.numLeavesMultiClass=5
# shrinkage of boosting
boost.shrinkageBinary=0.1
boost.shrinkageMultiClass=0.1
```

## Source Code
The source code files related to CBM can be found [here](https://github.com/cheng-li/pyramid/tree/master/src/main/java/edu/neu/ccs/pyramid/multilabel_classification/cbm) and [here](https://github.com/cheng-li/pyramid/blob/master/src/main/java/edu/neu/ccs/pyramid/application/App5.java).

## Sample Datasets
The sample multi-label datasets used in the CBM paper together with some other commonly used datasets can be downloaded here: 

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

These datasets are taken from the [LibSVM] (http://www.csie.ntu.edu.tw/~cjlin/libsvmtools/datasets/multilabel.html), [Mulan] (http://mulan.sourceforge.net/datasets-mlc.html) and [Meka] (http://meka.sourceforge.net/#datasets) packages, and reformatted to work with Pyramid. Please use the Pyramid format when running our code. The Arff format is also provided to facilitate comparison. 

## Citation
To cite the algorithm, please use the following bibtex entry

@inproceedings{li2016conditional,  
  author=	{Li, Cheng and Wang, Bingyu and Pavlu, Virgil and Aslam, Javed A.},  
  title=	{Conditional Bernoulli Mixtures for Multi-label Classification},  
  booktitle=	{Proceedings of the 33rd International Conference on Machine Learning},  
  year=	{2016},  
  pages={2482--2491}}