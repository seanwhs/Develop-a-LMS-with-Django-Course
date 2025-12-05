### **Day 4 Quiz: Quizzes, Assignments, and Grading System**

This quiz will test your understanding of the concepts learned during Day 4 of the course. It covers the creation and management of quizzes, assignments, the grading system, and the instructor dashboard.

---

#### **Multiple Choice Questions (MCQs)**

1. **Which of the following is the correct model to represent a multiple-choice question in Django?**

   * A) `Quiz`
   * B) `Question`
   * C) `Choice`
   * D) `Assignment`

2. **Which field type is used to store a student's answer for a multiple-choice question?**

   * A) `CharField`
   * B) `ForeignKey`
   * C) `BooleanField`
   * D) `IntegerField`

3. **In the `AssignmentSubmission` model, which field would you use to store the file submitted by a student?**

   * A) `grade`
   * B) `file_upload`
   * C) `submission_date`
   * D) `feedback`

4. **Which of the following functions is used to automatically grade a quiz in Django based on the student's answers?**

   * A) `grade_quiz()`
   * B) `calculate_grades()`
   * C) `score_quiz()`
   * D) `submit_quiz()`

5. **What does the `is_correct` field in the `Choice` model indicate?**

   * A) Whether the choice is displayed to the student.
   * B) Whether the choice is linked to the correct question.
   * C) Whether the choice is the correct answer to the question.
   * D) Whether the choice is part of the quiz.

---

#### **True/False Questions**

6. **True or False**: The `Quiz` model can contain multiple `Questions`, and each `Question` can contain multiple `Choices` in a many-to-one relationship.

7. **True or False**: The `AssignmentSubmission` model can be used to track the grade and feedback for each student’s submission.

8. **True or False**: The grading system for quizzes can only be manual, requiring instructors to grade every question.

9. **True or False**: Instructors can view student performance through the Instructor Dashboard, which aggregates data like quiz scores and assignment grades.

---

#### **Short Answer Questions**

10. **Explain the purpose of the `time_limit` field in the `Quiz` model.**

11. **What are the primary differences between grading a `Quiz` and grading an `Assignment` in the LMS?**

12. **How would you implement a feature that allows students to view their grades for assignments after they have been graded by the instructor?**

---

#### **Coding Exercise**

13. **Write a Django query to retrieve all `Assignments` that belong to a specific `Course` and are due within the next week.**

```python
# Your code here
```

14. **Write a function that calculates the final grade for a student in a course based on their quiz scores and assignment grades. The final grade is calculated as 60% quiz score and 40% assignment score.**

```python
# Your code here
```

---

### **Answer Key:**

---

#### **Multiple Choice Questions (MCQs)**

1. **B) `Question`**
2. **B) `ForeignKey`**
3. **B) `file_upload`**
4. **A) `grade_quiz()`**
5. **C) Whether the choice is the correct answer to the question**

---

#### **True/False Questions**

6. **True**
7. **True**
8. **False** (Quizzes can be graded automatically in many cases, depending on the model design.)
9. **True**

---

#### **Short Answer Questions**

10. **The `time_limit` field in the `Quiz` model sets a maximum duration for taking the quiz. This could be represented in minutes, and it helps restrict the time within which students must complete the quiz.**

11. **The grading system for quizzes is often automated, where answers are compared with correct answers to calculate the score. For assignments, grading is typically manual, where instructors review the submissions and assign grades based on criteria.**

12. **To implement a feature that allows students to view their grades, you would need to create a view that queries the `AssignmentSubmission` model for each student’s grade and feedback. This can be shown on the student’s dashboard or through a dedicated page that lists their performance.**

---

#### **Coding Exercise**

13. **Retrieve Assignments Due Within the Next Week**

```python
from datetime import timedelta
from django.utils import timezone

# Get current time and calculate the time window for the next week
now = timezone.now()
next_week = now + timedelta(weeks=1)

# Query for assignments due in the next week
assignments_due_soon = Assignment.objects.filter(
    due_date__lte=next_week, 
    due_date__gte=now
)
```

14. **Calculate the Final Grade for a Student**

```python
def calculate_final_grade(student, course):
    # Get all quiz and assignment scores for the student in the course
    quizzes = Quiz.objects.filter(course=course)
    assignments = Assignment.objects.filter(course=course)
    
    total_quiz_score = sum([grade_quiz(quiz, student) for quiz in quizzes])  # Assuming grade_quiz() returns a percentage
    total_assignment_score = sum([submission.grade for submission in AssignmentSubmission.objects.filter(student=student, assignment__in=assignments)])
    
    # Calculate average scores
    average_quiz_score = total_quiz_score / len(quizzes) if quizzes else 0
    average_assignment_score = total_assignment_score / len(assignments) if assignments else 0
    
    # Calculate final grade as a weighted average
    final_grade = (0.6 * average_quiz_score) + (0.4 * average_assignment_score)
    
    return final_grade
```

---

### **Grading Criteria:**

* **MCQs**: 1 point per correct answer.
* **True/False**: 1 point per correct answer.
* **Short Answer**: 2 points for completeness and clarity.
* **Coding Exercises**: 5 points for correctness, logic, and efficient coding.

---

**Total Points**: 30
