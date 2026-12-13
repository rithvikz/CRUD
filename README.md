Ex03 Ex 03 - CRUD Web Application Development Using Django

Date:13.12.2026
AIM:
To develop a simple CRUD (Create, Read, Update, and Delete) web application using Django and HTML to manage student records.

DESIGN STEPS:
Step 1:
Clone the repository from GitHub.

Step 2:
Create Django Admin project.

Step 3:
Create a New App under the Django Admin project.

Step 4:
Add the Bootstrap CDN link inside the <head> section.

Step 5:
Insert a table element with Bootstrap table classes.

Step 6:
Construct the complete table.

Step 7:
Add a header/footer displaying copyright information.

Step 8:
Publish the website in the LocalHost.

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
OUTPUT
<img width="1612" height="701" alt="crud exp1" src="https://github.com/user-attachments/assets/d9a387d1-fb5c-4ea5-92dc-749d369fa463" />


RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully

