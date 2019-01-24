Welcome to the frechet-queries wiki!

This repository contains code, experiment results, and other information related to our work for the paper "A Data Structure for Approximate Trajectory Queries under the Frechet Distance".

In a nutshell, we present a data structure and algorithms that can answer approximate proximity queries on trajectory datasets under a distance measure called the Frechet Distance.  The paper contains some computer science theory, and a relatively large experimentation section.

Experimentation is done using Matlab R2017a.  I chose to use Matlab for a few reasons:
It is easy to fairly quickly mock-up ideas and test various data structures and algorithms.
I was able to easily import a bunch of different trajectory data sources.
There was already a code implementation of the continuous Frechet distance that I could use and modify easily.
It was pretty simple to create lots of visual graphs 

Of course, there are downsides to using Matlab.  Programming languages such as Python or C++ give the developer more control over things such as: algorithm details, memory usage, threads.  This can often lead to faster running processes.  However, our main goal in this project was to count the number of quadratic distance computations four our proposed solution during data structure construction and query time. 
