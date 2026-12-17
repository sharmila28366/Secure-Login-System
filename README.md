
# Secure Login System

## Project Description
A secure authentication web application developed using Python Flask and SQLite.

## Features
- User Registration
- User Login
- Secure Password Hashing
- SQL Injection Protection
- Input Validation
- Session Management
- Secure Logout

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS
- Werkzeug

## Installation

1. Clone the repository.
2. Install dependencies:

   pip install -r requirements.txt

3. Set a secret key:

   Set the SECRET_KEY environment variable.

4. Run the application:

   python app.py

5. Open your browser:

   http://127.0.0.1:5000

## Security
- Passwords are stored as secure hashes.
- SQL queries use parameterized statements.
- Login sessions protect dashboard access.
- Input validation is implemented.
