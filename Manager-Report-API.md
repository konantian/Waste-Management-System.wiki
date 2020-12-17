**Manager Report**
----
  Create a summary report that contains the following summary information for each of the account managers that the supervisor supervises: the total number of master agreements for an account manager, the total number of service agreements, the sum of the prices and the sum of the internal cost of all service agreements for the account manager. The report should be sorted by the difference between the sum of prices and the sum of internal costs.

* **URL**

  `/api/supervisor/managerReport/`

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

[{
      "manager_name" : "Jack Ma",
      "master_count" : 6,
      "service_count" : 4,
      "cost_sum" : 1179.8,
      "price_sum" : 2456.8
}]

```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This supervisor has no data to generate the report" }`

* **Sample Call:**

 ```javascript
axios.get('/api/supervisor/managerReport/',
{
   "pid" : "11111",
})
 ```