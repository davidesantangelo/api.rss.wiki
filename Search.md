## Search

#### SEARCH ENTRIES ( NO TOKEN NEEDED )

``` ruby
RestClient.get "https://api.feedirss.com/search/entries?q={query}", { Authorization: "Token #{TOKEN}" }
```

#### SEARCH FEEDS

``` ruby
RestClient.get "https://api.feedirss.com/search/feeds?q={query}", { Authorization: "Token #{TOKEN}" }
```