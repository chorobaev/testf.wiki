## Taking a test

  Returns list of questions by test id.

* **URL:**

  `/auth/tests/{testId}`

* **Method:**

  `GET`
  
* **Headers:**

  `token=[string]`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `{ test: { Test... }, "questions": [ Question, ... ]}`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ "error": "Something bad happened" }` <br /> <br /> <br />

## Sending a test result

  Returns a test result by provide answer ids.

* **URL:**

  `/auth/tests/{testId}/finish`

* **Method:**

  `POST`
  
* **Headers:**

  `token=[string]`

* **Date Params:**
  
  * **Required:**
    `answerIds=[long list]`

* **Success Response:**

  * **Code:** 200 <br />
  * **Content:** `Take`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
  * **Content:** `{ "error": "Something bad happened" }` <br /> <br /> <br />


## Models

**Test:**
```
{
  id=[long],
  hostId=[long],
  title=[string],
  summary=[string],
  type=[int],
  score=[int],
  published=[bool],
  createdAt=[date],
  updatedAt=date],
  publishedAt=[date],
  startsAt=[date],
  endsAt=[date],
  content=[string]
}
```

**Question:**
```
{
  id=[long],
  testId=[long],
  type=[string], // MULTIPLE_CHOSE || SINGLE_CHOSE
  active=[bool],
  level=[int],
  score=[int],
  createdAt=[date],
  updatedAt=[date],
  content=[string],
  answers=[Answer lsit]
}
```

**Answer:**
```
{
  id=[long],
  testId=[long],
  questionId=[long],
  active=[bool],
  createdAt=[date],
  updatedAt=[date],
  content=[text]
}
```

**Take:**
```
{
  id=[long],
  userId=[long],
  testId=[long],
  status=[int], // 1: enrolled, 2: started, 3: paused, 4: finished, 5: declared
  score=[int],
  published=[bool],
  createdAt=[date],
  updatedAt=[date],
  startedAt=[date],
  finishedAt=[date],
  content=[string]
}
```