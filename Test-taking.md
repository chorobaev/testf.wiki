## Taking a test

  Starts the test and returns list of questions by test id.

* **URL:**

  `/auth/tests/{testId}/start`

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
   
## Sending the test result

  Returns the test result by provide answer ids.

* **URL:**

  `/auth/tests/{testId}/finish`

* **Method:**

  `POST`
  
* **Headers:**

  * **Required:** `token: String`

* **Date Params:**
  
  * **Required:** `answerIds: [ Long, ... ]`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `Take`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Submitting not started test" }` <br /> <br />