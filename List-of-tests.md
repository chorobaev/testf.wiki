## Getting a list of tests

  Returns a list of available test for the current user.

* **URL**

  /auth/test-list

* **Method:**

  `GET`

* **Headers**
  
  `token=[string]` 
  
* **URL Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `[ Test, ... ]`
 
* **Error Response:**

  * **Code:** 400 BAD REQUEST <br />
    **Content:** `{ error : "Something bad" } <br /> <br /> <br />

---

**Test format**
```json
{
  "title": 
}
```