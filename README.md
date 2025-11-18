dataset for [https://www.kaggle.com/datasets/subho117/nlp-sentiment-analysis-for-us-election
](url)

# NLP-Sentiment-Analysis-for-US-Election
Natural Language Processing is a subfield of Artificial Intelligence that enables computers to understand, analyze, and manipulate human language. This article discusses the prediction of U.S. election results based on Sentiment Analysis using tweets.

What is Sentiment Analysis?
Sentiment analysis is a technique through which we can examine a text to figure out the sentiment such as the mood or mentality it represents. This technique is performed on textual data and classifies its sentiment as positive, negative, or neutral to assist businesses in tracking consumer needs and comprehending their needs accordingly.

It is a powerful technique with significant business implications such as predicting election results. We can forecast the outcome of the U.S. election by examining the sentiment behind the significant number of tweets by the general public toward participating candidates in the U.S. election.

Election Sentiment Analysis by Analyzing Tweets 
Steps to be followed:
Importing necessary libraries
Loading datasets
Data preprocessing
Exploratory Data Analysis
Sentiment Analysis
Conclusion
Dataset: US Election 2020 Tweets | Kaggle

Dataset features:

created_at: Date and time of tweet posted
tweet_id: Tweet's unique ID
tweet: Full tweet text
likes: Number of likes
retweet_count: Number of retweets
source: Utility used to post the tweet
user_id: User ID of tweet creator
user_name: Username of tweet creator
user_screen_name: Screen name of tweet creator
user_description: Self-description by tweet creator
user_join_date: Join date of tweet creator
user_followers_count: Followers count on tweet creator
user_location: Address was given on tweeter's profile
lat: Latitude parsed from user_location
long: Longitude parsed from user_location
city: City parsed from user_location
country: Country parsed from user_location
state: State parsed from user_location
state_code: State code parsed from user_location
collected_at: Date and time tweet data was mined from Twitter
Let's begin with the implementation.

Installing/Importing necessary libraries
Install the following library

!pip install nltk
!pip install wordcloud
!pip install textblob
NLTK downloads
import nltk

nltk.download('omw-1.4')
nltk.download('stopwords')
nltk.download('wordnet')
Importing main libraries:


# Import Libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import plotly.express as px

# Libraries for Sentiment Analysis
import re
import nltk
from nltk.corpus import stopwords
from nltk.corpus import wordnet
from nltk.stem import WordNetLemmatizer
from textblob import TextBlob
from wordcloud import WordCloud

# to avoid warnings
import warnings
warnings.filterwarnings('ignore')
TextBlob: Used for tokenization as well as for finding the polarity and subjectivity of a text
Regular expression (re): removes unnecessary symbols that do not provide any meaning such as @, comma, hashtags, *, etc.
Natural Language Toolkit (nltk): removes stop words such as and, is, the, in, or, etc.


Conclusion:
let's analyze what each sentiment's percentage represents and its implications on the result.

Positive Sentiment: Positive tweets about Biden outnumber positive tweets about Trump: Biden's tweets have a higher percentage of positive feelings (36.43%) than Trump's ( 33.99%). This shows that Twitter users are responding more favorably to Biden.

Neutral Sentiment: Trump receives more neutral sentiments: In contrast, Trump receives slightly more neutral sentiments (43.22%) in comparison to Biden (46.83%) in his tweets. This may indicate that Trump's tweets are more likely to be seen as neutral or impersonal, leading to a higher neutral sentiment rate.

Negative Sentiment: Trump gets more unfavorable reactions: While both candidates have received criticism, Trump's tweets have a greater percentage of unfavorable reactions (22.78%) than Biden's (16.79%). This implies that there may have been more opposition to Trump's tweets on Twitter.

With respect to the U.S. voters, it was highlighted a lot of times that Trump was the most talked about and tweeted about among people however, Trump has received more negative comments as compared to Joe Biden. As a result, Joe Biden won the 2020 elections which is a proven fact. However, overall, the competition was close as shown by the data.

