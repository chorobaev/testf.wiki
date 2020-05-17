## Create a new test

  Creates a test hosted on the user.

* **URL:**

  `/tests`

* **Method:**

  `PUT`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**

  * **Required:** 
    ```
    title: String, 
    type: String
    ```
  
  * **Optional:** 
    ```
    slug: String, 
    summary: String, 
    published: Boolean, // default is true
    startsAt: Date, // default is a current date
    endsAt: Date,  // default is 10 years later
    content: String
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to add tests" }` <br /> <br />


## Add new questions to the test

  Adds new questions to the specified test.

* **URL:**

  `/tests/{testId}/questions`

* **Method:**

  `PUT`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**

  * **Required:** 
    ```
    [
        {
            type: String, // MULTIPLE_CHOSE || SINGLE_CHOSE
            level: Int, // From 1 to 10
            score: Int, // From 0 to 10
            content: String
        },
        ...
    ]
    ```
  
  * **Optional:** 
    ```
    active: Boolean, // default is true
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to add tests" }` <br /> <br />
  
## Add new answers to a question

  Adds new answers to a specified question.

* **URL:**

  `/tests/questions/{questionId}/answers`

* **Method:**

  `PUT`
  
* **Headers:**

  * **Required:** `token: String` 

* **Data Params**

  * **Required:** 
    ```
    [
        {
            correct: Boolean,
            content: String
        },
        ...
    ]
    ```
  
  * **Optional:** 
    ```
    active: Boolean, // default is true
    ```

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ message: String }`
  * **Example:** `{ "message": "Success" }`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ error: String }`
  * **Example:** `{ "error": "Unauthorized to add tests" }` <br /> <br />