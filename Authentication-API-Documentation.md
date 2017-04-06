**Authenticate a user**
----
  Authenticates a user.

* **URL**

  /auth

* **Method:**
  
 

  `POST`

*  **Data Params**

   **Required:**
 
   `username=[string]`
   
   `password=[string]`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{"success": true, "jwt_token": "aaaaaaaaaa.bbbbbbbbbbb.cccccccccccc"}]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ "success": false, "error" : "Wrong username or password" }`

OR

* **Code:** 404 MISSING RESOURCE <br />
    **Content:** `{ "success": false, "error" : "User does not exist" }`

 
* **Sample Call:**
 ```javascript
this.http.post("/auth", body)
.map(/* some code to extract JSON  response data */)
.catch(/* error handling codes here */); 
  ```