**Customer List**
----
  List all the master accounts that managed by account managers who are supervised by a given supervisor

* **URL**

  `/api/supervisor/customerList/`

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
    "customers" : [1111,2222,3333,4444,5555]
}
```
 
* **Error Response:**

  None

* **Sample Call:**

 ```javascript
axios.get('/api/supervisor/customerList/',
{
   "pid" : "11111",
})
 ```