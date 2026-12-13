EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
Date: 13.12.2026
AIM
To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

ALGORITHM
Create a Django project and an application.
Define the Student model with the required fields (Name and Email).
Run migrations to create the database table.
Configure URL routing for Home, Add, Update, and Delete operations.
Create the home() view to retrieve and display all student records.
Create the add() view to insert a new student record into the database.
Create the update() view to modify an existing student record using its ID.
Create the delete() view to remove a student record using its ID.
Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
Run the Django development server and perform all CRUD operations through the web browser.


PROGRAM :

admin.py
from django.contrib import admin
from .models import Student

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ("id", "name", "email")
    search_fields = ("name", "email")

models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    def __str__(self):
        return self.name

OUTPUT:
Student Management System (CRUD Interface)

<img width="1592" height="637" alt="crud exp1" src="https://github.com/user-attachments/assets/c0970186-ab01-47cb-8dfa-cc42c1f6bc42" />

RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully

