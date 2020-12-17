**Create an entry for a driver**
----
  Create entries in the table service_fulfillments for upcoming days (which will act as a schedule so that drivers will be able to obtain the information about which tours they have to drive). The dispatcher must be able to first select a service agreement. Then, he or she should be given options to select a driver, truck, and a container to be dropped off and picked up 

* **URL**

  `/api/dispatcher/creatEntry/`

* **Method:**

  `POST`
  
*  **URL Params**

   None

* **Data Params**

    **Required:**
 
   `agreement=[string]`

   `driver_id=[string]`

   `truck_id=[string]`

   `cid_drop_off=[string]`

   `date_time=[string]`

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
    **Content:** `{ error : "The truck entered is not available,please enter again" }`

* **Sample Call:**

 ```javascript
axios.post('/api/dispatcher/createEntry/',
{
   agreement: "24",
   driver_id: "17253",
   truck_id: "1HTMN",
   cid_drop_off: "1FAFP5",
   date_time: "2020-12-25"
})
 ```