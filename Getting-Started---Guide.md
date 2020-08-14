# Technical Documentation

## Technologies used:
    1. Springboot 
    2. Angular 8
    3. MySQL
    4. Docker
    5. Machine Learning
## Programming Languages used:
    1. Java
    2. Python
    3. HTML
    4. CSS
    5. Typescript

## Aim
Development of a driving analytics product which can:

    1. Collect and manage data being sent from hardware connected to OBD ports in multiple vehicles
    2. Provide live information about a vehicle’s different parameters during a trip like vehicle speed, engine RPM, engine load, throttle position etc. on the application dashboard
    3. Perform data crunching and provide the user with detailed information regarding the driver’s performance and the vehicle’s condition based on the driving style.

## Back-end
    1. It consists of a Springboot application connected to a MySQL DB hosted in AWS RDS.
    2. An API is developed which can accept data sent by the hardware through a URL and push it to a database table.
    3. Another API is developed which can take data from a table in the database and provide it to the frontend.

## Production Deployment
    1. The Springboot application is deployed using Docker in an EC2 instance using Amazon Web Services.
    2. The Machine Learning model is deployed along with a python application developed using the Flask framework.
    3. An image of the application is created in the local using docker which is then uploaded to Docker-Hub.
    4. This image can then be downloaded in the EC2 instance and deployed


## The Machine Learning Model
    1. Initially we used a dataset with a shape of 47,514 rows and 33 columns.
    2. After that we checked weather there are any null values in the dataset or not and also used describe function to know the minimum and maximum values of each columns and to know the central tendency values (mean, median & mode)
    3. We have dropped the columns which have more than 50% null values at initial stage of preprocessing. After that as it’s a real data the values can’t be imputed, we dropped the rows with null values and the final shape of the data 29157 rows and 6 columns.
    4. As our aim is to predict driving pattern of the driver, we built a cluster according to the feature which we extracted from the dataset. So, we used k-means clustering & hierarchal clustering as it’s a unsupervised learning.
    5. In cluster analysis, in order to find the optimal number of groups into which the data should be divided, we used the Elbow method. 
    6. We used Davies-Bouldin Index which is used for the mean measure of similarity of each group with its most similar group. The lowest possible score on this index is zero.
    7. In our case using the Davies-Bouldin Index, we achieved a score of 0.57 with hierarchical clustering technique and a score of 0.52 with the k-means algorithm.as the score of k-means is nearest to zero we considered it as our best model for clustering.
    8. So, we added predicted cluster column to our data, and assigned the features to variable ‘X’ and cluster to variable ‘Y’ as it’s our target variable.
    9.  We split the data as train and test using Scikit learn with a percentage of 70 & 30
    10. And we used different ML Classification Algorithms (logistic regression, multinomial Navie Bayes classifier, Multi-layer perceptron& Artificial Neural Networks).
    11. And finally, we got our best results while using ANN with 200 epochs, with an accuracy of 99% 

## Angular 8
    1. Dash board is made with login page.
    2. Have used visual studio code as ide. We are connecting our front end to server made in AWS to extract data and plot it accordingly in front end.
    3. Made two types of graphs line chart and pie chart. To plot charts chartjs is used.
    4. These graphs have been made in different pages under analytics.
    5. For multi chart we have used time in x-axis and on y axis features such as engine RPM and Engine coolant time are being used.
    6. Our pie chart tells us about which datapoint comes under which cluster (0-4) .
