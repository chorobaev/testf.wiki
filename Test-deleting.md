## Delete a test by id

  Deletes a specified test.

* **URL:**

  `/tests/{testId}`

* **Method:**

  `DELETE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` <br /> <br />


## Delete a question by id

  Deletes a specified question.

* **URL:**

  `/tests/questions/{questionId}`

* **Method:**

  `DELETE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` <br /> <br />
  
## Delete an answer by id

  Deletes a specified answer.

* **URL:**

  `/tests/questions/answers/{answerId}`

* **Method:**

  `DELETE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` <br /> <br />