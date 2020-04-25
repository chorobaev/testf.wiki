**Sign In via _username_ and _password_**
----
  Returns a bearer token if signing in succeeded.

* **URL**

  /auth/signin

* **Method:**

  `POST`
  
* **URL Params**

  None

* **Data Params**

  **Required:**

  `username=[string]` <br />
  `password=[string]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ username : "user", token : "BEARER_TOKEN" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Invalid username/password supplied" } <br /> <br /> <br />

**Sign Up**
----
  Signs up and returns a bearer token if signing in succeeded.

* **URL**

  /auth/signup

* **Method:**

  `POST`
  
* **URL Params**

  None

* **Data Params**

  **Required:**

  `username=[string]` <br />
  `password=[string]` <br />
  `firstname=[string]` <br />
  `lastname=[string]` <br />

  **Optional:**

  `email=[string]` <br />

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ username : "user", token : "BEARER_TOKEN" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "username already exists" }`

  OR

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "<FIELD> is not provided" }`