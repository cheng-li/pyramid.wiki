# Conditional Bernoulli Mixtures

Pyramid implements the "Conditional Bernoulli Mixtures (CBM)" algorithm described in the paper

[**Conditional Bernoulli Mixtures for Multi-label Classification**](http://www.chengli.io/publications/li2016conditional.html).  
Cheng Li, Bingyu Wang, Virgil Pavlu, and Javed Aslam.  
In Proceedings of the 33rd International Conference on Machine Learning (ICML), 2016.

CBM is designed to capture label dependencies and provide accurate predictions for multi-label classification problems. It reduces multi-label classification to multi-class and binary classifications and uses existing multi-class and binary classifiers as base learners.

We release 3 versions of CBM implementation with different base learners: L2 regularized logistic regressions, Elasticnet (L1+L2) regularized logistic regressions, and gradient boosting.

## CBM with L2 regularized logistic regression base learners
This is the fastest version. L2 regularized logistic regressions are trained by L-BFGS. 

## Usage
To run the CBM algorithm, please just type

`./pyramid config/cbm.properties`

where the `cbm.properties` file specifies all the algorithm parameters, as explained below.

## Program Properties

The properties file (a plain text file with each line being a key value pair) specifies all input, output and hyper parameters required by the program. A sample properties file is shown below. The same file can also be found in the `config` folder associated with the code release. You can modify this file to set up the the correct dataset paths on your computer and experiment with different model parameters.

```
# path to input train data
input.trainData=/Users/chengli/Datasets/scene/data_sets/train

# path to input test data
input.testData=/Users/chengli/Datasets/scene/data_sets/test

# matrix format; can be dense, sparse_random or sparse_sequential
# use sparse format for text data with large number of sparse features to save memory
# use dense or sparse_random for boosting
# use dense or sparse_sequential for logistic regression
input.matrixType=dense

# folder for the program output
output=/Users/chengli/tmp/out

# train the model on the training set
train=true

# test the model on the test set
test=true

# number of components in the CBM
mixture.numComponents=20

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

########## EM ###########
# number of EM iterations
# running all the way until convergence may overfit the training data
# sometimes early stopping can improve the test performance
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

######### prediction ########

# whether to allow empty subset to be predicted; 
# true = allow empty prediction
# false = do not allow empty prediction
# auto = allow empty prediction only if the training set contains empty label sets
predict.allowEmpty=auto

# to achieve optimal prediction under which target measure 
# subsetAccuracy or instanceFMeasure
predict.target=subsetAccuracy

# when generating prediction reports for individual label probabilities, labels with probabilities below the threshold will not be displayed
# This only make the reports more readable; it does not affect the actual prediction in any way.
report.labelProbThreshold=0.2

# the internal Java class name for this application. 
# users do not need to modify this.
pyramid.class=App5
```
## Prediction Results
The predictions made by the algorithm on training and test sets are saved into the folders `reports/train` and `reports/test` respectively. Inside each folder, there are two files:

In `predictions.txt`, each line contains the predicted set for an instance together with the probability of the set. An example:

`{4, 32}:0.5703314710396906`

In `label_probabilities.txt`, each lines contains all individual (marginal) label probabilities for an instance. Labels are sorted by probabilities in decreasing order. Since there are usually a large number of label candidates, to improve readability, labels with low probabilities are not displayed (the threshold can be specified in the properties file). An example:

`4:0.6144574339227634, 32:0.5964267467053088, 31:0.3740235851502197`

## CBM with elasticnet (L1+L2) regularized logistic regression base learners
This version uses both L1 penalty and L2 penalty to regularize logistic regression learners. It performs automatic feature selection and produces compact models, which makes it a good fit for high dimensional multi-label text data. Coordinate descent algorithm is used to train logistic regressions. The training takes longer time than the version with L2 regularized logistic regression base learners.

Coming soon.

## CBM with gradient boosting base learners
Gradient boosting learners are more powerful than logistic regression learners and handles non linearity better. CBM with gradient boosting learners is well suited for complex multi-label classification tasks that require non-linear mappings. 

Coming soon.

## Sample Datasets
The sample multi-label datasets used in the CBM paper together with some other commonly used datasets can be downloaded [here](https://github.com/cheng-li/pyramid/wiki/Sample-Data#multi-label-classification-datasets). 

## Source Code
The source code files related to CBM can be found [here](https://github.com/cheng-li/pyramid/tree/master/src/main/java/edu/neu/ccs/pyramid/multilabel_classification/cbm) and [here](https://github.com/cheng-li/pyramid/blob/master/src/main/java/edu/neu/ccs/pyramid/application/App5.java).

## Citation
To cite the algorithm, please use the following bibtex entry

@inproceedings{li2016conditional,  
  author=	{Li, Cheng and Wang, Bingyu and Pavlu, Virgil and Aslam, Javed A.},  
  title=	{Conditional Bernoulli Mixtures for Multi-label Classification},  
  booktitle=	{Proceedings of the 33rd International Conference on Machine Learning},  
  year=	{2016},  
  pages={2482--2491}}