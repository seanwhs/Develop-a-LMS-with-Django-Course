### **Day 1: Lesson Plan**

---

## **Lesson Title**: *Project Setup & Core Architecture for Building an LMS with Django*

---

### **Lesson Overview**

In Day 1, we will lay the foundation for building a **full-featured Learning Management System (LMS)** using **Django**. This lesson will guide learners through the initial project setup, including configuring the environment, creating the first app, designing database models, setting up user authentication, and customizing the Django admin interface.

By the end of today, learners will have a functional Django project with basic user authentication, scalable models, and version control, setting them up for building the full LMS.

---

### **Learning Objectives**

By the end of this lesson, participants will be able to:

1. Set up a Django project with the necessary structure.
2. Create essential database models, including **User**, **Course**, **Lesson**, and **Enrollment**.
3. Understand Django’s model relationships and how to run migrations.
4. Implement basic user authentication (register, login) with role-based access control.
5. Customize the Django admin interface to manage models.
6. Set up **version control** using Git and **collaborate via GitHub**.

---

### **Duration**: 6 Hours

---

### **Lesson Breakdown**

---

#### **Introduction (30 minutes)**

1. **Welcome and Overview** (10 minutes)

   * Brief introduction to the project: Building an LMS with Django.
   * Overview of Day 1 objectives and agenda.

2. **Introduction to Django** (20 minutes)

   * What is Django and why it’s a great choice for an LMS.
   * Core concepts: Models, Views, Templates, Admin Interface.

---

#### **Session 1: Project Setup & Initial Configuration (1 hour)**

**Objective**: Set up the Django project, configure the environment, and initialize version control.

1. **Creating a Virtual Environment** (15 minutes)

   * Why use virtual environments.
   * Step-by-step:

     ```bash
     python -m venv lms-env
     ```

     * Activating the virtual environment.

2. **Installing Django** (10 minutes)

   * Installing Django via pip:

     ```bash
     pip install django
     ```

3. **Creating the Django Project and App** (20 minutes)

   * Creating the main project:

     ```bash
     django-admin startproject lms
     ```
   * Creating the first app (core functionality):

     ```bash
     python manage.py startapp core
     ```

4. **Configuring `settings.py`** (15 minutes)

   * Setting up **database** (use SQLite for now, can scale to PostgreSQL later).
   * Adding the `core` app to `INSTALLED_APPS`.

---

#### **Session 2: Database Models & Migrations (1.5 hours)**

**Objective**: Learn how to define database models and their relationships.

1. **Designing the User Model** (30 minutes)

   * Extending `AbstractUser` to create custom user roles (Instructor, Student, Admin).
   * Sample code:

     ```python
     class User(AbstractUser):
         is_instructor = models.BooleanField(default=False)
         profile_picture = models.ImageField(upload_to='profile_pics/', null=True, blank=True)
     ```

2. **Designing the Course Model** (25 minutes)

   * Fields: title, description, instructor, price, category, and thumbnail.
   * Adding relationships: Each course can have multiple lessons and enrollments.
   * Sample code:

     ```python
     class Course(models.Model):
         title = models.CharField(max_length=100)
         description = models.TextField()
         instructor = models.ForeignKey(User, on_delete=models.CASCADE)
         price = models.DecimalField(max_digits=6, decimal_places=2)
         category = models.CharField(max_length=50)
         thumbnail = models.ImageField(upload_to='course_thumbnails/')
     ```

3. **Creating the Lesson and Enrollment Models** (20 minutes)

   * Lesson Model: Each lesson belongs to a course.
   * Enrollment Model: Tracks student enrollments.
   * Sample code for Lesson model:

     ```python
     class Lesson(models.Model):
         title = models.CharField(max_length=100)
         content = models.TextField()
         video_url = models.URLField()
         course = models.ForeignKey(Course, related_name='lessons', on_delete=models.CASCADE)
     ```

4. **Running Migrations** (15 minutes)

   * Commands to create and apply migrations:

     ```bash
     python manage.py makemigrations
     python manage.py migrate
     ```

---

#### **Session 3: User Authentication & Admin Customization (1.5 hours)**

**Objective**: Implement basic user registration, login functionality, and admin interface customization.

1. **User Registration and Login** (45 minutes)

   * Customizing Django’s user authentication system.
   * Creating registration and login views with forms.
   * Sample code for user registration:

     ```python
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
     ```

2. **Role-based Access Control** (30 minutes)

   * Creating role-based views for instructors and students using Django decorators.
   * Example:

     ```python
     from django.contrib.auth.decorators import user_passes_test

     def is_instructor(user):
         return user.is_instructor

     @user_passes_test(is_instructor)
     def instructor_dashboard(request):
         # Instructor dashboard logic
         pass
     ```

3. **Admin Interface Customization** (15 minutes)

   * Registering models in the Django admin to manage users, courses, and enrollments easily.
   * Sample code:

     ```python
     from django.contrib import admin
     from .models import User, Course, Lesson, Enrollment

     admin.site.register(User)
     admin.site.register(Course)
     admin.site.register(Lesson)
     admin.site.register(Enrollment)
     ```

---

#### **Session 4: Version Control with Git (30 minutes)**

**Objective**: Set up Git version control for the project, initialize the repository, and push to GitHub.

1. **Initialize a Git Repository** (15 minutes)

   * Steps to initialize the Git repository and make initial commits.
   * Sample commands:

     ```bash
     git init
     git add .
     git commit -m "Initial commit with project setup and models"
     ```

2. **Push to GitHub** (15 minutes)

   * Creating a repository on GitHub.
   * Linking the local repository to GitHub and pushing changes:

     ```bash
     git remote add origin https://github.com/yourusername/lms.git
     git push -u origin master
     ```

---

#### **Wrap-Up and Q&A (30 minutes)**

1. **Summary of Day 1** (10 minutes)

   * Recap of what was accomplished: Setting up the project, defining core models, user authentication, and version control.

2. **Q&A Session** (20 minutes)

   * Open the floor for any questions and clarify any doubts.
   * Encourage learners to explore the codebase and familiarize themselves with Django's admin interface.

---

### **Materials Needed**

* **Development Environment**: Laptop with Python 3.x, Django, Git installed.
* **Software**:

  * Visual Studio Code or any IDE for Python.
  * Git and GitHub account.
  * Access to a terminal/command prompt.

---

### **Homework/Practice**

* **Task 1**: Review and extend the models. Add fields like `course_start_date`, `lesson_duration`, or `progress_tracking` to the `Course` and `Lesson` models.
* **Task 2**: Add a custom **user profile page** where students and instructors can upload profile pictures.
* **Task 3**: Explore the **Django admin interface** and try adding, editing, or deleting records for users, courses, and lessons.

---

### **What’s Next?**

* **Day 2**: Course Management & Enrollment System

  * Enable instructors to create and manage courses and allow students to enroll.

---
