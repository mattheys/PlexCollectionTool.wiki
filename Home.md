# A place to share your Collection settings


## Top Popular movies
```
    - name: Top Popular movies
      trim: true
      imdb-search:
        - url: https://www.imdb.com/search/title/?title_type=feature
          limit: 100
```
## Chirstmas movies
```
    - name: Christmas Movies
      imdb-ids:
        - id: ls025976544
      regexs:
      - search: \bchristmas\b
        options: i
      - search: \bhoiday\b
        options: i
      - search: \bnoel\b
        options: i
      - search: \belf\b
        options: i
      - search: \bsanta\b
        options: i
      - search: \brudolph\b
        options: i
```