# Automating Data Transformation
## Learning Goals

In this unit, you’ll:

* Learn about data transformation like data processing, the data pipeline, and the Extract, Transform, Load (ETL) process.
* Learn about why ETL is an important step to do prior to building and training your models.


## Coursework

You'll have a mini-project involving ETL and data wrangling.

In this unit, you’ll learn about data transformations. Data transformations are essential to ensuring that you have high quality, high integrity data. Without performing good transformations, your machine learning models will never reach peak performance. Data transformations include the ETL process of extracting, transforming, and loading data. It also encompasses data processing and the steps of the data pipeline.


You’ll need this knowledge to succeed in creating accurate models, and it will be an essential task you perform in the workplace. When you are familiar with these tools you will be comfortable dealing with the larger datasets that you see later in this course. 


***

## 6.1 Introduction to ETL (Extraction, Transform, Load)

In this subunit, you'll learn about one of the most important parts of data transformation: the Extract, Transform, Load process. You will cover both batch streaming and batch processing in ETL. At the end of this unit, you'll learn a few data engineering principals to make your data pipeline more robust. 

* What is ETL?: [3 - ETL Tutorial | Extract Transform and Load](https://www.youtube.com/watch?v=WZw0OTgCBOY&feature=emb_logo)

This video will give you a high level overview of what the ETL process entails and different strategies for approaching it. You'll about full and partial extractions, major transformations, incremental loading, and more.

* ETL for Batching & Streaming Data: 
[3 Ways to Build An ETL Process with Examples](https://panoply.io/data-warehouse-guide/3-ways-to-build-an-etl-process/)

There are two major types of ETL processes: batching and streaming. Batching means loading data at spaced out intervals, streaming means constantly loading in new data. This article will give you a visual explanation of how to conduct validation, extraction, transformation, loading, and staging for the two processes. You'll also learn about some useful tools to help you accomplish batching and streaming. 

* Data Engineering Framework:[Data Engineering Principles - Build frameworks not pipelines - Gatis Seja](https://www.youtube.com/watch?v=pzfgbSfzhXg&feature=emb_logo)

In this video, you'll learn a strategy for managing a data flow from many sources. You'll get suggestions about best practices for building a massive and complicated data warehouse which is still reliable. You'll learn a number of applied data engineering principals so you can build robust and easily manageable pipelines in Python. 
Note: This video is pretty entertaining, including the little story at the beginning. 


***

## 6.2 Transforming Data

* Standardizing/Normalizing Data: [How, When, and Why Should You Normalize / Standardize / Rescale Your Data?](https://medium.com/towards-artificial-intelligence/how-when-and-why-should-you-normalize-standardize-rescale-your-data-3f083def38ff)

In this article, you'll learn about normalization, standardization, and rescaling. It will go over how you achieve these transformation tasks, why they are necessary, and how to time them for maximum efficiency. Feel free to work along in a Jupyter notebook. Note: Just a good review on the terminology. 


* Feature Engineering: [Automated Feature Engineering and Selection in Python](https://www.youtube.com/watch?v=4-4pKPv9lJ4&feature=emb_logo)

One of the most important tasks you'll have as a machine learning engineer is feature selection and feature engineering. Featuring engineering is as important to your success as picking the right model and hyperparameters. This resource will cover some options for automating feature engineering and selection with the autofeat library. 
Note: She mentions some interesting packages to take a look at for projects.

* Missing Value: [Handling Missing Data](https://jakevdp.github.io/PythonDataScienceHandbook/03.04-missing-values.html)

You will often encounter missing data in real world datasets. There are a number of built-in pandas functions like fillna and dropna that will help you remove these values, or interpolate them. Feel free to open the notebook in Colab from the top of the page and work alongside this tutorial.