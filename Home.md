**# Welcome to the DataScience-on-Covid-19 wiki!**
     This repository is created to show you data analysis of the pandemic that has spread today.
On the main page **.ipynb** file is the main repository code that consists all data work.
You can find used datasets at folder named **'Datasets'**. It consists of **COVID-19, SARS, MERS**, individual data from the most infected country - Italy. 

To predict future disease spread in Italy, we use FB prophet -  a modular regression model with interpretable parameters   created by Facebook team. 
FBProphet is best for data that consists of daily periodicity.  
Prophet makes it much more straightforward to create a reasonable, accurate forecast. The forecast package includes many different forecasting techniques (ARIMA, exponential smoothing, etc), each with their own strengths, weaknesses, and tuning parameters. Prophet forecasts are customizable in ways that are intuitive to non-experts. 

For comparison we are using Support Vector Machine (SVM) and Polynomial Regression, because they are commonly used to predict large datasets.

** Best features of SVM are:**
        -Effective in high dimensional spaces.
        -Still effective in cases where number of dimensions is greater than the number of samples.
        -The model produced by Support Vector Regression depends only on a subset of the training data, because the cost function for building the model ignores any training data close to the model prediction.

** Best features of Polynomial Regression are:**
        -Polynomial provides the best approximation of the relationship between the dependent and independent variable.
        -A Broad range of function can be fit under it.
        -Polynomial basically fits a wide range of curvature.

Different Plots are used to show difference between prediction models. It helps us to see mortality rate. 

We hope you enjoy our project. 

