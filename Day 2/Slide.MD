### **Day 2: Course Management, Enrollment, and Dashboards**

**Slides**

---

### **Slide 1: Welcome to Day 2!**

**Topic:**
Course Management, Enrollment System, and Dashboards

* Today, we'll dive deeper into building the core functionalities for our Learning Management System (LMS).
* We’ll implement:

  * Course creation and management for instructors.
  * Student enrollment functionality.
  * Personalized user dashboards for both instructors and students.

---

### **Slide 2: Course Management System**

**Instructor's Role**:

* Instructors should be able to **create, edit, and manage courses**.

**Course Model**:

* Fields:

  * `title`, `description`, `instructor (ForeignKey)`, `price`, `category`, `thumbnail`, `is_active`.
* Instructors should only be able to manage courses they have created.

**Course Display**:

* Students will see the list of available courses on the homepage.
* Implement a course detail page with more information.

---

### **Slide 3: Student Enrollment**

**Student’s Role**:

* Students should be able to **browse available courses** and **enroll**.

**Enrollment Model**:

* Fields:

  * `user (ForeignKey)`, `course (ForeignKey)`, `date_enrolled`, `status (active/completed)`.
* Enrollments track a student’s participation in each course.

**Enrollment Validation**:

* Prevent students from enrolling in a course they’ve already completed.
* Enrolled courses should be visible in the student dashboard.

---

### **Slide 4: User Dashboards**

**Instructor Dashboard**:

* List all courses created by the instructor.
* View and manage enrolled students.

**Student Dashboard**:

* Display enrolled courses.
* Track progress for each course.

  * **Example**: “You’ve completed 50% of the course.”

**Dashboards**:

* Personalization is key! Instructors and students will see only the relevant information.

---

### **Slide 5: Implementing Course Creation (Instructor)**

**Instructor's Workflow**:

1. Instructors log in and navigate to the "Create Course" page.
2. Fill in:

   * Course title, description, price, category, etc.
   * Upload a course thumbnail.
3. Submit to create a course that gets displayed on the student homepage.

**Instructor Access**:

* Only instructors who created a course can edit or delete it.

---

### **Slide 6: Enrollment System**

**How Enrollment Works**:

* Students can **enroll** in available courses.
* Enrollment records should capture:

  * The student’s user ID.
  * The course they’re enrolling in.
  * The enrollment status.

**Enrollment Validation**:

* Prevent multiple enrollments by checking if the student is already enrolled in the course.
* **Example**:

  * If a student tries to enroll in the same course twice, show a message:
  * “You’re already enrolled in this course!”

---

### **Slide 7: Building the Instructor Dashboard**

**Instructor Dashboard Features**:

* **My Courses**: List of all courses created by the instructor.
* **Manage Enrollments**: View students enrolled in each course.
* **Edit Course**: Ability to modify course details.

**Additional Features**:

* Display the current status of each course (Active, Inactive).
* Option to view student progress.

---

### **Slide 8: Building the Student Dashboard**

**Student Dashboard Features**:

* **Enrolled Courses**: List of all courses the student is enrolled in.
* **Progress Tracking**: Show completion percentage based on lessons completed.
* **Enroll in New Courses**: Browse and enroll in new courses available on the platform.

**Key Interaction**:

* Students should only see courses they are enrolled in.
* Display completion percentages and remaining lessons.

---

### **Slide 9: Putting It All Together**

**Summary of Features Built Today**:

1. **Course Management**: Instructors can create and manage courses.
2. **Enrollment System**: Students can enroll and manage their courses.
3. **User Dashboards**:

   * Instructors can view their courses and students.
   * Students can view enrolled courses and track progress.

**What’s Next**:
Tomorrow, we’ll build on this system with lesson creation, progress tracking, and the ability to issue course completion certificates.

---

### **Slide 10: Key Takeaways**

1. **Course Management** is essential for instructors to control their content.
2. **Enrollment Validation** ensures students only enroll in courses they haven’t completed yet.
3. **Dashboards** are a powerful way to give instructors and students a personalized experience.

---

### **Slide 11: Lab Exercise (After Class)**

**Lab Exercise**:

1. Implement **Course Management**:

   * Instructors should be able to create and manage courses.
   * Display all available courses on the homepage.
2. Set up **Student Enrollment**:

   * Allow students to enroll in courses.
   * Prevent duplicate enrollments.
3. Implement **User Dashboards**:

   * Create basic dashboards for both instructors and students.

---

### **Slide 12: Resources**

**Django Documentation Links**:

1. [Models](https://docs.djangoproject.com/en/stable/topics/db/models/)
2. [Forms in Django](https://docs.djangoproject.com/en/stable/topics/forms/)
3. [Admin Interface Customization](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)

---

### **Slide 13: Questions?**

**Ask the Learners**:

* Do you have any questions about today’s topics?
* Are you ready to dive into the lab exercise?

**End of Day 2**
Let's keep coding! 🚀
