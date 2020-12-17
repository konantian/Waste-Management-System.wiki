**List Owned Truck by driver id**
----
  List the owned truck by the given driver_id. If this driver does not own a truck, null will be returned.

* **URL**

  `/api/driver/trucks/<string:driver_id>`

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `id=[string]`

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
{ 
  "driver_id" : "17253",
  "truck_id" : "1HTMN"
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "This driver id does not exist" }`

* **Sample Call:**

 ```javascript
axios.get('/api/driver/trucks/17253')
 ```