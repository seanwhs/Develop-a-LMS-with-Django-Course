### **Day 2: Lesson Plan - Course Management, Enrollment, and Dashboards**

---

### **Objective:**

By the end of Day 2, learners will be able to:

1. Implement a **Course Management System** allowing instructors to create and manage courses.
2. Build a **Student Enrollment System** where students can browse and enroll in courses.
3. Design and implement **User Dashboards** for both instructors and students, displaying relevant data and progress.

---

### **Lesson Overview**

* **Total Duration**: 6 hours
* **Morning Session**: 3 hours

  * Course Management and Enrollment System
  * Instructor Course Creation and Editing
  * Basic Course Display for Students
* **Afternoon Session**: 3 hours

  * User Dashboards (Instructor and Student)
  * Enrollment Validation
  * Implementing Course List and Enrollment Features

---

### **Lesson Breakdown**

---

#### **Morning Session (3 Hours)**

---

**1. Introduction to Course Management and Enrollment System (30 minutes)**

* **Objective**: Introduce the key concepts of course management, instructor roles, and student enrollment.
* **Topics**:

  * Course creation and attributes (title, description, instructor, price, etc.)
  * The relationship between users (instructors) and courses
  * Creating, editing, and deleting courses
  * Student enrollment logic: preventing duplicates, tracking enrollments
  * Overview of the instructor and student dashboards
* **Learning Outcome**: Understand the overall flow of how instructors manage courses and how students enroll.

---

**2. Course Model & Forms (1 hour)**

* **Objective**: Learners will build a `Course` model and create the corresponding form for course creation.
* **Topics**:

  * Designing the `Course` model with Django fields
  * Extending the `User` model to link instructors to courses
  * Creating a `CourseForm` to capture course details from instructors
  * Adding the `create_course` view and displaying the form in templates
* **Hands-on**: Learners will implement the `Course` model and form.
* **Outcome**: Instructors can create new courses with relevant data like title, description, and price.

---

**3. Implementing the Enrollment System (1 hour)**

* **Objective**: Learn how to allow students to enroll in courses and track the enrollments.
* **Topics**:

  * Creating the `Enrollment` model
  * Connecting the `Enrollment` model with `User` and `Course`
  * Creating views for student enrollment and validation (to prevent duplicate enrollments)
  * Creating templates to display the "Enroll" button and handle student actions
* **Hands-on**: Learners will implement the `Enrollment` model and a view that allows students to enroll in courses.
* **Outcome**: Students can enroll in courses, and enrollment data is correctly tracked.

---

**4. Implementing Course List Page (30 minutes)**

* **Objective**: Create a page to list all available active courses for students.
* **Topics**:

  * Building the course list view to display active courses
  * Displaying course details on the homepage or a dedicated page
  * Implementing pagination or filters (optional)
* **Hands-on**: Learners will create a page that displays all available courses.
* **Outcome**: Students can browse available courses.

---

#### **Afternoon Session (3 Hours)**

---

**5. User Dashboards for Instructor and Student (1 hour)**

* **Objective**: Develop dashboards for instructors and students to display their relevant data.
* **Topics**:

  * Designing the **Instructor Dashboard** to show all created courses
  * Designing the **Student Dashboard** to show enrolled courses and progress
  * Creating views and templates for each dashboard
* **Hands-on**: Learners will implement the dashboards using Django's querysets to display relevant information for instructors and students.
* **Outcome**: Instructors can see a list of their courses and students can track their enrollments and progress.

---

**6. Implementing Enrollment Validation (30 minutes)**

* **Objective**: Prevent students from enrolling in the same course multiple times.
* **Topics**:

  * Checking if a student is already enrolled in a course
  * Showing a message or preventing a second enrollment attempt
  * Optional: Showing enrollment status (active/inactive) for students
* **Hands-on**: Learners will modify the `enroll` view to check for duplicate enrollments and display appropriate messages.
* **Outcome**: Students can only enroll once in a course.

---

**7. Testing & Debugging (30 minutes)**

* **Objective**: Review and debug the features implemented throughout the day.
* **Activities**:

  * Test the functionality of course creation, student enrollment, and dashboards.
  * Ensure that all views and templates work as expected.
  * Debug common issues such as form errors, missing database fields, or incorrect query results.
* **Hands-on**: Learners will run through the entire workflow (create courses, enroll in courses, view dashboards) and test for errors.
* **Outcome**: Ensure everything works as expected before moving on to the next day.

---

**8. Wrap-up and Q&A (30 minutes)**

* **Objective**: Review key concepts from the day and answer any questions.
* **Topics**:

  * Review of course management and enrollment
  * Recap of user dashboards and how they benefit both instructors and students
  * Address any questions or challenges learners faced during the lab
* **Outcome**: Learners are confident in the features they’ve built and are prepared to move on to the next day.

---

### **Materials Needed:**

* A **working Django project** (set up from Day 1)
* Access to **GitHub or GitLab** for version control
* A **text editor** like VS Code
* **Django documentation** (for reference)

---

### **Assessment:**

* **Formative**: Ongoing assessment through hands-on activities in the lab. Trainer should provide feedback as learners complete tasks.
* **Summative**: At the end of the session, learners should have working features of:

  * Course creation and management
  * Student enrollment and validation
  * Personalized dashboards for instructors and students

---

### **Learning Resources:**

* **Django Documentation**: [https://docs.djangoproject.com/en/stable/](https://docs.djangoproject.com/en/stable/)
* **Django Models and Forms Tutorial**: [https://realpython.com/django-forms/#using-modelforms](https://realpython.com/django-forms/#using-modelforms)
* **Django Views and Templates**: [https://www.djangoproject.com/start/](https://www.djangoproject.com/start/)

---

### **End of Lesson Plan**

At the end of the day, learners will have successfully implemented a **course management system**, **student enrollment** system, and **user dashboards**. They will have the foundational tools necessary to manage courses and track student progress in a Learning Management System.
