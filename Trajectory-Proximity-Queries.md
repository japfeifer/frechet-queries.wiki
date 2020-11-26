Trajectory Proximity Queries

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
