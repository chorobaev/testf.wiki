## Get user profile
   
   Returns a user information.
   
* **URL:**

  `/account`

* **Method:**

  `GET`
  
* **Headers:**
  
  * **Required:** `token: String`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `User`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Blocked user" }` <br /> <br />


## Update user information

  Updates a current user information.

* **URL:**

  `/account/update`

* **Method:**

  `PUT`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**
  
  * **Optional:** 
    ```
    firstName: String,
    middleName: String,
    lastName: String,
    host: Boolean,
    mobile: String
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update account" }` <br /> <br />