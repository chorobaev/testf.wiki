## Getting a list of tests

  Returns a list of available test for the current user.

* **URL**

  /auth/tests

* **Method:**

  `GET`

* **Headers:**
  
  `token=[string]` 
  
* **URL Params:**

  `len=[int] // default is 20`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[ Test, ... ]`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ "error": "Something bad happened" } <br /> <br /> <br />

---

**Test:**
```
{
  "id": [long],
  "hostId": [long],
  "title": [string],
  "summary": [string],
  "type": [int],
  "score": [int],
  "published": [bool],
  "createdAt": [date],
  "updatedAt": [date],
  "publishedAt": [date],
  "startsAt": [date],
  "endsAt": [date],
  "content": [string]
}
```