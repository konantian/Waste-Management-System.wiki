**List all the agreements service number**
----
  List all the current service number for each agreement

* **URL**

  `/api/dispatcher/agreements/`

* **Method:**

  `GET`
  
*  **URL Params**

    None

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{ 
  "service_no" : ["1","2","3","4","5"]
}
```
 
* **Error Response:**

  None

* **Sample Call:**

 ```javascript
axios.get('/api/dispatcher/agreements/')
 ```