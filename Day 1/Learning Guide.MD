## **Welcome to Day 1: Project Setup & Core Architecture**

Today marks the beginning of your journey to building a **full-featured Learning Management System (LMS)** using **Django**. In Day 1, you will focus on setting up the initial project structure, creating core database models, and implementing basic user authentication. By the end of today, you’ll have a solid foundation to expand upon throughout the rest of the course.

### **What Will You Learn Today?**

1. **Setting Up the Django Project**

   * How to create a Django project and configure essential settings.
   * How to structure your project for scalability.

2. **Database Models and Relationships**

   * How to design future-proof database models (e.g., User, Course, Lesson, Enrollment).
   * How to create relationships between models and set up migrations.

3. **User Authentication**

   * How to customize Django's built-in user authentication to manage roles like `Student`, `Instructor`, and `Admin`.
   * How to secure routes and manage access control using decorators.

4. **Admin Interface Customization**

   * How to customize Django’s admin interface for easy management of users, courses, and enrollments.

5. **Version Control with Git**

   * How to set up Git for version control.
   * How to collaborate using GitHub and manage project versions.

---

### **Step-by-Step Guide**

---

#### **1. Setting Up the Django Project**

**What You Will Do:**

* Create a virtual environment for your Django project.
* Install Django and create a new project using the Django command-line tools.
* Initialize the project structure, and configure essential files.

**Steps:**

1. **Create a Virtual Environment:**

   * Open your terminal or command prompt and navigate to your desired project folder.
   * Create a virtual environment:

     ```bash
     python -m venv lms-env
     ```
   * Activate the virtual environment:

     * **Windows**:

       ```bash
       lms-env\Scripts\activate
       ```
     * **Mac/Linux**:

       ```bash
       source lms-env/bin/activate
       ```

2. **Install Django:**

   ```bash
   pip install django
   ```

3. **Create the Project:**

   ```bash
   django-admin startproject lms
   cd lms
   ```

4. **Create a Django App for the Core Functionality:**

   ```bash
   python manage.py startapp core
   ```

5. **Configure `settings.py`:**

   * Set the database to **SQLite** (default, can change later).
   * Set up **static** and **media file** directories.
   * Add `core` to the `INSTALLED_APPS` list in `settings.py`.

6. **Run the Development Server:**

   ```bash
   python manage.py runserver
   ```

   * Visit `http://127.0.0.1:8000/` to verify that your Django project is running.

---

#### **2. Designing Database Models**

**What You Will Do:**

* Create models for **User**, **Course**, **Lesson**, and **Enrollment**.
* Define relationships between these models.
* Run migrations to create database tables.

**Steps:**

1. **Design the User Model** (extend `AbstractUser`):

   In the `core/models.py` file, extend the Django `User` model to include roles for **Student**, **Instructor**, and **Admin**:

   ```python
   from django.contrib.auth.models import AbstractUser
   from django.db import models

   class User(AbstractUser):
       is_instructor = models.BooleanField(default=False)
       profile_picture = models.ImageField(upload_to='profile_pics/', null=True, blank=True)
   ```

2. **Design the Course Model:**

   ```python
   class Course(models.Model):
       title = models.CharField(max_length=100)
       description = models.TextField()
       instructor = models.ForeignKey(User, on_delete=models.CASCADE)
       price = models.DecimalField(max_digits=6, decimal_places=2)
       category = models.CharField(max_length=50)
       thumbnail = models.ImageField(upload_to='course_thumbnails/')
       is_active = models.BooleanField(default=True)
       created_at = models.DateTimeField(auto_now_add=True)
       updated_at = models.DateTimeField(auto_now=True)
   ```

3. **Design the Lesson Model:**

   ```python
   class Lesson(models.Model):
       title = models.CharField(max_length=100)
       content = models.TextField()
       video_url = models.URLField()
       course = models.ForeignKey(Course, related_name='lessons', on_delete=models.CASCADE)
   ```

4. **Design the Enrollment Model:**

   ```python
   class Enrollment(models.Model):
       user = models.ForeignKey(User, on_delete=models.CASCADE)
       course = models.ForeignKey(Course, on_delete=models.CASCADE)
       date_enrolled = models.DateTimeField(auto_now_add=True)
       status = models.CharField(max_length=10, choices=[('active', 'Active'), ('completed', 'Completed')])
   ```

5. **Run Migrations:**

   * Create migration files and apply them:

     ```bash
     python manage.py makemigrations
     python manage.py migrate
     ```

---

#### **3. Implementing User Authentication**

**What You Will Do:**

* Customize user authentication to manage different roles.
* Implement basic user registration and login views.

**Steps:**

1. **Create Registration and Login Views:**

   In `core/views.py`:

   ```python
   from django.shortcuts import render, redirect
   from django.contrib.auth.forms import UserCreationForm
   from django.contrib.auth import login, authenticate

   def register(request):
       if request.method == 'POST':
           form = UserCreationForm(request.POST)
           if form.is_valid():
               user = form.save()
               login(request, user)
               return redirect('home')
       else:
           form = UserCreationForm()
       return render(request, 'register.html', {'form': form})

   def login_user(request):
       # Add login logic here (use Django's built-in login)
       pass
   ```

2. **Create Registration Template (`register.html`)**:

   ```html
   <form method="post">
       {% csrf_token %}
       {{ form.as_p }}
       <button type="submit">Register</button>
   </form>
   ```

3. **Role-based Access Control:**

   Use Django decorators to restrict views based on user roles:

   ```python
   from django.contrib.auth.decorators import user_passes_test

   def is_instructor(user):
       return user.is_instructor

   @user_passes_test(is_instructor)
   def instructor_dashboard(request):
       # Instructor dashboard logic
       pass
   ```

---

#### **4. Customizing the Admin Interface**

**What You Will Do:**

* Customize the **Django admin** interface to make it easier to manage users, courses, and enrollments.

**Steps:**

1. **Customize Admin for Courses and Enrollments:**

   In `core/admin.py`:

   ```python
   from django.contrib import admin
   from .models import User, Course, Lesson, Enrollment

   admin.site.register(User)
   admin.site.register(Course)
   admin.site.register(Lesson)
   admin.site.register(Enrollment)
   ```

2. **Admin Customization for User Roles**:

   * Optionally, add filters to the admin interface to make it easier for the admin to filter users by roles.

---

#### **5. Version Control with Git**

**What You Will Do:**

* Set up Git for version control and push the project to GitHub.

**Steps:**

1. **Initialize Git:**

   * In your project folder:

     ```bash
     git init
     ```

2. **Create `.gitignore` File:**

   * Exclude unnecessary files from Git (e.g., virtual environment, database files).
   * Example `.gitignore`:

     ```
     __pycache__/
     *.pyc
     lms-env/
     db.sqlite3
     ```

3. **Commit Your Changes:**

   ```bash
   git add .
   git commit -m "Initial project setup with models and user authentication"
   ```

4. **Push to GitHub:**

   * Create a new repository on GitHub.
   * Push your local changes:

     ```bash
     git remote add origin https://github.com/yourusername/lms.git
     git push -u origin master
     ```

---

### **Key Takeaways from Today**:

* You now have a functioning **Django project** with basic user authentication and database models.
* You’ve set up **Git version control**, which will allow you to manage the project’s progress.
* You’ve laid the groundwork for future features, such as course creation, enrollment, and progress tracking.

---

### **Looking Ahead**:

In Day 2, we will dive into building the **course management system** where instructors will be able to create and manage courses, and students will be able to enroll.

---
