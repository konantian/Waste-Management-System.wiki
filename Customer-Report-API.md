**Create a summary report for a single customer**
----
  List the total number of service agreements, the sum of the prices and the sum of the internal cost of the service agreements, as well as the number of different waste types that occur in the service agreements.

* **URL**

  `/api/accountManager/summaryReport/`

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `pid=[string]`

   `account=[string]`

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{ 
    "count": 2,
    "type_count" : 3,
    "price_sum" : 1342.78,
    "cost_sum" : 1198.7
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This master account does not exist, please enter again" }`
  OR
  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This account does not managed by you, please select another account" }`. 
  OR
  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This account has no data to generate the report" }`


* **Sample Call:**

 ```javascript
axios.get('/api/accountManager/summaryReport/',
{
   "pid" : "11111",
   "account" : "88888888"
})
 ```