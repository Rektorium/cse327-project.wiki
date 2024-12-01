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

**Post Condition:**

•Successful: User successfully logs into the system.

•Unsuccessful: Error message "Invalid login credentials".

•Exception: Stay on the same page with error message if database or page is unavailable.

# 2. Use Case: View Club Events
**Actor:** User

**Scenario:**

1.User navigates to the event page to see the list of upcoming events organized by clubs.

2.User can filter events by type, date, or club.

**Exception:**

1.Some events might be missing due to database errors or connectivity issues.

**Precondition:**

1.User must be logged into the system.

**Post Condition:**

•Successful: User can view all available events in the system.

•Unsuccessful: Shows an error message if no events are found.

•Exception: System displays a message like "No events available at the moment."

# 3. Use Case: Manage Event Registration

**Actor:** 

User (Student, Faculty)

**Scenario:**

1.User selects an event they are interested in attending.

2.User registers for the event.

3.Event registration is added to the database.

**Exception:**

1.Registration not successful due to event capacity or system errors.

2.Showing incorrect details of the event during registration.

**Precondition:**

1.User must be logged into the system and on the event registration page.

**Post Condition:**

•Successful: Event registration is successfully added.

•Unsuccessful: Registration fails, error message displayed.

•Exception: System remains on the same page with a message like "Please try again."

# 4. Use Case: Admin View Events and Approve

**Actor:**

Admin (Faculty, Event Coordinator)

**Scenario:**

1.Admin reviews event submissions.

2.Admin approves or denies events based on the event details (e.g., event budget, timings, venue).

3.Admin can change the event status to "Approved" or "Denied."

**Exception:**

1.Event submission form not available.

2.No database connection.

**Precondition:**

1.Admin must be logged into the system with appropriate permissions.

**Post Condition:**

•Successful: Event status is updated and reflected in the user interface.

•Unsuccessful: Failure to update event status due to system issues.

•Exception: Admin remains on the same page if there is an issue with the database or connectivity.

# 5. Use Case: Manage Club Information

**Actor: **

Admin

**Scenario:**

1.Admin can view, add, update, or delete clubs.

2.Admin can also update club-related information like club details, activities, faculty coordinator, etc.

**Exception:**

1.Club details page not found.

2.Not connected to the database.

**Precondition:**

1.Admin must be logged in and have the necessary permissions.

**Post Condition:**

•Successful: Club information is updated or added successfully.

•Unsuccessful: Error message like "Unable to add/update club."

•Exception: Admin stays on the same page if there is a problem with the database or page loading.

# 6. Use Case: Create a New Event

**Actor:** 

Admin

**Scenario:**

1.Admin adds a new event, providing details such as event name, description, date, time, venue, budget, etc.

2.Admin receives confirmation that the event has been successfully added.

**Exception:**

1.Event submission page not available.

2.Database connection failure.

**Precondition:**

1.Admin must be logged into the system as an administrator.

**Post Condition:**

•Successful: Event is successfully added to the system.

•Unsuccessful: Error message like "Failed to add event."

•Exception: Admin stays on the event creation page if there’s an issue with the database.

# 7. Use Case: Edit Event Details
**Actor:** 

Admin

**Scenario:**

1.Admin can edit event details like venue, timing, or budget.

2.Admin receives confirmation that the event details have been updated.

**Exception:**

1.Edit page not found.

2.Event details not updating correctly in the database.

**Precondition:**

1.Admin is logged in as an administrator and has the necessary permissions to edit events.

**Post Condition:**

•Successful: Event details are updated successfully.
•Unsuccessful: Error message displayed if editing fails.
•Exception: Admin stays on the same page if there’s an issue updating the event.

**8. Use Case: Delete Event**
**Actor:** 
Admin

**Scenario:**

1.Admin selects an event to delete.

2.Admin receives confirmation that the event has been successfully deleted.

**Exception:**
1.Event deletion page not found.

2.Failure to delete event from the database.

**Precondition:**

1.Admin is logged in and has sufficient permissions to delete events.

**Post Condition:**

•Successful: Event is deleted from the system.

•Unsuccessful: Error message displayed, "Failed to delete event."

•Exception: Admin stays on the same page if the deletion fails.

# 9. Use Case: View Past Events
**Actor:** User (Student, Faculty)

**Scenario:**

1.User can view past events after the event date has passed.

2.System automatically moves events to the "Past" section based on the event date.

**Exception:**

1.Past events are not correctly displayed.

2.No database connection.

**Precondition:**

1.User is logged in and navigates to the past events page.

**Post Condition:**

•Successful: Past events are correctly displayed.

•Unsuccessful: Error message "No past events available."

•Exception: System shows an error and stays on the same page.

# 10. Use Case: Manage User Information (Admin)
**Actor:** Admin

**Scenario:**

1.Admin manages users (students, faculty members, and student welfare members).

2.Admin can view, add, update, or delete user accounts.

**Exception:**

1.User management page not found.

2.Issues with database connectivity.

**Precondition:**
1.Admin is logged in as an administrator.

**Post Condition:**

•Successful: User information is successfully updated or added.
•Unsuccessful: Error message displayed when the operation fails.
•Exception: Admin stays on the user management page if an error occurs.

# 11. Use Case: Event Approval Workflow

**Actor:** Admin

**Scenario:**

1.Admin reviews event submissions and sets the status to "Approved" or "Denied."

2.If approved, events are displayed on the user interface as upcoming events.

**Exception:**

1.Event submission page not found.

2.Unable to update event status in the database.

**Precondition:**

1.Admin is logged in with appropriate permissions.

**Post Condition:**

•Successful: Event status updated to "Approved" or "Denied."

•Unsuccessful: Error message "Failed to approve event."

•Exception: Admin remains on the same page in case of system failure.

# 12. Use Case: Event Status Management (Admin)
**Actor:** Admin

**Scenario:**

1.Admin can change the event status to "Pending," "Approved," or "Past."

**Exception:**

1.Event status cannot be updated.

2.Database connection issue.

**Precondition:**

1.Admin is logged in as an administrator.

**Post Condition:**

•Successful: Event status is updated correctly.

•Unsuccessful: "Event status update failed."

•Exception: Admin remains on the current page if there is an error.



