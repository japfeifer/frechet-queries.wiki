Welcome to the frechet-queries wiki!

This repository contains code, experiment results, and other information related to our work for the paper "A Data Structure for Approximate Trajectory Queries under the Frechet Distance".

I focus on problems in the field of Computational Movement Analysis, which is a sub-field of Computational Geometry. In a nutshell, we present a data structure and algorithms that can answer approximate proximity queries on trajectory datasets under a distance measure called the Frechet distance.  The paper contains some computer science theory, and a relatively large experimentation section.  

Experimentation was done using Matlab R2017a.  I chose to use Matlab for a few reasons:
* It is fairly easy to quickly mock-up ideas and test various data structures and algorithms.
* I was able to easily import a bunch of different trajectory data sources.
* There was already a code implementation of the continuous Frechet distance that I could use and modify easily.
* It was pretty simple to create lots of visual graphs which comes in handy when putting together presentation slides or when trying to see how the data looks.

Of course, there are downsides to using Matlab.  Programming languages such as Python or C++ give the developer more control over things such as: algorithm details, memory usage, and threads.  This level of control can often lead to faster running processes.  However, our main goal in this project was to count the number of quadratic distance computations for our proposed solution during data structure construction and query time.  

A naive brute-force proximity query algorithm written in C++ running on a super-computer may never finish if the trajectory input size is large enough.  This is due to the quadratic runtime of the continuous Frechet computation. However, a data structure and algorithm designed to greatly reduce the number of quadratic computations has a chance at completing the computations, even on mediocre hardware and a potentially slower programming language.  In fact, most of the experimentation is run on my 4-year-old MacBook, and some is run on a newer Dell desktop that is only about twice as fast as the Mac. 

The other wiki pages are as follows:
* Experiments - provides details on all the experiments performed
* Code - Gives a brief overview of the code
* Datasets - Information on obtaining the datasets
* Project Notes Files - Gives a brief description of the files located in the "Project Notes" folder in the Code repository

