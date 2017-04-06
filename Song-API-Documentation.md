**Get Songs**
----
  Returns a list of songs

* **URL**

  /songs

* **Method:**
  
 

  `GET`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{"id": 10, "name": "Cool Song", "artist_first_name": "David", "artist_last_name": "Trinh", "state": "VA", "country": "USA", "audio_link": "/pathTo/audio.mp3", "likes": 101, "dislikes": 1, "hits": 100}, {id: "1", "name": "zzz Song", "artist_first_name": "Bad", "artist_last_name": "Artist", "state": "", "country": "England", "audio_link": "/pathTo/audio.mp3", "likes": 0, "dislikes": 20, "hits": -20}]`
 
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
    **Content:** `[{"id": 10, "name": "Cool Song", "artist_first_name": "David", "artist_last_name": "Trinh", "state": "VA", "country": "USA", "audio_link": "/pathTo/audio.mp3", "likes": 101, "dislikes": 1, "hits": 100}]`
 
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
**Create A Song**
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
this.http.post("/songs", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```

**Update Parts of A Song**
----
  Partially updates a song.

* **URL**

  /songs/:songId

* **Method:**
  
 

  `PATCH`

*  **URL Params**

   **Required:**
 
   `songId=[string]`
   
*  **Data Params**
   

   **Optional:**
   
   `name=[string]`
  
   `audio_link=[string]`
  
   `country=[string]`
  
   `state=[string]`
  
   `likes=[integer]`
  
   `dislikes=[integer]`

   `hits=[integer]`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{  "likes": 102, "hits": 101 }]`
 
* **Error Response:**

* **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "error" : "Update format issues" }`

OR

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR

* **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such song exists" }`

 
* **Sample Call:**
 ```javascript
this.http.patch("/songs/10", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```

**Delete A Song**
----
  Deletes song based on ID.

* **URL**

  /users/:songId

* **Method:**
  
 

  `DELETE`

*  **URL Params**

   **Required:**
 
   `songId=[string]`
   

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `{}`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR

* **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such song exists" }`

 
* **Sample Call:**
 ```javascript
this.http.delete("/songs/1")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 