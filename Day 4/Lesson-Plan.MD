### **Day 4 Lesson Plan: Quizzes, Assignments, and Grading System**

---

**Objective**:
By the end of this session, learners will be able to implement a **quiz system** with multiple-choice and short-answer questions, create **assignments** with file upload capabilities, and build a **grading system** for automatic quiz grading and manual assignment grading. Instructors will also learn how to track student performance through a **reporting dashboard**.

---

### **Morning Session: Quiz System and Grading**

#### **9:00 AM – 10:30 AM: Introduction to Quizzes in LMS**

1. **Overview of Quizzes in LMS**:

   * Why quizzes are important in eLearning.
   * How quizzes can be used for **assessing knowledge** and **tracking student progress**.

2. **Creating the Quiz Model**:

   * Walkthrough of the `Quiz` model.

     * Fields: `title`, `course`, `time_limit`.
     * Relating quizzes to courses.

3. **Creating the Question Model**:

   * Walkthrough of the `Question` model.

     * Fields: `question_text`, `question_type`.
     * Relationship to the `Quiz` model.
     * Handling multiple-choice and short-answer questions.

4. **Creating the Choice Model**:

   * Walkthrough of the `Choice` model for multiple-choice questions.

     * Fields: `choice_text`, `is_correct`.

#### **10:30 AM – 10:45 AM: Break**

---

#### **10:45 AM – 12:00 PM: Building the Quiz Interface**

1. **Quiz Form**:

   * Walkthrough on how to create a form for instructors to add quiz questions and choices.
   * Demonstrate how to use **ModelForm** for quiz and question creation.

2. **Student Quiz Interface**:

   * Create a simple interface where students can view and take quizzes.
   * Show how to capture student answers and link them to the `Progress` model.

3. **Automatic Grading for Multiple-Choice Questions**:

   * Discuss how to automatically grade quizzes by comparing selected answers with the correct ones.
   * Walkthrough of the grading function and how scores are calculated.

#### **12:00 PM – 1:00 PM: Lunch Break**

---

### **Afternoon Session: Assignment Submission and Grading System**

#### **1:00 PM – 2:30 PM: Assignment System**

1. **Creating the Assignment Model**:

   * Walkthrough of the `Assignment` model.

     * Fields: `title`, `description`, `due_date`, `file_upload`.
     * Why assignments are important for in-depth assessments.

2. **Creating the Assignment Submission Model**:

   * Walkthrough of the `AssignmentSubmission` model.

     * Fields: `file`, `grade`, `feedback`.
     * Associating student submissions with the assignments.

3. **Student Assignment Interface**:

   * Creating a simple page for students to view assignments, download instructions, and submit files.
   * Handling file uploads for assignments.

#### **2:30 PM – 3:00 PM: Grading System for Quizzes and Assignments**

1. **Manual Grading for Assignments**:

   * Discuss how instructors can manually grade assignments.
   * Provide feedback and update student grades.

2. **Creating the Grading System for Quizzes**:

   * Walkthrough on grading quizzes using the `Choice` model.
   * Automatically grade multiple-choice questions and calculate the total score.

#### **3:00 PM – 3:30 PM: Break**

---

#### **3:30 PM – 5:00 PM: Instructor Dashboard and Reporting**

1. **Creating the Instructor Dashboard**:

   * Discuss the importance of an instructor dashboard.
   * Show how to display quiz and assignment grades for each student.
   * Demonstrate how to aggregate student performance data for instructors to view.

2. **Instructor Reports**:

   * Walkthrough on generating and displaying performance reports for instructors.
   * Allow instructors to download or print student performance reports.

#### **5:00 PM – 5:30 PM: Q&A and Lab Time**

* Address any questions related to the lesson.
* Provide lab time for learners to implement the quiz, assignment, and grading features.

---

### **Homework/Assignments for Day 4**

* **Quiz Task**: Add a new quiz with multiple-choice and short-answer questions to a course. Implement grading functionality.
* **Assignment Task**: Create an assignment with a file upload. Implement the grading system and allow for manual grading of submitted assignments.

---

### **Materials Provided**

* **Code Examples**:

  * `Quiz` model, `Question` model, `Choice` model.
  * `Assignment` model and `AssignmentSubmission` model.
  * Grading functions and views.

* **Templates**:

  * `quiz_detail.html` and `assignment_detail.html` for displaying quizzes and assignments to students.

* **Instructor Dashboard Example**:

  * A basic template for displaying student performance.

---

### **Assessment for Day 4**

* **Lab Task**: Implement a quiz system and assignment submission system in your LMS.
* **Quiz**: A short quiz will be given at the end of the day to test your understanding of:

  * How to create and manage quizzes and assignments.
  * How to implement the grading system for both quizzes and assignments.

---

### **End of Day 4**

* **Closing Remarks**:
  Tomorrow, we will focus on final touches, testing, security enhancements, and preparing the LMS for deployment.
