# Data Sets

Experiment data sets consist of original source files and processed files in Matlab file format. You can just download the Matlab data files to run the experiments, or generate the Matlab data files by downloading the original source files and then running Matlab code that loads in the data sets and processes them into a Matlab file format.

To obtain the American sign language **KinTrans** data set, you must first contact and obtain permission from [linedanceAI](https://www.linedanceai.com/).  Once permission has been granted please contact me at johnapfeifer@yahoo.com and I will provide the original XML source data files and Matlab data files.

The data set original source files can be downloaded here (files should be places in the "SourceData" folder):
* American sign language data set [LM](https://cloudstor.aarnet.edu.au/plus/s/0U0Cl6T2Q7CK7oo) (click [here](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0228869) for associated paper)
* Human action data set [NTU-RGB+D-60](https://cloudstor.aarnet.edu.au/plus/s/TMkM1PGMwF2DkEv) (click [here](https://openaccess.thecvf.com/content_cvpr_2016/html/Shahroudy_NTU_RGBD_A_CVPR_2016_paper.html) for associated paper)
* Human action data set [UCF](https://cloudstor.aarnet.edu.au/plus/s/BjzAl2zN3TuwHVS) (click [here](https://link.springer.com/article/10.1007%2Fs11263-012-0550-7) for associated paper)
* Human action data set [MHAD](https://cloudstor.aarnet.edu.au/plus/s/rJaFzLzfKMnWbWM) (click [here](https://ieeexplore.ieee.org/abstract/document/6474999/) for associated paper)

Data sets are processed and loaded into Matlab.  The associated Matlab files for the data sets can be downloaded here (files should be places in the "MatlabData" folder):
* American sign language data set LM files are [here](https://cloudstor.aarnet.edu.au/plus/s/5OUsBWJtPiXqX9R), [here](https://cloudstor.aarnet.edu.au/plus/s/BX1xPvdYHdCa68D), and [here](https://cloudstor.aarnet.edu.au/plus/s/G67SInXGvYHMMDB).
* Human action data set NTU-RGB+D-60 files are [here](https://cloudstor.aarnet.edu.au/plus/s/d1yx2020OLuO8aG), [here](https://cloudstor.aarnet.edu.au/plus/s/wyWMIrnOuZP4wXw), [here](https://cloudstor.aarnet.edu.au/plus/s/ko0TTUDic05th9H), and [here](https://cloudstor.aarnet.edu.au/plus/s/HSIyTO5GPxh57Gx).
* Human action data set UCF files are [here](https://cloudstor.aarnet.edu.au/plus/s/CEpjfhjrJpxMatV) and [here](https://cloudstor.aarnet.edu.au/plus/s/x1pUTe7wPAFEkCo).
* Human action data set MHAD files are [here](https://cloudstor.aarnet.edu.au/plus/s/X3T0w8XOVBAbkJ0), and [here](https://cloudstor.aarnet.edu.au/plus/s/U0GlIqecXgLDIDs).

If you with to process original source data files, run the following Matlab code which loads the source data into a Matlab cell variable called `CompMoveData`:
* KinTrans
* LM - run `ImportLMData.m` (you can save the interim results with command `save('CompMoveData','LMData.mat')` but this step is not required). Next, cut each sequence into segments by running `LMCutSeq.m` and then save the results with commands `CompMoveData = CompMoveData2;` and `save('CompMoveData','LMSubSeqData.mat')`.
* NTU60 - run `ImportNTURGBD2.m` and then save the results with command `save('CompMoveData','NTURGBD60NoSimpSingleSubjectData.mat')`.
* UCF - run `ImportUCFData.m` and then then save the results with command `save('CompMoveData','UCFData.mat')`.
* MHAD - run `ImportMHAD.m` and then then save the results with command `save('CompMoveData','MHADData.mat')`.

All `*.mat` data files generated above should be placed in the "MatlabData" folder.