### **Day 2: Learner Guide**

---

### **Welcome to Day 2 of the LMS Development Course!**

In this session, we’ll be building key features of your Learning Management System (LMS) that will make it functional for instructors and students. By the end of the day, you will have implemented course creation, student enrollment, and personalized user dashboards for both instructors and students.

---

### **Learning Objectives for Day 2**

By the end of this session, you will be able to:

1. **Course Management**:

   * Implement course creation functionality for instructors.
   * Display courses on the homepage and create detailed course pages.

2. **Student Enrollment**:

   * Build a system where students can enroll in courses.
   * Prevent duplicate enrollments to avoid students enrolling in the same course multiple times.

3. **User Dashboards**:

   * Design user dashboards for both instructors and students.
   * Ensure that the dashboards display personalized, relevant information based on user roles.

---

### **Agenda for the Day**

#### **Morning Session: Course Management & Enrollment System**

* **Course Creation**:
  Instructors will be able to create, edit, and manage courses.
* **Enrollment System**:
  Students can browse courses and enroll.
  Enrollment data will be stored in the database to track which student is enrolled in which course.

#### **Afternoon Session: User Dashboards & Validation**

* **Instructor Dashboard**:
  Display all courses created by the instructor.
  Include options to manage courses and view enrolled students.
* **Student Dashboard**:
  Display all courses the student is enrolled in, with progress tracking.
* **Enrollment Validation**:
  Ensure students cannot enroll in a course they have already completed.

---

### **Key Concepts Covered Today**

1. **Course Creation for Instructors**:
   Instructors should be able to easily create new courses, edit them, and delete them. You’ll create a form to capture all relevant information (title, description, price, etc.) and display this course on the student homepage.

2. **Enrollment System**:
   Students will be able to enroll in courses. An `Enrollment` model will track which student is enrolled in which course. We will also build functionality to prevent students from enrolling in the same course more than once.

3. **Dashboards**:

   * **Instructor Dashboard**: This will list all courses the instructor has created. They will also be able to manage course details and see a list of enrolled students.
   * **Student Dashboard**: The dashboard will show all courses the student is enrolled in and track their progress.

4. **Enrollment Validation**:
   To prevent duplicate enrollments, you will add logic to check if a student is already enrolled in a course before they can enroll again.

---

### **Step-by-Step Guide**

#### **1. Course Management for Instructors**

Instructors will have the ability to create, edit, and delete courses in the system. This is how you will build it:

1. **Create a Course Model**:

   * The `Course` model should contain fields like:

     * `title`, `description`, `instructor (ForeignKey)`, `price`, `category`, `thumbnail`, `is_active`.
   * Use a form to capture course data.

2. **Instructor Views**:

   * Create views to handle course creation and editing.
   * Set up the necessary permissions so that only the instructor who created a course can edit or delete it.

3. **Course List Page**:

   * Display all active courses on the homepage.
   * Create a detailed course page where students can view more information about each course.

---

#### **2. Student Enrollment**

Students will be able to enroll in available courses. Here’s how you will implement it:

1. **Create an Enrollment Model**:

   * The `Enrollment` model will track which student is enrolled in which course. Fields will include:

     * `user (ForeignKey to User model)`, `course (ForeignKey to Course model)`, `date_enrolled`, `status (active/completed)`.
2. **Enrollment Workflow**:

   * Create a view where students can browse courses and enroll.
   * Upon enrollment, an `Enrollment` record will be created.
3. **Enrollment Validation**:

   * Add validation to ensure that a student can’t enroll in the same course twice.
   * Display a message to inform the student that they’re already enrolled.

---

#### **3. User Dashboards**

You will now design personalized dashboards for both instructors and students:

1. **Instructor Dashboard**:

   * The dashboard will display a list of courses that the instructor has created.
   * You will also display the number of students enrolled in each course.
2. **Student Dashboard**:

   * Display all the courses the student is enrolled in.
   * Show course progress based on completed lessons.
   * Add a progress bar or percentage indicator.

---

#### **4. Enrollment Validation**

To prevent multiple enrollments in the same course, you’ll need to add logic to your `Enrollment` model:

1. **Check if the Student is Already Enrolled**:

   * Before allowing a student to enroll, check the `Enrollment` model to see if a record already exists for that student and course.
2. **Display a Helpful Message**:

   * If the student is already enrolled, show a message like: “You are already enrolled in this course!”

---

### **Lab Activity**

In the lab session, you will apply what you’ve learned by completing the following tasks:

1. **Course Management**:

   * Implement functionality for instructors to create, edit, and delete courses.
   * Make sure courses are displayed on the homepage for students.

2. **Enrollment System**:

   * Implement the enrollment system that allows students to enroll in courses.
   * Ensure students cannot enroll in the same course twice.

3. **Dashboards**:

   * Create dashboards for both students and instructors.
   * Display relevant information (enrolled courses, course progress for students; created courses and enrolled students for instructors).

---

### **Troubleshooting Tips**

* **If the enrollment system isn’t working**:
  Double-check the `ForeignKey` relationships between `User`, `Course`, and `Enrollment`. Make sure that you are correctly linking these models and validating enrollments.

* **If the dashboard isn’t showing the correct data**:
  Ensure that you’re querying the database correctly for each user type. Use `user.is_instructor` to differentiate between students and instructors.

* **If instructors can’t edit their courses**:
  Check if you’ve correctly set permissions so that only the instructor who created the course can modify it. Verify that the `User` object is linked correctly in the `Course` model.

---

### **Resources**

**Useful Django Documentation Links**:

1. [Models in Django](https://docs.djangoproject.com/en/stable/topics/db/models/)
2. [Forms in Django](https://docs.djangoproject.com/en/stable/topics/forms/)
3. [Django Admin Customization](https://docs.djangoproject.com/en/stable/ref/contrib/admin/)

---

### **Key Takeaways for Day 2**

* **Course Management** is crucial for instructors to manage their content effectively.
* **Enrollment System** ensures students can easily sign up for courses, and validation prevents duplicates.
* **Dashboards** offer a personalized user experience, showing relevant data for both instructors and students.
* You’ve learned how to integrate models, views, and templates to make the LMS functional.

---

### **Next Steps**

* Tomorrow, we will move on to **lesson management**, **progress tracking**, and **course completion certificates**. Make sure you’ve completed today’s tasks before tomorrow’s session to ensure smooth progress.

Good luck, and keep coding! 🚀
