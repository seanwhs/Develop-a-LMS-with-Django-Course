### **Day 4 Trainer Guide: Quizzes, Assignments, and Grading System**

---

### **Overview:**

Day 4 focuses on building and implementing key features for **quizzes**, **assignments**, and the **grading system**. By the end of this session, participants will learn how to create quizzes with multiple-choice and short-answer questions, set up assignments with file uploads, implement automated quiz grading, and enable manual grading for assignments. Additionally, instructors will be able to track student performance through the **Instructor Dashboard**.

---

### **Learning Objectives:**

By the end of the session, the learners should be able to:

1. Create and manage **quizzes** with multiple-choice and short-answer questions.
2. Implement an **assignment submission** system with file upload functionality.
3. Implement **automatic grading** for quizzes and **manual grading** for assignments.
4. Develop an **Instructor Dashboard** to track student performance.

---

### **Trainer Preparation:**

Before starting the lesson, ensure the following:

1. **Project Setup**:

   * The LMS project from Day 1 and Day 2 should be set up and running.
   * Models for `Course` and `Enrollment` should already exist and be functioning.

2. **Development Environment**:

   * Ensure that Django and related tools (e.g., WeasyPrint for certificate generation) are installed and ready to use.
   * Ensure participants have access to their code editor and can start/stop the development server.

3. **Materials**:

   * Prepare any code examples, pre-built templates, or slides to explain key concepts.
   * Make sure you have the `Quiz`, `Assignment`, `Choice`, and `AssignmentSubmission` models ready for demonstration.

4. **Demo Environment**:

   * Have a demo environment (a running project) for each section where you can show live coding and explain implementation details.
   * Create a sample `Course` and `Instructor` to use during demonstrations.

---

### **Lesson Plan Breakdown:**

---

### **Morning Session: Quiz System and Grading**

#### **9:00 AM – 10:30 AM: Introduction to Quizzes and the Quiz Model**

1. **Overview of Quizzes**:

   * Start with the role quizzes play in an LMS and the need for different types of questions (e.g., multiple-choice, short-answer).
   * Discuss how quizzes are used for knowledge assessment and tracking student progress.

2. **Create the `Quiz` Model**:

   * Walk the learners through creating a `Quiz` model:

     * `title` for the quiz name.
     * `course` to associate the quiz with a course.
     * `time_limit` to set the duration of the quiz.
   * Show the code implementation and explain each field in the `Quiz` model.

```python
class Quiz(models.Model):
    title = models.CharField(max_length=200)
    course = models.ForeignKey(Course, related_name='quizzes', on_delete=models.CASCADE)
    time_limit = models.IntegerField()
```

3. **Creating the `Question` Model**:

   * Discuss the creation of the `Question` model:

     * `question_text` to hold the content of the question.
     * `question_type` to define whether the question is multiple-choice or short-answer.
   * Highlight the relationship between quizzes and questions (one-to-many).

```python
class Question(models.Model):
    quiz = models.ForeignKey(Quiz, related_name='questions', on_delete=models.CASCADE)
    question_text = models.TextField()
    question_type = models.CharField(choices=[('MCQ', 'Multiple Choice'), ('SA', 'Short Answer')], max_length=3)
```

4. **Creating the `Choice` Model (for MCQs)**:

   * Walk through the `Choice` model, which will hold the options for multiple-choice questions:

     * `choice_text` for the option text.
     * `is_correct` to mark the correct answer.

```python
class Choice(models.Model):
    question = models.ForeignKey(Question, related_name='choices', on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    is_correct = models.BooleanField()
```

#### **10:30 AM – 10:45 AM: Break**

---

#### **10:45 AM – 12:00 PM: Student Quiz Interface and Grading**

1. **Creating Forms for Quiz Creation**:

   * Demonstrate how to create Django forms for the `Quiz`, `Question`, and `Choice` models.
   * Show how instructors can add quizzes and questions through forms or Django Admin.

2. **Student Quiz Interface**:

   * Show how to create a view where students can take the quiz:

     * Display all questions and choices.
     * Collect answers and submit them.
     * Discuss capturing answers through `POST` requests.

3. **Grading System for Quizzes**:

   * Discuss the automatic grading process for quizzes:

     * Compare student answers to the correct choices.
     * Calculate the total score and display it.
   * Walk through the code for automatically grading the quiz, using the `Choice` model and student submissions.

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

---

### **Afternoon Session: Assignment Submission and Grading System**

#### **1:00 PM – 2:30 PM: Assignment Model and Submission**

1. **Creating the `Assignment` Model**:

   * Walk through the `Assignment` model, which stores assignment details:

     * `title`, `description`, `due_date`, and `file_upload`.
   * Explain the `FileField` used for assignment file uploads.

```python
class Assignment(models.Model):
    course = models.ForeignKey(Course, related_name='assignments', on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    description = models.TextField()
    due_date = models.DateTimeField()
    file_upload = models.FileField(upload_to='assignments/')
```

2. **Creating the `AssignmentSubmission` Model**:

   * Discuss the creation of the `AssignmentSubmission` model:

     * `student`, `file`, `grade`, and `feedback` fields.
     * Allow instructors to grade submissions manually.

```python
class AssignmentSubmission(models.Model):
    assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    file = models.FileField(upload_to='submissions/')
    submission_date = models.DateTimeField(auto_now_add=True)
    grade = models.FloatField(null=True, blank=True)
    feedback = models.TextField(null=True, blank=True)
```

#### **2:30 PM – 3:00 PM: Grading System for Assignments**

1. **Manual Grading for Assignments**:

   * Discuss how instructors can manually grade assignments by reviewing the submitted files.
   * Provide feedback and grade using the Django admin interface or custom views.

```python
def grade_assignment(submission, grade, feedback):
    submission.grade = grade
    submission.feedback = feedback
    submission.save()
```

2. **Automated Grading for Quizzes**:

   * Reiterate the process of automated grading for quizzes.
   * Discuss possible extensions for grading short-answer questions, if needed.

---

#### **3:00 PM – 3:30 PM: Break**

---

#### **3:30 PM – 5:00 PM: Instructor Dashboard and Reporting**

1. **Creating the Instructor Dashboard**:

   * Walk through the creation of the instructor dashboard to view quizzes, assignments, and student performance.
   * Explain how to retrieve and display data for each student in a course.
   * Show how to provide a simple interface for instructors to access performance data (quiz scores, assignment grades, etc.).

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

2. **Generating Reports**:

   * Demonstrate how to generate performance reports for instructors.
   * Show how to aggregate data such as average grades, completion rates, etc.

---

### **Q&A Session (5:00 PM – 5:30 PM)**

* Allow time for participants to ask questions and clarify doubts.
* Address common challenges related to quiz grading and assignment submission.
* Review key points from the day’s lessons.

---

### **End of Day 4**

**Homework/Assignments**:

* **Task 1**: Implement a quiz system with multiple-choice and short-answer questions. Ensure the grading system works correctly.
* **Task 2**: Create an assignment with a file upload feature. Set up a manual grading system and allow instructors to grade submissions.

**Closing Remarks**:

* Tomorrow, we will finalize the LMS by focusing on **Testing, Security, and Deployment**.
