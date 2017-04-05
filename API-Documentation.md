**Get Users**
----
  Returns a list of users

* **URL**

  /users

* **Method:**
  
 

  `GET`

 * **Success Response:**
  
* **Code:** 200 <br />
    **Content:** `[{ "id" : 1, "first_name": "David", "last_name": "Trinh", "pic_url": "www.example.com/pic", "contributions": [], "my_playlist": [] }, { "id" : 2, "first_name": "Hector", "last_name": "Lovo", "pic_url": "www.example.com/pic", "contributions": [], "my_playlist": [] }]`
 
* **Error Response:**

* **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "Please login" }`

 
* **Sample Call:**

` this.http.get("/users")`
             `.map(/* some code to extract JSON  response data */)`
             `.catch(/* error handling codes here */);`
