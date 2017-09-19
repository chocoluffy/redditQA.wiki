This repo is dedicated to the topic over personal interests recommendation. Given user's comments, it compares them with existing models and recommends subreddit back to users. 

## Soccer fan’s comments:

```
(gensim) ➜  redditQA git:(master) ✗ python app/subreddit.py
Suggest you sub reddit given your words.
Enter your comment:
I hope barcelona will win tomorrow's game
1 comments yields the following suggestions.
set([u'WWE', u'de', u'ukraina', u'truegaming', u'sportsbook', u'Denmark', u'boardgames', u'politota', u'sweden', u'Suomi', u'rangers', u'gamecollecting', u'croatia', u'MMORPG', u'GameDeals', u'SoccerBetting'])

Enter your comment:
did you watch yesterday world cup final?
2 comments yields the following suggestions.
set([u'AFL', u'ukraina', u'truegaming', u'sportsbook', u'Denmark', u'de', u'politota', u'sweden', u'NASCAR', u'KingOfTheHill', u'Suomi', u'rangers', u'FinalFantasy', u'croatia', u'GameDeals', u'SoccerBetting'])

Enter your comment:
messi! my god, he score
3 comments yields the following suggestions.
set([u'LiverpoolFC', u'de', u'ukraina', u'sportsbook', u'Denmark', u'stlouisblues', u'dfsports', u'politota', u'ColoradoAvalanche', u'Suomi', u'rangers', u'sweden', u'dbz', u'croatia', u'hockey', u'SoccerBetting'])

Enter your comment:
manchester united
4 comments yields the following suggestions.
set([u'LiverpoolFC', u'AFL', u'de', u'ukraina', u'sportsbook', u'Denmark', u'dfsports', u'politota', u'Suomi', u'rangers', u'sweden', u'FantasyPL', u'croatia', u'dbz', u'reddevils', u'SoccerBetting'])

Enter your comment:
he dribble well, and skillful
5 comments yields the following suggestions.
set([u'LiverpoolFC', u'AFL', u'de', u'ukraina', u'sportsbook', u'Denmark', u'dfsports', u'politota', u'Suomi', u'rangers', u'sweden', u'FantasyPL', u'croatia', u'dbz', u'reddevils', u'SoccerBetting'])
(gensim) ➜  SubredditDiscovery git:(master) ✗ python app/subreddit.py
Suggest you sub reddit given your words.
Enter your comment:
I hope barcelona will win tomorrow's game
1 comments yields the following suggestions.
set([u'WWE', u'de', u'ukraina', u'truegaming', u'sportsbook', u'Denmark', u'boardgames', u'politota', u'sweden', u'Suomi', u'rangers', u'gamecollecting', u'croatia', u'MMORPG', u'GameDeals', u'SoccerBetting'])

Enter your comment:
did you watch yesterday world cup final?
2 comments yields the following suggestions.
set([u'AFL', u'ukraina', u'truegaming', u'sportsbook', u'Denmark', u'de', u'politota', u'sweden', u'NASCAR', u'KingOfTheHill', u'Suomi', u'rangers', u'FinalFantasy', u'croatia', u'GameDeals', u'SoccerBetting'])

Enter your comment:
messi! my god, he score
3 comments yields the following suggestions.
set([u'LiverpoolFC', u'de', u'ukraina', u'sportsbook', u'Denmark', u'stlouisblues', u'dfsports', u'politota', u'ColoradoAvalanche', u'Suomi', u'rangers', u'sweden', u'dbz', u'croatia', u'hockey', u'SoccerBetting'])

Enter your comment:
manchester united
4 comments yields the following suggestions.
set([u'LiverpoolFC', u'AFL', u'de', u'ukraina', u'sportsbook', u'Denmark', u'dfsports', u'politota', u'Suomi', u'rangers', u'sweden', u'FantasyPL', u'croatia', u'dbz', u'reddevils', u'SoccerBetting'])

Enter your comment:
he dribble well, and skillful
5 comments yields the following suggestions.
set([u'LiverpoolFC', u'AFL', u'de', u'ukraina', u'sportsbook', u'Denmark', u'dfsports', u'politota', u'Suomi', u'rangers', u'sweden', u'FantasyPL', u'croatia', u'dbz', u'reddevils', u'SoccerBetting'])

```


## Anime fan’s comments:
```
(gensim) ➜  redditQA git:(master) ✗ python app/subreddit.py
Suggest you sub reddit given your words.
Enter your comment:
one piece is a good anime
1 comments yields the following suggestions.
set([u'tattoos', u'OnePiece', u'politota', u'4chan', u'Animesuggest', u'anime', u'TwoBestFriendsPlay', u'hentai', u'fatestaynight', u'katawashoujo'])

Enter your comment:
luffy is funny
2 comments yields the following suggestions.
set([u'ukraina', u'Suomi', u'Denmark', u'OnePiece', u'de', u'politota', u'sweden', u'vegan', u'opieandanthony', u'KingOfTheHill', u'4chan', u'Animesuggest', u'anime', u'hentai', u'fatestaynight'])

Enter your comment:
gum gum pistol
3 comments yields the following suggestions.
set([u'ukraina', u'Suomi', u'Denmark', u'OnePiece', u'de', u'politota', u'sweden', u'vegan', u'KingOfTheHill', u'4chan', u'Animesuggest', u'croatia', u'anime', u'hentai', u'fatestaynight', u'Firearms'])
```

## Anime fan and a coach potato’s comments:
```
(gensim) ➜  redditQA git:(master) ✗ python app/subreddit.py
Suggest you sub reddit given your words.
Enter your comment:
chiense dumplings, a juicy bun, and spare ribs
1 comments yields the following suggestions.
[u'recipes', u'slowcooking', u'EatCheapAndHealthy', u'AskCulinary', u'Cooking', u'FoodPorn', u'Breadit', u'steak']
[u'politota', u'ukraina', u'Suomi', u'sweden', u'de', u'Denmark', u'croatia', u'italy']

Enter your comment:
japanese anime, come and watch the latest episode with me tonight
2 comments yields the following suggestions.
[u'Animesuggest', u'anime', u'gallifrey', u'futurama', u'TheSimpsons', u'KingOfTheHill', u'dbz', u'netflix']
[u'politota', u'ukraina', u'Suomi', u'sweden', u'KingOfTheHill', u'de', u'dbz', u'Denmark']

Enter your comment:
order some pizza for me, just bother cooking myself
3 comments yields the following suggestions.
[u'Animesuggest', u'anime', u'gallifrey', u'TheSimpsons', u'futurama', u'steak', u'KingOfTheHill', u'dbz']
[u'politota', u'ukraina', u'sweden', u'Suomi', u'KingOfTheHill', u'de', u'Denmark', u'dbz']

```