## Getting a list of tests

  Returns a list of available test for the current user.

* **URL:**

  `/auth/tests`

* **Method:**

  `GET`

* **Headers:**

  * **Required:** `token: String` 
  
* **URL Params:**

  * **Optional:** `len: String // default is 20`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `[ Test, ... ]`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Something bad happened" }` <br /> <br />
  
  
## Get the test

  Returns list of questions by test id. Only for host users.

* **URL:**

  `/auth/tests/{testId}`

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