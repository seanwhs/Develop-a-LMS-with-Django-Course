### **Pre-Course Quiz: Introduction to LMS Development**

This quiz will assess your understanding of the key concepts that will be covered in the **Learning Management System (LMS)** course. Based on your score, the course will adapt to help you better understand the areas where you might need more focus.

---

#### **1. What is an LMS?**

* A) A system for managing logistics in a company
* B) A software application for managing and delivering educational content
* C) A tool for financial accounting in educational institutions
* D) A website for e-commerce businesses

---

#### **2. Which of the following is the primary function of a Learning Management System?**

* A) To store and retrieve student grades
* B) To manage and track learning activities and course materials
* C) To help in social networking
* D) To perform financial transactions

---

#### **3. What is Django?**

* A) A programming language used to build websites
* B) A high-level Python web framework for rapid development
* C) A database management system
* D) A front-end JavaScript framework

---

#### **4. What is the purpose of a **User Model** in an LMS?**

* A) To manage course content
* B) To define the types of users, such as students, instructors, and admins
* C) To handle financial transactions in the system
* D) To display course contents on the user dashboard

---

#### **5. Which of the following is NOT typically part of an LMS?**

* A) Course management
* B) User authentication and roles (e.g., student, instructor)
* C) A shopping cart system
* D) Assignment and grading system

---

#### **6. What is the role of a **ForeignKey** in Django models?**

* A) It represents a one-to-one relationship between two models
* B) It defines a many-to-many relationship between models
* C) It establishes a many-to-one relationship between two models
* D) It is used to create virtual fields in the model

---

#### **7. Which Django command is used to create a new migration after making changes to models?**

* A) `python manage.py migrate`
* B) `python manage.py makemigrations`
* C) `python manage.py startapp`
* D) `python manage.py runserver`

---

#### **8. What is the purpose of role-based access control in an LMS?**

* A) To limit access to course content based on the user’s level (student, instructor, admin)
* B) To allow users to access the system from multiple devices
* C) To provide high-quality graphics and videos to students
* D) To integrate with third-party payment systems

---

#### **9. Which feature of Django allows us to manage the back-end interface for administrators?**

* A) Django ORM
* B) Django Admin
* C) Django Templates
* D) Django Rest Framework

---

#### **10. Which of the following is a good security practice for production deployment?**

* A) Set `DEBUG=True` to help with debugging errors
* B) Allow unrestricted access to all user roles
* C) Use HTTPS to encrypt user data in transit
* D) Store passwords as plain text in the database

---

### **Pre-Course Quiz Grading System**

Once participants complete the quiz, the results can be automatically graded, and feedback can be provided based on their score.

---

### **Grading System:**

1. **Scoring Criteria:**

   * Each question is worth **10 points**, so the quiz has a total of **100 points**.
   * Correct answers are worth **10 points** each, while incorrect answers receive **0 points**.

2. **Answer Key:**

   * **Q1**: B) A software application for managing and delivering educational content
   * **Q2**: B) To manage and track learning activities and course materials
   * **Q3**: B) A high-level Python web framework for rapid development
   * **Q4**: B) To define the types of users, such as students, instructors, and admins
   * **Q5**: C) A shopping cart system
   * **Q6**: C) It establishes a many-to-one relationship between two models
   * **Q7**: B) `python manage.py makemigrations`
   * **Q8**: A) To limit access to course content based on the user’s level (student, instructor, admin)
   * **Q9**: B) Django Admin
   * **Q10**: C) Use HTTPS to encrypt user data in transit

---

### **Results & Feedback:**

* **90-100 points (Excellent)**:
  You have a solid understanding of LMS concepts, and you're ready to dive into the technical aspects of LMS development!
  *Feedback*: This course will help you enhance your skills in Django and LMS development, but you’re already on the right track!

* **70-89 points (Good)**:
  You have a good grasp of the basics, but there are areas to focus on during the course.
  *Feedback*: Pay attention to the sections on Django models and user roles, as they will be important for building your LMS.

* **50-69 points (Average)**:
  You have some foundational knowledge but may need more clarity on certain topics.
  *Feedback*: Take extra time to review the key concepts like Django models, role-based access, and course management. The course will help strengthen these areas.

* **Below 50 points (Needs Improvement)**:
  Don’t worry! You’ll learn everything you need in this course, but you might want to review some basic concepts like Django’s purpose and general LMS features.
  *Feedback*: Focus on understanding how Django works as a web framework, and make sure you are comfortable with basic concepts like models, views, and URLs before continuing.

---

### **Automated Grading System in Django**

To implement the **grading system** programmatically in Django, you would need to:

1. **Create a model to store quiz results** for each user.
2. **Compare the user’s responses** with the correct answers.
3. **Calculate the score** and give feedback.

Here’s an example of how you could implement it in your Django views:

#### **1. Define the Grading Model**

You can create a model to store the quiz results:

```python
from django.db import models
from django.contrib.auth.models import User

class PreCourseQuizResult(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    score = models.IntegerField(default=0)
    total_score = models.IntegerField(default=100)  # Total possible score
    feedback = models.TextField()

    def save(self, *args, **kwargs):
        if not self.pk:  # Don't recalculate score if result already exists
            self.calculate_score()
        super().save(*args, **kwargs)

    def calculate_score(self):
        # Logic to calculate score based on correct answers
        correct_answers = [1, 2, 2, 2, 3, 3, 2, 1, 2, 3]  # Predefined answer key
        user_answers = self.user.answers.all()  # Assuming answers are stored in related model
        
        score = sum(1 for i, answer in enumerate(user_answers) if answer == correct_answers[i])
        self.score = score * 10  # Each question is worth 10 points
        
        # Set feedback based on score
        if self.score >= 90:
            self.feedback = "Excellent! You're ready to dive into the course."
        elif self.score >= 70:
            self.feedback = "Good! You have a solid understanding but can improve in some areas."
        elif self.score >= 50:
            self.feedback = "Average. Review some of the basics to strengthen your foundation."
        else:
            self.feedback = "Needs Improvement. Don't worry, this course will help you build the knowledge."

```

#### **2. Handling Quiz Submission in Views**

Here’s how you can handle quiz submission and grading:

```python
from django.shortcuts import render, redirect
from .models import PreCourseQuizResult

def submit_quiz(request):
    if request.method == 'POST':
        # Collect answers from the form submission (assuming the form is well-structured)
        user_answers = request.POST.getlist('answers')
        
        # Store answers (you would likely want a model to store the answers)
        result = PreCourseQuizResult.objects.create(user=request.user, answers=user_answers)
        result.save()
        
        # Redirect to results page with feedback
        return redirect('quiz_results', result_id=result.id)
    return render(request, 'quiz/quiz_form.html')

def quiz_results(request, result_id):
    result = PreCourseQuizResult.objects.get(id=result_id)
    return render(request, 'quiz/quiz_results.html', {'result': result})
```

#### **3. Displaying the Results & Feedback**

In your `quiz_results.html` template, you can display the score and feedback:

```html
<h2>Quiz Results</h2>
<p>Your score: {{ result.score }} / {{ result.total_score }}</p>
<p>{{ result.feedback }}</p>
```

---

