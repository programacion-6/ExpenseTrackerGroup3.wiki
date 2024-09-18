# UserController
**GET /user/{userId}/profile - Get Profile**

Description: Retrieves the profile of a user based on the userId.

Parameters:

* userId (GUID) - Unique identifier of the user.

**PUT /user/{userId}/profile - Update Profile**

Description: Updates the user’s profile information.

Parameters:

* userId (GUID) - Unique identifier of the user.

* Request body containing the user information.

# AuthController
**POST /auth/register - Register User**

Description: Registers a new user

**POST /auth/login - Login User**

Description: Authenticates the user and returns a session token.

Parameters:

* email (string) - User’s email.

* password (string) - User’s password.

**POST /auth/request-password-reset - Request Password Reset**

Description: Sends an email to request password reset.

Parameters:

* email (string) - Registered email address.

**POST /auth/reset-password - Password Reset**

Description: Resets the user’s password.

Parameters:

* token (string) - Password reset token from email.

* newPassword (string) - New password.

# IncomeController

**POST /income/{userId} - Add Income**

Description: Adds a new income entry for a user.

Parameters:

* userId (GUID) - Unique identifier of the user.

* Request body containing income information.

**GET /income/{userId} - Get User Income By ID**

Description: Retrieves all income entries for a user based on the userId.

Parameters:

* userId (GUID) - Unique identifier of the user.

**GET /income/{userId}/monthly - Get Monthly Income**

Description: Retrieves the user’s income for a specific month.

Parameters:

* userId (GUID) - Unique identifier of the user.

* month (DateTime) - The month and year for filtering income.

**PUT /income/{userId} - Update Income**

Description: Updates an income entry.

Parameters:

* userId (GUID) - Unique identifier of the user.

* Request body containing updated income information.
