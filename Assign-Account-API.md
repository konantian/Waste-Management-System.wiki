**Create a master account and assigned it to an account manager**
----
  Create a new master account with all the required information, but with the difference that the supervisor should be able to assign the account manager for the account by selecting one of his/her account managers before creating the account. 

* **URL**

  `/api/supervisor/assignAccount/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

    **Required:**
 
   `pid=[string]`

   `manager=[string]`

   `account_no=[string]`

   `customer_name=[string]`

   `contact_info=[string]`

   `customer_type=[string]`

   `start_date=[string]`

   `end_date=[string]`

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** 
```json
{ 
    "success": "New master account has been created",
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This account manager does not supervised by you!" }`

  OR

   * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "The account number you entered is existed, please enter another account number" }`

* **Sample Call:**

 ```javascript
axios.post('/api/supervisor/assignAccount/',
{
   pid: '34725',
   manager: '57135',
   account_no: '88888888',
   customer_name: 'Jack Ma',
   customer_type: 'Industrial',
   contact_info: '(123)456-7890',
   start_date: '2001-10-01',
   end_date: '2020-10-01
})
 ```