**List Tour Information**
----
  For a given date range, list all the tours that they have been assigned to. The information about a tour consists of the following:

  The location where to exchange containers. The local contact information for the service agreement. The waste_type involved in the service agreement. The container ID of the container to be dropped off. The container ID of the container to be picked up. 

* **URL**

  `/api/driver/listTour/`

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `pid=[string]`

   `start_date=[string]`

   `end_date=[string]`

* **Data Params**

    None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```json
[
    {
        "key": "13",
        "location": "Hanover Court",
        "local_contact": "(663) 847-0513",
        "waste_type": "Hazardous Waste",
        "cid_pick_up": "0000",
        "cid_drop_off": "3GTP1T"
    },
    {
        "key": "19",
        "location": "Hickory Street",
        "local_contact": "(209) 164-7895",
        "waste_type": "Metal",
        "cid_pick_up": "1M2P27",
        "cid_drop_off": "4CDR5B"
    },
    {
        "key": "20",
        "location": "Essex Court",
        "local_contact": "(947) 900-1946",
        "waste_type": "Construction Waste",
        "cid_pick_up": "WAUGGA",
        "cid_drop_off": "JM1NA3"
    }
]
```
 
* **Error Response:**

  None

* **Sample Call:**

 ```javascript
axios.get('/api/driver/listTour/',
{
   "pid" : "17253",
   "start_date" : "2005-10-01",
   "end_date" : "2020-10-01"
})
 ```