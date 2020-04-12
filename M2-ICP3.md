## **Python-Deep Learning ICP3**

### **Name: Sahaja Adavelli**


### **Class I’d: 16291623**

Task-1: In the code provided there are three mistake which stopsthe code from running successfully; find those mistakes and explain why they need to be corrected to be able to get the code run


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img1.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img2.PNG)


The input dimensions value is 2000 which is  the size of vocabulary in data and the output dimension is 3. We have used softmax activation function because it can also classify the multiclass classification whereas sigmoid only classifies binomial classification. Here we can also use sigmoid because there are only 2 labels (negative, unsup), but the accuracy when using softmax is drastically high.


Task2: Add embedding layer to the model, did you experience any improvement?


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img3.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img4.PNG)
Task3: Apply the code on 20_newsgroup data set we worked in the previous classes


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img5.PNG)


Output: 


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img6.PNG)


Task4: Plot the loss and accuracy using history object


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img7.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img8.PNG)


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img9.PNG)


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP3/Documentation/img10.PNG)
