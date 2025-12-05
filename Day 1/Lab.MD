### **Day 1: Lab**

---

#### **Objective:**

The goal of this lab is for learners to apply what they've learned in Day 1's sessions. They will set up a Django project, configure models for user authentication, courses, lessons, and enrollments, and customize the Django admin interface to manage these models.

By the end of this lab, learners should have a working Django application with basic user authentication, models for courses and lessons, and an admin interface for managing the content.

---

### **Pre-Lab Setup**

Ensure that learners have the following installed before starting the lab:

* Python 3.x
* Django (latest version)
* Git (to manage version control)
* A code editor (VSCode, PyCharm, etc.)
* A GitHub account (for version control and collaboration)

If not all students have the environment set up, spend the first 10 minutes guiding them through setting up Python, Django, and Git.

---

### **Lab Exercise: Building the Core LMS Features**

---

#### **1. Set up the Django Project**

**Objective:** Create a new Django project and application for the LMS.

**Instructions:**

1. **Create a Virtual Environment:**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
   ```

2. **Install Django:**

   ```bash
   pip install django
   ```

3. **Create a Django Project:**

   ```bash
   django-admin startproject lms
   cd lms
   ```

4. **Create an App for the LMS:**

   ```bash
   python manage.py startapp core
   ```

5. **Start the Development Server:**

   ```bash
   python manage.py runserver
   ```

   Verify that the project is working by navigating to `http://127.0.0.1:8000` in a web browser.

---

#### **2. Database Models and Migrations**

**Objective:** Define the models for users, courses, lessons, and enrollments.

**Instructions:**

1. **Edit the `models.py` file inside the `core` app** to define the following models:

   * **User Model:** Extend the built-in `User` model to include a `is_instructor` field.

     ```python
     from django.contrib.auth.models import AbstractUser
     from django.db import models

     class User(AbstractUser):
         is_instructor = models.BooleanField(default=False)
         profile_picture = models.ImageField(upload_to='profiles/', null=True, blank=True)
     ```

   * **Course Model:** Define a `Course` model to represent a course in the LMS.

     ```python
     class Course(models.Model):
         title = models.CharField(max_length=200)
         description = models.TextField()
         instructor = models.ForeignKey(User, on_delete=models.CASCADE, related_name='courses')
         price = models.DecimalField(max_digits=10, decimal_places=2)
         category = models.CharField(max_length=100)
         thumbnail = models.ImageField(upload_to='course_thumbnails/')
         is_active = models.BooleanField(default=True)
         created_at = models.DateTimeField(auto_now_add=True)
         updated_at = models.DateTimeField(auto_now=True)

         def __str__(self):
             return self.title
     ```

   * **Lesson Model:** Define a `Lesson` model to represent lessons inside a course.

     ```python
     class Lesson(models.Model):
         title = models.CharField(max_length=200)
         content = models.TextField()
         video_url = models.URLField(null=True, blank=True)
         course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')

         def __str__(self):
             return self.title
     ```

   * **Enrollment Model:** Define an `Enrollment` model to represent a student's enrollment in a course.

     ```python
     class Enrollment(models.Model):
         user = models.ForeignKey(User, on_delete=models.CASCADE)
         course = models.ForeignKey(Course, on_delete=models.CASCADE)
         date_enrolled = models.DateTimeField(auto_now_add=True)
         status = models.CharField(max_length=20, choices=[('active', 'Active'), ('completed', 'Completed')], default='active')

         def __str__(self):
             return f"{self.user.username} enrolled in {self.course.title}"
     ```

2. **Apply Migrations:**

   * Make migrations for the models you just created:

     ```bash
     python manage.py makemigrations
     ```

   * Apply migrations to the database:

     ```bash
     python manage.py migrate
     ```

---

#### **3. User Authentication & Admin Interface**

**Objective:** Set up user authentication and register models with the Django admin interface.

**Instructions:**

1. **Create User Registration and Login Views:**

   * Create a view to handle user registration. In the `views.py` file of the `core` app, add:

     ```python
     from django.shortcuts import render, redirect
     from django.contrib.auth.forms import UserCreationForm

     def register(request):
         if request.method == "POST":
             form = UserCreationForm(request.POST)
             if form.is_valid():
                 form.save()
                 return redirect('login')
         else:
             form = UserCreationForm()
         return render(request, 'core/register.html', {'form': form})
     ```

   * Create a view for user login using Django's built-in authentication views. In `urls.py`, link the registration and login URLs.

2. **Customize the Admin Interface:**

   * In the `admin.py` file of the `core` app, register your models to make them accessible in the Django admin interface:

     ```python
     from django.contrib import admin
     from .models import User, Course, Lesson, Enrollment

     admin.site.register(User)
     admin.site.register(Course)
     admin.site.register(Lesson)
     admin.site.register(Enrollment)
     ```

   * Once registered, you can access the admin interface by running the Django server (`python manage.py runserver`) and navigating to `http://127.0.0.1:8000/admin`. Use the Django admin login to manage courses and enrollments.

---

#### **4. Version Control with Git**

**Objective:** Ensure that learners are regularly committing their changes to Git.

**Instructions:**

1. **Initialize Git Repository:**

   * From the root of your project (`lms` directory), initialize the Git repository:

     ```bash
     git init
     ```

2. **Add Files to Git:**

   * Stage and commit the files you’ve worked on so far:

     ```bash
     git add .
     git commit -m "Initial project setup with models"
     ```

3. **Push to GitHub:**

   * Create a repository on GitHub (if not already done).
   * Push your code to GitHub:

     ```bash
     git remote add origin https://github.com/yourusername/lms.git
     git push -u origin master
     ```

---

### **Lab Deliverables:**

By the end of this lab, learners should submit the following:

1. **GitHub Repository Link:** Submit the link to their GitHub repository.
2. **Working Django Project:** The project should have:

   * User registration and login functionality.
   * Models for users, courses, lessons, and enrollments.
   * Admin interface customized to manage users and courses.

---

### **Troubleshooting Tips:**

* If learners encounter issues with migrations, remind them to check for typos in their models and ensure that each model class is properly defined.
* For problems with user registration, double-check the form handling and make sure the `UserCreationForm` is being used correctly.
* If students can’t access the admin interface, verify that they have created a superuser (`python manage.py createsuperuser`).

---

### **Wrap-Up:**

* Review the key concepts covered in this lab: setting up a Django project, defining models, running migrations, and using the admin interface.
* Encourage learners to test their project further and explore additional Django features (e.g., customizing views, adding more models).
* Let learners know that tomorrow, they will work on expanding the course creation and enrollment system.

---

**End of Day 1 Lab**
