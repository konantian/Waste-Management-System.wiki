**Create a summary report for a single customer**
----
  List the total number of service agreements, the sum of the prices and the sum of the internal cost of the service agreements, as well as the number of different waste types that occur in the service agreements.

* **URL**

  `/api/supervisor/customerReport/`

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `pid=[string]`

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{ 
    "mangaer_id": "34725",
    "manager_name": "Jack Ma",
    "service_count": 5,
    "cost_sum": 4765.3,
    "price_sum": 5487.2,
    "type_count": 3
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This master account does not exist, please enter again" }`

* **Sample Call:**

 ```javascript
axios.get('/api/supervisor/customerReport/',
{
   "pid" : "11111",
   "account" : "88888888"
})
 ```