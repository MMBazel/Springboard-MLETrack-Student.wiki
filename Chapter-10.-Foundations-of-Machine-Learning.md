# Foundations of Machine Learning

## Learning Goals

In this unit, you'll:

* Get a primer on machine learning
* Learn about the major types of algorithms
* Get a taste of how ML works at scale
* Learn how to measure the success of your models

## Coursework

There is no coursework in this unit
Congratulations on completing the data units. We know that data can be a dry subject at times, but now that you understand how to refine crude data into hi-octane fuel you can finally start to learn the juicy stuff: machine learning models. 

In this unit, we'll transition you into machine learning models. This is a short unit that will just give you a primer on the materials you'll learn in units 11-20. You'll start to develop an intuition surrounding the major types of algorithms, from basic regression modeling to more complex algorithms. You'll also get a primer on about how machine learning works at scale, what it takes to bring an algorithm from the lab to the wild. You'll see that the automation tools you learned earlier will be useful for this task. Finally, you'll get a taste of evaluating model and what kind of success metrics you should use to ensure your models are performing well. 


***

### Ch 10.1 - Demystify ML Work

Ready to get started learning about ML algorithms? In this subunit, you’ll jumpstart your ML practice by learning about linear regression, which is one of the most widely used ML models in the industry. You’ll also take a look at logistic regression, a powerful algorithm you can use to solve classification problems, and dive into a discussion about statistical modeling, which will give you a better understanding of how it’s taught vs. how it’s used. You’ll also get some hands-on algorithm practice by working through two mini-projects, one focused on linear regression and the other on logistic regression.


* Creating Business Values With ML: [Bring ML to Every Corner of your Organization, Danny Lange - Applied AI Conference 2016](https://www.youtube.com/watch?v=YRhi9oGtQYg)


* An Introduction to Machine Learning: [Applied ML 2020 - 01 Introduction](https://youtu.be/rbvpiPJuK64)

This video will give you a primer on machine learning. It will cover supervised and unsupervised learning, that is training your model with a labeled training set and a testing set, or training it entirely on unlabeled data with no testing set. You will see the common ground between statistics and machine learning, and get familiar with many of the buzz words surrounding machine learning. This is a broad overview, so coming knowledge can be put into context.

Note: Good overview video, some interesting case studies of bias & explanation of reinforcement learning.
Also link to the course supplementary materials: [ COMS W4995 Applied Machine Learning Spring 2020 - Schedule](https://www.cs.columbia.edu/~amueller/comsw4995s20/schedule/)



***

### Ch 10.2 - ML At-Scale

In this subunit, you'll learn about the differences between big and small data, and how these differences effect the machine learning models you'll work with. This will equip you with the knowledge and skills you need for doing machine learning at scale. We will also introduce you to big data tools that will make it easier to deal with ML at scale. You must understand that most of the data you'll deal with throughout your career is not small or locally hosted, so you need to know the technologies to help bring your work to scale. 

* Big Data Analysis with Python: [Big Data Analytics Using Python | Python Big Data Tutorial | Python And Big Data | Simplilearn](https://www.youtube.com/watch?v=cUw3DsDpQCE&feature=emb_logo)

To work with datasets that are a too large to fit on a local machine you need the right tools. This video will introduce you to Python tools like Hadoop and Spark you'll need to be familiar with to deal with big data. This will be vital in later units when you are doing Ml deployments at scale. 

Note: This was an okay overview.

* Cloud Computing For Big Data - ML: [What are the Benefits of Machine Learning in the Cloud?](https://cloudacademy.com/blog/what-are-the-benefits-of-machine-learning-in-the-cloud/)

This article will explain the benefits of running machine learning models on cloud services. You'll recap different cloud AI services like AWS, Azure, and GCP, then you'll learn how to integrate them with Python. 

* Machine Learning Pipeline: [Architecting a Machine Learning Pipeline || How to build scalable Machine Learning systems — Part 2/2](https://towardsdatascience.com/architecting-a-machine-learning-pipeline-a847f094d1c7)

This article will introduce you to the general architecture of ML systems and how to build them. You'll walk through how the architecture helps to define business problems, collect and process data, build and deploy models, and monitor performance. You must have a systematic viewpoint to manage data and tie insights to value generating business questions. 






***

### Ch 10.3 - Metrics for ML Model Evaluation

In this subunit, you'll learn about performance metrics which can be used at various stages throughout the machine learning pipeline. You'll learn how consider the relationship between the evaluation metrics for accuracy and RMSE and dive into the actual prediction power of ML models. Remember, a single high performing metric does not indicate good model performance. 


* Commonly Used Metrics For Regression & Classification: [Machine Learning Model Evaluation Metrics](https://youtu.be/wpQiEHYkBys)

This video will discuss common evaluation metrics used for classification and regression models. It will also talk about common mistakes, like reading too deeply into a single high performing metric. 

Choosing the right evaluation metric for your machine learning project is crucial, as it decides which model you’ll ultimately use. Those coming to ML from software development are often self-taught, but practice exercises and competitions generally dictate the evaluation metric. In a real-world scenario, how do you choose an appropriate metric? This talk will explore the important evaluation metrics used in regression and classification tasks, their pros and cons, and how to make a smart decision.

Note: This was a pretty good video on evaluation metrics. Worth rewatching again. 

* Classification: The Avoid Accuracy Paradox: [Is accuracy EVERYTHING? || Various metrics to evaluate the classification model](https://towardsdatascience.com/is-accuracy-everything-96da9afd540d)

Note: The post wasn't that great -- spelling was pretty atrocious. But worth coming back the just for mention of MCC.

This article will describe the problem of using accuracy to evaluate a classification model, as this may not reflect predictive power. It will also address false positives and false negatives, and different metrics such as F1 score.

* Regression: MAE or RMSE: [Art of Choosing Metrics in Supervised Models Part 1](https://towardsdatascience.com/art-of-choosing-metrics-in-supervised-models-part-1-f960ae46902e)

This article will discuss the difference between Mean Absolute Error (MAE) and Root Mean Square Error (RMSE) when applying them to evaluate regression models. Both metrics have pros and cons in terms of evaluating the tasks that MLEs commonly perform, you must understand the nuances in order to properly determine the timing to use either metric.

* Other Model Evaluation Pitfalls: [4 Reasons Your Machine Learning Model is Wrong (and How to Fix It)](https://www.kdnuggets.com/2016/12/4-reasons-machine-learning-model-wrong.html)

This article will take a dive into model evaluation issues like high bias and variance, and low precision and recall. Sometimes these issues can show up even if it appears your model is performing great. This video will also make suggestions about how to vary the number of features and adjust the probability threshold to fix these issues.

