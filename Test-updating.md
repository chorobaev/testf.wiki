## Update a test by id

  Updates a specified test.

* **URL:**

  `/tests/{testId}`

* **Method:**

  `PUT`
  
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


## Update a question by id

  Updates a specified question.

* **URL:**

  `/tests/questions/{questionId}`

* **Method:**

  `PUT`
  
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
  
## Update an answer by id

  Updates a specified answer.

* **URL:**

  `/tests/questions/answers/{answerId}`

* **Method:**

  `PUT`
  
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