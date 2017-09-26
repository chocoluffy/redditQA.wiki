## Mongo aggregation
on RC_2015-01 dataset. 31G. 
local machine:
first 1G of above data, including 1892000 documents.

## Interesting experiments
* [basic] find total comments up votes for each person, sorted by ups counts.
* [basic] distribution of sub reddit and their average properties.
* [basic] find non-duplicate authors under sub reddit.
* high gilded\upvoted comments.

## Plots
#### Distribution of subreddits: x: number of comments; y: average scores
![](https://github.com/chocoluffy/redditQA/blob/master/1-Predict-Topics/plots/commentscount-upsavg.png)

#### Distribution of subreddits: x: number of comments; y: number of authors; radius: average ups
![](https://github.com/chocoluffy/redditQA/blob/master/1-Predict-Topics/plots/commentscount-authorcount-upsavg.png)
(Note that nearly 1.2 comments per person.)

#### Distribution of authors: x: number of comments; y: total scores
![](https://github.com/chocoluffy/redditQA/blob/master/1-Predict-Topics/plots/commentscount-scoresum-each-author.png)

## Detailed Implementations

* find total comments up votes for each person, sorted by ups counts: 

```
db.getCollection('docs_large').aggregate(
   [{$group: 
	{_id: "$author",
        commentCount: {$sum: 1},
	upsCount: { $sum: "$ups" },
	upsAvg: { $avg: "$ups" },
	scoreAvg: { $avg: "$score" },
	controversiality: { $avg: "$controversiality"}
        }
   },
   {$sort: {upsCount: -1}
   },
   { $limit : 5 }
   ]
, { "allowDiskUse" : true } )
```

```
some example results:

/* 1 */
{
    "_id" : "[deleted]",
    "commentCount" : 153745.0,
    "upsCount" : 361774,
    "upsAvg" : 2.35307814888289,
    "scoreAvg" : 2.35307814888289,
    "controversiality" : 0.0
}

/* 2 */
{
    "_id" : "iminthenewsthrowaway",
    "commentCount" : 138.0,
    "upsCount" : 14988,
    "upsAvg" : 108.608695652174,
    "scoreAvg" : 108.608695652174,
    "controversiality" : 0.0
}

/* 3 */
{
    "_id" : "the_rabble_alliance",
    "commentCount" : 80.0,
    "upsCount" : 13270,
    "upsAvg" : 165.875,
    "scoreAvg" : 165.875,
    "controversiality" : 0.0
}
```


* distribution of sub reddit and their average properties:
```
db.getCollection('docs_large').aggregate(
   [{$group: 
		{_id: "$subreddit_id",
		 commentCount: {$sum: 1},
                 upsAvg: { $avg: "$ups" },
                 scoreAvg: { $avg: "$score" },
                 gildedAvg: { $avg: "$gilded" },
                 controversiality: { $avg: "$controversiality"}
		}
   },
   {$sort: {commentCount: -1}
   },
   { $limit : 5 }
   ]
, { "allowDiskUse" : true } )
```

```
/* 1 */
{
    "_id" : "t5_2qh1i",
    "commentCount" : 161016.0,
    "upsAvg" : 11.3389166294033,
    "scoreAvg" : 11.3389166294033,
    "gildedAvg" : 0.00103095344562031,
    "controversiality" : 0.0
}

/* 2 */
{
    "_id" : "t5_2qm9d",
    "commentCount" : 110027.0,
    "upsAvg" : 5.67618857189599,
    "scoreAvg" : 5.67618857189599,
    "gildedAvg" : 0.000390813164041553,
    "controversiality" : 0.0
}

/* 3 */
{
    "_id" : "t5_2sgp1",
    "commentCount" : 34662.0,
    "upsAvg" : 2.29568403438924,
    "scoreAvg" : 2.29568403438924,
    "gildedAvg" : 8.65501125151463e-05,
    "controversiality" : 0.0
}
```


* find non-duplicate authors under sub reddit:
```
db.getCollection('docs_large').aggregate(
   [{$group: 
		{_id: "$subreddit_id",
		 commentCount: {$sum: 1},
	     authorInvolved: {$addToSet: "$name"},
	     upsAvg: { $avg: "$ups" },
	     scoreAvg: { $avg: "$score" },
	     gildedAvg: { $avg: "$gilded" },
	     controversiality: { $avg: "$controversiality"}
		}
   },
   {$addFields: { "authorUniqueCount": { $size: "$authorInvolved" } } },
   {$project:{ authorInvolved: 0 } } ,
   {$sort: {authorUniqueCount: -1}
   },
   { $limit : 5 }
   ]
, { "allowDiskUse" : true } )
```

* find total number of non-duplicate commenter :
```
db.getCollection('docs_large').distinct("author").length
> 451472
```

non-duplicate sub reddit:
```
db.getCollection('docs_large').distinct("subreddit_id").length
> 13685
```


* high gilded\upvoted comments.
```
db.getCollection('docs_large').find({"gilded": {$gt: 1}}, {"body": 1, "gilded": 1}).sort({"gilded": 1})
```

```
/* 1 */
{
    "_id" : ObjectId("59bff7d44d485be0bb35a359"),
    "body" : "Fuck semantic bullshit. ",
    "gilded" : 2
}

/* 2 */
{
    "_id" : ObjectId("59bff7d44d485be0bb3621c8"),
    "gilded" : 2,
    "body" : "The funny thing about my back is that it is located on my cock."
}

/* 3 */
{
    "_id" : ObjectId("59bff7d44d485be0bb362d4a"),
    "body" : "This kills the crab ",
    "gilded" : 2
}

/* 4 */
{
    "_id" : ObjectId("59bff7d44d485be0bb3634f8"),
    "body" : "Ever since I started I've been caring less and less about what sexuality I identify with. I don't really feel straight, or gay, or anything that's somewhere in between. Fuck it, y'know. I'll appreciate beauty and love whom makes me happy, and that's about as much that I'll think about it. \n\nThis is the first time I've tried to put it down in words. Can anyone kind of relate?",
    "gilded" : 2
}

/* 5 */
{
    "_id" : ObjectId("59bff7d54d485be0bb36fa78"),
    "gilded" : 2,
    "body" : "I'm currently living in Minneapolis. The park board ice rinks opened today. I got to play hockey on a lake today. Then the Rangers won. Perfect way to end 2014."
}
```


## Useful mongo command:
* $group ~ group
* $match ~ where 
* $project ~ select
* $unwind ~ unfolding the array into separate documents.
* $sort, $limit