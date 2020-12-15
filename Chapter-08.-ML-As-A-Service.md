# ML As A Service
## Learning Goals

In this unit, you’ll:

* Familiarize yourself with a variety of platforms that provide AI services like AWS, Azure, and GCP
* Explore the great debate: whether you should build an ML model or buy a premade one 
* Learn about the importance of data storytelling to share your findings 

## Coursework

* You will complete a variety of hands-on tutorials from the various service providers
* You will complete the next step of your Capstone Project: the project proposal

## Further Description

In this unit, you’ll learn about the various AI/ML services available from the three major cloud service provides: Amazon Web Services, Good Cloud Platform, and Microsoft Azure. These platforms all have pretrained ML models that you can plug data into right away and see results. Most of these pre-trained models work in a black box way, where you just provide them with data and it generates predictions for you without you having any knowledge of what has happened to your data. 

As an engineer, you might be naturally drawn towards the most convenient pre-made tools. But you will need to know how these tools work in case you ever want to tweak them. 

Here are a few questions to consider when going through this unit:

* Why reinvent the wheel?
* How do all those AI services work?
* What are the potential drawbacks or reason why you would not want to use those services?


***

## Ch 8.1 - Exploring GCP AI Services

In this sub-unit, you'll learn about the AI services offered on Google Cloud. We'll show you a few different cloud provider, Google Cloud Services has a plethora of AI offerings. Make an account, sign up for a trial, and you'll get enough credits to proceed through this course.


* Building Blocks Of GCP: [Google Cloud: Cloud AI building blocks](https://cloud.google.com/products/ai/building-blocks)

Here's the services that Google AI provides. They offer both pre-trained models and AutoML models that you can train.  Take a few minutes to explore the options you have to play with, and watch a few of the videos. Google AI offers Computer Vision, Translation, NLP, Recommendation Systems, and many more services. 

* Introduction to AI Hub: [Learn how to collaborate using AI Hub](https://aihub.cloud.google.com/u/0/)

AI Hub has more information about all of the prepackaged solutions available through Google. Read through the fine details about using the services you saw in the last resource. You might find something that inspires your capstone! 

Note: Come back here & review the different ideas.

* Vision API: [Using the Vision API with Python](https://codelabs.developers.google.com/codelabs/cloud-vision-api-python/index.html?index=..%2F..index#0)

This 12-step tutorial will walk you through setting up and accessing Google Cloud Vision's API. You'll learn how to use the API for label, text, landmark, and emotion detection.

* AutoML on GCP: [Google Cloud AutoML Vision for Medical Image Classification](https://towardsdatascience.com/google-cloud-automl-vision-for-medical-image-classification-76dfbf12a77e)

One of the key features that GCS provides is the ability for AutoML models to train on your data then make unique, accurate predictions. This has been a holy grail of machine learning technology, and useful to developers all over the world. This article will show you how truly revolutionary this service is by using it to classify medical images. 

Note: A pretty good tutorial/example.

***

## Ch 8.2 - Exploring AWS AI Services

In this subunit, you'll create an Amazon Web Services account and play with some of their offerings. AWS has some of the best machine learning tools available to the public. Many of the services they provide are similar to Google AI, but there are key differences. Also, make a note of which services are in production and which are in beta testing or similar earlier stages of development. Pushing data through these services will make you feel powerful, and should give you an idea of what your capstone deliverables could look like. Just like GCP, you'll need to create a trial account before using the tools.


* AWS As AI Services: [Explore AWS AI services](https://aws.amazon.com/machine-learning/ai-services)

AWS's cocky tagline says, "No Machine Learning Experience Required." 

This is only partially true, machine learning expertise may not be required, but having it will allow you to leverage these tools in a more sophisticated way. For now, just have fun exploring the available options, and later on you'll learn about how they work behind the scenes. 

* Example AWS Pipeline: [How to get started with AWS AI Services](https://towardsdatascience.com/how-to-get-started-with-aws-ai-services-877883eecbe1)

Calling the AI service is usually the easiest part of the job. Creating a complete, automated data pipeline for the service is more challenging, and we'll cover how to do that later in the course. This tutorial will walk you through setting up an AWS AI service so it runs every time you drop a file into the cloud storage bucket. 

Note: Nice summary and example of using AWS. 

* AWS Transcribe Tutorial: [Voice To Text Using AWS Transcribe With Python](https://dev.to/botreetechnologies/voice-to-text-using-aws-transcribe-with-python-1cfc)

One of the biggest AI breakthroughs of the 2010s was accurate speech-to-text transcription. This is mostly due to advancement in deep learning. In this tutorial you'll use Boto3 from AWS's Software Development Kit for Python to transcribe audio samples. 

Please read through this article and work through the exercise in a Jupyter notebook
Save your Jupyter notebook as [student name_exercise name]

* AWS Forecast Walk Through: [Amazon Forecast: Predicting Monthly Rainfall Patterns](https://towardsdatascience.com/amazon-forecast-predicting-monthly-rainfall-patterns-ebbb172b1182)

Forecasting is one of the most sought after machine learning capabilities. People want to be able to predict the future weather, the price of stocks, or what a customer is likely to buy. This article will walk you through AWS Forecast, you can try it out with your own dataset if you'd like!

***

## Ch 8.3 - Build Versus Buy

In this subunit, you'll recap the different cloud service providers and discuss when to build and when to buy an ML model.

* Summary of ML/AI Service Providers: [Comparing Machine Learning as a Service: Amazon, Microsoft Azure, Google Cloud AI, IBM Watson](https://www.altexsoft.com/blog/datascience/comparing-machine-learning-as-a-service-amazon-microsoft-azure-google-cloud-ai-ibm-watson/)

Note: This is pretty outdated by this point as Amazon recently announced a crazy line-up of products. 

This article will give you a side-by-side comparison of the AI/ML offerings from Amazon, Google, Microsoft, and IBM's Watson - which we have not discussed thus far.

* Build Versus Buy: [The build or buy decision for AI](https://heartbeat.fritz.ai/the-build-or-buy-decision-in-ai-899a13f6a01c)

The intent of this unit is to show you existing tools to make your future job easier. There are many cases when building your own machine learning models, and deploying them as AI services, is preferable to using an out of the box provider. This article will give you some food for thought about when to buy and when to build.




***

## Ch 8.5 - Data storytelling

In this subunit, you'll learn about the art of data storytelling. The cloud based services you've been learning about will give you great results, but you need to be able to communicate your findings effectively to an audience of your peers and company stakeholders. This is where data storytelling comes in. You'll learn many data visualization and presentation skills in this subunit!



* The Importance of Telling Stories with Data: [Making data mean more through storytelling | Ben Wellington | TEDxBroadway](https://www.youtube.com/watch?v=6xsvGYIxJok)

Data storytelling is the expressive heart of data science. To be a successful machine learning engineer, you'll need to be able to analyze and visualize your data before modeling. You'll also need to be able to communicate your findings to key stakeholders who may not have a technical background. In this TEDx talk, you'll see how Ben Wellington used New York's available open data to tell stories about the Big Apple.

Note: This is a really entertaining talk and worth watching.

* Declutter Your Data Visualizations: [Declutter Your Data Visualizations](https://youtu.be/X79o46W5plI)

Data storytelling is not about building complex, cluttered visualizations that leave your audience scratching their heads. No way. It's about providing simple, smooth stories to be consumed. This video will show you how to declutter your visualizations to make them digestible. 
Notes: Some really good tips.  

* [Storytelling with Data | Cole Nussbaumer Knaflic | Talks at Google](https://youtu.be/8EMW7io4rSI)

You've got to use the right visualizations, otherwise it could be costly. This talk discusses some ways that the wrong visualizations can be misleading, and lead to bad business decisions, and also will talk about how to correct misleading visualizations.

* Interactive Visualization of Big Data: [LOTCON 2016: Peter Wang, Interactive Viz of a Billion Points with Bokeh Datashader](https://www.youtube.com/watch?v=fB3cUrwxMVY)

To prepare for your Capstone, pick one of the AI service providers we've covered. Run the dataset you are thinking of using for your Capstone project through the chosen service. This can be used as a great baseline in terms of accuracy for what you are wanting to model. After you do this, have a discussion about the results and the service provider with your mentor. 

* The Art of Effective Visualization: [The Art of Effective Visualization of Multi-dimensional Data || Strategies for Effective Data Visualization](https://towardsdatascience.com/the-art-of-effective-visualization-of-multi-dimensional-data-6c7202990c57)

Data storytelling becomes challenging when you are dealing with multi-dimensional datasets with more than two attributes. In this hands-on article, you'll learn strategies for visualizing data in up to six dimensions.

Note: Survey of different charts in seaborn and matplotlib. Also shows how to do a 3rd axis.


* Effective Data Visualization: [A Comprehensive Guide to the Grammar of Graphics for Effective Visualization of Multi-dimensional Data || Learn effective strategies for leveraging a layered Grammar of Graphics framework for effective data visualization](https://towardsdatascience.com/a-comprehensive-guide-to-the-grammar-of-graphics-for-effective-visualization-of-multi-dimensional-1f92b4ed4149)

This article will teach you about a layered framework for data visualizations called "The Grammar of Graphics." You'll look at the essential concepts that support the framework and discuss how you can use a layered component to build effective visualizations of multidimensional data. This article was written by Dipanjan Sarkar, who is a Springboard mentor and one of the sharp minds behind developing this course!

Note: Good discussion of the hierarchy of principles when it comes to data visualization. Worth a return down the line when needing to think about viz more abstractly. Also does a walkthrough/example tutorial of plotnine. 


