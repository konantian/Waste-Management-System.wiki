**Sign Up**
----
  Register a new user

* **URL**

  `/api/signup/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `userId=[string]`

   `role=[string]`

   `login=[string]`
  
   `password=[string]`

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** `{ success : "You are ready to log in"}`

 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This userId does not exist, please enter again" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This userId is already exist, please login directly" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "The role entered is not matched, please enter again" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This username has been occupied, please select another username" }`


* **Sample Call:**

 ```javascript
axios.post('/api/signup/',
{
   "userId" : "11111"
   "role" : "account manager",
   "login" : "user1",
   "password" : "11111"
})
 ```