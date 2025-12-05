### **Day 4 Lab: Quizzes, Assignments, and Grading System**

---

### **Objective:**

In today’s lab, you will build the **Quiz** and **Assignment** features of your Learning Management System (LMS). You will also implement grading for quizzes and assignments, allowing instructors to grade automatically and manually. By the end of this session, you will have set up a **student quiz interface**, an **assignment submission system**, and an **instructor grading dashboard**.

---

### **Lab Setup**

1. **Ensure Your Environment is Ready:**

   * Your Django LMS project should already be set up from Days 1–3, with courses and enrollments in place.
   * Ensure you have the following models from previous lessons:

     * **Course Model**
     * **Enrollment Model**
     * **User Model** (Student/Instructor roles)

2. **Install Required Packages** (if not already installed):

   * Ensure all dependencies for the grading system are installed (e.g., Django, any needed libraries for handling file uploads).

   ```bash
   pip install django
   ```

3. **Verify Existing Models**:

   * Ensure that `Course` and `Enrollment` models are in place, as you will be linking quizzes and assignments to them.

---

### **Lab Tasks**

---

#### **Lab Task 1: Create the Quiz Model**

1. **Create the `Quiz` Model**:

   * In `models.py`, define the `Quiz` model.
   * Add fields like `title`, `course` (ForeignKey to the `Course` model), and `time_limit`.

   ```python
   from django.db import models

   class Course(models.Model):
       title = models.CharField(max_length=200)
       description = models.TextField()

   class Quiz(models.Model):
       title = models.CharField(max_length=200)
       course = models.ForeignKey(Course, related_name="quizzes", on_delete=models.CASCADE)
       time_limit = models.IntegerField(help_text="Time limit for the quiz in minutes.")

       def __str__(self):
           return self.title
   ```

2. **Create the `Question` Model**:

   * Define a `Question` model that is related to `Quiz`. Each quiz will have multiple questions.

   ```python
   class Question(models.Model):
       quiz = models.ForeignKey(Quiz, related_name="questions", on_delete=models.CASCADE)
       question_text = models.TextField()
       question_type = models.CharField(
           choices=[('MCQ', 'Multiple Choice'), ('SA', 'Short Answer')],
           max_length=3
       )

       def __str__(self):
           return self.question_text
   ```

3. **Create the `Choice` Model** (for Multiple Choice Questions):

   * Add a `Choice` model for multiple-choice questions, allowing each question to have multiple options.

   ```python
   class Choice(models.Model):
       question = models.ForeignKey(Question, related_name="choices", on_delete=models.CASCADE)
       choice_text = models.CharField(max_length=200)
       is_correct = models.BooleanField()

       def __str__(self):
           return self.choice_text
   ```

4. **Apply Migrations**:

   * Once the models are created, run the migrations to apply them to the database.

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

#### **Lab Task 2: Create the Assignment Model**

1. **Create the `Assignment` Model**:

   * Define an `Assignment` model that is related to the `Course` model and includes fields like `title`, `description`, `due_date`, and `file_upload`.

   ```python
   class Assignment(models.Model):
       course = models.ForeignKey(Course, related_name="assignments", on_delete=models.CASCADE)
       title = models.CharField(max_length=200)
       description = models.TextField()
       due_date = models.DateTimeField()
       file_upload = models.FileField(upload_to="assignments/")

       def __str__(self):
           return self.title
   ```

2. **Create the `AssignmentSubmission` Model**:

   * Define a model to handle student submissions, including a file field to upload the assignment and a grade/feedback field.

   ```python
   class AssignmentSubmission(models.Model):
       assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
       student = models.ForeignKey(User, on_delete=models.CASCADE)
       file = models.FileField(upload_to="submissions/")
       submission_date = models.DateTimeField(auto_now_add=True)
       grade = models.FloatField(null=True, blank=True)
       feedback = models.TextField(null=True, blank=True)

       def __str__(self):
           return f"{self.student.username} - {self.assignment.title}"
   ```

3. **Apply Migrations**:

   * After defining the models, create and apply migrations.

   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

#### **Lab Task 3: Implement Automatic Grading for Quizzes**

1. **Automatic Grading Function for Multiple Choice Quizzes**:

   * Create a function to grade multiple-choice quizzes. For each question, compare the student’s selected answer with the correct answer and calculate the score.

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

2. **Test Grading**:

   * Create a test quiz, take the quiz as a student, and check if the automatic grading function works correctly.

---

#### **Lab Task 4: Grading Assignments**

1. **Manual Grading for Assignments**:

   * Create a view that allows instructors to grade assignments manually.

   ```python
   def grade_assignment(request, submission_id):
       submission = AssignmentSubmission.objects.get(id=submission_id)
       if request.method == 'POST':
           grade = request.POST['grade']
           feedback = request.POST['feedback']
           submission.grade = grade
           submission.feedback = feedback
           submission.save()
           return redirect('assignment_detail', submission.assignment.id)
       return render(request, 'grade_assignment.html', {'submission': submission})
   ```

2. **Test Grading**:

   * Create a test assignment, submit it as a student, and then grade it manually through the instructor interface.

---

#### **Lab Task 5: Instructor Dashboard for Performance Tracking**

1. **Create the Instructor Dashboard**:

   * Display the list of quizzes and assignments in each course, along with the performance data for each student.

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

2. **Display Student Performance**:

   * In the dashboard, show the grades for each student in the quizzes and assignments, allowing instructors to track overall performance.

---

### **Lab Testing and Debugging**

1. **Test 1**: Ensure that quizzes are created and displayed properly with multiple-choice questions and choices. Test the automatic grading function.
2. **Test 2**: Check that students can submit assignments with file uploads, and ensure that instructors can grade these assignments manually.
3. **Test 3**: Verify that the Instructor Dashboard correctly displays student grades and quizzes/assignments for each course.

---

### **Lab Review**

* **Review Key Concepts**:

  * Create and manage quizzes and assignments.
  * Implement automatic grading for quizzes.
  * Manually grade assignments and provide feedback.
  * Build an Instructor Dashboard to view performance.

* **Q&A**: Address any questions or challenges students faced during the lab.

---

### **Lab Completion**

By the end of the lab, you should have:

1. Successfully created the **Quiz** model and associated models (e.g., `Question`, `Choice`).
2. Created the **Assignment** model and **AssignmentSubmission** model for tracking student submissions.
3. Implemented a **grading system** for quizzes and assignments.
4. Built an **Instructor Dashboard** to track student performance.

---

**Next Steps**:
Tomorrow, we will focus on **Security Enhancements**, **Testing**, and **Deploying the LMS** to a production environment.
