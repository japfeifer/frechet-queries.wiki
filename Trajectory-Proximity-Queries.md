This page contains details on our Trajectory Proximity search work.  Our paper can be accessed [here](https://dl.acm.org/doi/abs/10.1145/3460121?casa_token=dIzPBUElUggAAAAA:yGGjDAv2aPBDTeiNuUIJ2eBOZXyukg5KB_HtGsSJpDdcuiKgPba0gIiwNwMoeE7knrOQUfDrbbE6). 

**Data Sets**

A large number of real and synthetic datasets were used to test our contribution.  There are 16 real-world and over 20 synthetic datasets.  For real data sets, we downloaded source files, and then imported them into a standard Matlab format.  To run our experiments, you only need the Matlab data files.  Click here to access the Matlab data files.  If you are interested in obtaining the source files, and want to see how we imported them into Matlab, click [here](https://github.com/japfeifer/frechet-queries/wiki/Source-Trajectory-Data-Sets).

**Experiments**

Experiments are run by executing `Process*.m` script files.  In the code, CCT1 = Relaxed CCT, CCT2 = Approximate CCT, and CCT3 = Exact CCT.

CCT Construction Experiments:
* `ProcessConstCCT1Real.m`
* `ProcessConstCCT1RealTaxi.m`
* `ProcessConstCCT1Syn.m`
* `ProcessConstCCT1SynOneMillion.m`
* `ProcessConstCCT1SynTenMillion.m`
* `ProcessConstCCT2Real.m`
* `ProcessConstCCT2Syn.m`
* `ProcessConstCCT2SynTenMillion.m`
* `ProcessConstCCT3Real.m`
* `ProcessConstCCT3Synthetic.m`
* `ProcessConstMtreeReal.m`

Insert Experiments:

NN Query Experiments:

kNN Query Experiments:

Range Query Experiments:

