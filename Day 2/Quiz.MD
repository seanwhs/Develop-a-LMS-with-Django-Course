### **Day 2 Quiz - Course Management, Enrollment, and Dashboards**

---

#### **Objective**:

Assess learners' understanding of **Course Management**, **Student Enrollment**, and **User Dashboards** functionalities built during Day 2.

---

### **Multiple Choice Questions (MCQs)**

1. **What is the primary role of the `Enrollment` model in an LMS?**
   a) To store course content like text and videos
   b) To track which courses a user is enrolled in
   c) To manage user authentication
   d) To manage payment information for courses

   **Answer**: b) To track which courses a user is enrolled in

---

2. **Which of the following is NOT a valid field for the `Course` model?**
   a) `title`
   b) `description`
   c) `is_active`
   d) `password`

   **Answer**: d) `password`

---

3. **When implementing a course creation form, which Django feature is typically used to automatically generate a form for a model?**
   a) `ModelForm`
   b) `FormView`
   c) `CharField`
   d) `ModelChoiceField`

   **Answer**: a) `ModelForm`

---

4. **Which Django function is used to retrieve all active courses for display to students on the homepage?**
   a) `filter()`
   b) `get()`
   c) `select_related()`
   d) `order_by()`

   **Answer**: a) `filter()`

---

5. **What is the purpose of the `ForeignKey` field in Django models like `Course` and `Enrollment`?**
   a) To define a one-to-one relationship between two models
   b) To create a many-to-many relationship
   c) To define a one-to-many relationship
   d) To store user credentials securely

   **Answer**: c) To define a one-to-many relationship

---

6. **In the context of course enrollment, what would you use to prevent a student from enrolling in the same course multiple times?**
   a) `unique()` query
   b) `unique_together` constraint
   c) `exclude()` filter
   d) `if` condition in the view

   **Answer**: b) `unique_together` constraint

---

### **True/False Questions**

7. **True or False**: The `Instructor Dashboard` should only display courses created by the currently logged-in instructor.

   **Answer**: True

---

8. **True or False**: A `ModelForm` is a special kind of Django form that binds form fields to a database model automatically.

   **Answer**: True

---

9. **True or False**: The `Enrollment` model should store both the student's ID and the course ID to establish the relationship between the two entities.

   **Answer**: True

---

10. **True or False**: Students can enroll in any course without any checks for previous enrollments.

**Answer**: False

---

### **Short Answer Questions**

11. **Explain how Django’s `ForeignKey` works in the `Enrollment` model.**

**Sample Answer**:
The `ForeignKey` field in the `Enrollment` model establishes a **one-to-many relationship** between students and courses. It links the `Enrollment` model to both the `User` (student) model and the `Course` model. This means each student can be enrolled in multiple courses, and each course can have multiple students. However, a specific student’s enrollment in a specific course is recorded once in the `Enrollment` model.

---

12. **What would be a good reason for using a dashboard for both instructors and students in an LMS?**

**Sample Answer**:
Dashboards provide a personalized view of the LMS for both instructors and students. For instructors, the dashboard shows all the courses they have created and their student enrollments, while for students, it shows their enrolled courses and progress. This makes navigation more efficient and allows users to manage and track their activities within the LMS.

---

13. **Describe the role of the `CourseForm` in Django and its connection to the `Course` model.**

**Sample Answer**:
The `CourseForm` is a **ModelForm** in Django that automatically generates form fields based on the `Course` model’s fields. It simplifies course creation by linking the form directly to the model’s attributes, ensuring that when an instructor submits the form, the data gets saved directly into the database. This form provides an easy and structured way to capture course information from instructors.

---

14. **How would you handle the case where a student tries to enroll in the same course more than once?**

**Sample Answer**:
To prevent duplicate enrollments, I would check if the student is already enrolled in the course before allowing the enrollment to proceed. This can be done by querying the `Enrollment` model to see if the combination of the student (`user`) and course (`course`) already exists. If it does, I would display a message informing the student that they are already enrolled in the course.

---

15. **In your opinion, why is it essential to have role-based access control (RBAC) in an LMS (for example, limiting course creation to instructors only)?**

**Sample Answer**:
Role-based access control is essential to maintain the integrity and security of the system. It ensures that only authorized users can perform specific actions. For instance, instructors should be the only users who can create or edit courses, while students should only be able to view and enroll in courses. This prevents unauthorized access and maintains the structure and functionality of the LMS.

---

### **Practical Task** (Optional)

**Task**:
Create a new `Course` instance using Django's admin interface or by using the Django shell. Then, enroll a student in the course through the admin or a custom view. After enrolling, verify that the student's enrollment status is correctly updated in the `Enrollment` model.

---

### **Quiz Grading Criteria:**

* **Multiple Choice**: 1 point per correct answer.
* **True/False**: 1 point per correct answer.
* **Short Answer**: Up to 2 points per question, graded based on clarity and completeness of the response.
* **Practical Task**: 5 points for successful implementation of course creation and enrollment, with proper validation.

---

### **Conclusion:**

* **Quiz Duration**: 30-45 minutes
* **Total Score**: 20 points

---

This quiz covers the essential concepts learned during Day 2, including models, form handling, and validation. It ensures learners grasp the core functionalities of building a course management system and user dashboards in an LMS.
