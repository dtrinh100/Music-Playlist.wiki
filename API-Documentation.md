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

  <_Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable._> 

* **Notes:**

  <_This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here._> 