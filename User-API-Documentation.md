**Get Users**
----
  Returns a list of users

* **URL**

  /users

* **Method:**
  
 

  `GET`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{ "id" : 1, "username": "dtrinh100", "first_name": "David", "last_name": "Trinh", "pic_url": "www.example.com/pic", "contributions": [], "my_playlist": [] }, { "id" : 2, "username": "lovohh", "first_name": "Hector", "last_name": "Lovo", "pic_url": "www.example.com/pic", "contributions": [], "my_playlist": [] }]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

 
* **Sample Call:**
 ```javascript
this.http.get("/users")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```
**Get A User**
----
  Returns a user based on the requested ID

* **URL**

  /users/:userId

* **Method:**
  
 

  `GET`

*  **URL Params**

   **Required:**
 
   `userId=[integer]`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{ "id" : 1, "username": "dtrinh100", "first_name": "David", "last_name": "Trinh", "pic_url": "www.example.com/pic", "contributions": [], "my_playlist": [] }]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

OR
  * **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "error" : "No such user exists" }`
 
* **Sample Call:**
 ```javascript
this.http.get("/users/1")
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```
**Create A User**
----
  Creates a user.

* **URL**

  /users

* **Method:**
  
 

  `POST`

*  **Data Params**

   **Required:**
 
   `username=[string]`
   
   `password=[string]`

   **Optional:**
  
   `first_name=[string]`
  
   `last_name=[string]`
  
   `pic_url=[string]`
  
   `contributions=[array]`
  
   `my_playlist=[array]`

 * **Success Response:**
  
* **Code:** 201 <br />
    **Content:** `[{ "id" : 1, "username": "dtrinh100", "password": "p@ss1234", "first_name": "David", "last_name": "", "pic_url": "www.example.com/pic", "contributions": [/*array of strings*/], "my_playlist": [/*array of song objects*/] }]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "error" : "Please login" }`

 
* **Sample Call:**
 ```javascript
this.http.post("/users", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```

* **Notes:**
Passwords should never be passed through network as plain text. This is also for demo purposes only.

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

**Deletes A User**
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
  ```
