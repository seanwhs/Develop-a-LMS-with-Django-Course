### **Day 4 Learner Guide: Quizzes, Assignments, and Grading System**

---

### **Overview**

Welcome to Day 4 of building your Learning Management System (LMS). Today, we will focus on implementing **quizzes**, **assignments**, and a **grading system** to assess student performance. By the end of this day, you will be able to:

1. Create and manage quizzes with multiple-choice and short-answer questions.
2. Set up assignments with file upload functionality.
3. Implement an automated grading system for quizzes.
4. Allow instructors to manually grade assignments and provide feedback.
5. Build a dashboard to track student performance across quizzes and assignments.

---

### **Learning Objectives**

By the end of this session, you should be able to:

1. **Create the Quiz Model**: Build quizzes that can be associated with a course and contain multiple-choice or short-answer questions.
2. **Create the Assignment Model**: Enable instructors to upload assignments with deadlines and allow students to submit their work.
3. **Grade Quizzes Automatically**: Implement automatic grading for multiple-choice quizzes.
4. **Grade Assignments Manually**: Allow instructors to manually grade assignments and provide feedback.
5. **Instructor Dashboard**: Create a dashboard for instructors to view student performance and generate reports.

---

### **Prerequisites**

Ensure that you have the following ready before starting Day 4:

* **Basic Django knowledge**: You should be comfortable with creating models, views, forms, and templates.
* **Course and Lesson models**: Ensure that you have already built the `Course` and `Lesson` models, and the `Enrollment` model is tracking students.
* **Day 1 and 2 Setup**: Ensure the LMS project from Days 1 and 2 is functioning correctly and you're ready to add these new features.

---

### **Key Tasks for Day 4**

#### **Task 1: Creating the Quiz System**

1. **Quiz Model**:

   * Define the `Quiz` model with fields like `title`, `course`, and `time_limit`.
   * Link quizzes to courses using a foreign key relationship.

2. **Question Model**:

   * Define the `Question` model to hold different types of questions (e.g., multiple-choice or short-answer).
   * Link questions to quizzes.

3. **Choice Model** (For Multiple-Choice Questions):

   * Add the `Choice` model to represent the options for multiple-choice questions.
   * Implement a field `is_correct` to indicate the correct answer.

4. **Creating Forms for Quiz Creation**:

   * Create forms to allow instructors to add quizzes and questions through the Django admin interface or custom views.

---

#### **Task 2: Creating the Assignment System**

1. **Assignment Model**:

   * Define the `Assignment` model to store assignment information like `title`, `description`, `due_date`, and `file_upload`.
   * Allow instructors to upload assignment files.

2. **Assignment Submission Model**:

   * Define the `AssignmentSubmission` model to track student submissions, grades, and feedback.

3. **Creating Forms for Assignment Creation**:

   * Create forms that allow instructors to create and manage assignments.

4. **Student Assignment Submission**:

   * Create an interface for students to submit their assignments (including file uploads).

---

#### **Task 3: Grading System**

1. **Automatic Grading for Quizzes**:

   * Write a function to automatically grade multiple-choice quizzes by comparing answers to the correct choices.
   * Display quiz scores to students after they submit their responses.

2. **Manual Grading for Assignments**:

   * Allow instructors to review and grade assignments manually.
   * Enable instructors to add feedback for students.

---

#### **Task 4: Instructor Dashboard**

1. **Performance Tracking**:

   * Create a dashboard for instructors where they can track student performance in quizzes and assignments.
   * Display quiz scores and assignment grades for each student.

2. **Reporting**:

   * Allow instructors to generate reports on student performance, including grades and feedback.

---

### **Detailed Steps**

#### **1. Quiz Model and Creation**

* **Quiz Model**:
  The `Quiz` model should have a `title`, `course` (ForeignKey), and `time_limit` field.
* **Question Model**:
  Each quiz can have multiple questions, so create a `Question` model that is related to a `Quiz` through a ForeignKey.
* **Choice Model**:
  For multiple-choice questions, create a `Choice` model to hold the options, and a boolean `is_correct` field to mark the correct choice.

```python
class Quiz(models.Model):
    title = models.CharField(max_length=200)
    course = models.ForeignKey(Course, related_name='quizzes', on_delete=models.CASCADE)
    time_limit = models.IntegerField()

class Question(models.Model):
    quiz = models.ForeignKey(Quiz, related_name='questions', on_delete=models.CASCADE)
    question_text = models.TextField()
    question_type = models.CharField(choices=[('MCQ', 'Multiple Choice'), ('SA', 'Short Answer')], max_length=3)

class Choice(models.Model):
    question = models.ForeignKey(Question, related_name='choices', on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    is_correct = models.BooleanField()
```

---

#### **2. Assignment Model and Submission**

* **Assignment Model**:
  The `Assignment` model will store assignment details like `title`, `description`, `due_date`, and `file_upload`.
* **Assignment Submission**:
  The `AssignmentSubmission` model will track student submissions, including their files and grades.

```python
class Assignment(models.Model):
    course = models.ForeignKey(Course, related_name='assignments', on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    description = models.TextField()
    due_date = models.DateTimeField()
    file_upload = models.FileField(upload_to='assignments/')

class AssignmentSubmission(models.Model):
    assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    file = models.FileField(upload_to='submissions/')
    submission_date = models.DateTimeField(auto_now_add=True)
    grade = models.FloatField(null=True, blank=True)
    feedback = models.TextField(null=True, blank=True)
```

---

#### **3. Grading System**

* **Automatic Grading for Quizzes**:
  Create a function to grade quizzes by comparing student answers to the correct choices.

```python
def grade_quiz(quiz, student):
    score = 0
    total_questions = quiz.questions.count()
    for question in quiz.questions.all():
        student_answer = student.answers.filter(question=question).first()
        if student_answer.choice.is_correct:
            score += 1
    return (score / total_questions) * 100  # Percentage score
```

* **Manual Grading for Assignments**:
  Instructors can grade assignments by reviewing submitted files and providing feedback.

```python
def grade_assignment(submission, grade, feedback):
    submission.grade = grade
    submission.feedback = feedback
    submission.save()
```

---

#### **4. Instructor Dashboard**

* **Instructor Dashboard View**:
  Create a view to show each course’s quizzes, assignments, and performance statistics for students.

```python
def instructor_dashboard(request):
    instructor_courses = Course.objects.filter(instructor=request.user)
    performance_data = {
        course: {
            'quizzes': course.quizzes.all(),
            'assignments': course.assignments.all(),
        }
        for course in instructor_courses
    }
    return render(request, 'instructor_dashboard.html', {'performance_data': performance_data})
```

---

### **Testing and Debugging**

* **Test 1**: After creating quizzes, test the quiz interface to ensure it displays questions and choices correctly. Verify that scores are calculated accurately.
* **Test 2**: Test the assignment submission system by uploading assignments, submitting files, and verifying that they appear in the instructor’s view.
* **Test 3**: Ensure the grading system works as expected, both for quizzes (automatic grading) and assignments (manual grading).
* **Test 4**: Check the instructor dashboard for accurate performance data and the ability to generate reports.

---

### **Next Steps**

* **Day 5**: We will focus on **Testing and Debugging** the LMS, adding **security enhancements**, and preparing for **deployment**.
