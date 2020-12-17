**List all the available containers**
----
  List the available containers for the dispatcher to select given the agreement number

* **URL**

  `/api/dispatcher/container/<string:agreement>`

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `agreement=[string]`

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{
    "containers": [
        "2GTHK3",
        "JH2SC6",
        "JM1NA3",
        "3B6WF3",
        "5ASGRG",
        "4S2CG5",
        "1M2P27",
        "2G1FP3"
    ]
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This agreement does not exist!" }`

* **Sample Call:**

 ```javascript
axios.get('/api/dispatcher/container/34')
 ```