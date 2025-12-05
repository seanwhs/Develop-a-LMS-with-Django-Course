### **Day 1: Project Setup & Core Architecture**

#### **Slide 1: Welcome to Day 1!**

---

**Building a Full-Featured Learning Management System (LMS) with Django**

**Goal for Day 1:**

* Set up the **core architecture** of the LMS.
* Implement basic **user authentication** and **database models**.
* Introduce **version control** (Git) for project management.

---

#### **Slide 2: Agenda for Today**

---

1. **Morning Session: Project Setup & Django Introduction**

   * Setting up the Django project.
   * Installing dependencies and creating the first app.

2. **Afternoon Session: Designing Database Models**

   * Creating scalable models for **User**, **Course**, **Lesson**, and **Enrollment**.
   * Running migrations.

3. **Evening Session: User Authentication & Admin Interface**

   * Customizing user authentication for **roles**.
   * Setting up role-based access control.
   * Customizing Django admin interface.

---

#### **Slide 3: Why Django for an LMS?**

---

* **Rapid Development**: Django's built-in tools speed up development.
* **Scalability**: Django’s ORM and architecture scale as your LMS grows.
* **Security**: Django comes with built-in protections against common security threats.
* **Community Support**: Large community and a wealth of documentation.

---

#### **Slide 4: Setting Up the Django Project**

---

1. **Create a Virtual Environment**:

   ```bash
   python -m venv lms-env
   ```

2. **Activate the Virtual Environment**:

   * **Windows**:

     ```bash
     lms-env\Scripts\activate
     ```
   * **Mac/Linux**:

     ```bash
     source lms-env/bin/activate
     ```

3. **Install Django**:

   ```bash
   pip install django
   ```

4. **Create the Project and App**:

   ```bash
   django-admin startproject lms
   cd lms
   python manage.py startapp core
   ```

---

#### **Slide 5: Project Configuration**

---

1. **`settings.py` Configuration**:

   * Set up **SQLite** (default database) or migrate to PostgreSQL later.
   * Add `core` app to the `INSTALLED_APPS` list.

2. **Static and Media Files**:

   * Configure static files for CSS, JS, and media files for course assets.

---

#### **Slide 6: Database Models Overview**

---

1. **User Model**:

   * Extend `AbstractUser` to include roles like **Instructor**, **Student**, and **Admin**.

2. **Course Model**:

   * Fields: `title`, `description`, `instructor`, `price`, `category`, `thumbnail`, `is_active`.

3. **Lesson Model**:

   * Fields: `title`, `content`, `video_url`, `course` (ForeignKey).

4. **Enrollment Model**:

   * Fields: `user`, `course`, `date_enrolled`, `status` (active/completed).

---

#### **Slide 7: Creating Database Models**

---

**User Model (extends `AbstractUser`)**:

```python
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    is_instructor = models.BooleanField(default=False)
    profile_picture = models.ImageField(upload_to='profile_pics/', null=True, blank=True)
```

**Course Model**:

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

---

#### **Slide 8: Running Migrations**

---

1. **Create Migrations**:

   ```bash
   python manage.py makemigrations
   ```

2. **Apply Migrations**:

   ```bash
   python manage.py migrate
   ```

3. **Check the Database**:

   * Use Django Admin to verify that the tables have been created.

---

#### **Slide 9: User Authentication in Django**

---

1. **Registration**:

   * Customize the **UserCreationForm** to handle user registration.

2. **Login**:

   * Use Django's built-in **login** functionality.

3. **Role-based Access Control**:

   * Use decorators like `@user_passes_test` for controlling access based on user roles (Instructor/Student).

---

#### **Slide 10: Customizing Admin Interface**

---

1. **Register Models in Admin**:

   * Customize `admin.py` to make it easy for admins to manage users, courses, and enrollments.

2. **Admin Customization**:

   * Add search, filters, and display options for better usability.

   ```python
   from django.contrib import admin
   from .models import User, Course, Lesson, Enrollment

   admin.site.register(User)
   admin.site.register(Course)
   admin.site.register(Lesson)
   admin.site.register(Enrollment)
   ```

---

#### **Slide 11: Version Control with Git**

---

1. **Initialize Git Repository**:

   ```bash
   git init
   ```

2. **Create `.gitignore`**:

   * Exclude unnecessary files:

     ```plaintext
     __pycache__/
     *.pyc
     lms-env/
     db.sqlite3
     ```

3. **Commit Changes**:

   ```bash
   git add .
   git commit -m "Initial setup with project structure and models"
   ```

4. **Push to GitHub**:

   ```bash
   git remote add origin https://github.com/yourusername/lms.git
   git push -u origin master
   ```

---

#### **Slide 12: Summary of Day 1**

---

**Today You Have Learned:**

* Setting up a **Django project** from scratch.
* Designing basic **database models** for users, courses, and enrollments.
* Implementing **user authentication** with role-based access control.
* Customizing the **Django Admin Interface** for easy content management.
* Using **Git** for version control and collaboration.

---

#### **Slide 13: What’s Next?**

---

* **Day 2**: Course Management & Enrollment System

  * Enable instructors to create courses and manage enrollments.

* **Remember**: Review the concepts you’ve learned today and experiment with the code.

---

#### **Slide 14: Questions & Discussion**

---

* Open the floor for any questions.
* Discuss common challenges and how to troubleshoot issues.

**Thank you for joining today! Let’s make tomorrow even more exciting!**
