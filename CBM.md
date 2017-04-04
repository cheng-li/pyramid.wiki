# Conditional Bernoulli Mixtures

Pyramid implements the "Conditional Bernoulli Mixtures (CBM)" algorithm described in the paper

[**Conditional Bernoulli Mixtures for Multi-label Classification**](http://www.chengli.io/publications/li2016conditional.html).  
Cheng Li, Bingyu Wang, Virgil Pavlu, and Javed Aslam.  
In Proceedings of the 33rd International Conference on Machine Learning (ICML), 2016.

CBM is designed to capture label dependencies and provide accurate predictions for multi-label classification problems. It reduces multi-label classification to multi-class and binary classifications and uses existing multi-class and binary classifiers as base learners.

We release 3 versions of CBM implementation with different base learners: L2 regularized logistic regressions, Elasticnet (L1+L2) regularized logistic regressions, and gradient boosting.

## CBM with L2 regularized logistic regression base learners
This is the fastest version. L2 regularized logistic regressions are trained by L-BFGS. 

### Usage
To run the CBM algorithm, please just type

`./pyramid config/cbm_lr.properties`

where the `cbm_lr.properties` file (can be found in the config folder of the package) specifies all the algorithm parameters, as explained below.

### Program Properties

The properties file (a plain text file with each line being a key value pair) specifies all input, output and hyper parameters required by the program. A sample properties file is shown below. The same file can also be found in the `config` folder associated with the code release. You can modify this file to set up the the correct dataset paths on your computer and experiment with different model parameters.

```
############## input and output ###############

# Full path to input train dataset
input.trainData=/scratch/li.che/mlc_data_pyramid/rcv1subset_topics_1/train_test_split/train

# Full path to input validation dataset, if available
# Used for hyper parameter tuning and early stopping
# If no additional validation set is available, leave it as blank, 
# and random 20% of the training data will be used as the validation set. 
input.validData=

# Full path to input test dataset
input.testData=/scratch/li.che/mlc_data_pyramid/rcv1subset_topics_1/train_test_split/test

# Directory for the program output
output.dir=/scratch/li.che/out/cbm_lr/rcv1

# Whether to show detailed debugging information
output.verbose=false

################# functions #####################

# Perform hyper parameter tuning before training
# If external validation data is given, the model is trained on the full training data
# and tuned on the given validation data; otherwise, the model is trained on 80% of the training data,
# and tuned on the rest 20% of the training data.
tune=false

# Train the model on all the available data (excluding test data), using tuned or user specified hyper parameters
# If the external validation data is also given, the model is trained on training data + validation data
train=true

# Load back trained model, make predictions on the test set, and evaluate test performance.
# The program shows several different predictions designed to optimize different evaluation metrics.
test=true

######### prediction method ########

# Whether to allow empty subset to be predicted; 
# true = allow empty prediction
# false = do not allow empty prediction
# auto = allow empty prediction only if the training set contains empty label sets
predict.allowEmpty=auto

# The threshold for skipping components with small contributions
# This is designed to speed up prediction
predict.piThreshold=0.001


######### tune #########
# Hyper parameter tuning uses the validation set to decide logistic regression regularization variance, 
# number of CBM components and number of EM training iterations.
# Users can specify candidate values for variance and components.
# The optimal EM training iterations will be determined automatically by monitoring the validation performance.
# The metric monitored is specified in predict.targetMetric.

# To achieve optimal prediction under which target evaluation metric? 
# Currently supported metrics: instance_set_accuracy, instance_f1 and instance_hamming_loss.
# Generally speaking no single model is well suited for all evaluation metrics.
# Optimizing different metrics require different prediction methods and hyper parameters.
# The program automatically chooses the optimal prediction method designed for each metric.
# The predictor designed for instance set accuracy outputs the joint mode.
# The predictor designed for instance Hamming loss outputs the marginal modes.
# The predictor designed for instance F1 runs the GFM algorithm.
# The metric specified here will serve as the main metric for selecting the best model during hyper parameter tuning
# Once the model is trained, the program shows all different predictions made by different prediction methods
tune.targetMetric=instance_set_accuracy

# What values to try for logistic regression Gaussian prior variance (for L2 regularization)
# Small values indicate strong regularizations
# The variance can greatly affect the performance and thus requires careful tuning
tune.variance.candidates=0.1,1,1000,1000000

# What values to try for number of CBM components
# The default value 50 usually gives good performance
# To reduce turning time, users can just set tune.numComponents.candidates=50
tune.numComponents.candidates=1,20,50,100


# Evaluate the metric on the validation set every k iterations
# Frequent evaluation may slow down training
# Use a small value (e.g. 1) if we expect the training to take just a few iterations (e.g. 20)
# Use a big value (e.g. 10) if we expect the training to take many iterations (e.g. 200)
tune.monitorInterval=1

# the model training will never stop before it reaches this minimum number of iterations
tune.earlyStop.minIterations=5

# If the validation metric does not improve after k successive evaluations, the training will stop
# for example, if tune.monitorInterval=5 and tune.earlyStop.patience=2, trains stops if no improvement in 10 iterations
# Using a patient value too small make cause the training to stop too early
# Using a patient value too big make increase the tuning time
tune.earlyStop.patience=10


######### train #################
# Whether to use optimal hyper parameter value found by tuning
# These hyper parameters include: train.iterations, train.variance, and train.numComponents

# if true, users do not need to specify these values
# if false or if no tuning has be performed, users need to provide a value for each of them 
train.useTunedHyperParameters=false

# Number of EM training iterations
train.iterations=4

# Logistic regression Gaussian prior variance (for L2 regularization)
# The variance can greatly affect the performance and thus requires careful tuning
# The default value 1 may not be optimal
train.variance=1000000

# Number of CBM components
# The default value 50 usually gives good performance
train.numComponents=50


# The parameters below usually do not affect the performance much
# Users can use default values

# number of LBFGS parameter updates for LR in each M step
# The default value 10 is good most of the time
# If the train.iterations found by hyper parameter tuning is 1 or 2, each M step is probably doing too much work and the training overfits too quickly. In this case, we can decrease train.updatesPerIteration
train.updatesPerIteration=10

# In each component, skip instances with small memberships values (gammas)
# This is designed to speed up training
train.skipDataThreshold=0.00001

# Skip training a classifier for a label in a component if that label almost never appears or almost always appears in that component. 
# A constant output (the prior probability) will be used in this case.
# This is designed to speed up training
train.skipLabelThreshold=0.00001
# Smooth the probability of a non-existent label in a component with the its overall probability in the dataset
# This is designed to avoid zero probabilities
train.smoothStrength=0.0001

######## test ##############
# When generating prediction reports for individual label probabilities, labels with probabilities below the threshold will not be displayed
# This only make the reports more readable; it does not affect the actual prediction in any way.
report.labelProbThreshold=0.2

# the internal Java class name for this application. 
# users do not need to modify this.
pyramid.class=CBMLR

```
### Training the model
First make sure the input and output paths are set correctly on your computer. The training set is mandatory; the validation set is optional; and the test set does not need to be provided at training time. The training algorithm relies on a few hyper parameters (those parameters with the `train` prefix). If you know how to choose the proper hyper parameter values, you can set 
`tune=false`, `train.useTunedHyperParameters=false` and the program with start training with provided hyper parameters.

### Tuning hyper parameters
Sometimes the default hyper parameters do not work well and picking the right hyper parameters by hand can be tricky. The program provides a simple tuning function that selects the best hyper parameters based on a validation set. You specify some candidate hyper parameter values and grid search will be performed to pick the best combination. You can also specify in `tune.targetMetric` the evaluation metric you wish to monitor and optimize during tuning. If you set `tune=true`, `tune=true`,`train.useTunedHyperParameters=true`, the program will first tune hyper parameters and then train the model using the tuned hyper parameters.

### Making predictions
The program currently supports three different prediction methods designed for different evaluation metrics. The predictor designed for instance set accuracy outputs the joint mode. The predictor designed for instance Hamming loss outputs the marginal modes. The predictor designed for instance F1 runs the GFM algorithm. Once the model is trained, the program shows all different predictions made by different prediction methods.

## Prediction Results


In `predictions.txt`, each line contains the predicted set for an instance together with the probability of the set. An example:

`{4, 32}:0.5703314710396906`

In `label_probabilities.txt`, each lines contains all individual (marginal) label probabilities for an instance. Labels are sorted by probabilities in decreasing order. Since there are usually a large number of label candidates, to improve readability, labels with low probabilities are not displayed (the threshold can be specified in the properties file). An example:

`4:0.6144574339227634, 32:0.5964267467053088, 31:0.3740235851502197`




## CBM with elasticnet (L1+L2) regularized logistic regression base learners
This version uses both L1 penalty and L2 penalty to regularize logistic regression learners. It performs automatic feature selection and produces compact models, which makes it a good fit for high dimensional multi-label text data. Coordinate descent algorithm is used to train logistic regressions. The training takes longer time than the version with L2 regularized logistic regression base learners.

Coming soon.

## CBM with gradient boosting base learners
Gradient boosting learners are more powerful than logistic regression learners and handles non-linearity better. CBM with gradient boosting learners is well suited for complex multi-label classification tasks that require non-linear mappings. 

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