### Signup Endpoint (Email & Password)

#### Task:

Create a Node.js API endpoint that allows users to sign up by providing their email and password. The endpoint should validate inputs and store the new user in a PostgreSQL database.


#### Instructions:

1. **Create a Users table in NeonConsole, or use the existing table from the mock test:**

   - Ensure a users table exists with columns:
      - id – primary key, auto-increment
      - email – string
      - password – string (plain-text or hashed)
   - Insert some test data so endpoints can be tested

2. **Create a Signup Endpoint:**

   - Set up an Express server and create a POST /signup route.
   - Accept user data in the request body: email and password.
   - Validate that both fields are provided. If not, return a 400 error.
   - Optionally use bcrypt to hash the password before storing it in PostgreSQL.
   - Insert the new record into the users table.

3. **PostgreSQL Setup:**
   - Ensure PostgreSQL is set up
   - Use a package like pg to connect Node.js to PostgreSQL.


4. **Expected Interactions:**

   - Signup Request:
     - Client sends POST request to /signup with email and password.
     - Valid input, new record is added and return success message.
     - Missing fields, return 400 error.
     - Bonus: password is hashed before storage if implemented.

   - Example:
     `POST /signup`

     ```json
     {
        "email": "john@example.com",
        "password": "securePassword123"
     }
     ```

     Success response:
     ```json
     { "message": "User successfully registered" }
     ```

     Error response:
     ```json
     { "error": "Please provide email and password" }
     ```
     
5. **Testing the Endpoint:**

   - Use ThunderClient/ Postman or similar tools to send test requests.
   - Verify that new users are correctly added to PostgreSQL.
   - Ensure the users table exists and has proper structure before testing.

6. **Reference:**
   - Creating an Express application: https://expressjs.com/en/5x/api.html 
   
   - Express Routing: https://www.w3schools.com/nodejs/nodejs_express.asp#BasicRouting 
   
   - PostgreSQL with Node.js: Connection: https://neon.com/docs/guides/express (node-postgres)
   
   - PostgreSQL with Node.js: Query: https://marmelab.com/postgres-queries/pool.html 
   
   - PostgreSQL CREATE Table: https://www.w3schools.com/postgresql/postgresql_create_table.php
   
   - PostgreSQL SELECT: https://www.w3schools.com/postgresql/postgresql_select.php 
   
   - PostgreSQL INSERT: https://www.w3schools.com/postgresql/postgresql_insert_into.php 
