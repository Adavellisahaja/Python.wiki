## **Lab1-Python and Deep Learning**


### **Name of the Instructor:** Ahmed Albishri

### **Lab I’d: 04**

### **Team Members:**

### **Sahaja Adavelli (Class I’d: 01)**

### **Zeal Patel (Class I’d: 18)**

### **SreeValli Tata (Class I’d: 23)**



**Objective:** The main objective of this lab-1 is to know about basic concepts of python such as tuples, Object oriented concepts, web scraping, loops, inheritance and machine learning concepts using different datasets.


### **Task-1: Given a collection of integers that might contain duplicates, nums, return all possible subsets.**
Code:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img1.PNG)

Output:
 
![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img2.PNG)

### Task-2: Concatenate two dictionaries and sort the concatenated dictionary by value.

We first do the simple concatenation of dictionary, and last value of same key will be the final. Finally, concatenation of dictionary can be done by merging values of same key

Code:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img3.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img4.PNG)

### **Task-3: Write  a  python  program  to  Library Management System(eg: Student, Book, Faculty, Department etc.)(Use class, Inheritance, Method Overriding concepts)**

The code contains three classes, init constructor in all the classes, Library, Student, and Book are the classes taken. Student and Book has inherited from the class library. Comments along with code as given below.

Code :

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img5.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img6.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img7.PNG)

Output: 

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img8.PNG)

### **Task-4: Go to the given URL and fetch the course name and overview of course.**

In this task we are using the BeautifulSoup package. We are iterating the value of class in a for loop to fetch the values of course title, its overview, and the course code.

Code:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img9.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img10.PNG)

### **Task 5: Perform exploratory data analysis on the data set and plot different patterns and Apply the three classification algorithms Naïve Bayes, SVM and KNN on the chosen data set and report which classifier gives better result.**

**Performing EDA on train data set**

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img11.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img12.PNG)

Applying classification algorithms on train data set

SVM:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img13.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img14.PNG)

Navie Bayes and KNN

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img15.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img16.PNG)

**Observation**: We can see that svm accuracy is 89.47, Naïve Bayes accuracy is 78.93 and KNN accuracy is 84.41 so we can conclude that SVM classifier will give better accuracy


### **Task 6: Applying K-means on the data set and visualize the clusters using matpllotlib and Reporting which K is the best using the elbow method also Evaluation with silhouette score for unsupervised approaches.**


![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img17.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img18.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img19.PNG)

**Observation**: From the elbow graph we got the optimistic K as 3 and corresponding silhouette score  is 0.46523317417484894

### **Task 7: From the given input file, perform the NLP techniques**

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img20.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img21.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img22.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img23.PNG)

### **Task 8: Create Multiple Regression by Diabetes dataset also (we did on train dataset) also Evaluate the model using RMSE and R2 and provide report on improvement before and after the EDA.**

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img24.PNG)

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img25.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img26.PNG)

Before EDA:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img27.PNG)

Output:

![](https://github.com/Adavellisahaja/Python/blob/master/Lab1/Documentation/img28.PNG)

**Observation**: Before and after EDA RMSE and R2 values does not change for wine quality dataset.


