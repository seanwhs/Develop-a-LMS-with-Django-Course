### **Day 2: Readme**

---

### **Course Overview**

**Day 2 Focus**: Today, we will be diving deeper into building the core functionalities of the Learning Management System (LMS). The main objectives for Day 2 are:

1. **Course Management**:

   * Instructors will be able to create, edit, and manage courses in the LMS.
   * Students will be able to browse and view courses, and enroll in them.
2. **Enrollment System**:

   * Students can enroll in courses.
   * Instructors can view and manage enrollments.
3. **User Dashboards**:

   * Both students and instructors will have personalized dashboards that help them keep track of their courses and progress.

By the end of Day 2, you will have a functioning system where users can interact with courses, enroll in them, and view/manage their dashboard. We will also implement a basic enrollment validation system to ensure students cannot enroll in the same course multiple times.

---

### **Learning Objectives**

By the end of Day 2, learners should be able to:

* Implement **Course Creation** functionality for instructors.
* Display all available courses on the homepage.
* Implement **Student Enrollment** into courses.
* Create personalized **User Dashboards** for both instructors and students.
* Add basic **enrollment validation** to ensure students can't enroll in a course they have already completed.

---

### **Agenda**

**Morning Session:**

1. **Course Management System**:

   * Course creation and management for instructors.
   * Displaying courses on the homepage.
   * Implementing course detail pages for students.

2. **Implement Enrollment System**:

   * Creating an enrollment model and form.
   * Allowing students to enroll in courses.

**Afternoon Session:**

1. **User Dashboards**:

   * Instructor Dashboard: View created courses, enrolled students, and course progress.
   * Student Dashboard: View enrolled courses and track progress.

2. **Enrollment Validation**:

   * Ensure that students cannot enroll in a course they've already completed.

**Evening Session:**

1. **Lab Exercise**:

   * Implement Course Management, Enrollment, and Dashboards.
   * Code review and Q&A session.

---

### **Pre-Requisites**

Before starting Day 2:

* Ensure that the Django project from Day 1 is up and running.
* The basic models for `User`, `Course`, `Lesson`, and `Enrollment` should be implemented.
* The Django admin interface should be functional for managing these models.

If you have not completed the Day 1 tasks, please revisit them before starting today's lessons.

---

### **Resources**

**Key References for Today:**

1. **Django Documentation on Models**:
   [Django Models](https://docs.djangoproject.com/en/stable/topics/db/models/)

2. **Django Forms**:
   [Django Forms](https://docs.djangoproject.com/en/stable/topics/forms/)

3. **Django Admin Customization**:
   [Django Admin](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)

4. **GitHub Repository for the Project**:

   * The repository from Day 1 should be up-to-date and reflect the changes made in the previous session.

---

### **Key Concepts Covered Today**

1. **Course Management**:

   * How to create, edit, and manage courses.
   * Building forms to handle course input from instructors.

2. **Enrollment System**:

   * Designing an `Enrollment` model to track student enrollments.
   * Allowing students to enroll in courses and preventing multiple enrollments.

3. **User Dashboards**:

   * How to design simple dashboards that cater to both instructors and students.
   * Displaying data specific to each user.

4. **Data Validation**:

   * Implementing business logic such as checking for duplicate enrollments to improve user experience.

---

### **Lab Work for Today**

After going through the morning and afternoon sessions, you will be expected to complete the following tasks in the lab:

1. **Instructor Course Management**:

   * Implement the ability for instructors to create, edit, and delete courses.
   * Ensure courses are displayed on the homepage for students to browse.

2. **Student Enrollment System**:

   * Allow students to enroll in courses.
   * Prevent students from enrolling in the same course more than once.

3. **User Dashboards**:

   * Build a dashboard for both instructors and students to display their courses and enrollment status.

---

### **Troubleshooting and Common Issues**

1. **Course Creation Issues**:
   If instructors cannot create courses, make sure you have correctly linked the `Course` model to the `User` model using `ForeignKey`. Ensure the correct form is being used for the course creation process.

2. **Enrollment Issues**:
   If students are able to enroll in the same course multiple times, check the logic in your `Enrollment` model and make sure you’re properly checking if a student is already enrolled before allowing them to enroll again.

3. **Dashboard Display Problems**:
   If dashboards aren’t showing the correct data, ensure you’re querying the data using `ForeignKey` relationships correctly, and that you’re passing the necessary context to the template.

---

### **Wrap-Up for Day 2**

At the end of the day, we will have covered:

* Creating and managing courses.
* Enabling students to enroll in courses.
* Implementing dashboards for students and instructors.
* Validating course enrollments to ensure students only enroll once.

After completing today's tasks, be prepared to review your code and discuss any issues in the evening Q&A session. Tomorrow, we will continue to expand on this by adding lessons, progress tracking, and certificates for course completion.

---

**Good luck, and happy coding!** 🚀
