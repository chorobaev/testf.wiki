## Attempt a test

  Starts a test and returns list of questions by test id.

* **URL:**

  `/attempt/{testId}`

* **Method:**

  `GET`
  
* **Headers:**

  * **Required:** `token: String` 

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** 
    ```
    {   
        attemptId: Long,
        test:Test::fields, 
        questions: [ Question, ... ] 
    }
    ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Test is not available" }` <br /> <br />
   
## Finishing an attempt

  Returns an attempt result by provided answer ids.

* **URL:**

  `/attempt/{attemptId}`

* **Method:**

  `POST`
  
* **Headers:**

  * **Required:** `token: String`

* **Date Params:**
  
  * **Required:** `answerIds: [ Long, ... ]`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** 
    ```
    {
        attemptId: Long,
        testId: Long,
        testTitle: String,
        totalQuestions: Integer,
        answerQuestions: Integer,
        totalScore: Integer,
        earnedScore: Integer,
        summary: String
    }
    ```
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Submitting not started test" }` <br /> <br />
  
## Getting a list of tests

  Returns a list of available test for the current user.

* **URL:**

  `/attempt/history`

* **Method:**

  `GET`

* **Headers:**

  * **Required:** `token: String` 
  
* **URL Params:**

  * **Optional:** 
  ```
  size: String // default is 20
  ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `[ Attempt, ... ]`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Something bad happened" }` <br /> <br />