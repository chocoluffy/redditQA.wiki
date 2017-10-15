## Data preparation

since the file is too big, > 30G as a sample, only grab the first 100 documents to save into local mongo for testing purposes. 

`head -100 file > newfile`

and then, save them into mongodb.

`mongoimport --db test --collection docs --file filename --batchSize 2000` into test collection.


## Potential ideas
* What makes one thread get more votes and be replied to more often versus another similar thread posted at the same time. 
* Is there a time when a comment is more likely to be voted for, based on wall clock or relative to the start of the thread. 
* What topics are more likely to receive votes than others. 
* Is there a minimum time between when reposts can be posted and still get upvotes. 
* What are the most reposted things on Reddit. Why do people keep voting for reposts.


### Q&A engine
* 🌶️ a **QA engine**?
	* use editing distance to build a small prototype that when user ask something as input, search for the most similar reddit question and return its top comment as response.


### Assign topics & tags
* try classify the reddit content into different category given its raw text:
	1. extractive 
		* remove stop words, identify important nouns!
	2. abstractive 
		* given topics, use word vector & cosine similarity. 
		* supervised classifiers: naive bayes; or SVM.


### Predict up vote counts
train NN or any classifiers to predict if a comment will receive higher counts.


### Classify how irony it is
high gilded\upvoted comments are somehow irony.


### Personal interest engine
given a user’s reddit comment’s history, build a recommendation system to give new reddits.
* construct a subreddit-to-subreddit simularity matrix, based on the assumption that people’s interests also shift along such similarity.

-> TF-IDF for rescue, based on the assumption that if the comments words under subreddit are similar, then they are talking about the same thing. (one pitfall: cannot recognize the synonyms.)

->  Latent Semantic Indexing? (will handle the synonyms cases).

## Useful resources

[dataset in sqlite](https://archive.org/details/2015_reddit_comments_corpus_sqlite)

[Subreddit Clustering – Devin Wieker – Yet Another Data Science and Programming Blog](http://dwieker.github.io/Reddit/) for clustering reddit.