**Welcome to the Dog-Breed-Classifier wiki!**

Here are some resources if you wish to explore CNN and its application:
* My post about School of AI NDs
* 9 Deep Learning papers
* MIT AGI: Building machines that see, learn, and think like people
* YOLO Object Detection
* The AlphaGo Movie
* Inception Network Overview
* Research Paper Xception network
* Weight Initialization Techniques in Neural Networks


**Guideline for selecting an optimizer for training neural network:**

1. AdaGrad penalizes the learning rate too harshly for parameters which are frequently updated and gives more learning rate to sparse * parameters,parameters that are not updated as frequently. In several problems often the most critical information is present in the data that is not as frequent but sparse. So if the problem you are working on deals with sparse data such as tf-idf,etc. Adagrad can be useful.

2. AdaDelta,RMSProp almost works on similar lines with the only difference in Adadelta you don't require an initial learning rate constant to start with.

3. Adam combines the good properties of Adadelta and RMSprop and hence tend to do better for most of the problems.

4. Stochastic gradient descent is very basic and is seldom used now. One problem is with the global learning rate associated with the same. Hence it doesn't work well when the parameters are in different scales since a low learning rate will make the learning slow while a large learning rate might lead to oscillations. Also Stochastic gradient descent generally has a hard time escaping the saddle points. Adagrad,Adadelta,RMSprop and ADAM generally handle saddle points better. SGD with momentum renders some speed to the optimization and also helps escape local minima better.