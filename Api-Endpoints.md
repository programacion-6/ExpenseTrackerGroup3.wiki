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

# ExpenseController
**POST /expense/{userId} - Add Expense**  
**Description:** Adds a new expense for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* Request body containing the expense information (CreateExpense).  

**GET /expense/{userId} - Get User Expenses**  
**Description:** Retrieves expenses for a user based on month and category.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* month (DateTime) - Month for which to retrieve expenses.
* category (string) - Category of expenses to retrieve.  

**GET /expense/{userId}/all - Get User Expense By Id**  
**Description:** Retrieves all expenses for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.  

**PUT /expense/{userId} - Update Expense**  
**Description:** Updates an existing expense for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* Request body containing the updated expense information (CreateExpense).  

**DELETE /expense/{expenseId} - Delete Expense**  
**Description:** Deletes an expense.  
**Parameters:**  
* expenseId (GUID) - Unique identifier of the expense to delete.  

**GET /expense/{userId}/highest-category - Get Highest Expense Category**  
**Description:** Retrieves the category with the highest expense for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* category (string) - Category to consider.

**GET /expense/{userId}/most-expensive-month - Get Most Expensive Month**  
**Description:** Retrieves the month with the highest expenses for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* month (DateTime) - Month to consider.  

**GET /expense/{userId}/recurring - Check Recurring Expense**  
**Description:** Checks for recurring expenses for a user.  
**Parameters:**
* userId (GUID) - Unique identifier of the user.  

**GET /expense/{expenseId} - Get Expense by ID**  
**Description:** Retrieves a specific expense by its ID.  
**Parameters:**  
* expenseId (GUID) - Unique identifier of the expense.  

# BudgetController
**POST /budget/{userId} - Add Budget**  
**Description:** Adds a new budget for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* Request body containing the budget information (CreateBudget).  

**PUT /budget/{userId} - Update Budget**  
**Description: Updates an existing budget for a user.**  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* Request body containing the updated budget information (CreateBudget).  

**GET /budget/{id}/monthly - Get Monthly Budget**  
**Description:** Retrieves the monthly budget for a specific user and month.  
**Parameters:**  
* id (GUID) - Unique identifier of the user.
* month (DateTime) - Month for which to retrieve the budget.  

**GET /budget/{userId}/remaining - Get Budget Remaining**  
**Description: Retrieves the remaining budget for a user.**  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.  

# GoalController
**POST /goal/{userId} - Add Goal**  
**Description:** Adds a new financial goal for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.
* Request body containing the goal information (CreateGoal).  

** PUT /goal/{userId} - Update Goal**  
**Description:** Updates an existing financial goal for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.  
* Request body containing the updated goal information (CreateGoal).  

**GET /goal/{userId}/active - Get Active Goals**  
**Description:** Retrieves all active financial goals for a user.  
**Parameters:**  
* userId (GUID) - Unique identifier of the user.  

**GET /goal/{goalId}/progress - Get Goal Progress**  
**Description:** Retrieves the progress of a specific financial goal.  
**Parameters:**  
* goalId (GUID) - Unique identifier of the goal.  

**PUT /goal/{goalId}/progress - Update Goal Progress**  
**Description:** Updates the progress of a specific financial goal.  
**Parameters:**  
* goalId (GUID) - Unique identifier of the goal.
* amount (decimal) - Amount to update the goal progress.

