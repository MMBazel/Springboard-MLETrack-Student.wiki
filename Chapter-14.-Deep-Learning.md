# Deep Learning

## Learning Objectives

In this unit, you’ll:

* Learn about many different deep learning models, including deep, convolutional, and recurrent neural networks, and generative adversarial networks.
* Get experience implementing the models with libraries like TensorFlow, PyTorch, Keras, and Numpy
* Learn general techniques that will increase the accuracy of any deep learning model, and decrease overfitting


## Coursework:

In this unit, you’ll learn about one of the most exciting fields of machine learning: deep learning! Honestly, many of the coolest machine learning models - like generative adversarial networks - are deep learning models. Deep learning can process enormous amongst of unstructured data and can provide insights about images, text, and audio data that classical machine learning models would struggle to analyze in a meaningful way. The models you will learn about can also be used for regression and classification problems, but have the unique ability to generate images and text data. 


Deep learning can create realistic images of people who have never existed, power the speech capabilities of Alexa, colorize black and white images, and much much more. Deep learning models train neural networks which then go on to train additional neural networks in a "hidden" way, such that we do not have direct control over how those subsequent layers operate. These networks are inspired by the way our actual brains operate!


***

### Ch. 14.1 - Intro to DL


Deep Learning is one of the most exciting and innovative fields of machine learning. Deep learning involves training self-generating neural networks, which take their inspiration from the mechanics of our brains. In this subunit, you'll learn about how deep learning differs from the other machine learning models, why neural networks have such high predictive accuracy, and some of the drawbacks of these models. 

#### Resources: 

* Intro To Deep Learning: [MIT Introduction to Deep Learning | 6.S191](https://www.youtube.com/watch?v=njKP3FqW3Sk)

This video will give you an overview of deep learning and neural networks. You'll see what type of data, hardware, and software it takes to train a deep learning model successfully. It will show you how deep neural networks utilize forward and back propagation and gradient descent, how to calculate the loss function and learning rate, and use mini batches to train the model to avoid overfitting. 

Note: I need to come back and really watch this video. Covered a ton of ground in a single lecture, especially core topics I need to understand. 


* State of the Art DL: [Deep Learning State of the Art (2020)](https://www.youtube.com/watch?v=0VH1Lim8gL8)

When it comes to machine learning, deep learning is the sharpened point of the cutting edge. This technology is young and rapidly evolving. This video will give you an overview of how deep learning has developed, the current state-of-the art algorithms, and what new frontiers can be crossed with deep learning in the next decade.  

* Deep Learning Versus Machine Learning: [Why Deep Learning over Traditional Machine Learning?](https://towardsdatascience.com/why-deep-learning-is-needed-over-traditional-machine-learning-1b6a99177063)

Note: Not a great article but some useful bullet points. 

Deep Learning models produce some of the most powerful and accurate results out of all machine learning techniques. However, properly training a deep learning model requires an enormous dataset, high end GPUs, and they are used to solve particular type of business problem. Training them can take weeks, but testing them can be must faster than testing a more traditional ML model.

Deep learning models are able to process and interpret datasets through many layers of abstraction, where the lower layers model simpler features of the data, and each subsequent layer models more complicated features with an understanding built off of the earlier layers in a more abstract way. 

***

### Ch. 14.3 - Tools To Train DL Models

This subunit will take a side-by-side look at two of the most popular libraries used in deep learning: TensorFlow and PyTorch. Both libraries have their advantages and weaknesses. You'll also learn how to set up Google Collab with TensorFlow and Keras, which are free tools with significant GPU processing power. 

#### Resources: 

* TF vs. PyTorch: [PyTorch vs TensorFlow: The Force Is Strong With Which One? | Which One You Should Learn? | Edureka | 6.S191](https://www.youtube.com/watch?v=Mn1AACvK-YI)

Note: this was a pretty good short run down of the major differences. Worth re-watching again.

Since TensorFlow is Google's brainchild it integrates neatly into Collab  and run easily both at scale and through Google Cloud Services. PyTorch is extremely popular because of it's flexibility and how simple it is to fine tune model training details. This video will cover why these are the go-to tools of the machine learning community.

* TensorFlow with Google Colab: [Getting Started with TensorFlow in Google Colaboratory (Coding TensorFlow)](https://www.youtube.com/watch?v=PitcORQSjNM)

This video will walk you through setting up Google Collab with TensorFlow and Keras.


***

### Ch. 14.7 - Limits & Futures of DL

In this subunit, you'll learn about the currently limitations of deep learning, and the great advancements that are predicted to come soon. 

#### Resources: 

* Limits & Frontiers of DL: [MIT 6.S191 (2019): Deep Learning Limitations and New Frontiers](https://www.youtube.com/watch?v=INja7C5_vqk)

This video will recap the deep learning models you've learned about in this unit, and discuss some of the limitations of these models, like uncertainty and bias. It will also examine the ground breaking AI work being done AutoML and AutoAI technologies.

* Future of Deep Learning: [Research in Brief: Yann LeCun on the future of deep learning hardware](https://www.youtube.com/watch?v=9r2lqrtQXFQ)

Yann LeCun, Facebook's Chief AI Scientist, has been called one of the Godfathers of Deep Learning. He's seen how the field has evolved, and is developing some of the most cutting edge deep learning technologies, so he knows what he's talking about when it comes to the hardware architecture that will become common-place in the future. His talk will dive into the future chips, devices, and hardware infrastructure that arise to support dynamic neural networks.