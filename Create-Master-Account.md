**Create a summary report for a single customer**
----
  Create a new master account with all the required information. 

* **URL**

  `/api/accountManager/createAccount/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

    **Required:**
 
   `pid=[string]`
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
    **Content:** `{ error : "The account number you entered is existed, please enter another account number" }`

* **Sample Call:**

 ```javascript
axios.post('/api/accountManager/createAccount/',
{
   pid: "34725",
   account_no: "12345678",
   customer_name: "Jack Ma",
   contact_info: "(123)456-789",
   customer_type: "capitalist",
   start_date : "2001-01-01",
   end_date : "2020-01-01",
})
 ```