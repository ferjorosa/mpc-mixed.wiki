The clustering experiment with Parkinson disease data consider six methods. Four of this methods are implemented in Java and the other two are implemented in R.

#### Java
* LCM
* uk-DB
* MPMM
* GLSL

#### R
* ClustMD
* MixCluster

All of the considered methods are prepared to be run from our repository. 

## Run Java methods
In order to run the methods that are implemented in Java, we encourage to use Intellij IDEA. We provide a straightforward script that executes all of the Java-implemented methods:

![alt text](https://i.imgur.com/DTB9EOX.png "Run Java parkinson script")

## Run R methods
In order to run the methods that are implemented in R, we encourage to use RStudio. We provide two scripts, one for ClustMD and another for MixCluster:

![alt text](https://i.imgur.com/qyY9uoV.png "Run Parkinson R script")

## Comparative cluster analysis
GLSL generates a completed dataset that allows us to analyze the partitions using Python. We can analyze the socio-demographic aspects of each cluster with the "python-project/analyze_results/Parkinson analysis.ipynb" notebook: 

![alt text](https://i.imgur.com/ZORcf2J.png "Run Parkinson analysis notebook")
