## Update the test

  Updates the specified test.

* **URL:**

  `/auth/tests/{testId}`

* **Method:**

  `UPDATE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**
  
  * **Optional:** 
    ```
    title: String,
    type: String,
    slug: String, 
    summary: String, 
    published: Boolean,
    startsAt: Date,
    endsAt: Date,
    content: String
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` <br /> <br />


## Update the question

  Updates the specified question.

* **URL:**

  `/auth/tests/{testId}/questions/{questionId}`

* **Method:**

  `UPDATE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**

  * **Optional:** 
    ```
    type: String, // MULTIPLE_CHOSE || SINGLE_CHOSE
    level: Int, // From 1 to 10
    score: Int, // From 0 to 10
    content: String
    active: Boolean, // default is true
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` <br /> <br />
  
## Update the answer

  Updates the specified answer.

* **URL:**

  `/auth/tests/{testId}/questions/{questionId}/answers/{answerId}`

* **Method:**

  `UPDATE`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**

  * **Optional:** 
    ```
    correct: Boolean,
    content: String,
    active: Boolean, // default is true
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to update tests" }` OR 
  `{ "error": "More than one correct answer in a single chose" }` <br /> <br />