# Pair-wise Conditional Random Fields for multi-label classification

Pyramid implements the pair-wise Conditional Random Field algorithm for multi-label classification as described in the paper below.

Collective multi-label classification.

Ghamrawi, Nadia, and Andrew McCallum. 

In proceedings of the 14th ACM international conference on Information and knowledge management. ACM, 2005.

Pair-wise CRF is a log-linear model and captures pair-wise label dependencies. The paper describes three model variants, and the one implemented here is called "CML" in the paper. For inference, the implementation uses "supported inference".

# Source Code
The source code files related to pair-wise CRF can be found [here](https://github.com/cheng-li/pyramid/tree/master/src/main/java/edu/neu/ccs/pyramid/multilabel_classification/crf) and [here](https://github.com/cheng-li/pyramid/blob/master/src/main/java/edu/neu/ccs/pyramid/application/App6.java).
