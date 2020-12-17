**Create a service agreement for a single customer**
----
  For a given customer, add a new service agreement with all the required information -except for the master account number, and the service_no, which should be automatically filled in by the system; master_account is the number of the selected customer, and the service_no is a running number, so the next available number should be filled in.

* **URL**

  `/api/accountManager/createAgreement/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

    **Required:**
 
   `pid=[string]`

   `account_no=[string]`

   `location=[string]`

   `waste_type=[string]`

   `pick_up_schedule=[string]`

   `local_contact=[string]`

   `internal_cost=[int]`

   `price=[int]`

* **Success Response:**

  * **Code:** 201 <br />
    **Content:** 
```json
{ 
    "success": "New service agreement has been created",
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This master account does not exist, please enter again" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This account does not managed by you, please select another account" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Update total amount failed, please check your data" }`



* **Sample Call:**

 ```javascript
axios.post('/api/accountManager/createAgreement/',
{
   pid: '34725'
   account_no: '88888888',
   location: 'Edmonton',
   waste_type: 'Metal',
   pick_up_schedule: 'Every Tuesday',
   local_contact: '(123)456-7890'
   internal_cost: 125,
   price: 145,
})
 ```