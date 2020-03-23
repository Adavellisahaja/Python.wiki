## **Python-Deep Learning ICP1**<br>
### **Name: Sahaja Adavelli**<br>
### **Class ID:01**<br>


1.Add more Dense layers to the existing code and check how the accuracy changes.

Before adding layers 


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img9.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img10.PNG)


After Adding dense layers


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img1.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img2.PNG)


Added two layers with ‘softmax’ and ‘softplus’ activation function and we can observe that after adding more dense layers accuracy is decreasing.



2. Change the data source to Breast Cancerdataset * available in the source folder and make required changes


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img3.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img4.PNG)



3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img5.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img6.PNG)


We can observe that there is negligible difference in case of Breast Cancer dataset.


4. Try new different optimizers and report the accuracyfor each one.


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img7.PNG)


Output:


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img8.PNG)


Without changing the optimizer :


![](https://github.com/Adavellisahaja/Python/blob/master/DeepLearning/ICP1/Documentation/img2.PNG)


I have change the optimizer from ‘adam’ to ‘rmsprop’ and increased epochs to 200, we can observe that there is increase in accuracy
