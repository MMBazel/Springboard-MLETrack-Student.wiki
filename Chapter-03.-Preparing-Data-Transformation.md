# Preparing Data Transformation

## Learning Goals

In this unit, you'll:

* Get an overview of the data landscape, including big, small, batch, and streaming data.
* Learn how to gather data through web scraping, APIs, and RSSs.
* Grow to understand how important properly processed data is for gaining meaningful insights through machine learning.

## Coursework

You'll have your first mini-project, where you use data wrangling techniques to access stock price data.
Start to brainstorm some ideas about what kind of datasets you'd like to work with for your Capstone.
 

In this unit, you’ll focus on data and how processing data correctly leads to building machine learning models that are actually useful. If data is the fuel that powers the engine of machine learning, you have to make sure you’re using the right fuel. You wouldn’t put the wrong octane gas into your car, so why would you pump dirty, bad data into your model?  


We’ll give you an overview of the data landscape, including data types, sources, and ways of retrieving data such as APIs and RSSs. We’ll talk about how you can integrate multiple data sources into a single project, processing data to be uniform and ready for analysis, and ensure data quality. You’ll learn techniques for getting meaningful insights out of insufficient datasets. When you start your next job, you’ll want to ask for an overview of the data landscape first thing during onboarding.


Data can be a dry topic, but it is of the utmost importance to machine learning engineers to make sure their data is properly explored, processed, cleaned, transformed, and wrangled. In the real world, there is no such thing as a clean and ready to go dataset. Be very skeptical if someone gives you a “clean” dataset, and always do your own analysis. If there is incorrectly formatted data, values are missing or duplicated, or any number of other possible inconsistencies then you will be training your model to look patterns that doesn’t exist and you will inevitably get incorrect results. And, if you are training a model to look for something sensitive like possible cancerous growths on a lung or falsely incarcerated inmates, then these incorrect results can have disastrous consequences.

***

## 3.1 - Touring The Data Landscape

In this subunit, we'll take a look at the data landscape, through which you will blaze your machine learning trail. Data is usually not going to be in the structure you want it in. There will be defects, especially if it was not originally digitized or if you scraped the data. Besides this, there's a lot to consider about data: what format the data is in, where it comes from, how it's been processed, does the data contain temporal information, is your dataset entering the realm of big data, who the business stakeholders are, and much more. As you move through the subunit, you'll learn critical information about data and how to handle it. 

### Resources

* Data Quality & ML - [Data Quality Matters - Tech Vision 2018 Trend](https://www.youtube.com/watch?v=abNDyLt8ilU)

Quality data gives you quality results. Many companies will provide you with extremely messy datasets, however, and will expect you to make sense of it. This video will use a few companies as case studies and explain how the quality data collection will influence your machine learning work.  Note: Decent opinion piece.

* Batch and Streaming Data: [Keira Zhou - Batch and Streaming Processing in the World of Data Engineering and Data Science](https://www.youtube.com/watch?v=lpXCd2dcWUE)

This video compares and contrasts batching and streaming data, two ways of retrieving and processing data. These methods are vital to machine learning work, as which method you choose will dictate what kind of pipeline you build. Note: This video looks pretty interesting, should come back and re-watch.Also potentially has an interesting demo. 

***
## 3.2 - Data Access & Extraction

In this subunit, you'll learn many methods to access and extract data for your models. These methods range from web-scraping through platforms like ScrappingHub to APIs and RSS. Once you grasp these methods, you'll be able to brainstorm where to extract your data when embarking on your own projects, and you'll have a better idea what kind of queries you need to run. Consider gathering your own data for your capstone!

Start by pulling the GitHub repo in the first resource, where you'll find the code you need for the rest of the subunit!


* GitHub Repository For This Subunit: [Fantastic Data and Where To Find Them: An introduction to APIs, RSS, and Scraping](https://github.com/nd1/pycon_2017)

Video: [https://www.youtube.com/watch?v=A42voDYkFZw&feature=emb_err_woyt](https://www.youtube.com/watch?v=A42voDYkFZw&feature=emb_err_woyt)
Follow the link to this GitHub repository, where you'll find the the source code and other materials for the hands-on activities in this subunit. 

* Data From Web Scraping: [Intro to Web Scraping with Python and Beautiful Soup](https://www.youtube.com/watch?v=XQgXKtPSzUI&ab_channel=DataScienceDojo)

There is a treasure trove of data online, if you know how gather it. In this code-along video, you'll learn how to use Python and Beautiful Soup to scrape web data.

***

## 3.3 - Data Collection (Data Acquisition)

In this subunit, you will take a pragmatic look at some real issues in data collection. You'll look at situations that you will face in the workplace, like merging multiple data sources to solve a single problem, collecting meaningful data, and what to do when your data is insufficient. We'll also show you a few more web scraping frameworks.

### Resources

* Multiple Data Sources: [Working with multiple types of Data in a single problem in Machine learning](https://towardsdatascience.com/working-with-multiple-types-of-data-in-a-single-problem-in-machine-learning-31b667930179)

Often, you will be working with multiple types of data to solve a single problem. You might have to analyze image and text data to solve an image recognition problem, for instance. This article will introduce you to collecting a range of data types for holistic analysis.  Note: This is actually a really good interview question that's worth thinking about, especially how someone would architect a solution.


* Different Web Scrapping Frameworks: [Best Open Source Web Scraping Frameworks and Tools in 2020](https://www.scrapehero.com/open-source-web-scraping-frameworks-and-tools/)

ScrappingHub is far from the only tool you have available for web scraping. This resource will go over tools that return data in different formats like CSV, JSON, and XML. It weighs the pros and cons of these tools and offers guidelines about how to use them. 