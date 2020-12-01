# Paper

The associated paper for this project can be found [here](https://github.com/japfeifer/frechet-queries/blob/master/Images/Main%20Paper%20-%20SL%20Recog%20From%20Traj%20Data.pdf). Note that this paper is currently in the peer-review process and has not yet been published. Below is a short description of the problem space and contribution, and then the rest of this page describes details on how to download data sets and run experiments.

## Problem Statement
Recent advances in tracking sensors and pose estimation software enable smart systems to use trajectories of skeleton joint locations for supervised learning.
We study the problem of accurately recognizing human sign language words, which is key to narrowing the communication gap between hard and non-hard of hearing people.
We focus on data sets that consist of extracted, single word labeled inputs along with the sequences of skeletal joint locations of the actors.
Our goals are to attain high classification accuracy with acceptable learning and query latency on diverse data sources, requiring little to no parameter tuning. 
We are particularly interested in simple, effective methods that can run on standard non-GPU desktop hardware.

## Main Claim
Our main contribution is a novel method that _automatically mines_ a set of maximal discriminating sub-skeleton features
using a stepwise inclusion algorithm and time-invariant geometric trajectory distance measures (e.g. Fréchet or Dynamic Time Warp distances).

Specifically, we: (i) provide a mining method that discovers those absolute and relative joint movement aspects in the data sets that best separate classes, (ii) describe simple Nearest Neighbor and Boosted Classification methods that are more interpretable and easier to visualize compared to other contributions, (iii) show that our approach generalises to the human action recognition problem, (iv) introduce a new KinTrans American Sign Language data set obtained from linedanceAI, and (v) experimentally demonstrate that we achieve similar or better accuracy results compared to other methods, especially on _very small_ training sets.
To the best of our knowledge, we are the first to apply spatio-temporal trajectory similarity measures as feature predictors for sign language and human action movement classification problems.

# Data Sets

Experiments are run on five diverse data sets.
Experiment data sets consist of original source files and processed files in Matlab file format. You can just download the Matlab data files to run the experiments, or if you chose to, you can generate the Matlab data files by downloading the original source files and then running Matlab code that loads in the data sets and processes them into a Matlab file format.

To obtain the American sign language **KinTrans** data set, you must first contact and obtain permission from [linedanceAI](https://www.linedanceai.com/).  Once permission has been granted please contact me at johnapfeifer@yahoo.com and I will provide the original XML source data files and Matlab data files.

The other four data set original source files can be downloaded below (files should be places in the "SourceData" folder):
* American sign language data set [LM](https://cloudstor.aarnet.edu.au/plus/s/0U0Cl6T2Q7CK7oo) (click [here](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0228869) for associated paper)
* Human action data set [NTU-RGB+D-60](https://cloudstor.aarnet.edu.au/plus/s/TMkM1PGMwF2DkEv) (click [here](https://openaccess.thecvf.com/content_cvpr_2016/html/Shahroudy_NTU_RGBD_A_CVPR_2016_paper.html) for associated paper)
* Human action data set [UCF](https://cloudstor.aarnet.edu.au/plus/s/BjzAl2zN3TuwHVS) (click [here](https://link.springer.com/article/10.1007%2Fs11263-012-0550-7) for associated paper)
* Human action data set [MHAD](https://cloudstor.aarnet.edu.au/plus/s/rJaFzLzfKMnWbWM) (click [here](https://ieeexplore.ieee.org/abstract/document/6474999/) for associated paper)

Original source data sets are processed and loaded into Matlab.  The associated Matlab files for the data sets can be downloaded below (files should be places in the "MatlabData" folder):
* American sign language data set LM files are [here](https://cloudstor.aarnet.edu.au/plus/s/5OUsBWJtPiXqX9R), [here](https://cloudstor.aarnet.edu.au/plus/s/BX1xPvdYHdCa68D), and [here](https://cloudstor.aarnet.edu.au/plus/s/G67SInXGvYHMMDB).
* Human action data set NTU-RGB+D-60 files are [here](https://cloudstor.aarnet.edu.au/plus/s/d1yx2020OLuO8aG), [here](https://cloudstor.aarnet.edu.au/plus/s/wyWMIrnOuZP4wXw), [here](https://cloudstor.aarnet.edu.au/plus/s/ko0TTUDic05th9H), and [here](https://cloudstor.aarnet.edu.au/plus/s/HSIyTO5GPxh57Gx).
* Human action data set UCF files are [here](https://cloudstor.aarnet.edu.au/plus/s/CEpjfhjrJpxMatV) and [here](https://cloudstor.aarnet.edu.au/plus/s/x1pUTe7wPAFEkCo).
* Human action data set MHAD files are [here](https://cloudstor.aarnet.edu.au/plus/s/X3T0w8XOVBAbkJ0) and [here](https://cloudstor.aarnet.edu.au/plus/s/U0GlIqecXgLDIDs).

If you wish to process original source data files, then run the following Matlab code which loads the source data into a Matlab cell variable called `CompMoveData`:
* KinTrans - There are three xml files to import. The first step creates a Matlab data file for each XML file, and the second step loads in all three Matlab data files, determines all unique sequences, and saves the "full" set of unique sequences. Run `ImportKinTransData.m` three times, each time uncommenting the specific `fileName` to load in (`Health.xml`, `Airport.xml`, or `Bank.xml`). For each xml load, save results with command `save('CompMoveData','KintransHealthData.mat')`, `save('CompMoveData','KintransAirportData.mat')`, or `save('CompMoveData','KintransBankData.mat')`, respectively. Next, run `KinTransCombineDatasets.m` and then then save the results with command `save('KinTransAllData.mat','CompMoveData')`.
* LM - run `ImportLMData.m` (you can save the interim results with command `save('LMData.mat','CompMoveData')` but this step is not required). Next, cut each sequence into segments by running `LMCutSeq.m` and then save the results with commands `CompMoveData = CompMoveData2;` and `save('LMSubSeqData.mat','CompMoveData')`.
* NTU60 - run `ImportNTURGBD2.m` and then save the results with command `save('NTURGBD60NoSimpSingleSubjectData.mat','CompMoveData')`.
* UCF - run `ImportUCFData.m` and then then save the results with command `save('UCFData.mat','CompMoveData')`.
* MHAD - run `ImportMHAD.m` and then then save the results with command `save('MHADData.mat','CompMoveData')`.

All `*.mat` data files generated above should be placed in the "MatlabData" folder.

# Experiments

Instructions below show how to run experiments in the paper, as well as other tools. Experiments are run on Matlab (click [here](https://github.com/japfeifer/frechet-queries/wiki) for version details).

## Data set statistics

Information on a data set can be obtained by running `CompMoveDataStats.m`. Ensure that the data has been loaded prior to running this, i.e. load in the `CompMoveData` cell variable (You can see which data files are loaded for each of the experiments by looking at `LoadModelDataset.m`).

## Confusion Matrix

After an accuracy experiment has been run, you can view the resulting confusion matrix by running `CompMoveAnalyzeResults.m`.

## LM sequence 'cutting' diagram

To create a visual graph on how a particular LM sequence is 'cut' into sub-sequences, first load the uncut LM data (`LMData.mat`) and then run `LMCutSeqGraph.m` (you can change the `seqID` variable to see how various sequences are segmented into smaller sub-sequences).

## Sequence animation

Simple animation graphs are provided to help visualize a given sequence. The data set must first be loaded.

### KinTrans

* `KinTransAnimation.m` - animation for a single sequence. You can set the `seqID` variable.
* `KinTransAnimation3.m` - animation for an accuracy experiment. Shows the query sequence, predicted sequence, and true sequence. You can set the `queryResultID` variable.
* `KinTransAnimationFigure.m` - animation used for a figure in the paper. You can set the `seqID` variable, and also change the `seq` variable to the frames you want to visualize.

### LM
* `LMAnimation.m` - animation for a single sequence. You can set the `seqID` variable.
* `LMAnimationFigure.m` - animation used for a figure in the paper. You can set the `seqID` variable, and also change the `seq` variable to the frames you want to visualize.

### NTU60
* `NTURGBDAnimation.m` - animation for a single sequence. You can set the `seqID` variable.
* `NTUAnimationFigure.m` - animation used for a figure in the paper. You can set the `seqID` variable, and also change the `seq` variable to the frames you want to visualize.

### UCF
* `UCFAnimation.m` - animation for a single sequence. You can set the `seqID` variable.

### MHAD
* `MHADAnimation.m` - animation for a single sequence. You can set the `seqID` variable.
* `MHADAnimationReduced.m` - animation for a single sequence, with a reduced number of joints. You can set the `seqID` variable.

### General Animation Examples

Files `AnimationExample1.m` to `AnimationExample6.m` show examples of how to animate graphs in Matlab.

## Template Mining

The set of scripts for running the template mining experiments have the following file name format: `ProcessHM<dataset>_Opt_*.m` where `<dataset>` is one of `KinTrans LM NTURGBD60 UCF MHAD`. For example, to generate a feature template for the KinTrans data set, NN-s, and 2 trainers per class you run `ProcessHMKinTrans_Opt_Sing_Traj_NN_2.m`.

The classification accuracy experiments below already have the various feature template results contained in the scripts. For each accuracy experiment below, the accompanying template mining experiment is listed in case you want to verify the template that is generated.

## Our method vs. ST-GCN accuracy results on KinTrans data set

The script files below run our various accuracy experiments on the KinTrans data set.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/Ours_vs_STGCN_KinTrans.png)

To run the ST-GCN experiments we installed their software, exported the KinTrans data from our Matlab environment into ST-GCN, and ran their training and testing code.  For details click here.

## Our method vs. Kinetics-LSTM accuracy results on LM data set

The script files below run our various accuracy experiments on the LM data set.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/LM_scripts.png)

## Our method vs. others on human action data sets

The script files below run our various accuracy experiments on three human action data sets.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/human_action_scripts.png)

## Query latency on KinTrans data set

The script files below run our various query latency experiments on the KinTrans data set.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/query_latency.png)

## Classifier Interpretability on NN-s

A NN-s heatmap similar to the one in the paper can be generated.  First run the classification accuracy experiment.  Then run `NNHeatMap.m`.

## Classifier Interpretability on DM-m

A DM-m heatmap similar to the one in the paper can be generated.  First run the classification accuracy experiment.  Then run `TrainMatHeatMap.m`.

## Feature template speedup

The script files below run our various template speedup experiments on the KinTrans data set.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/template_speedup.png)

## DM query time scalability

The script files below run our various feature column reduction experiments on the KinTrans data set.

![](https://github.com/japfeifer/frechet-queries/blob/master/Images/reduce_feature_columns.png)

## Sign language hip movement

The NN-s hip-only classification accuracy experiment is run with script `ProcessHMKinTrans_20pct_NN_DTW_hip_sing.m`, and the DM-m with script `ProcessHMKinTrans_20pct_SD_DTW_hip_sing.m`.


