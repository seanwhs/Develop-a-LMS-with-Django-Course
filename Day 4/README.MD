### **Day 4: Quizzes, Assignments, and Grading System - README**

---

#### **Overview**

Welcome to Day 4 of building your Learning Management System (LMS). Today, we will focus on enhancing the functionality of the LMS by adding **Quizzes**, **Assignments**, and a **Grading System**. These features will help instructors assess students' learning and performance throughout the course.

By the end of this session, you will have:

* Created a **Quiz** model with multiple-choice and short-answer questions.
* Built an interface for students to take quizzes and submit assignments.
* Implemented an automated **grading system**.
* Developed a reporting system to help instructors track student performance.

---

### **Learning Objectives**

* **Quizzes**: Implement quizzes for courses with multiple-choice and short-answer questions. Allow automatic grading for multiple-choice questions.
* **Assignments**: Enable instructors to create assignments with deadlines and file upload capabilities. Allow students to submit their assignments.
* **Grading System**: Implement a grading system for quizzes and assignments that automatically grades multiple-choice questions and allows manual grading for assignments.
* **Instructor Reports**: Provide instructors with a dashboard to track student performance across quizzes and assignments.

---

### **Pre-Requisites**

Before you start, make sure that the following are set up and ready in your LMS:

* The **Django project** from Day 1 and Day 2 should be running and fully functional.
* The **Course** and **Lesson** models should be in place, with the `Enrollment` model already tracking student enrollments.
* You should have a working knowledge of creating **Django models**, **views**, and **forms**.
* **Unit testing** basics should be familiar since we will be writing tests for the grading system.

---

### **Tasks Overview**

#### **1. Quiz Model and Management (1 hour)**

* Create a **Quiz** model that holds quiz data like title, associated course, and questions.
* Define a **Question** model for different types of questions (e.g., multiple-choice and short-answer).
* Create forms to allow instructors to add quizzes and questions to courses.

#### **2. Assignment Model and Submission (1 hour)**

* Create an **Assignment** model that allows instructors to upload assignments with file submission.
* Create an interface for students to submit their assignments, track deadlines, and manage their submissions.

#### **3. Grading System (1 hour)**

* Implement a **Grading System** for automatic grading of multiple-choice quizzes.
* Allow instructors to manually grade assignments and provide feedback.
* Develop a view to display the student's grade and feedback.

#### **4. Instructor Dashboard and Reporting (1 hour)**

* Create a **dashboard** where instructors can view students' quiz scores, assignment grades, and overall performance.
* Provide an option for instructors to download or view detailed reports on student performance.

---

### **Detailed Steps**

---

#### **1. Quiz Model and Management**

* **Create the `Quiz` model**:

  Define the `Quiz` model with fields like `title`, `course` (foreign key), and `time_limit`.

  ```python
  class Quiz(models.Model):
      title = models.CharField(max_length=200)
      course = models.ForeignKey(Course, related_name='quizzes', on_delete=models.CASCADE)
      time_limit = models.IntegerField()  # Time limit in minutes

      def __str__(self):
          return self.title
  ```

* **Create the `Question` model**:

  Define the `Question` model with fields like `question_text`, `question_type` (multiple-choice or short-answer), and possible choices for multiple-choice questions.

  ```python
  class Question(models.Model):
      quiz = models.ForeignKey(Quiz, related_name='questions', on_delete=models.CASCADE)
      question_text = models.TextField()
      question_type = models.CharField(choices=[('MCQ', 'Multiple Choice'), ('SA', 'Short Answer')], max_length=3)

      def __str__(self):
          return self.question_text
  ```

* **Create the `Choice` model** for multiple-choice questions:

  ```python
  class Choice(models.Model):
      question = models.ForeignKey(Question, related_name='choices', on_delete=models.CASCADE)
      choice_text = models.CharField(max_length=200)
      is_correct = models.BooleanField()

      def __str__(self):
          return self.choice_text
  ```

---

#### **2. Assignment Model and Submission**

* **Create the `Assignment` model**:

  This model should allow file submissions and track deadlines.

  ```python
  class Assignment(models.Model):
      course = models.ForeignKey(Course, related_name='assignments', on_delete=models.CASCADE)
      title = models.CharField(max_length=200)
      description = models.TextField()
      due_date = models.DateTimeField()
      file_upload = models.FileField(upload_to='assignments/')

      def __str__(self):
          return self.title
  ```

* **Create the `AssignmentSubmission` model**:

  This model will track student submissions and submission status.

  ```python
  class AssignmentSubmission(models.Model):
      assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
      student = models.ForeignKey(User, on_delete=models.CASCADE)
      file = models.FileField(upload_to='submissions/')
      submission_date = models.DateTimeField(auto_now_add=True)
      grade = models.FloatField(null=True, blank=True)
      feedback = models.TextField(null=True, blank=True)

      def __str__(self):
          return f"Submission by {self.student.username} for {self.assignment.title}"
  ```

---

#### **3. Grading System**

* **Create the quiz grading system**:

  You can grade multiple-choice questions by checking the `is_correct` flag in the `Choice` model. After the quiz is submitted, compare the student's selected answers with the correct ones and calculate the grade.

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

  Instructors will review assignments manually, update the grade, and provide feedback.

  ```python
  def grade_assignment(submission, grade, feedback):
      submission.grade = grade
      submission.feedback = feedback
      submission.save()
  ```

---

#### **4. Instructor Dashboard and Reporting**

* **Instructor Dashboard**:

  Create a view where instructors can see the performance of students in quizzes and assignments. You can create a dashboard view that aggregates data from `Quiz`, `Assignment`, and `AssignmentSubmission`.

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

* **Downloadable Reports**:

  Provide instructors with an option to download reports of student performance, perhaps in CSV format.

---

### **Testing and Debugging**

* Ensure quizzes and assignments are being properly graded (both automatically and manually).
* Test file uploads for assignments to ensure students can submit their work and instructors can view the submissions.
* Check the dashboard to ensure all performance data is correctly displayed for instructors.

---

### **Wrap-Up and Review**

At the end of Day 4, the LMS should have a fully functional **quiz and assignment system**, a **grading system**, and an **instructor reporting dashboard**. You’ve created a robust infrastructure that allows for both automated and manual grading, providing a full-featured assessment system for students and instructors.

---

#### **Next Steps**

In the upcoming days, we’ll work on **Testing and Debugging** the system, integrating **Security Enhancements**, and preparing the LMS for **Deployment** to production.
