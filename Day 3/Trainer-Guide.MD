### **Day 3 Trainer Guide: Lesson Management, Content Delivery & Progress Tracking**

---

#### **Overview**

Today’s session focuses on implementing key features of an **LMS**: **Lesson Management**, **Content Delivery**, and **Progress Tracking**. The goal is to equip learners with the skills to allow instructors to create and manage lessons, and for students to track their progress, with the added functionality of generating certificates upon course completion.

---

### **Trainer Objectives**

By the end of this session, the learners should:

1. Understand how to create and manage **lessons** within a course.
2. Implement **progress tracking** for each student, including marking lessons as completed.
3. Build a **progress bar** to visually represent course completion.
4. Develop the functionality to **generate certificates** for students upon course completion.

---

### **Pre-Class Preparation**

* **Review Key Concepts**:

  * Ensure that learners have completed the previous lessons on **course creation** and **enrollment**.
  * Familiarize yourself with the **WeasyPrint** library for PDF generation (if used for certificates).

* **Prepare Demo Code**:

  * Have the base Django project set up and ready.
  * Ensure models (`Course`, `Enrollment`, and `Lesson`) are created and ready to use.
  * If providing templates, have the `lesson_detail.html` and `certificate_template.html` ready for learners to download.

* **Set up Lab Environment**:

  * Ensure all required libraries are installed (e.g., `WeasyPrint` for generating certificates).
  * Verify that the learners’ environments are properly configured (database migrations, model updates).

---

### **Class Structure**

---

#### **1. Introduction (20 minutes)**

**Objective**: Set the stage for the day's lesson, emphasizing the importance of lesson management and progress tracking.

**Suggested Talking Points**:

* Explain the role of **Lesson Management** in an LMS: Lessons are the core content of any course, and instructors need an easy way to create and organize them.
* Discuss the importance of **Progress Tracking**: Tracking student progress helps both students and instructors gauge how well the course is being absorbed.
* Highlight the added value of **Certificates** in an LMS: They act as proof of course completion and can motivate students to finish their courses.

**Demonstrate Key Features**:

* Show an example of a course with multiple lessons.
* Show how progress tracking would look in the LMS (e.g., a visual representation like a progress bar).

---

#### **2. Lab Task 1: Create the `Lesson` Model and `LessonForm` (40 minutes)**

**Objective**: Teach learners how to create a lesson model and form for instructors to add lessons to a course.

**Key Steps**:

1. **Lesson Model**:

   * Explain the structure of the `Lesson` model: title, content, video URL, and course association.
   * Discuss how **ForeignKey** relationships work in Django, especially between **Lesson** and **Course**.

2. **Lesson Form**:

   * Walk through creating a `LessonForm` using Django’s `ModelForm`.
   * Explain the benefits of using **ModelForm** for easier form creation and validation.

**Teaching Tips**:

* Show learners how to test their models in Django Admin, making sure that they can create and manage lessons from there.
* Emphasize the flexibility of Django’s form handling and how **ModelForm** can automatically handle most of the validation and saving.

---

#### **3. Lab Task 2: Display Lessons on the Student Dashboard (40 minutes)**

**Objective**: Teach learners how to display lesson details to students, including content and video.

**Key Steps**:

1. **Create Lesson Detail View**:

   * Walk through the code to create a **lesson_detail** view, explaining how to use `get_object_or_404` to fetch the lesson from the database.
   * Discuss how the view renders the **lesson_detail.html** template and passes the lesson data to it.

2. **Create the `lesson_detail.html` Template**:

   * Walk through the HTML template that displays the lesson’s content and embedded video (if provided).
   * Show how to conditionally render the video using `{% if lesson.video_url %}`.

**Teaching Tips**:

* Use a live coding demo to show how easy it is to display dynamic content in Django templates.
* Encourage learners to style the lesson page to improve the user experience (basic styling for video and content).

---

#### **4. Lab Task 3: Implement the `Progress` Model (40 minutes)**

**Objective**: Teach learners how to create a `Progress` model to track students’ lesson completion.

**Key Steps**:

1. **Progress Model**:

   * Explain how the `Progress` model tracks whether a student has completed a lesson.
   * Walk through the creation of the `Progress` model, emphasizing the `completed` boolean field and the `completion_date` timestamp.

2. **Marking Lessons as Complete**:

   * Show how the `mark_complete` view is used to mark lessons as completed by a student. Explain how the `Progress` model is updated when a student marks a lesson as complete.

**Teaching Tips**:

* Encourage learners to explore the `Progress` model in Django Admin to see the status of each lesson for different students.
* Walk learners through testing the completion status on the backend, ensuring the model saves correctly.

**Lab Challenge**: Ask learners to manually mark some lessons as completed in the Django Admin and view the data in the database.

---

#### **5. Lab Task 4: Display a Progress Bar on the Student Dashboard (40 minutes)**

**Objective**: Show how to create a visual progress bar that displays course completion for students.

**Key Steps**:

1. **Progress Calculation**:

   * Walk through the code for calculating the percentage of completed lessons in a course. Explain the logic behind `calculate_progress`.

2. **Display the Progress Bar**:

   * Show learners how to display the progress as a percentage on the student dashboard using HTML and inline styles for the progress bar.
   * Discuss how Django templates pass the percentage to the frontend.

**Teaching Tips**:

* Demonstrate how to use basic CSS to style the progress bar (e.g., using background colors or gradients to represent progress).
* Encourage learners to implement interactive elements (like animations) to make the progress bar more dynamic.

**Lab Challenge**: Ask learners to test the progress bar by marking lessons as complete and refreshing the student dashboard to see if the progress bar updates.

---

#### **6. Lab Task 5: Generate a Completion Certificate (60 minutes)**

**Objective**: Teach learners how to generate PDF certificates when a student completes a course.

**Key Steps**:

1. **Install `WeasyPrint`**:

   * Walk learners through installing **WeasyPrint** for PDF generation. Ensure they understand why it’s necessary for generating certificates.

2. **Create Certificate Generation Logic**:

   * Walk through the certificate generation function. Explain how **WeasyPrint** works with HTML templates to generate PDFs.
   * Discuss how to pass context to the template to personalize the certificate with the student's name, course title, and completion date.

3. **Trigger Certificate Generation**:

   * Show how to trigger certificate generation once a course is completed by checking if all lessons are marked as complete.

**Teaching Tips**:

* Demonstrate how the PDF certificate can be dynamically generated and returned to the user as an HTTP response.
* Walk through the styling of the certificate template and offer tips for improving design (e.g., including the instructor's signature, using professional fonts).

**Lab Challenge**: Ask learners to test the certificate generation by completing a course and downloading the PDF certificate.

---

### **Wrap-Up (20 minutes)**

**Recap**: Summarize what learners have accomplished today:

1. Created a `Lesson` model and form for instructors.
2. Implemented lesson detail pages and media (video/audio).
3. Implemented a progress tracking system.
4. Added a progress bar to display course completion.
5. Developed a PDF certificate generation system.

**Q&A**: Open the floor for questions. Provide guidance on any specific challenges learners faced during the lab.

---

### **Closing Notes for Trainers**

* **Encourage experimentation**: This is a highly interactive lab, so encourage learners to try out additional features like adding quizzes or assignments.
* **Provide real-world examples**: Share examples of how these features are used in professional environments (e.g., Coursera, Udemy).
* **Test your learners' understanding**: During breaks or at the end, ask learners to explain key concepts like **progress tracking** and **certificate generation** in their own words.

---

By following this guide, you’ll be able to effectively teach and guide your learners in implementing core LMS functionality such as lesson management, progress tracking, and certificate generation.
