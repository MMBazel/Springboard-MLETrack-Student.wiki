# Unleash The Power of ML!
## Learning Goals

In this unit, you’ll:

* Give you a primer on what your daily life as a machine learning engineer will be like
* Introduce you you to many of the specific libraries and their documentation you'll be using over the course of  your career
* Clearly define the difference between parameters and hyperparameters
* Teach you how to tune hyperparameters
* Introduce you to the difficult realities of moving a model to production, and give you some tools to make the process easier

## Coursework

* You'll have two small projects in this unit

## Further Description

Are you ready to unleash the full power of machine learning? In this unit, you'll find the details and documentation for many libraries you'll use every day throughout your career. Implementing a custom machine learning library on your own might seem like an interesting pet project if you have a background in software engineering, but these cutting edge libraries are among the most tedious libraries to write and debug. Unless you get a job working on a machine learning team at Google where your role is focused on developing new libraries, then you will be using an existing library, like the ones you'll find in the first subunit. These are battle tested tools, and will serve you well.

In order to get the most out of them, you'll need to know how to properly tune hyperparameters. You've worked a bit on this, but we'll have an entire subunit focused on how parameters differ from hyperparameters, and best practices for hyperparameter tuning - which is one of the best ways to make your models better.

Lastly, you'll be introduced to a new concept: deployment. Everything you've been learning thus far in the course will serve you in a research or data science role, but the next few units will focus on the engineering side of machine learning. Moving a model from development to production is an intense process, where a million things could blow up and leave you scratching your head. Deployment will likely take at least 25% of your on the job time, and it can take upwards of a month to get a model functionally moved to production. You'll just go over your predeployment Self-evaluation Checklist in this unit, but the next three units will be focused entirely on deployment, scaling, and production. 




***

## Ch 20.1 - Battle Tested Engineering Solutions

In this subunit, you'll look at the documentation for many of the most popular ML libraries. These libraries are plug and play, you won't have to implement anything yourself and they'll give you the tools you'll need to solve most problems. This list is not exhaustive but is a fantastic jumping point to start thinking about which model you'll use for your Capstone. Learning to read documentation is a vital skill as an engineer and understanding these tools will greatly increase your engineering capacity. Feel free to revisit these pages as needed.

* Top Performing Machine Learning Libraries At A Glance (4 pages):

In this article, you'll find many of the best machine learning libraries and tools. Think of this as your cheat sheet as you work on future projects.

In the every day work of a machine learning engineer, you don't often write algorithms from scratch. It is important to know how classical they work under the hood, but there are a lot of libraries you can leverage to speed up your daily work. Some of these tools are better used for image data, others work better for NLP. Some run best on your local machine, some won't offer good performance unless you can leverage cloud based solutions. You'll need to plug in data and play around with them in order to figure out which libraries are best for your needs. Remember, as a machine learning engineer you need to constantly be learning and keeping up to date with new developments in the field. 

Look through this list, sharpen up your skills at reading documentation, and think about which of these you could leverage for your capstone. These libraries allow you to start working with your data immediately and will give you a great benchmark for performance if you do implement your own models! Plug in a few data sets and see what happens!

* Machine Learning Engineering Career Track | Top Performing Machine Learning Tools At A Glance | Top Machine Learning Libraries

This guide is a one-stop-shop where you can find the documentation for many of the most
popular, high-performance machine learning libraries you’ll be using in your daily work. No tool
is going to work in every situation: some of these libraries are screwdrivers, others are drills,
hammers, or wrenches. You’ll need to learn how to recognize which problem calls for which tool.
Several of the libraries below do accomplish similar things, by playing around with the various
offerings you’ll be able to find the right library to suit your needs.
We’ve broken down the libraries by the services they provide like NLP tools or Computer Vision.
We’ll give you a link to the documentation and a description of each library. Take a look at the
documentation on your own time, and return to this guide whenever you are choosing between
libraries.


###  General Purpose Libraries
* [Scikit-learn](https://scikit-learn.org/stable/)

Scikit-learn is the closest thing you’ll find to a one-stop-shop for all your machine learning
needs. It is a library with tools for classification, regression, clustering, SVMs, random forests,
gradient boosting, KNN, and it was designed to use alongside NumPy. As you can see from this
list of algorithms, scikit-learn is constantly in a state of evolution, keeping up with trends in ML
as they emerge. It is a great starting point for an engineer and essential knowledge for all
industry professionals.

### Gradient Boosting Libraries 

* [Xgboost](https://xgboost.readthedocs.io/en/latest/)
Extreme Gradient Boost is considered the most state of the art, highest-performing gradient
boost model on the market. The cream of Kaggle, XGBoost is commonly used in winning
solutions on the competition platform. It is worth some time familiarizing yourself with this tool.

* [LightGBM](https://lightgbm.readthedocs.io/en/latest/)
There are few boosting algorithms that can rival XGBoost, however, lightGBM is a powerful
competition. This model can handle categorical data and boasts faster training and tuning times
than XGBoost. There will always be situations where lightGBM is a better tool than XGBoost, so
dive into the documentation.

* [CatBoost](https://catboost.ai/)
Another strong contender for the gradient boosting throne is CatBoost. Developed by Yandex,
one of the most innovative tech companies in Russia, CatBoost has incredible features like
native GPU support and lightning-fast training time.

### Deep Learning Libraries

* [PyTorch](https://pytorch.org/)
PyTorch is a bright beacon of deep learning prowess, loved and lauded by machine learning
practitioners worldwide. The framework allows you to create new styles of deep neural networks
but also allows you to use out of the box solutions. If you ever hope to implement research
papers yourself, you’ll need to be familiar with the PyTorch documentation.

* [TensorFlow](https://www.tensorflow.org/)
TensorFlow is Google’s gift to the world. It is perhaps the most sophisticated deep learning
library in the machine learning ecosystem, and many of the world’s most cutting edge machine
learning applications are built with TensorFlow. We’ve used it extensively for our course already,
but explore more on your own time.

* [Vowpal Wabbit](https://vowpalwabbit.org/)
Vowpal Wabbit offers a wide range of high-speed algorithms. It is especially useful for online
machine learning problems where data is fed in continuously. This library is easy to miss, but
will undoubtedly contain tools you’ll want to use over the course of your career.

### Computer Vision Libraries

* [OpenCV](https://opencv.org/)
The most popular Computer Vision library is OpenCV. This library is an open-source
masterpiece which is one of the most high tech free resources available in all of machine
learning. If Computer Vision interests you one iota, then you must get used to OpenCV.

* [https://www.fast.ai/](fast.ai)
Jeremy Howard is one of the towering figures in machine learning. His company fast.ai is aimed
at democratizing machine learning, and their fast.ai library has some of the best deep learning
tools for NLP, Computer Vision, and more. User testimonial from one student says that they
were able to build models with a 91% accuracy for image classification their first-day using
fast.ai. What will you do with fast.ai today?

### NLP Libraries

* [spaCy](https://spacy.io/)
spaCy is a great starting point for NLP. The production-oriented library is able to handle reams
of data and return fantastic results. You can use spaCy both as an the primary processing
library, or as part of your pre-processing pipeline!

* [Flair](https://github.com/flairNLP/flair)
Flair is an easy to use framework for multilingual NLP that is built on top of PyTorch. You can
use it for tasks like entity and speech recognition, and it has extremely high performance. If NLP
interests you, Flair is certainly worth a look.

* [gensim](https://radimrehurek.com/gensim/index.html)
gensim is a metalibrary which combines tons of small NLP libraries together into a cohesive and
easy to use package. It is a mix of classic and fresh NLP algorithms. Go take a look!

* [fastText](https://fasttext.cc/)
If there’s anyone who knows about analyzing big data amounts of texts in an intelligent way, it’s
Facebook. And fastText is Facebook’s publicly available NLP library. It’s perfect if you have a
small amount of computing power, like a PC, but a large text dataset. If you want to get an
intimate understanding of NLP, there is no better place to start than fastText.

* [Stanford Core NLP](https://stanfordnlp.github.io/CoreNLP/)
Stanford is almost synonymous with machine learning excellence. After all, it’s where Andrew
Ng based himself. The Stanford Core NLP library has more valuable tools than we can count.
Every aspiring NLP practitioner should get used to these juicy tools.

***

## Ch 20.2 - Model Tuning
So far, this course has been much more focused on training models than tuning them. Now, we'll devote this subunit to one of the best ways to increase model performance - hyperparameter tuning. Most models have many parameters that can affect overall performance, training time, or how well a model generalizes the data. This subunit will teach you about optimizing the parameters and hyperparameters of your model specifically for the problem at hand. You'll learn some of the best techniques for evaluating, selecting, and combining models. Model tuning is a vast subject that you will dedicate a large portion of your time to, so this subunit will just present some common strategies and libraries for you to dive-in to.

* Introduction to Model Tuning: [Intro to Model Tuning: Grid and Random Search](https://www.kaggle.com/willkoehrsen/intro-to-model-tuning-grid-and-random-search)

Note: This post is pretty amazing, probably one of the most in-depth and well-documented tutorials I've seen on the topic. Definitely need to come back to it soon. 

One of the most common techniques for tuning is also one of the most common sense and basic methods: searching for the best parameters to use in the algorithm at hand. You can achieve this by searching through a grid of parameters you define, or through a random search of the space of possibilities. 

* Parameters Versus Hyperparameters: [What is the Difference Between a Parameter and a Hyperparameter?](https://machinelearningmastery.com/difference-between-a-parameter-and-a-hyperparameter/)

Note: This is a pretty good 
Before you dive deeper into the topic of model tuning, let's take a second to clarify what separates hyperparameters from normal parameters. Hyperparameters are parameters whose value is set before the learning process begins, the values of regular parameters are derived via training. This article will give you a more comprehensive definition of each.


* HyperOpt and Bayesian Optimization: [Automated Machine Learning Hyperparameter Tuning in Python || A complete walk through using Bayesian optimization for automated hyperparameter tuning in Python](https://towardsdatascience.com/automated-machine-learning-hyperparameter-tuning-in-python-dfda59b72f8a)

Note: Need to come back to this piece and re-read/consume.

The previous example demonstrated that randomly searching for the best parameters is computationally expensive. Luckily, we can use probability and the Bayesian Optimization algorithm to reduce the time it takes to find the best parameters. If you need a refresher on the Bayesian approach, refer to the subunit on Bayes methodology. 


* [scikit-optimize || Sequential model-based optimization in Python](https://scikit-optimize.github.io/stable/)

Scikit-learn has a package just for Bayesian Optimization of hyperparameters - called Hyperopt. You should familiarize yourself with this library and build this kind of optimization into your workflows, as its more efficient than grid or random search. You'll be documenting what kind of model tuning you used during your Capstone - so consider this option. 

* Hyperparameters Optimization in TensorFlow: [Hyperparameter Tuning with the HParams Dashboard](https://www.tensorflow.org/tensorboard/hyperparameter_tuning_with_hparams)

You can easily run the code in Google Colab to try hyperparameter optimization in the Tensorflow framework.


* Bagging: 

When you've maximized your results with one model, a common technique is to then train an ensemble of models with different parameters or or portions of the data, then have these ensembles collectively decide what the best results are. This is a technique called bagging. This walkthrough tutorial on Kaggle will give you a basic overview of how to do this. 