### **Post-Course Assessment: Learning Management System (LMS) Development**

This assessment will help you evaluate your understanding of the material covered in the **LMS Development** course. It consists of multiple-choice questions and practical coding problems. Use this as an opportunity to demonstrate your learning and identify areas where you may need further review.

---

#### **Multiple-Choice Questions**

**1. Which of the following Django models is used to manage user data and roles (e.g., student, instructor, admin)?**

* A) `UserProfile`
* B) `Course`
* C) `User`
* D) `Enrollment`

---

**2. What is the purpose of Django's `ForeignKey` field in the context of an LMS?**

* A) To define a one-to-one relationship between two models
* B) To define a many-to-one relationship between two models
* C) To create a new database table
* D) To represent user authentication data

---

**3. How can an instructor upload video lessons in an LMS built with Django?**

* A) By using the `VideoField` in the `Lesson` model
* B) By uploading files through Django’s `FileField` or `URLField`
* C) By embedding videos using JavaScript in the template
* D) By writing video content directly into a `TextField`

---

**4. What feature of an LMS allows instructors to track students' progress and provide feedback on assignments?**

* A) Quiz Management
* B) Enrollment System
* C) Grading System
* D) Certificate Generation

---

**5. Which Django feature is used to generate PDFs of certificates for students completing a course?**

* A) `Django PDF Library`
* B) `WeasyPrint` or `ReportLab`
* C) `Django Rest Framework`
* D) `Django Templates`

---

**6. Which command is used in Django to generate the necessary SQL queries to create tables in the database after changing your models?**

* A) `python manage.py migrate`
* B) `python manage.py makemigrations`
* C) `python manage.py collectstatic`
* D) `python manage.py startapp`

---

**7. Which Django feature is used to manage roles such as "student" or "instructor" and restrict access to different parts of the application?**

* A) Django Admin
* B) Role-based access control with decorators like `@user_passes_test`
* C) Django Signals
* D) Django Forms

---

**8. In the LMS, which model would likely be used to store details of the quizzes, such as the course it belongs to, the questions, and the allowed number of attempts?**

* A) `QuizModel`
* B) `LessonModel`
* C) `CourseModel`
* D) `AssignmentModel`

---

**9. Which of the following best describes the purpose of `makemigrations` in Django?**

* A) It updates the URL routes in the project
* B) It handles user authentication
* C) It generates migration files for database schema changes
* D) It initializes the project structure

---

**10. Which of the following deployment platforms can be used to deploy your Django-based LMS for free?**

* A) Heroku
* B) AWS
* C) Railway
* D) Google Cloud Platform

---

---

#### **Practical Coding Questions**

**1. Create a Django model to store quiz questions for a course, supporting multiple-choice questions and correct answers.**

Write the Django model code for `Quiz` and `Question`, making sure to establish a relationship between them.

**Model Requirements:**

* A `Quiz` model should contain a `title`, a `course` (ForeignKey to Course), and a `time_limit`.
* A `Question` model should contain a `question_text`, possible answer choices, and the `correct_answer`.

```python
from django.db import models

class Course(models.Model):
    title = models.CharField(max_length=255)
    description = models.TextField()

class Quiz(models.Model):
    title = models.CharField(max_length=255)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    time_limit = models.IntegerField(help_text="Time limit for the quiz in minutes")

class Question(models.Model):
    quiz = models.ForeignKey(Quiz, on_delete=models.CASCADE)
    question_text = models.TextField()
    option_a = models.CharField(max_length=255)
    option_b = models.CharField(max_length=255)
    option_c = models.CharField(max_length=255)
    option_d = models.CharField(max_length=255)
    correct_answer = models.CharField(max_length=255)
```

---

**2. Create a Django form to allow instructors to add new courses, including the course title, description, and instructor.**

**Form Requirements:**

* The form should include fields for `title`, `description`, and a `ForeignKey` to the instructor (`User`).

```python
from django import forms
from django.contrib.auth.models import User
from .models import Course

class CourseForm(forms.ModelForm):
    instructor = forms.ModelChoiceField(queryset=User.objects.filter(is_instructor=True))

    class Meta:
        model = Course
        fields = ['title', 'description', 'instructor']
```

---

**3. Write a view function to track student progress in a course.**

**Function Requirements:**

* The function should accept a `student_id` and a `course_id`.
* It should return the percentage of the course completed based on the lessons completed.

```python
from django.shortcuts import render
from .models import Enrollment, Lesson, Progress

def track_progress(request, student_id, course_id):
    try:
        enrollment = Enrollment.objects.get(student_id=student_id, course_id=course_id)
        lessons = Lesson.objects.filter(course_id=course_id)
        total_lessons = lessons.count()
        completed_lessons = Progress.objects.filter(student_id=student_id, lesson__in=lessons, completed=True).count()

        completion_percentage = (completed_lessons / total_lessons) * 100 if total_lessons > 0 else 0

        return render(request, 'core/progress.html', {'completion_percentage': completion_percentage})
    except Enrollment.DoesNotExist:
        return render(request, 'core/error.html', {'message': 'Enrollment not found'})
```

---

#### **Grading System for the Post-Course Assessment**

**Grading Criteria:**

* Each **multiple-choice question** is worth **10 points**.
* Each **coding question** is worth **20 points**.

  * **Correct implementation**: 20 points
  * **Partial implementation**: 10-15 points depending on how much functionality is implemented.
  * **Incorrect or incomplete**: 0 points

**Answer Key for Multiple-Choice Questions:**

* **Q1**: C) `User`
* **Q2**: B) To define a many-to-one relationship between two models
* **Q3**: B) By uploading files through Django’s `FileField` or `URLField`
* **Q4**: C) Grading System
* **Q5**: B) `WeasyPrint` or `ReportLab`
* **Q6**: B) `python manage.py makemigrations`
* **Q7**: B) Role-based access control with decorators like `@user_passes_test`
* **Q8**: A) `QuizModel`
* **Q9**: C) It generates migration files for database schema changes
* **Q10**: C) Railway

---

### **Feedback Based on Score**

* **90-100 points**: Excellent! You have a solid understanding of LMS development with Django and are ready to build advanced features.
* **70-89 points**: Good job! You have a strong grasp of the material but may want to review some concepts, particularly Django models and the grading system.
* **50-69 points**: Fair. You’ve picked up the basics, but some areas may need further attention, especially around Django’s functionality and model relationships.
* **Below 50 points**: Needs improvement. Make sure to revisit the course content, particularly Django's core concepts, and focus on hands-on practice to strengthen your understanding.

---

This **Post-Course Assessment** is designed to evaluate both theoretical understanding and practical skills in Django-based LMS development. It will help both instructors and learners understand which areas need improvement and provide a final review of the course material.
