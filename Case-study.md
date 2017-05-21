 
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
### Feature Generation 
We use the following features defined by the team: 
* Number of words
* Number of characters
* Number of symbols
* Number of stopwords
* Average char per word
* Average caps (capital letters) per char

## Modeling

## Evaluation

## Deployment