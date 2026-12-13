# Student Management CRUD (Django)

A beginner-friendly Django CRUD project for student records (Create, Read, Update, Delete).

## Run in VS Code

1. Open this folder in VS Code.
2. Open Terminal in the project folder.
3. Create and activate a virtual environment:

   **Windows**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

4. Install Django:
   ```bash
   pip install -r requirements.txt
   ```
5. Create the database tables:
   ```bash
   python manage.py migrate
   ```
6. Start the server:
   ```bash
   python manage.py runserver
   ```
7. Open http://127.0.0.1:8000/

## Features
- Add student name and email
- View all student records
- Edit an existing record
- Delete a record with confirmation
- SQLite database and Django admin support

To create an admin account, run `python manage.py createsuperuser`, then visit
http://127.0.0.1:8000/admin/.
