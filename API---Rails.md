# Api - Ruby on rails

## Movie

**GET a movie**

`GET /movies`

Response

     Status: 200 ok
     

     {
       "movies": {
           "The Avengers": {
               "tagline": "Avengers Assemble!",
               "overview": "Earth's mightiest heroes must come together and learn to fight as a team if they are going to stop the mischievous Loki and his alien army from enslaving humanity.",
               "release_date": 11/04/2012,
               "poster_url": "https://i.pinimg.com/originals/0f/03/e6/0f03e6733b0cf567cc92e8e20290462f.jpg",
               "backdrop_url": "https://images-na.ssl-images-amazon.com/images/I/81qHQC-6sAL._AC_SL1333_.jpg",
               "imdb_id": "0848228"
           },
          "Harry Potter and the Philosopher's Stone": {
               "tagline": "Let The Magic Begin.",
               "overview": "Harry Potter, an eleven-year-old orphan, discovers that he is a wizard and is invited to study at Hogwarts. Even as he escapes a dreary life and enters a world of magic, he finds trouble awaiting him.",
               "release_data": 04/11/2001,
               "poster_url": "https://images-na.ssl-images-amazon.com/images/I/81gpmMdKOHL._AC_SL1500_.jpg",
               "backdrop_url": "https://images5.alphacoders.com/339/thumb-1920-339227.jpg",
               "imdb_url": "0241527"
          }
       }
     }

**Create a movie**

`POST /movies`

|  Name        |   Type    |           Description
|------------- |---------- |---------------------------------     
|  `movies`    | `object`  | Contains the name of the movie and all the other attributes of the movie. The keys in the `movies` object represent the movie name and have the type `string`.
|  `tagline`   | `String`  | It's the tagline of the movie.
|  `overview`  | `String`  | Is a summary of what the movie is about.
|`release_data`| `Data`    | Is the release date of the movie.
| `poster_url` | `String`  | Is the url of the movie poster.
|`backdrop_url`| `String`  | It's the backdrop of the movie.
|  `imdb_id`   | `String`  | IMDb is a database with information about movies, `imdb_id` corresponds to the id of the movie in this database.

     {
       "movies": {
           "The Avengers": {
               "tagline": "Avengers Assemble!",
               "overview": "Earth's mightiest heroes must come together and learn to fight as a team if they are going to stop the mischievous Loki and his alien army from enslaving humanity.",
               "release_date": 11/04/2012,
               "poster_url": "https://i.pinimg.com/originals/0f/03/e6/0f03e6733b0cf567cc92e8e20290462f.jpg",
               "backdrop_url": "https://images-na.ssl-images-amazon.com/images/I/81qHQC-6sAL._AC_SL1333_.jpg",
               "imdb_id": "0848228"
           }
       }
     }

Response

    {
      "movies": {
         "The Avengers": {
               "tagline": "Avengers Assemble!",
               "overview": "Earth's mightiest heroes must come together and learn to fight as a team if they are going to stop the mischievous Loki and his alien army from enslaving humanity.",
               "release_date": 11/04/2012,
               "poster_url": "https://i.pinimg.com/originals/0f/03/e6/0f03e6733b0cf567cc92e8e20290462f.jpg",
               "backdrop_url": "https://images-na.ssl-images-amazon.com/images/I/81qHQC-6sAL._AC_SL1333_.jpg",
               "imdb_id": "0848228"
           }
      }
    }

**Update a movie**

`PATCH /movies`


**Delete a movie**

`DELETE /movies/:imdb_id`

    {
     "code": 200,
     "message": "has been removed"
    }


***


## Lists

**Get users list**

`GET /list/users`

Response

    Status: 200 OK
    
    {
      "email": "user@gmail.com",
      "full_name": "name user",
      "photo_path": "images/default-user-image.png",
      "password_salt": "r2gSnTwShIzM",
      "password_hash": ""5f4dcc3b5aa765d61d8327deb882cf99"
    }

**Create list**

`POST /list`

|     Name    |   Type  |  Description
|-------------|---------|------------------
|`name`       | `String`| Is the name of the list.  
|`description`| `String`| A description for this list.
|`public`     |`boolean`| When `true`, the list will be public and available for anyone to see. If it is `false` it will not be visible.


    {
      "name": "Mylist",
      "description": "List",
      "public": true
    }

Response

    {
      "name": "Mylist",
      "description": "List",
      "public": true
    }
    
**Show list**

`GET /list`

Response

    Status: 200 OK
    
    {
      "email": "user@gmail.com",
      "full_name": "name user",
      "photo_path": "images/default-user-image.png",
      "password_salt": "r2gSnTwShIzM",
      "password_hash": ""5f4dcc3b5aa765d61d8327deb882cf99"
    }

**Update list**

`PATCH /list`

    {
      "name": "Mylist",
      "description": "List",
      "public": true
    }

    {
      "name": "Mylist",
      "description": "Updated list",
      "public": true
    }

Response


    Status: 200 OK


    {
      "name": "Mylist",
      "description": "Updated list",
      "public": true
    }

**Delete list**

`DELETE /list`

Response

    {
      "code": 200,
      "message": "has been removed"
    }
