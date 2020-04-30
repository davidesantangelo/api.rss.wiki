FeediRSS uses ElasticSearch as an indexing engine. Entry's search is free of the authentication constraint. The search returns a list of serialized [Entry](https://github.com/davidesantangelo/feedirss-api/wiki/Entry) objects.

#### SEARCH ENTRIES ( NO TOKEN NEEDED )

``` ruby
RestClient.get "https://api.feedirss.com/search/entries?q={query}", { }
```

#### SEARCH FEEDS

``` ruby
RestClient.get "https://api.feedirss.com/search/feeds?q={query}", { Authorization: "Token #{TOKEN}" }
```