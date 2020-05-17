## Getting a list of tests

  Returns a list of available test for the current user.

* **URL:**

  `/tests`

* **Method:**

  `GET`

* **Headers:**

  * **Required:** `token: String` 
  
* **URL Params:**

  * **Optional:** 
  ```
  size: String // default is 20
  userId: Long // returns tests of specific host
  ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `[ Test, ... ]`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Something bad happened" }` <br /> <br />
  
  
## Get a test by id

  Returns list of questions by test id. Only for host users for review.

* **URL:**

  `/tests/{testId}`

* **Method:**

  `GET`

* **Headers:**

  * **Required:** `token: String` 

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ test: Test, questions: [ Question, ... ] }`

* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Test is not available" }` <br /> <br />