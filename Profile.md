## Get user profile
   
   Returns a bearer token if signing in succeeded.
   
   * **URL:**
   
     `/auth/users/{userId}`
   
   * **Method:**
   
     `GET`
   
   * **Success Response:**
   
     * **Code:** 200 <br />
     * **Content:** `User`
    
   * **Error Response:**
   
     * **Code:** 400 BAD REQUEST <br />
     * **Content:** `{ error: String }`
     * **Example:** `{ "error": "Blocked user" }` <br /> <br />