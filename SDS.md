# 1. Use Case: User Login to the System
**Actor:** User (Student, Faculty, Student Welfare)
**Scenario:**
1.Input user ID and password on the login page.
2.System verifies the credentials with the database.
3.If credentials are correct, the system grants access and logs the user in. If not, an error message is displayed.
**Exception:**
1.Required page not found.
2.No database connection.
**Precondition:**
1.User is on the login page of the website.
Post Condition:
•Successful: User successfully logs into the system.
•Unsuccessful: Error message "Invalid login credentials".
•Exception: Stay on the same page with error message if database or page is unavailable.
