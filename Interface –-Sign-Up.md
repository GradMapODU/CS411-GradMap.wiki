## Interface – Sign-Up
 
**Authors:** Ivan Gunn
 
This page describes the registration page for new users of GradMap.
 
**Page Elements:**
- First name field
- Last name field
- Username field
- Password field
- Confirm password field
- Role selection 
- Register button
- Return to Login button

**Behavior:**
The system verifies that the requested username is unique , hashes and salts the password using a modern algorithm such as bcrypt or Argon2id before storing it, and creates a role-specific profile in the database (FR-8). On success a confirmation message is displayed and the user is redirected to the Login page. On failure an appropriate inline error message is shown.
 
**Navigation:**
Accessed through the Create Account button on the Login page.

<img width="1074" height="456" alt="RegisterPage" src="https://github.com/user-attachments/assets/4376fb72-ee81-4dae-b214-c6b095b9673c" />
