**Login**
----
  Login the user

* **URL**

  `/api/login/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

  **Required:**
 
   `username=[string]`

   `password=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{ 
    "success": "Welcome to the waste management system!",
    "role" : "accountManager",
    "userId" : "11111",
    "name" : "Jack Ma"
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "The username inputed does not exist, please input again" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "The username and password entered is not matched, please input again" }`

* **Sample Call:**

 ```javascript
axios.post('/api/login/',
{
   "username" : "user1",
   "password" : "11111"
})
 ```