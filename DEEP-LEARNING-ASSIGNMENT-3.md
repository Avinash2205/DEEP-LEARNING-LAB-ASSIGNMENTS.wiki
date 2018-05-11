### INTRODUCTION:


### CNN- CONVOLUTIONAL NEURAL NETWORK SYSTEMS



If we consider machine language, CNN is a Convolutional neural system used in visualizing images. Convolutional refers to as a sliding window connected to an nXn grid. Convolution and Sub inspecting are the most significant part in CNN.



### RNN-RECURRENT NEURAL NETWORKS


It is a class of simulated neural systems whose motive is to establish coordinated cycles with associations between the units which displays dynamic temporal behavior. Unlike feed-forward, RNNs utilize the inside memory for grouping the subjective info which results in unsegmented, associated penmanship acknowledgment or discourse acknowledgment.




### LONG SHORT TERM MEMORY SYSTEMS



They are a type of RNN, which works on expansive assortment of issues. The main motive is to recall data for a long stretch of time.A RNN composed of LSTM units is often called an LSTM network. A common LSTM unit is composed of a cell, an input gate, an output gate and a forget gate. The cell is responsible for "remembering" values over arbitrary time intervals; hence the word "memory" in LSTM. Each of the three gates can be thought of as a "conventional" artificial neuron, as in a multi-layer (or feedforward) neural network: that is, they compute an activation (using an activation function) of a weighted sum.






### OBJECTIVE


• The primary objective is to perform text classification over CNN, RNN AND RNN using a new data set that is not used in class and then compare the results of the three classifications.



• We then analyze every classification over the neural network and compare the results






### APPROACHES/METHODS



1. We first load the dataset into a data folder which is used for the classification of the neural networks.


2. We first train the parameters of the dataset to train the model.


3. Certain types of importing functions and importing layers have been fetched from the settings library and added into it.


4. Linear methods are to be analysed for calculating the models of the data.



5. Embedding layer has to be assigned for the data considered.


6. We use the ADAM optimiser for optimising the results through the equation assigned.


7. We train the model for getting the accuracy of each models.



8. Then the accuracy has been performed and acquired the desired results.







### WORKFLOW




1. Training the parameters and loading the dataset will be the main option for analysing the models.


2. Load the data in dataset and then perform the training operations.



3. Parameters are to be set for designing the results.




4. Compute accuracy and loss parameters.





5. Repeat the process for all the three text classifications over CNN , RNN and LSTM.






6. Every time you run the text classification over a neural network for the considered dataset, make note of the accuracy and loss values that are obtained when running the model.







### DATASETS



IMDB dataset is used. Each dataset is contained in a gripped, tab-separated-values (TSV) formatted file in the UTF-8 character set. The first line in each file contains headers that describe what is in each column.   






### PARAMETERS





The parameters have been set for running the model such as max_features, maxlen, and many which is used for running the model and getting the desired results, calculating the accuracy and also comparing them.






### CODE SCREENSHOTS




### CONVOLUTIONAL LINEAR MODEL:








![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/cnn1.PNG)



























![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/cnn2.PNG)





















### RECURRENT NEURAL NETWORKS









![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/rnn1.PNG)












![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/rnn2.PNG)















### LONG SHORT TERM MEMORY










![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/lstm1.PNG)























![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/lstm2.PNG)




























### OUTPUT







![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/output.PNG)

















![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/output1.PNG)













### TENSORBOARD SCREENSHOTS









![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/tensorboard.PNG)





























![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/tensorboard1.PNG)

















![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/tensorboard2.PNG)


















![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/tensorboard3.PNG)

















![](https://github.com/Avinash2205/DEEP-LEARNING-LAB-ASSIGNMENTS/blob/master/Lab%20Assignment-3/Documentation/tensorboard4.PNG)













### EVALUATION and DISCUSSION



For performing LSTM we got the accuracy value of 0.836 






For performing CNN we got the accuracy value of 0.804 







For performing RNN we got the accuracy value of  0.551 












### CONCLUSION




Over this dataset we observe that the highest accuracy is obtained when we perform text classification over the imdb data set while considering the case of lstm. LSTM performs better than both rnn and cnn.







### REFERENCES






 https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard 





 https://github.com/keras-team 
  















