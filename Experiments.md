A spreadsheet containing detailed information on all of the experiment results is located in the ??? folder in the Code Repository.  There is also a spreadsheet in the same folder that contains detailed instructions on how to run the experiments in Matlab.

This page will describe the contents of all the tabs in the experiment results spreadsheet.

First, some terminology that is used in the spreadsheet:
|S| - the size of the dataset (number of trajectories)
CCT - the Cluster Centre Tree.  This is our proposed data structure.
CFD - continuous Frechet distance
FDP = Frechet decision procedure

Now, a description of the contents of each of the experiment results tabs:

Build Data Str
This tab contains results for constructing the CCT for all 16 real-world datasets.  Column "CCT Algo 1" shows results for the primary algorithm proposed in the paper.  Column "CCT Algo 2" shows results for a different construction algorithm that did not perform quite as well (and is mentioned in a "Remarks" section in the paper).

The column "CCT3 Tree Depth" shows results for an experiment that is not in the paper.  We have designed an algorithm that can construct a CCT with ZERO quadratic Frechet computations.  It uses Frechet upper bounds to construct the CCT, and the construction algorithm can have a dramatically faster runtime compared to the algorithm that performs quadratic Frechet computations.  The tradeoff is that the CCT clusters can have a larger radius and hence queries may perform more node visits and hence be slower. 