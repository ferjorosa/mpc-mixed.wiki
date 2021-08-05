Density estimation experiments consider six methods. Three of them are programmed in Java and the other three are programmed in Python

#### Java
* GS (named HC in our repository)
* IL
* GLSL

#### Python
* MKDE (named KDE in our repository)
* MSPN
* GLFM

## Run Java scripts

Each dataset has its own Java experiment which can easily be run with Intellij IDEA:

![alt text](https://i.imgur.com/mvAKmy1.png "Java density estimation experiment")

## Before running Python scripts

While Java scripts automatically generate Fold data, Python scripts need those datasets to be generated beforehand. In order to do so, we simply need to execute the "src/java/experiments/util/GenerateLatentData.java" script:

![alt text](https://i.imgur.com/2BV7exB.png "Generate latent data")

## Run Python scripts

All of the considered methods are prepared to be run in our repository except GLFM, which requires a specific Python configuration. We developed a specific project to run the experiments (see <a href="https://github.com/ferjorosa/test-glfm">test-glfm</a>). For more information about the specificic installation of GLFM, we advise to visit the original repository (<a href="https://github.com/ivaleraM/GLFM">ivaleraM/GLFM</a>). For MKDE and MSPN, they can be easily run with Pycharm and Python 3.x:

![alt text](https://i.imgur.com/sX8iCYV.png "Python density estimation experiment")