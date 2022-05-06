# Overview
Movie API is a JSON-based API that can be used to search list of movies with id, title, genre, year and add new rating to movies.
# Common Components
### Common request headers
``` 
content-type: application/json
```

# Movie API

### Get all movies.

• Request: `GET /api/movies`    
• Header: 
```
content-type: application/json
```
• Response: status code 200
• Response body:    
```
{
  "movie_list": [
    {
      "movie_id": 1,
      "genre": "Action",
      "year": 2014,
      "title": "Guardians of the Galaxy",
      "director": "James Gunn",
      "runtime": 121
    },
    {
      "movie_id": 2,
      "genre": "Adventure",
      "year": 2012,
      "title": "Prometheus",
      "director": "Ridley Scott",
      "runtime": 124
    },
    {
      "movie_id": 3,
      "genre": "Horror",
      "year": 2016,
      "title": "Split",
      "director": "M. Night Shyamalan",
      "runtime": 117
    },
    ...
    ]
}
```
• Example Response:    
```
{ 
  "movie_list": [
    {
      "movie_id": Integer,
      "genre": String,
      "year": Integer,
      "title": String,
      "director": String,
      "runtime": Integer
    }
  ]
}
```
### Get movie by id
• Request: `GET /api/movie/id/{id}`    
• Parameter: `id (integer): identifier number of movie.`
• Header:
```
content-type: application/json 
```
• Reponse: status code 200
• Response body:    
```
{
  "movie_info": {
    "movie_id": 1,
    "genre": "Action",
    "year": 2014,
    "title": "Guardians of the Galaxy",
    "director": "James Gunn",
    "runtime": 121
  }
}
```
• Example Response:
```
{
  "movie_info": {
    "movie_id": Integer,
    "genre": String,
    "year": Integer,
    "title": String,
    "director": String,
    "runtime": Integer
  }
}
```
### Get movie by title
• Request: `GET /api/movie/title/{title}`    
• Parameters: `title (string): name of movie`
• Header:
```
content-type: application/json
```    
• Response: status code 200
• Response body:
```
{
  "movie_info": {
    "movie_id": 3,
    "genre": "Horror",
    "year": 2016,
    "title": "Split",
    "director": "M. Night Shyamalan",
    "runtime": 117
  }
}
```
• Example Response:
```
{
  "movie_info": {
    "movie_id": Integer,
    "genre": String,
    "year": Integer,
    "title": String,
    "director": String,
    "runtime": Integer
  }
}

```


