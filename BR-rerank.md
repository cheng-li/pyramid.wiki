This page provides the code and data associated with the paper

Learning to Calibrate and Rerank Multi-label Predictions.

Cheng Li, Virgil Pavlu, Javed Aslam, Bingyu Wang, and Kechen Qin.

In ECML-PKDD, 2019.

---------------------------------

The BR-Rerank method proposed in the paper is a two stage multi-label classification algorithm:
1. Use BR to estimate the probability of each label independently and generate top-K set prediction candidates with highest scores
2. Extract features from set candidates which capture label dependencies and apply a second calibrator model to rescore and rerank set candidates

Compared to standard BR, BR-rerank provides 
* Higher classification accuracy
* Better calibrated prediction confidence scores

![](https://pyramidia.s3.amazonaws.com/pyramid/pictures/br_rerank_prediction.png)

### Download code and data

Pre-compiled code can be downloaded from the [pyramid package release page](https://github.com/cheng-li/pyramid/releases). Datasets and properties files can be downloaded [here](https://pyramidia.s3.amazonaws.com/pyramid/br_rerank_release.zip).  After downloading, please unzip all the files.

### Reproduce the results reported in the paper
To reproduce the calibration result on RCV1 dataset (reported in Table 2 in the paper), first edit the first two lines of the calibration_exps/rcv1.properties file. Set the dataPath and outputDir to the proper (absolute) paths on your local computer. Then run pyramid with this properties file:

`./pyramid-0.12.5/pyramid calibration_exps/rcv1.properties`

(Note that you may need to change the version number if you are using a different version of pyramid.)

It will start training BR and GB calibrator and then report calibration performance.

You can do the same for other datasets as well using their properties files. The hyper parameters in each properties file have been set to be the ones tuned on validation set.


---------------------------------
To reproduce the reranking classification result on RCV1 dataset (reported in Table 4 in the paper), first edit the first two lines of the rerank_exps/rcv1.properties file. Set the dataPath and outputDir to the proper (absolute) paths on your local computer. Then run pyramid with this properties file:

`./pyramid-0.12.5/pyramid rerank_exps/rcv1.properties`

It will start training BR and GB calibrator and then report reranking performance.

You can do the same for other datasets as well.

---------------------------------
To increase memory allocation so that the code can run on larger datasets:

Open pyramid-0.12.5/pyramid with a text editor and change -Xmx10g to -Xmx100g if you want to allocate 100g memory, for instance.

### Source Code
The source code associated with BR-Rerank can be found [here](https://github.com/cheng-li/pyramid/blob/master/core/src/main/java/edu/neu/ccs/pyramid/application/BRRerank.java). Note that BR is implemented as a CBM with 1 component.