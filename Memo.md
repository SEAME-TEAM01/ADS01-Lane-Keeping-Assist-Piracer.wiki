#### User Story (1)  
**lane detection using Computer Vision**

#Story Flow
1. data collected from the camera 
2. send data to the program that is responsible for the image process 
3. The program using opencv detect the line
4. determine the position of piracer
5. controlling piracer to drive within the lane

#features
- Data collecting from PiCamera
- detect white line using several methods in opencv

#### User Story (2)  
**train a ML model to detect line**

#Story Flow
1. collecting data from the camera about 1-2K images to train a model
2. train a model using Tensorflow, Keras whatever
3. controlling a piracer by decision the decision making program decides

#features
- collecting data to train a model
- Train a model to detect line

#### User Story (3)  
**Lane detection in small module units using ROS (Robot Operating System)**

#outline
1. split into each service like camera module and lane detection module, making a decision. 

#### User Story (4)  
**Testing a Piracer to make sure not to be out of order**

#outline
- not to drive outside of lane
- not to drive like a snake
- when stop a camera, piracer is also stop correctly



