# **EX. NO: 03 – DEVELOP A DJANGO-BASED CRUD APPLICATION**

**Date:** 13.12.2026

## **AIM**

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## **ALGORITHM**

1. Create a Django project and an application.
2. Define the Student model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## **PROGRAM**

### **1. admin.py**

```python
from django.contrib import admin
from .models import Student

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "email")
    search_fields = ("name", "email")
```

### **2. models.py**

```python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    def __str__(self):
        return self.name
```

## **OUTPUT**

**Student Management System (CRUD Interface)**
<img width="1592" height="637" alt="crud exp1" src="https://github.com/user-attachments/assets/d504ef93-264b-4e7c-b23a-e836a210ab22" />

## **RESULT**

Thus, the program for creating a Django-based CRUD application to manage student records using ORM has been executed successfully.
## **RESULT**

Thus, the program for creating a Django-based CRUD application to manage student records using ORM has been executed successfully.
