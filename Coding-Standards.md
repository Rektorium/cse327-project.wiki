# Coding Standards for Club Event Management System

## 1. Naming Conventions:

### 1.1 Variable Names:

• General Variables: 

Use lowercase letters with words separated by underscores (lower_case_with_underscores).

Example:

•event_name

•event_date

•club_id

•Boolean Variables: For boolean variables, use is, has, or have as prefixes to indicate state, unless the variable name makes it obvious.

Example:

•is_event_approved = True

•has_event_ended = False

### 1.2 Constants Names:

•Constants should be written in ALL CAPS with underscores separating words.

•Constants are typically defined at the module level and should not change during the program’s execution.

Example:

•MAX_EVENT_CAPACITY

•DEFAULT_EVENT_VENUE

•ADMIN_ROLE

### 1.3 Method Names:

•Method names should be written in lowercase with words separated by underscores.

•Method names should describe the action that the method performs.

Example:

•def create_event()

•def update_event_status()

•def get_user_data()

### 1.4 Package and Module Names:

•Package or module names should be lowercase, and for multiple words, use underscores (_).

•Keep the names concise yet descriptive.

Example:

•	event_management

•	user_authentication

•	database_connection

### 1.5 Class Names:

•	Class names should use Pascal Case, i.e., capitalize the first letter of each word without underscores.

Example:

•	class EventManager

•	class Club

•	class UserAuthentication

### 1.6 Exception Names:

•	Exception class names should follow Pascal Case convention and should end with the suffix Error.

Example:

•	class DatabaseConnectionError

•	class EventNotFoundError

•	class InvalidUserCredentialsError

2. Indentation:

•	Use 4 spaces per indentation level.

•	Do not mix tabs and spaces for indentation.

Example:

python

Copy code

if user_is_authenticated:
    
   create_event()

## 3. Line Length:

•	Limit all lines to 79 characters. For long lines of code or comments, break them into multiple lines, ensuring that no line exceeds the limit.

Example:

python

Copy code

event_details = fetch_event_details_from_database(event_id, club_id)

4. Function and Method Documentation:

•	All methods and functions should have docstrings that describe their purpose, parameters, and return values. This is important for clarity and maintainability.

Example:

python

Copy code

def create_event(event_name, event_date, event_venue):
    """
    Creates a new event in the system.

    Parameters:
    
    event_name (str): The name of the event.
    
    event_date (str): The date of the event.
    
    event_venue (str): The venue of the event.

    Returns:
    
    bool: Returns True if event creation is successful, False otherwise.
    """
    pass

## 5. Comments:

•	Use comments sparingly, only when the code is not self-explanatory.

•	Comments should explain why something is done, not what is done (which should be clear from the code itself).

•	Inline comments should be avoided unless necessary, and multi-line comments should be used to describe complex blocks of code.

Example:

python

Copy code

# Check if the event date is in the future

if event_date > current_date:
    
    # Proceed with event creation
    
    pass

## 6. Imports:

**•	Imports should be on separate lines, and follow the order of:**

1.	Standard library imports (e.g., os, datetime)

2.	Third-party imports (e.g., flask, pyodbc)

3.	Application-specific imports (e.g., event_management, user_authentication)

Example:

python

Copy code

import os

import datetime

import pyodbc

from flask import Flask, render_template

from event_management import EventManager

## 7. Database Handling:

•	Connection Handling: Always ensure that database connections are properly opened and closed.

•	Use context managers (with statement) whenever possible to automatically handle closing the connection.

Example:

python

Copy code

with pyodbc.connect(connection_string) as cnxn:

    cursor = cnxn.cursor()

    cursor.execute("SELECT * FROM Events")

•	SQL Queries: Ensure that SQL queries are written in a safe and clean manner, avoiding SQL injection.

Example:

python

Copy code

cursor.execute("SELECT * FROM Events WHERE Event_ID = ?", (event_id,))

## 8. Error Handling:

•	Use try-except blocks for error handling, and always log or provide meaningful error messages.

•	Raise custom exceptions when needed, following the convention for exception names.

Example:

python

Copy code

try:

    event_details = fetch_event_details(event_id)

except DatabaseConnectionError as e:

    print(f"Database error occurred: {str(e)}")

    # Handle the exception accordingly
## **9. Database Models:**

•	If using an ORM (e.g., SQLAlchemy), model class names should be singular (e.g., Event, Club).

•	The table names in the database should be plural (e.g., events, clubs).

**Example:**

python

Copy code

class Event(db.Model):

    __tablename__ = 'events'

    id = db.Column(db.Integer, primary_key=True)

    name = db.Column(db.String(100), nullable=False)

    date = db.Column(db.Date, nullable=False)


## 10. Security Practices:

•	Always hash passwords before storing them in the database (use libraries like bcrypt or hashlib).

•	Never log sensitive data such as passwords, credit card numbers, or personal user details.

Example:

python

Copy code

import bcrypt

password = "user_password"

hashed_password = bcrypt.hashpw(password.encode('utf-8'), bcrypt.gensalt())

## 11. Testing:

•Ensure that unit tests are written for important components of the application, including the database interaction, event creation logic, and user login.

•Test method names should be prefixed with test_ to make it clear that they are test cases.

Example:

python

Copy code

def test_create_event():
    
    # Test case to verify event creation
    
    assert create_event("Test Event", "2024-12-01", "Test Venue") == True

## 12. Version Control:

•	Use Git for version control.

•	Always provide meaningful commit messages that describe the changes made in each commit.

•	Good commit message: "Added validation for event date in event creation process."

•	Bad commit message: "Fixed stuff.
