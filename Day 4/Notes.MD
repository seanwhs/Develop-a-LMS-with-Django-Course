Sure! Let's move on to **Day 4: Quizzes, Assignments, and Grading System**. On this day, we will implement the **quiz and assignment management system** in our LMS. This will include building the functionality to create quizzes and assignments, allow students to take them, grade them, and provide feedback.

### **Day 4 Notes: Quizzes, Assignments, and Grading System**

---

### **1. Quiz Management**

Quizzes are an essential part of any LMS. They help assess the student's understanding of the course material. In this part, we will focus on building a **quiz management system** that allows instructors to create quizzes, add questions, and let students take the quizzes.

#### **a) Quiz Model**

A **Quiz** consists of multiple-choice or short-answer questions. We will create a model for quizzes that can be linked to a specific course.

```python
class Quiz(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=255)
    time_limit = models.IntegerField()  # Time limit in minutes
    attempts_allowed = models.IntegerField(default=1)  # Number of attempts allowed

    def __str__(self):
        return self.title
```

* **`course`**: The course that the quiz belongs to.
* **`title`**: The title of the quiz.
* **`time_limit`**: How much time a student has to complete the quiz (in minutes).
* **`attempts_allowed`**: The number of attempts a student can make to complete the quiz.

#### **b) Question Model**

Each quiz will have multiple questions. For simplicity, let's start by supporting **multiple-choice questions**. You could later extend this to support other question types like short-answer questions.

```python
class Question(models.Model):
    quiz = models.ForeignKey(Quiz, on_delete=models.CASCADE, related_name='questions')
    question_text = models.TextField()
    option_1 = models.CharField(max_length=255)
    option_2 = models.CharField(max_length=255)
    option_3 = models.CharField(max_length=255)
    option_4 = models.CharField(max_length=255)
    correct_option = models.IntegerField()  # 1 = option_1, 2 = option_2, etc.

    def __str__(self):
        return self.question_text
```

* **`quiz`**: This links each question to a quiz.
* **`question_text`**: The actual text of the question.
* **`option_1`, `option_2`, `option_3`, `option_4`**: The multiple-choice options.
* **`correct_option`**: Stores the index of the correct answer (1 for option_1, 2 for option_2, etc.).

#### **c) Creating the Quiz Form**

In `core/forms.py`, create a form for the `Quiz` model:

```python
from django import forms
from .models import Quiz, Question

class QuizForm(forms.ModelForm):
    class Meta:
        model = Quiz
        fields = ['title', 'time_limit', 'attempts_allowed']

class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question
        fields = ['question_text', 'option_1', 'option_2', 'option_3', 'option_4', 'correct_option']
```

#### **d) Creating a Quiz**

In `core/views.py`, create a view for instructors to create quizzes:

```python
from django.shortcuts import get_object_or_404, render, redirect
from .models import Course, Quiz
from .forms import QuizForm

@login_required
def create_quiz(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    if request.user == course.instructor:
        if request.method == 'POST':
            form = QuizForm(request.POST)
            if form.is_valid():
                quiz = form.save(commit=False)
                quiz.course = course
                quiz.save()
                return redirect('quiz_list', course_id=course.id)
        else:
            form = QuizForm()
        return render(request, 'core/create_quiz.html', {'form': form, 'course': course})
    else:
        return redirect('course_list')
```

In `create_quiz.html`, create a form to input the quiz details:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Create a New Quiz for {{ course.title }}</h2>
  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Create Quiz</button>
  </form>
{% endblock %}
```

This form will allow instructors to create quizzes for a specific course.

#### **e) Taking a Quiz**

To allow students to take the quiz, we will need to create a page where students can select answers to the questions. First, let’s create a view to display the quiz questions and options to the student.

```python
@login_required
def take_quiz(request, quiz_id):
    quiz = get_object_or_404(Quiz, id=quiz_id)
    if request.method == 'POST':
        # Logic for grading the quiz goes here
        return redirect('quiz_results', quiz_id=quiz.id)

    questions = quiz.questions.all()
    return render(request, 'core/take_quiz.html', {'quiz': quiz, 'questions': questions})
```

Create a form for the student to submit answers in `take_quiz.html`:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>{{ quiz.title }}</h2>
  <form method="post">
    {% csrf_token %}
    {% for question in questions %}
      <p>{{ question.question_text }}</p>
      <input type="radio" name="q{{ question.id }}" value="1"> {{ question.option_1 }}<br>
      <input type="radio" name="q{{ question.id }}" value="2"> {{ question.option_2 }}<br>
      <input type="radio" name="q{{ question.id }}" value="3"> {{ question.option_3 }}<br>
      <input type="radio" name="q{{ question.id }}" value="4"> {{ question.option_4 }}<br>
    {% endfor %}
    <button type="submit">Submit</button>
  </form>
{% endblock %}
```

---

### **2. Assignment Management**

Assignments are another type of assessment that allows instructors to grade students based on submitted work. Assignments can include file uploads, which can be tracked and graded.

#### **a) Assignment Model**

Define an `Assignment` model where instructors can create assignments for students:

```python
class Assignment(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    title = models.CharField(max_length=255)
    description = models.TextField()
    due_date = models.DateTimeField()
    
    def __str__(self):
        return self.title
```

* **`course`**: The course this assignment is linked to.
* **`title`**: The title of the assignment.
* **`description`**: A brief description of the assignment.
* **`due_date`**: The due date for submission.

#### **b) Assignment Submission Model**

Students can submit assignments via file uploads. Define an `AssignmentSubmission` model to track these submissions:

```python
class AssignmentSubmission(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
    file = models.FileField(upload_to='assignments/')
    submission_date = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"Submission for {self.assignment.title} by {self.student.username}"
```

* **`file`**: The file uploaded by the student.
* **`submission_date`**: The date when the assignment was submitted.

#### **c) Assignment Submission View**

Create a view to allow students to submit their assignments:

```python
@login_required
def submit_assignment(request, assignment_id):
    assignment = get_object_or_404(Assignment, id=assignment_id)
    if request.method == 'POST':
        file = request.FILES['file']
        submission = AssignmentSubmission.objects.create(
            student=request.user,
            assignment=assignment,
            file=file
        )
        return redirect('assignment_submission_success')
    return render(request, 'core/submit_assignment.html', {'assignment': assignment})
```

Create the `submit_assignment.html` template for students to submit their work:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Submit Assignment: {{ assignment.title }}</h2>
  <form method="post" enctype="multipart/form-data">
    {% csrf_token %}
    <p>{{ assignment.description }}</p>
    <input type="file" name="file"><br>
    <button type="submit">Submit Assignment</button>
  </form>
{% endblock %}
```

---

### **3. Grading System**

After quizzes and assignments are submitted, instructors need to grade them. Let's handle **quiz grading** first.

#### **a) Grading the Quiz**

When a student submits their quiz, the system will grade their answers and provide feedback. In `take_quiz` view:

```python
@login_required
def grade_quiz(request, quiz_id):
    quiz = get_object_or_404(Quiz, id=quiz_id)
    student_answers = request.POST
    total_score = 0
    
    for question in quiz.questions.all():
        correct_answer = question.correct_option
        student_answer = student_answers.get(f"q{question.id}")
        
        if int(student
```


_answer) == correct_answer:
total_score += 1  # Increase score for correct answer

```
# Create or update the grade record (e.g., in a Grade model)
return render(request, 'core/quiz_results.html', {'total_score': total_score})
```

````

This code will compare the student's answers with the correct answers and calculate their total score.

#### **b) Grading Assignments**

For assignments, the instructor can manually grade submissions. To enable grading, add a `Grade` model:

```python
class Grade(models.Model):
    submission = models.ForeignKey(AssignmentSubmission, on_delete=models.CASCADE)
    score = models.IntegerField()
    feedback = models.TextField()
````

In the view, instructors can grade assignments by providing a score and feedback.

---

### **Conclusion**

By the end of **Day 4**, you’ve implemented:

1. **Quiz creation** and management for instructors.
2. **Multiple-choice question model** and functionality for students to take quizzes.
3. **Assignment management**, allowing instructors to create assignments and students to submit them.
4. **Grading system** for quizzes and assignments, enabling instructors to grade student submissions.

These are foundational features that allow for full-fledged assessments in your LMS. Next up, in **Day 5**, we’ll focus on testing, security, deployment, and final polish. Let me know if you're ready for the final day!
