## Name: Kothinti Niteesha
## CLASS ID : 13
## COURSE : BIG DATA PROGRAMMING

## OBJECTIVE-
1.Classification: 

a.Naïve Bayes 

b.Decision Tree 

c.Random Forest 

2.Clustering: 

a.KMeans 

3.Regression: 

a.Linear Regression 

b.Logistic Regression

## TOOLS USED
* python is installed and variables are set.
* spark is set and the environment variables are set.
* winutils are set up.
* all packages are installed and pip also.

## APPROACHES
### NAIVE BAYES
The first algorithm we take here is naive bayes where the dataset is already given in the source which we have taken and downloaded. The dataset taken is adult .csv file on which rdd was created. here we have given input as labeled point of the rdd and output is generated as naive bayes algorithm as showning the accuracy. The code is in the below screenshot.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/naive%20code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/naive%20code%201-1.PNG)

Here in the code we can see that the age column is taken and renamed it as the label column and some column which are having the catrergorical data is changed into the numerical data. then the dataset is splitted into the testing and the training part. here the model is fit and the accuracy is generated. The output is shown as folloews.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/naiveop.PNG)

### DECISION TREES
This is nothing but the greedy algorithms. here it does the recurrsive binary partitioning and each partitioin is chosen by selecting the best splits in order to maximize the information gain at a tree node. as here rdd is given as input and the classifier is runned and the accuracy is produced.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/decision%20code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/decision%20code%201-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/decisionop.PNG)


### RANDOM FOREST
random forests are the learning methods for the classification and regression and also the others that happens by constructing mutltitude of decision trees at training time .then output of the mean prediction of the individual trees is shown.

## CLUSTERING 
### K-MEANS
this is a clustering algorithm that clusters the data points into defined number of clusters. we have taken the diabetics patients csv file is loaded and rdd is created and also vector is created and conversion of the categorical to numerical is done. after that predictions are made and cluster centers are shown.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/k%20means%20code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/k%20means%20code%201-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/kmenasop.PNG)

## REGRESSION
* First is the linear regression for which is performed on the csv file and iterations and transformations are also done on the data. after fitting the data the model is run. the output shown below shows the iterations , residuals and rmse.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/linear%20code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/linear%20code%201-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/linearregop1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/linearregop2.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/linearregop3.PNG)

* Second one is the logistic regression which is the another statistical model which uses the logistic function which models the binary dependent variable. here the regression is run on the fitted data and the csv file is also given. The output is also shown in the below screenshots.

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/logistic%20code%201.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/logistic%20code%201-1.PNG)

![](https://github.com/Niteesha97/Big_Data_Programming_ICP/blob/master/MODULE%202/ICP%207/DOCUMENTATION/logisticop.PNG)

