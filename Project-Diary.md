Welcome to our Pynion Sentiment Analyser learning diary.

## Day One

We started by brainstorming on what path we wanted to go down for the final projects. There were ideas on Cyber security, Networks, and even going into the dark web. We finally settled on Machine Learning as the key theme we wanted to explore. But how would we use machine learning. We trawled through many ideas from sales forecasts, house prices, stock prices, the Enron investigation, to social media.

The next question was: something cool and flashy or something that was more concept focussed. The first would be a good marketing tool whereas the second would offer us more learning. We agreed to go down the second option. None of us were familiar with the idea of Machine learning and we agreed that even if we could develop a basic underling of ML, underlying algorithms, the evaluation process etc, it would be a very good learning for us.

We then reviewed lots of options on Machine learning - Pattern recognition, voice recognition, linear regression, deep learning etc. The conclusion: we chose sentiment analysis because:

1. The data from Twitter was easily available
2. There was a range of algorithms of varying complexity we could explore
3. The idea of sentiment analysis is easily ported to all kinds of social media and can be applied to most areas of marketing campaigns and evaluating customer feedback.

Resources used:
https://elitedatascience.com/machine-learning-projects-for-beginners#social-media
https://marcobonzanini.com/2015/03/02/mining-twitter-data-with-python-part-1/
https://pythonspot.com/machine-learning/

We split off to investigate learning opportunities around machine learning (Preeti and Sundar), and what our application stack should be (David and Neil).

The application stack we are investigating is a Flask web server, Python for business logic and JS/React front end.
Resources used:
https://realpython.com/the-ultimate-flask-front-end/
http://flask.pocoo.org
https://www.fullstackpython.com/flask.html

**MVP1**
A web page where you can enter a word to search and it will return a list of tweets containing that word

**MVP2**
A web page where you can search and it will return a structured table of results

**MVP3**
A web page where you can search and it will return positive or negative smiley picture for that search

**MVP4**
A web page where you can search and it will return more detailed sentiment analysis

**MVP5**
A web page where you can search and it will return a graph/chart displaying the sentiment analysis

## Day Two

Created mockups for search and results webpages.

![Webpage Mockups](https://github.com/Br0ckers/Pynion-Sentiment-Analyser/blob/master/wiki/mockups.JPG)

Built Flask framework for python. Created webpages with CSS. Created logic to search for text in a css file and to display an output of lines where the searched text was found.

## Day Three

Preeti worked on unit testing. Python offer Pytest and UNITTEST both equally popular. We have selected Pytest for Unit testing.

Neil and David investigated taking the search criteria from the index page and rendering the results on the result page. Made changes to page format.

Sundar investigated algorithms for positive/negative sentiment and pulling data from Twitter.
1. Twitter api keys generated
2. sample code to connect to twitter and retrieve tweets completed
3. Used textblob, an NLTK based library to obtain polarity on tweets
4. Integrated the console output to flask website - tried using flash method and then session
5. Used redirect function in the main app upon form submit action.
By end of day Sundar had completed the our MVP2 and MVP3 

![Results Page](https://github.com/Br0ckers/Pynion-Sentiment-Analyser/blob/master/wiki/Sentiment.png)

## Day Four
Sundar
1. Refactored the code to retrieve api keys from environment variable
2. Refactored the code to run the flask app to be accessible by fellow users within same network
3. Tweaked CSS and HTML UI
4. Updated the README with more info and instructions

Preeti/Dave
Setup database to store previous searches so that history can be displayed. We utilised the inbuilt SQL3 functionality that comes with Flask.

## Day Five
Dave/Neil
Investigated inclusion of voice recognition utilising Google Cloud Speech-to-Text (https://cloud.google.com/speech-to-text/docs/). We were able to install the required libraries and return an output to a webpage. Next stage is to implement a record button on our homepage, alongside the text search field, and feed the output into the sentiment analyser to display it's analysis on screen.

## Day Six
Dave/Neil spent time investigating how to incorporate the speech capture into the analyser. Dave/Preeti spent time debugging an issue with saving entries to the database.

## Day Seven
Dave split html pages out into a base page so we can have banners across all pages and extending the unique layouts to our individual pages. Re-arranged pinion results page so graph and word cloud are displayed in a separate 
