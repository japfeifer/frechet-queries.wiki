# $$$$$$$$ THIS PAGE IS UNDER CONSTRUCTION $$$$$$$$

Datasets

A relatively large number of real and synthetic datasets were used to test our contribution.  There are currently 16 real-world and over 20 synthetic datasets.  Each of the real-world data sources have a Matlab "standard" dataset, and a subset of the data sources have other Matlab datasets to test experiments such as: cross-query, non-simplified trajectories, and trajectory insertions.

The size of the originating source data and Matlab experiment datasets is over 6GB, and hence it is too large to include in this repository.

Instead, click [here](https://cloudstor.aarnet.edu.au/plus/s/59vbMCOUMOhrO2t) to download the source trajectory datasets.

And, click [here](https://cloudstor.aarnet.edu.au/plus/s/nWurva8N7I1TPjC) to download the Matlab experiment datasets.

Note that you can generate new synthetic datasets on your own, by following the steps on the "BuildSyntheticCCT" tab in the "FrechetQueryExperimentInstructions" spreadsheet, located in the Project Notes folder in the code repository.

The spreadsheet titled "Trajectory Data Sources" in the Project Notes code repository contains information on the dataset sources, including datasets that we could not use for various reasons.

Project Notes

The following files are in the Project Notes folder in the code repository:

* Frechet Query Experiment Instructions - details how to run all of the experiments in Matlab
* Frechet Query Experiment Results - details all of the experiment results
* Trajectory Data Sources - provides information on the sources of the real-world trajectories, including datasets that we could not use for various reasons
* Related VLDB Papers - a list of some VLDB papers that were related to our research topic
* Analyzing multiplicative vs additive approximation - a short analysis detailing some thoughts on the two different approximation methods
* Frechet Queries 2018 80min - some slides on our contribution that include some visual representations of the data
* Frechet Queries 2018 20min - a shorter version of the slides
* queryTraj result columns - query results are stored in this data structure, so this is a key part of the Matlab technical implementation

Experiments

A spreadsheet titled "Frechet Query Experiment Results" contains detailed information on all of the experiment results, and is located in the "Project Notes" folder in the Code Repository.  There is also a spreadsheet in the same folder that contains detailed instructions on how to run the experiments in Matlab, titled "Frechet Query Experiment Instructions".

This page will describe the contents of all the tabs in the Frechet experiment results spreadsheet.

First, some terminology that is used in the spreadsheet:

|S| - the size of the dataset (number of trajectories)

CCT - the Cluster Centre Tree.  This is our proposed data structure.

CFD - continuous Frechet distance

FDP = Frechet decision procedure

p = number of CCT node visits

S2 = number of reduced candidate trajectories

Now, here is a description of the contents of each of the experiment results tabs:

**Build Data Str**

This tab contains results for constructing the CCT for all 16 real-world datasets.  Column "CCT Algo 1" shows results for the primary algorithm proposed in the paper.  Column "CCT Algo 2" shows results for a different construction algorithm that did not perform quite as well (and is mentioned in a "Remarks" section in the paper).

The column "CCT3 Tree Depth" shows results for an experiment that is not in the paper.  We have designed an algorithm that can construct a CCT with ZERO quadratic Frechet computations.  It uses Frechet upper bounds to construct the CCT, and the construction algorithm can have a dramatically faster runtime compared to the algorithm that performs quadratic Frechet computations.  The tradeoff is that the CCT clusters can have a larger radius and hence queries may perform more node visits and thus be slower. 

**NN**

This tab contains six NN experiment results, with results for the 16 real-world datasets.

The first experiment shows NN Query results for the additive epsilon error.  This experiment was not mentioned in the paper.  We tried to choose "reasonable" error values based on getting familiar with the distance measure of the dataset, i.e. not too big or small for the respective datasets, such that it would compare somewhat to a 0.5 multiplicative error.

The second experiment shows NN query results for the CCT3 data structure that was built using no quadratic Frechet computations.  This experiment was not mentioned in the paper.  In some cases there are more than double the number of node visits, and in other cases the number of node visits increases only a small amount.  It should be noted that node visits tend to make up a smaller amount of computational time compared with potential quadratic Frechet computations, especially when the trajectories have larger numbers of vertices.

The third experiment shows NN Query results for the multiplicative epsilon error.

The forth experiment shows NN Query results for an experiment that was not mentioned in the paper.  In this experiment we queried for trajectories that had an error up to 3% of the "reach" of the query.  The reach is the distance from the first vertex to the furthest vertex.  This experiment may not add value from a computer science perspective, but it may have practical applications and be useful from an end-user standpoint.

The fifth experiment shows NN Query results for and exact query, i.e. epsilon = 0.

The sixth experiment shows NN Query results for an experiment that was not mentioned in the paper. In this experiment we perform a NN search using zero quadratic Frechet computations.  We achieve this by not requiring an epsilon as part of the query input, and selecting the "best" trajectory that is in the reduced candidate trajectory set.  The best is defined as the trajectory with the smallest error.  The results were quite good, with the worst (Yangtze Vessel) having an average multiplicative error of 0.5 which is reasonably small.  This type of approach may be useful for trajectories that have very large numbers of vertices, since even one quadratic Frechet computation during query time may take a long time to complete.

**NN no simpl**

This tab contains results for NN queries on six real-world datasets where the trajectories were not simplified.  The "Build Data Str" tab shows the average number of simplified and non-simplified vertices for each dataset.  Note that it takes considerably more time to build the data structures and run the NN queries for this experiment compared to the simplified trajectory datasets, since there are many more average trajectory vertices, and hence longer quadratic Frechet computations.

**NNCrossQuery**
This tab contains results for NN cross-queries on four real-world datasets where the queries were created by uniformly randomly sampling without replacement 1000 trajectories from each dataset (and then removing those trajectories from each dataset).  Note that the dataset sizes are each 1000 smaller than the original datasets.

**NNSyntheticData**

This tab contains results for exact NN queries on synthetically generated trajectory datasets. It describes how each of the synthetic datasets are generated, i.e. what their attributes are.

This tab also contains a place-holder for a new experiment that will be run (and is not in the paper).  In this experiment we will perform a NN search using zero quadratic Frechet computations (the same as the sixth experiment in the NN tab).

**NN Insert**

This tab contains partial results for a new experiment (and is not in the paper).  In this experiment we look at the impact of inserting new trajectories into a dataset.  We are developing an insertion algorithm that inserts trajectories into the CCT.  Essentially the algorithm takes a new trajectory and searches the CCT for its nearest-neighbor in the CCT, and then determines what parent node it should belong to.  The goals of the insertion algorithm are to minimize the average depth of the tree and average cluster radius.

The experiment works as follows, using the Yangte Vessel dataset as an example.  Column "number insert" shows how many trajectories to insert.  If "number insert" = 0, then that is just the original dataset with no inserts.  When "number insert" = 50, then uniformly randomly select without replacement 50 trajectories from the Yangte Vessel dataset (and remove those 50 trajectories from the dataset).  Then use the insertion algorithm to insert each of the 50 trajectories into the dataset.  Now, the Yangte Vessel "inserted" dataset will have the same trajectories as the "original" dataset, but 50 of them were inserted.  The table shows the number of CCT node visits for an exact NN query as well as tree depth information.

Initial results show that tree depth and CCT node visits increase as the number of inserts increase.  However these measures tend to be somewhat reasonable.  For example, with the original Taxi dataset there are 2.4% NN node visits per query, and with a Taxi dataset where 10,000 trajectories were inserted, this only increases slightly to 2.9% NN node visits.

**kNN**

This tab contains five kNN experiment results, for the 16 real-world datasets.

The first experiment shows kNN Query results for the additive epsilon error.  This experiment was not mentioned in the paper. We choose the same additive epsilon error values as the NN tab.

The second experiment shows kNN Query results for the multiplicative epsilon error.

The third experiment is a place-holder to run kNN queries on the CCT3 data structure that was built using no quadratic Frechet computations. This experiment was not mentioned in the paper and will be completed at a later date (the code has been written).

The forth experiment varies k for the Hurdat2 Atlantic Hurricane dataset.

The fifth experiment varies k for the Football dataset.

**RNN**

This tab contains three RNN experiment results, for the 16 real-world datasets.

The first experiment shows RNN Query results for the multiplicative epsilon error, and a "reasonable" tau distance (range distance from query trajectory).

The second experiment is a place-holder to run RNN queries on the CCT3 data structure that was built using no quadratic Frechet computations. This experiment was not mentioned in the paper and will be completed at a later date (the code has been written).

The third experiment varies the tau distance for the Hurdat2 Atlantic Hurricane dataset.

**Taxi - scaling**

This tab shows results for an experiment that shows the impact of increasing dataset sizes on CCT construction and queries.

**Vary epsilon**

This tab contains two experiment results showing the impact of varying the epsilon error on NN queries using the Yangtze Vessel dataset. We chose this dataset since it has the largest average number of Frechet computations and so has the largest impact as epsilon is varied.

The first experiment uses the additive epsilon error, and was not mentioned in the paper.

The second experiment uses the multiplicative epsilon error.

**Brute Force**

This tab contains results for an experiment that compares an naive brute-force NN query algorithm to our NN algorithm contribution.  The brute-force algorithm simply computes the continuous Frechet distance between the query trajectory and each trajectory in the dataset.  

**Bounds Analysis 1**

This tab contains results from an experiment that measures the effectiveness of the Frechet upper and lower bounds.  The experiment locates the Exact NN trajectory for each query, and then it determines the upper/lower bound distances and ranks the bounds.

The paper provides an overall summary of the ranking results, however the experiment contains more detailed information on each real-world dataset including a comparison of the bound distances to the exact Frechet distance.  Detailed information is also provided on the effectiveness of bounding box rotations, and padding.

Column Terminology: 

* SE - Start/End Vertex
* BB - Bounding Box
* SSE - Simplified Single Edge
* ADF - Approximate Discrete Frechet
* NF - Negative Filter

**Bounds Analysis 2**

This tab contains results from an experiment that measures the effectiveness of NN queries with and without the SSE lower bound. This experiment was not mentioned in the paper. The experiment simply comments out the SSE logic, and the number of Frechet distance and decision procedure computations are captured for NN queries. These results are compared to the standard logic that uses the SSE lower bound.  Basically, results show that the SSE bound is better than other lower bounds when the trajectories "zig-zag" back and forth.  Other lower bounds may not capture the distance as well in this specific scenario.

**ExactVsApproxNN**

This tab contains results from an experiment that compares what percent of the time an exact NN query trajectory matches an approximate NN query trajectory.  The additive error results were not mentioned in the paper.  As expected, as the error increases, the percent of matches decreases.  Datasets such as the Yangtze Vessel have lower match percentages, and datasets such as Taxi have higher match percentages.  This is due to high clustering for the former, and lower clustering for the latter.

**CompAddError**

This tab shows that the additive error values chosen for each real-world dataset are "reasonable".  These results were not mentioned in the paper.  

The "Avg Reach Distance" column shows that the additive error is typically a small percent of the reach of a trajectory (all are less than 6%).  This shows that the error is relatively small.

The "Avg exact NN distance" column shows the exact NN distance, and then compares the additive error to the average exact distance.  The additive error is always less than the average exact distance, which shows that the error is relatively small.