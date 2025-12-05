### **Day 4: Quizzes, Assignments, and Grading System - Slide Deck**

---

#### **Slide 1: Title Slide**

**Day 4: Quizzes, Assignments, and Grading System**
Building a Learning Management System (LMS)
Instructor: [Your Name]
Date: [Current Date]

---

#### **Slide 2: Learning Objectives**

**By the end of today, you will be able to:**

* Implement a **Quiz** system with multiple-choice and short-answer questions.
* Create an **Assignment** submission system with file upload capabilities.
* Build an automated **Grading System** for quizzes.
* Develop a reporting dashboard for instructors to track student performance.

---

#### **Slide 3: Overview**

**Today's Focus:**

* **Quizzes**: Add quizzes to courses with auto-grading.
* **Assignments**: Allow students to submit assignments, and allow instructors to grade them.
* **Grading System**: Implement automatic and manual grading.
* **Instructor Reporting**: Create a dashboard for tracking student performance.

---

#### **Slide 4: Quiz Model**

**Creating the `Quiz` Model:**

* **Fields:**

  * `title`: Title of the quiz.
  * `course`: The course the quiz belongs to.
  * `time_limit`: Time in minutes for the quiz.

```python
class Quiz(models.Model):
    title = models.CharField(max_length=200)
    course = models.ForeignKey(Course, related_name='quizzes', on_delete=models.CASCADE)
    time_limit = models.IntegerField()
```

---

#### **Slide 5: Question Model**

**Creating the `Question` Model:**

* **Fields:**

  * `question_text`: Text for the question.
  * `question_type`: Type of the question (e.g., Multiple Choice or Short Answer).

```python
class Question(models.Model):
    quiz = models.ForeignKey(Quiz, related_name='questions', on_delete=models.CASCADE)
    question_text = models.TextField()
    question_type = models.CharField(choices=[('MCQ', 'Multiple Choice'), ('SA', 'Short Answer')], max_length=3)
```

---

#### **Slide 6: Choice Model**

**For Multiple-Choice Questions:**

* **Fields:**

  * `choice_text`: The text for each choice.
  * `is_correct`: Whether this choice is the correct answer.

```python
class Choice(models.Model):
    question = models.ForeignKey(Question, related_name='choices', on_delete=models.CASCADE)
    choice_text = models.CharField(max_length=200)
    is_correct = models.BooleanField()
```

---

#### **Slide 7: Assignment Model**

**Creating the `Assignment` Model:**

* **Fields:**

  * `title`: Title of the assignment.
  * `description`: A description of the assignment.
  * `due_date`: Deadline for submission.
  * `file_upload`: The file submitted by the student.

```python
class Assignment(models.Model):
    course = models.ForeignKey(Course, related_name='assignments', on_delete=models.CASCADE)
    title = models.CharField(max_length=200)
    description = models.TextField()
    due_date = models.DateTimeField()
    file_upload = models.FileField(upload_to='assignments/')
```

---

#### **Slide 8: Assignment Submission Model**

**Tracking Assignment Submissions:**

* **Fields:**

  * `assignment`: The assignment being submitted.
  * `student`: The student submitting the work.
  * `file`: The submitted file.
  * `grade`: The grade given by the instructor.

```python
class AssignmentSubmission(models.Model):
    assignment = models.ForeignKey(Assignment, on_delete=models.CASCADE)
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    file = models.FileField(upload_to='submissions/')
    submission_date = models.DateTimeField(auto_now_add=True)
    grade = models.FloatField(null=True, blank=True)
    feedback = models.TextField(null=True, blank=True)
```

---

#### **Slide 9: Grading System**

**Automating Quiz Grading:**

* **Calculate the score** based on correct answers.
* For each **multiple-choice question**, check the `is_correct` flag.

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

#### **Slide 10: Manual Grading for Assignments**

**Grading Assignments:**

* Instructors manually review submissions.
* Provide feedback and grade the assignment.

```python
def grade_assignment(submission, grade, feedback):
    submission.grade = grade
    submission.feedback = feedback
    submission.save()
```

---

#### **Slide 11: Instructor Dashboard**

**Instructor Reporting Dashboard:**

* **View all quizzes and assignments** for a course.
* **Track performance**: Display student grades for quizzes and assignments.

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

#### **Slide 12: Summary**

**Key Takeaways from Day 4:**

* **Quizzes**: Added multiple-choice and short-answer questions.
* **Assignments**: Enabled file uploads and deadlines for student submissions.
* **Grading System**: Implemented automated quiz grading and manual assignment grading.
* **Instructor Dashboard**: Created a dashboard for tracking student performance and generating reports.

---

#### **Slide 13: Next Steps**

* **Day 5**: We’ll work on **Testing, Security, and Deployment** of the LMS.
* Focus on **polishing** the system, adding **security best practices**, and preparing it for production.

---

### **End of Day 4**

* **Q&A Session**: Any questions or clarifications?
