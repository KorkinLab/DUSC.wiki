DUSC was developed and tested on Windows and Ubuntu. It works on both operating systems and can use either CPUs or Nvidia GPUs for deep learning.
There are two major runtime dependencies for DUSC 
1. Python 2.7 (necessary for deep learning)
2. Java 1.8 (necessary for clustering)

The steps below help to obtain the necessary runtime dependencies and Python libraries:
1. It is suggested to install the Anaconda distribution to get Python 2.7 and Anaconda includes many of the necessary dependencies.
The Anaconda2 installer can be downloaded from this [link](https://www.anaconda.com/download/).

2. After installing Anaconda, the next requirement is Theano, the deep learning framework for DAWN.  
a. The use of Nvidia GPUs for deep learning requires installation of the CUDA toolkit and its dependencies, available from this [link](https://developer.nvidia.com/computeworks ).  
b. Please select the Theano installation [instructions](http://deeplearning.net/software/theano/install.html) specific to your operating system.  

3. The Java 1.8 runtime can be downloaded from this [link](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html)

4. Weka is required to compute the clusters from the output of DAWN. Weka can be downloaded from this [link](https://www.cs.waikato.ac.nz/ml/weka/downloading.html)
