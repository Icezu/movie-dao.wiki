# Overview
Movie API is a JSON-based API that can be used to search list of movies with id, title, genre, year and add new rating to movies.
# Common Components
### Common request headers
``` 
content-type: application/json
```
### Common response status code
```
200: Request successful.
201: Request successful and new resource was created.
404: Not found.
```
### Response status code
| Status code      | Description of status code|
| ----------- | ----------- |
| 200 (OK)      | Request successful.       |
| 201 (Created)   | Request successful and new resource was created.        |
| 202 (Accepted) | Request received but not act upon. |
| 203 (Non-Authoritative Information) | the returned metadata is not exactly the same as is available from the origin server, but is collected from a local or a third-party copy.|
| 204 (No Content) | No content to send for this request. |
| 400 (Bad Request) | Server can't or won't process the request due to something that is perceived to be a client error |
| 401 (Unauthorized) | The client must authenticate itself to get the requested response. |
| 403 (Forbidden) | The client does not have access rights to the content. |
| 404 (Not Found) | The server can not find the requested resource. |
| 500 (Internal Server Error) | The server has encountered a situation it does not know how to handle. |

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
### Get movie by genre
• Request: `GET /api/movie/genre/{genre}`    
• Parameters: `genre (string): genre of movie`    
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
      "movie_id": 3,
      "genre": "Horror",
      "year": 2016,
      "title": "Split",
      "director": "M. Night Shyamalan",
      "runtime": 117
    },
    {
      "movie_id": 28,
      "genre": "Horror",
      "year": 2016,
      "title": "Dead Awake",
      "director": "Phillip Guzman",
      "runtime": 99
    },
    {
      "movie_id": 43,
      "genre": "Horror",
      "year": 2016,
      "title": "Don't Fuck in the Woods",
      "director": "Shawn Burkett",
      "runtime": 73
    }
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
### Get movie by year
• Request: `GET /api/movie/year/{year}`    
• Parameters: `year (Integer): year of movie`    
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
      "movie_id": 3,
      "genre": "Horror",
      "year": 2016,
      "title": "Split",
      "director": "M. Night Shyamalan",
      "runtime": 117
    },
    {
      "movie_id": 4,
      "genre": "Animation",
      "year": 2016,
      "title": "Sing",
      "director": "Christophe Lourdelet",
      "runtime": 108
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
### Add new Rating
• Request: `POST /api/user/rating`    
• Parameters:
```
user_id (Integer): identifier number of user
movie_id (Integer): identifier number of movie
rating (Float): rating of movie
```    
• Header:
```
content-type: application/json
```    
• Response: status code 201   
• Response body:
```
{"message": "Rating Added Successfully!"}
```
• Example Response:
```
{"message": "String"}
```
• Response: status code 404    
• Response body:
```
{"message": "Not Found"}
```
• Example Response:
```
{"message": "String"}
```

### Update user rating
• Request: `PUT /api/user/rating`    
• Parameters:
```
user_id (Integer): identifier number of user
movie_id (Integer): identifier number of movie
rating (Float): rating of movie
```    
• Header:
```
content-type: application/json
```    
• Response: status code 200    
• Response body:
```
{"message": "Update rating Successfully!"}
```
• Example Response:
```
{"message": "String"}
```
• Response: status code 404    
• Response body:
```
{"message": "Not Found"}
```
• Example Response:
```
{"message": "String"}
```
