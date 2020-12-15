**List Customer Information**
----
  List all the information associated with this customer, followed by the list of all the individual service agreements under for this customer, ordered by service_no. 

* **URL**

  `/api/accountManager/listInformation/`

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
    "account_no": 88888888,
    "account_mgr": 11111,
    "customer_name": "Ponny Ma",
    "contact_info": "(123)456-789",
    "customer_type": "Commericial",
    "start_date": "2020-01-01",
    "end_date": "2020-12-31",
    "total_amount": 123.45,
    "service_agreements": [{
          "service_no": 10,
          "master_account": 88888888,
          "location": "Shenzhen",
          "waste_type": "metal",
          "pick_up_schedule": "every Thursday",
          "local_contact": "(123)456-789",
          "internal_cost": 45.67,
          "price": 59.99
     }]
}
```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "The master account you inputed does not exist or you have no access right on that account" }`

* **Sample Call:**

 ```javascript
axios.get('/api/accountManager/listInformation/',
{
   "pid" : "11111",
   "account" : "88888888"
})
 ```