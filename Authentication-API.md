## Sign in via email & password

  Returns a bearer token if signing in succeeded.

* **URL:**

  `/auth/signin`

* **Method:**

  `POST`

* **Data Params**

  * **Required:** `username: String, password: String`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ username: String, token: String}`
  * **Example:** 
      ```json
      { 
        "username": "user", 
        "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyIiwicm9sZXMiOlsiUk9MRV9VU0VSIl0sImlhdCI6MTU4NzgwNTc4OCwiZXhwIjoxNTg3ODA5Mzg4fQ.-Ks9bIBQKdTWZkeDO6-OiRueIgk8WFRXQGveZSAqLCk"
      }
      ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Invalid username/password supplied" }` <br /> <br />

## Sign Up

  Signs up and returns a bearer token if signing in succeeded.

* **URL:**

  `/auth/signup`

* **Method:**

  `POST`
  
* **Data Params:**

  * **Required:** 
    ```
    username: String, 
    password: String, 
    firstName: String
    ```
  
  * **Optional:**
    ```
    middleName: String,
    lastName: String,
    host: Boolean,
    mobile: String
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ username: String, token: String }`
  * **Example:** `{ "username": "user", "token": "BEARER_TOKEN" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "username already exists" }` OR 
  `{ "error": "<FIELD> is not provided" }`