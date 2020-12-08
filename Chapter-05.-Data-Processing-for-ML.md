# Data Processing for ML

## Learning Goals

In this unit, you’ll:

* Learn how critical proper data processing is to ML model performance.
* Learn how to do Exploratory Data Analysis on tabular, text, and image data.
* Learn how to use pandas and other tools to do data wrangling.

## Projects & Exercises

* You’ll have a mini-project where you do some data wrangling with panda.
* You’ll have a mini-project working with JSON data.

In this unit, you’ll get introduced to the major components of data processing: exploratory data analysis, data wrangling, dealing with unstructured data, and working with data at scale. People often don’t realize the importance of data processing in machine learning work. Many machine learning experts will spend up to 80% of their time on data processing before they are ready to use the data for modeling. 


You’ll use the pandas data science library for data wrangling and Spark to work with data at scale. These are two of the most popular and in-demand Python libraries available today. 

***

## Ch 5.1 - Overview of Data Preparation

In this subunit, you'll learn the skills to ensure that your data processing proceeds smoothly, including checking and cleaning raw data, dimensional reduction, and feature engineering for modeling. It is important you know all of these vital steps before you begin fitting models and tuning them. If you put garbage data in, you will get garbage results, so take some notes and prepare your data like the ingredients of a gourmet feast. In this course we do not differentiation between data pre-processing and processing. There is a bit of nuance between the two in the data science world, but for the purposes of this course you do not need to worry too much about this nuance. 

***

## Ch 5.2 Exploratory Data Analysis (EDA)

In this subunit, you'll learn all about exploratory data analysis (EDA). EDA is a technique for summarizing the main features of a dataset without formally modeling it invented by John Tukey, who also coined the term bit. You'll learn common EDA approaches for tabular, text, and image data. You'll also learn why it is important to do this kind of analysis before any other in-depth modeling. It is a critical, but oft ignored, first step to ensure data quality and model performance. You'll also gain a feel for the data through EDA, which will help guide you through data wrangling and model selection. You can learn a lot about the distribution, outliers, missing values, and incorrect data through EDA!



***
# Ch 5.3 - Data Wrangling With Python


In this subunit, you'll learn how to do data wrangling using Python and the Pandas library. After EDA, data wrangling is the next data related step in the machine learning pipeline. We'll discuss different data processing needs like how to handle missing data and what to do with outliers. The subunit will end with two code-along activity to help you cement your skills. 





***

# Ch 5.4 - Working with Unstructured Data


In this subunit, we'll take a look at how to handle unstructured data. Many datasets you'll look at do not have a structured format and will require additional processing on your part, especially string data and time series data. You'll learn how to use regular expressions and other methods to clean these data. Lots of real world datasets are very messy, so this is essential knowledge. 

* Regular Expressions: [Al Sweigart Yes, It's Time to Learn Regular Expressions PyCon 2017](https://www.youtube.com/watch?v=abrcJ9MpF60&feature=emb_err_woyt)

A powerful tool for extracting useful insights from unstructured text data is regular expressions, or regexs, which look for outlined patterns in strings and therefore are great for pattern recognition. It will take time to master regexes, but this video will start you off by giving you a tour of Python's regex module

* String Operations in pandas: [Vectorized String Operations](https://nbviewer.jupyter.org/github/Springboard-CourseDev/PythonDataScienceHandbook/blob/master/notebooks/03.10-Working-With-Strings.ipynb)

Handling unstructured text data — like strings — in structured data frames can sometimes get a little messy. In this resource, you'll learn how to quickly work with text data by getting a comprehensive overview of the set of vectorized string operations that is essential for wrangling real-world unstructured data. You’ll also learn about pandas string operations and how you can use them to partially clean up a very messy dataset of recipes collected from the Internet. 

Please work through this article in your own Jupyter notebook
Save your Jupyter notebook as [student name_exercise name]

* Datetime Data: [Working with Time Series](https://nbviewer.jupyter.org/github/jakevdp/PythonDataScienceHandbook/blob/master/notebooks/03.11-Working-with-Time-Series.ipynb)

Code along with this article! You'll learn how to use pandas's extensive tools to work with dates and time as they are commonly formatted.

Please work through this article in your own Jupyter notebook
Save your Jupyter notebook as [student name_exercise name]

***

# Ch 5.5 - Data Wrangling In A SQL Database

In this subunit, you'll learn how to do data wrangling directly in SQL. Often, people will import a dataset prior to processing, but depending on the size of the dataset or other considerations you may need to complete the initial stages of the data science pipeline in a SQL database environment. This subunit will walk you through that, including giving you a refresher on SQL.

