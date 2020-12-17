**List all the available drivers**
----
  List all the drivers

* **URL**

  `/api/drivers/drivers/`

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
  "drivers" : ["11157","12345","15822","16392","17253","23769","25897","29609","37547","41024","41179"]
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "The master account you inputed does not exist or you have no access right on that account" }`

* **Sample Call:**

 ```javascript
axios.get('/api/driver/drivers/')
 ```