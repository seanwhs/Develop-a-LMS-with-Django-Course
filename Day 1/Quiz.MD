### **Day 1 Quiz - Project Setup, Core Architecture, and User Authentication**

---

#### **Objective**:

Assess learners' understanding of **Project Setup**, **Core Architecture**, and **User Authentication** functionalities developed during Day 1.

---

### **Multiple Choice Questions (MCQs)**

1. **What is the purpose of setting up a virtual environment in a Django project?**
   a) To install Django automatically
   b) To manage project dependencies separately from the global Python environment
   c) To store project files
   d) To create an isolated server for production

   **Answer**: b) To manage project dependencies separately from the global Python environment

---

2. **Which Django command is used to create a new Django project?**
   a) `python manage.py startproject`
   b) `django-admin startproject`
   c) `django-admin startapp`
   d) `python manage.py startapp`

   **Answer**: b) `django-admin startproject`

---

3. **Which of the following is used to define user roles (like Instructor or Student) in the LMS?**
   a) `User` model
   b) `AbstractUser` model
   c) `Admin` model
   d) `Permissions` model

   **Answer**: b) `AbstractUser` model

---

4. **Which file in the Django project is responsible for configuring settings such as database connection, middleware, and installed apps?**
   a) `models.py`
   b) `views.py`
   c) `settings.py`
   d) `urls.py`

   **Answer**: c) `settings.py`

---

5. **What is the purpose of the `makemigrations` command in Django?**
   a) To run the migrations and apply changes to the database
   b) To create the initial database schema
   c) To generate migration files based on model changes
   d) To delete migrations from the project

   **Answer**: c) To generate migration files based on model changes

---

6. **What does the `ForeignKey` in the `Enrollment` model represent?**
   a) A link to an external database
   b) A one-to-one relationship between two models
   c) A many-to-one relationship between two models
   d) A one-to-many relationship between two models

   **Answer**: c) A many-to-one relationship between two models

---

### **True/False Questions**

7. **True or False**: The `User` model in Django is highly customizable, and you can add extra fields to it using the `AbstractUser` class.

   **Answer**: True

---

8. **True or False**: The `Enrollment` model should link both the `User` and `Course` models to track which students are enrolled in which courses.

   **Answer**: True

---

9. **True or False**: You do not need to run migrations after creating or modifying models in Django, as the database updates automatically.

   **Answer**: False

---

10. **True or False**: The Django admin interface allows you to manage and manipulate data in the database, such as creating, editing, and deleting records for models.

**Answer**: True

---

### **Short Answer Questions**

11. **Explain the role of the `AbstractUser` class in customizing the Django `User` model.**

**Sample Answer**:
The `AbstractUser` class allows you to extend Django's built-in `User` model by adding additional fields, such as `is_instructor`, `profile_picture`, etc. It provides a customizable base for the `User` model while retaining all of the default functionalities provided by the `User` model, such as authentication and permissions.

---

12. **What is the purpose of a `ForeignKey` in a Django model like `Enrollment`? How is it different from `ManyToManyField`?**

**Sample Answer**:
A `ForeignKey` is used to establish a one-to-many relationship between models. In the `Enrollment` model, for example, it links a student (`User`) to a course (`Course`), indicating that one student can enroll in many courses, but each enrollment record corresponds to one student and one course.
On the other hand, a `ManyToManyField` is used when both sides of the relationship can have multiple connections. For example, if a student can enroll in multiple courses and each course can have multiple students, a `ManyToManyField` could be used. In `ForeignKey`, the "many" side (enrollments) refers to the "one" side (students or courses).

---

13. **Why is it important to use version control (like Git) when working on a Django project?**

**Sample Answer**:
Version control helps to track changes made to the codebase over time, providing a history of edits and enabling collaboration among multiple developers. It ensures that developers can roll back to a previous version of the project if something breaks and allows them to work on separate features without interfering with each other’s work. Git also facilitates deploying code to different environments by ensuring the latest code is always versioned and properly stored.

---

14. **How does Django's admin interface simplify managing the LMS?**

**Sample Answer**:
Django's admin interface allows instructors, admins, and even developers to manage key aspects of the LMS (like users, courses, and enrollments) directly from a web-based interface. It automatically generates forms for models, making it easier to add, edit, or delete data. This interface can be customized to fit the specific needs of the application, ensuring that admins can manage the system efficiently without needing to directly interact with the database.

---

15. **What would be a good use case for extending the `User` model with a custom field like `is_instructor`?**

**Sample Answer**:
Extending the `User` model with a custom field like `is_instructor` would allow you to easily distinguish between students and instructors. This field could be used for role-based access control, enabling different permissions or access levels within the LMS. For example, instructors might have the ability to create, edit, and manage courses, while students can only enroll in and view courses. The `is_instructor` field allows the system to automatically determine a user’s role and restrict access to certain functionalities accordingly.

---

### **Practical Task** (Optional)

**Task**:
Using Django's admin interface, add a new instructor to the system, create a course, and enroll the instructor in the course. Verify that the `Enrollment` model correctly reflects the course and the instructor's enrollment.

---

### **Quiz Grading Criteria:**

* **Multiple Choice**: 1 point per correct answer.
* **True/False**: 1 point per correct answer.
* **Short Answer**: Up to 2 points per question, graded based on clarity and completeness of the response.
* **Practical Task**: 5 points for successful completion of creating a course and enrollment record in the database.

---

### **Conclusion:**

* **Quiz Duration**: 30-45 minutes
* **Total Score**: 20 points

---

This Day 1 quiz tests learners' understanding of the fundamental concepts such as setting up the Django project, configuring the `User` model, understanding core relationships like `ForeignKey`, and the basics of the Django admin interface. It ensures learners are equipped with the foundational knowledge to move forward in building the LMS.
