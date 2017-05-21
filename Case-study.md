 
Angel Damyanov (adamyanov@vmware.com), Alexander Kolev (akolev@vmware.com), Antoni Ivanov (aivanov@vmware.com), Jivko (contact?)

## Business Understanding
You can find more details on the task https://gitlab.com/datasciencesociety/case_fake_news
The competition aims at discovering ways for detecting "fake news" (Fake news is a type of yellow journalism that consists of deliberate misinformation or hoaxes spread via the traditional print, broadcasting news media, or via Internet-based social media. - see https://en.wikipedia.org/wiki/Fake_news)



## Data Understanding
You can find more details for data exploration in http://localhost:8888/notebooks/git_fake_news/feature_extraction/DataExplore%26FeatureBuilding.ipynb 

The data has the following fields
* fake_news_score	
* click_bait_score (almost always the same as fake_news)score
* Content Title	
* Content Url	
* Content Published Time	
* Content 

The fake_news_score is used to label the set (fake_news_score = 3 fake otherwise it's geninute , only 3 and 1 are used) ?

## Data Preparation
### Data normalization 

### Feature Generation 
We use the following features defined by the team: 
* Number of words
* Number of characters
* Number of symbols
* Number of stopwords
* Average char per word
* Average caps (capital letters) per char
All of those are defined for both "Content title" and "Title"

Aside from that a [Word2Vec](https://radimrehurek.com/gensim/models/word2vec.html) has been used to generate vectorization of the data in four way
- Using Bulgaria wiki corpus with dimension 400
- Using Bulgaria wiki corpus with dimension 100
- Using both BG wiki corpus and the news articles corpus provided with dimension 400
- Using both BG wiki corpus and the news articles corpus provided with dimension 100

## Modeling

Different approaches were evaluated and used using part of the feature set or part of the data set .
For details: 
 
###
### 
###
### [Bag of words](https://en.wikipedia.org/wiki/Bag-of-words_model)