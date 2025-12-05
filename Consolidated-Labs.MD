### **Consolidated Labs: Building a Full-Featured LMS (Day 1 to Day 5)**

---

## **Day 1: Project Setup & Core Architecture**

### **Objective**: Set up the Django project structure, configure models, user authentication, and the admin interface.

### **Steps**:

#### **1. Set Up Django Project**

* **Install Django**:

  ```bash
  pip install django
  ```
* **Create a new Django project**:

  ```bash
  django-admin startproject lms
  cd lms
  ```
* **Create an app for the LMS** (we’ll call it `core`):

  ```bash
  python manage.py startapp core
  ```
* **Initialize a Git repository**:

  ```bash
  git init
  ```

#### **2. Core Architecture**

* **Create a custom User model**:

  * In `core/models.py`, extend Django’s `AbstractUser` to add roles (student, instructor, admin).

  ```python
  from django.contrib.auth.models import AbstractUser
  from django.db import models

  class User(AbstractUser):
      is_instructor = models.BooleanField(default=False)
      is_student = models.BooleanField(default=True)
  ```

* **Create models for Course, Lesson, and Enrollment**:

  * In `core/models.py`, define the Course, Lesson, and Enrollment models:

  ```python
  class Course(models.Model):
      title = models.CharField(max_length=255)
      description = models.TextField()
      instructor = models.ForeignKey(User, on_delete=models.CASCADE, related_name='courses')
      created_at = models.DateTimeField(auto_now_add=True)

  class Lesson(models.Model):
      course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
      title = models.CharField(max_length=255)
      content = models.TextField()
      video_url = models.URLField(null=True, blank=True)
      created_at = models.DateTimeField(auto_now_add=True)

  class Enrollment(models.Model):
      student = models.ForeignKey(User, on_delete=models.CASCADE)
      course = models.ForeignKey(Course, on_delete=models.CASCADE)
      enrolled_at = models.DateTimeField(auto_now_add=True)
  ```

* **Run Migrations**:

  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```

#### **3. User Authentication & Admin Interface**

* **Custom registration and login views** (for login and registration):

  * In `core/views.py`, create basic views for registration and login using Django's `UserCreationForm` and `AuthenticationForm`.
  * Customize Django’s admin interface in `core/admin.py` to manage users, courses, and enrollments:

  ```python
  from django.contrib import admin
  from .models import User, Course, Lesson, Enrollment

  admin.site.register(User)
  admin.site.register(Course)
  admin.site.register(Lesson)
  admin.site.register(Enrollment)
  ```

* **Run the server** and check that the Django admin interface is working:

  ```bash
  python manage.py createsuperuser  # to create admin user
  python manage.py runserver
  ```

---

## **Day 2: Course Management & Enrollment System**

### **Objective**: Develop course creation, management, and enrollment features.

### **Steps**:

#### **1. Course Creation by Instructors**

* **Create a form for instructors** to add courses in `core/forms.py`:

  ```python
  from django import forms
  from .models import Course

  class CourseForm(forms.ModelForm):
      class Meta:
          model = Course
          fields = ['title', 'description']
  ```

* **Course creation view**:
  In `core/views.py`, allow instructors to create courses:

  ```python
  from django.shortcuts import render, redirect
  from .forms import CourseForm

  def create_course(request):
      if request.method == 'POST':
          form = CourseForm(request.POST)
          if form.is_valid():
              form.save()
              return redirect('course_list')
      else:
          form = CourseForm()
      return render(request, 'core/create_course.html', {'form': form})
  ```

#### **2. Course Listings & Detail Pages**

* **List available courses**:
  Create a view to display all available courses in `core/views.py`:

  ```python
  def course_list(request):
      courses = Course.objects.all()
      return render(request, 'core/course_list.html', {'courses': courses})
  ```

* **Course detail view** (showing lessons):

  ```python
  def course_detail(request, course_id):
      course = Course.objects.get(id=course_id)
      lessons = course.lessons.all()
      return render(request, 'core/course_detail.html', {'course': course, 'lessons': lessons})
  ```

#### **3. Enrollment System**

* **Enrollment functionality**:
  Allow students to enroll in a course:

  ```python
  from django.shortcuts import get_object_or_404
  from .models import Course, Enrollment

  def enroll_in_course(request, course_id):
      course = get_object_or_404(Course, id=course_id)
      Enrollment.objects.create(student=request.user, course=course)
      return redirect('course_list')
  ```

* **Display enrolled courses** on the student dashboard:

  ```python
  def student_dashboard(request):
      enrollments = Enrollment.objects.filter(student=request.user)
      return render(request, 'core/student_dashboard.html', {'enrollments': enrollments})
  ```

---

## **Day 3: Lesson Management & Progress Tracking**

### **Objective**: Implement lesson management and student progress tracking.

### **Steps**:

#### **1. Lesson Creation by Instructors**

* **Lesson model** (created earlier) allows instructors to add lessons for each course. Create a form for lesson creation:

  ```python
  from .models import Lesson

  class LessonForm(forms.ModelForm):
      class Meta:
          model = Lesson
          fields = ['course', 'title', 'content', 'video_url']
  ```

* **Lesson creation view**:

  ```python
  def create_lesson(request, course_id):
      course = get_object_or_404(Course, id=course_id)
      if request.method == 'POST':
          form = LessonForm(request.POST)
          if form.is_valid():
              lesson = form.save(commit=False)
              lesson.course = course
              lesson.save()
              return redirect('course_detail', course_id=course.id)
      else:
          form = LessonForm()
      return render(request, 'core/create_lesson.html', {'form': form})
  ```

#### **2. Progress Tracking**

* **Student progress model**: Create a `Progress` model to track student progress in each lesson:

  ```python
  class Progress(models.Model):
      student = models.ForeignKey(User, on_delete=models.CASCADE)
      lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
      completed = models.BooleanField(default=False)
  ```

* **Track and update progress** when a student completes a lesson:

  ```python
  def complete_lesson(request, lesson_id):
      lesson = get_object_or_404(Lesson, id=lesson_id)
      Progress.objects.update_or_create(student=request.user, lesson=lesson, defaults={'completed': True})
      return redirect('student_dashboard')
  ```

---

## **Day 4: Quizzes, Assignments, and Grading System**

### **Objective**: Implement quizzes, assignments, and grading systems.

### **Steps**:

#### **1. Quiz Creation & Grading**

* **Quiz model**:

  ```python
  class Quiz(models.Model):
      title = models.CharField(max_length=255)
      course = models.ForeignKey(Course, on_delete=models.CASCADE)
      questions = models.ManyToManyField('Question')
  ```

* **Question model**:

  ```python
  class Question(models.Model):
      text = models.CharField(max_length=255)
      answer = models.CharField(max_length=255)
  ```

* **Quiz grading**: Implement quiz attempt logic (grading can be automated based on predefined answers).

#### **2. Assignment Creation**

* **Assignment model**:

  ```python
  class Assignment(models.Model):
      course = models.ForeignKey(Course, on_delete=models.CASCADE)
      title = models.CharField(max_length=255)
      description = models.TextField()
      file_upload = models.FileField(upload_to='assignments/')
  ```

#### **3. Grading System**

* Allow instructors to grade quizzes and assignments, providing feedback for students.

---

## **Day 5: Testing, Security, Deployment & Final Touches**

### **Objective**: Test, secure, and deploy the LMS.

### **Steps**:

#### **1. Unit Testing**

* **Test models, views, and forms** to ensure functionality.

  * Use `django.test.TestCase` to create tests for the `Course`, `Enrollment`, `Quiz`, and `Progress` models.

#### **2. Security Enhancements**

* **Set `DEBUG=False`** and configure proper CSRF protection, SSL, and session security.
* Use **`Whitenoise`** for serving static files efficiently in production.

#### **3. Deployment**

* **Prepare for deployment** to a platform like **Railway.app**, **Heroku**, or **Render**:

  * Set up **


environment variables** and configure **`ALLOWED_HOSTS`**.
- Deploy the application, configure the database (e.g., PostgreSQL), and set up **SSL**.

---

### **Result: A Fully Functional LMS**

By following these steps, you will have created a **full-featured Learning Management System** with:

1. **User authentication** (registration, login, role-based access).
2. **Course management** (instructors can create and manage courses).
3. **Lesson creation and progress tracking** (students can track their learning).
4. **Quiz and assignment creation with grading**.
5. **Final testing, security, and deployment** to a production environment.

This system is now ready for deployment, and you can further enhance it with additional features such as **live classes**, **gamification**, or **AI-powered recommendations**.
