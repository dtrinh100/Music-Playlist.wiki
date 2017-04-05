**Get Songs**
----
  Returns a list of songs

* **URL**

  /songs

* **Method:**
  
 

  `GET`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{"id": 10, "name": "Cool Song", "artist_first_name": "David", "artist_last_name": "Trinh", "state": "VA", "country": "USA", "audio_link": "/pathTo/audio.mp3", "hits": 100}, {id: "1", "name": "zzz Song", "artist_first_name": "Bad", "artist_last_name": "Artist", "state": "", "country": "England", "audio_link": "/pathTo/audio.mp3", "hits": -20}]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

 
* **Sample Call:**
 ```javascript
this.http.get("/songs")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```
**Get A Song**
----
  Returns a song based on the requested ID

* **URL**

  /users/:songId

* **Method:**
  
 

  `GET`

*  **URL Params**

   **Required:**
 
   `songId=[integer]`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{"id": 10, "name": "Cool Song", "artist_first_name": "David", "artist_last_name": "Trinh", "state": "VA", "country": "USA", "audio_link": "/pathTo/audio.mp3", "hits": 100}]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR
  * **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such song exists" }`
 
* **Sample Call:**
 ```javascript
this.http.get("/songs/10")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```
**Create A User**
----
  Creates a song.

* **URL**

  /songs

* **Method:**
  
 

  `POST`

*  **Data Params**

   **Required:**
 
   `name=[string]`
   
   `artist_first_name=[string]`

   `artist_last_name=[string]`

   `audio_link=[string]`

   **Optional:**
  
   `state=[string]`
  
   `country=[string]`

 * **Success Response:**
  
* **Code:** 201 <br />
    **Content:** `[{"id": 10, "name": "Cool Song", "artist_first_name": "David", "artist_last_name": "Trinh", "state": "VA", "country": "USA", "audio_link": "/pathTo/audio.mp3"}]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

 
* **Sample Call:**
 ```javascript
this.http.post("/songss", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```

**Update A User**
----
  Partially updates a user.

* **URL**

  /users/:userId

* **Method:**
  
 

  `PATCH`

*  **URL Params**

   **Required:**
 
   `userId=[string]`
   
*  **Data Params**
   

   **Optional:**
   
   `password=[string]`
  
   `first_name=[string]`
  
   `last_name=[string]`
  
   `pic_url=[string]`
  
   `contributions=[array]`
  
   `my_playlist=[array]`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{  "password": "cleverpassword", "first_name": "David1", "last_name": "Trinh2", "pic_url": "www.example.com/newPic", "contributions": [/*some new string(s)*/], "my_playlist": { [/*New song object(s)/*]  }]`
 
* **Error Response:**

* **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "error" : "Update format issues" }`

OR

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR

* **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such user exists" }`

 
* **Sample Call:**
 ```javascript
this.http.patch("/users/1", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```

**Delete A User**
----
  Deletes user based on ID.

* **URL**

  /users/:userId

* **Method:**
  
 

  `DELETE`

*  **URL Params**

   **Required:**
 
   `userId=[string]`
   

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `{}`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR

* **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such user exists" }`

 
* **Sample Call:**
 ```javascript
this.http.delete("/users/1")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 