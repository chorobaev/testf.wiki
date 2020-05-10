## Get user profile
   
   Returns a user information.
   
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