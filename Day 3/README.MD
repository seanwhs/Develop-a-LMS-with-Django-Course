### **Day 3: ReadMe - Lesson Management, Content Delivery & Progress Tracking**

---

#### **Objective**:

By the end of Day 3, learners will be able to implement **Lesson Management**, **Content Delivery**, and **Progress Tracking** features in the Learning Management System (LMS). You will learn how to create and display lessons, track student progress, and manage course completion.

---

### **Key Concepts Covered**:

1. **Lesson Management**:

   * How to create, store, and display lessons in the LMS.
   * The use of Django forms to handle lesson creation by instructors.

2. **Content Delivery**:

   * How to deliver video lessons, text-based lessons, and downloadable resources (PDFs, slides) to students.
   * Embedding video players in the lesson detail view.

3. **Progress Tracking**:

   * How to track student progress on individual lessons and entire courses.
   * How to implement a progress bar to display course completion.
   * Generating a **Completion Certificate** once the course is finished.

---

### **Learning Objectives**:

By the end of Day 3, learners will be able to:

* **Create Lessons**: Enable instructors to create lessons, each containing video content, text, and downloadable resources.
* **Display Lessons**: Provide a detailed lesson page for students that shows lesson content and media (e.g., videos and documents).
* **Track Progress**: Implement a system that tracks student progress on each lesson and calculates the overall completion percentage of the course.
* **Generate Certificates**: Automatically issue a **Certificate of Completion** for students who complete the course.
* **Use Django Models and Forms**: Understand how Django's `ModelForm` works to simplify the creation of forms tied to models.

---

### **Schedule for Day 3**:

1. **Morning Session: Lesson Creation & Content Delivery**

   * **Lesson Model & Form**: Introduction to the `Lesson` model and form creation for instructors to input lesson data.
   * **Displaying Lessons**: Create a lesson detail page where students can view the lesson content, videos, and download materials.
2. **Afternoon Session: Progress Tracking System**

   * **Progress Model**: Introduce a `Progress` model to track a student’s completion of individual lessons and courses.
   * **Progress Bar**: Display a progress bar on the student dashboard showing overall course completion.
3. **Evening Session: Course Completion & Certificate Generation**

   * **Course Completion Logic**: Set up the logic for determining when a student has completed a course (i.e., when all lessons are marked as complete).
   * **Certificate Generation**: Use tools like `WeasyPrint` to generate PDF certificates once the course is completed.

---

### **Resources**:

* **Django Official Documentation**: [Django Models](https://docs.djangoproject.com/en/stable/topics/db/models/)
* **Django Forms**: [Django Forms Documentation](https://docs.djangoproject.com/en/stable/topics/forms/)
* **WeasyPrint (PDF Generation)**: [WeasyPrint Docs](https://weasyprint.readthedocs.io/en/stable/)

---

### **Expected Deliverables**:

* **Lesson Model and Form**: A form where instructors can create lessons, and the lessons will be saved in the database.
* **Lesson Detail View**: A view where students can access lessons, watch videos, read lesson texts, and download related resources.
* **Progress Model**: A model that tracks whether a student has completed each lesson and calculates the overall course completion.
* **Certificate Generation**: A feature that generates a PDF certificate for students who complete all the lessons in a course.

---

### **Steps to Complete Day 3 Tasks**:

1. **Create the `Lesson` model**:
   Define a `Lesson` model that will store details like title, content (text), video URL, and associated course. Ensure that this model uses a `ForeignKey` to link it to the `Course` model.

2. **Create a `LessonForm`**:
   Develop a `ModelForm` for the `Lesson` model that allows instructors to create new lessons through a user-friendly form.

3. **Create the lesson detail page**:
   Design a page where students can view the lesson's content, watch videos, and download files. This page should be part of the student dashboard.

4. **Track Student Progress**:
   Implement a `Progress` model that links students to lessons and tracks whether they have completed them. Use a boolean field (e.g., `completed = True/False`) to track progress for each lesson.

5. **Create a Progress Bar**:
   Implement a visual progress bar that updates as students complete lessons. This bar should be visible in the student's dashboard and reflect the percentage of course completion based on the number of completed lessons.

6. **Generate Completion Certificates**:
   Once a student completes all the lessons in a course, generate a certificate (using a library like `WeasyPrint`). The certificate should include the student's name, course title, completion date, and a unique certificate number.

---

### **Key Models & Code Snippets**:

1. **Lesson Model**:

```python
class Lesson(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    video_url = models.URLField(null=True, blank=True)
    course = models.ForeignKey(Course, related_name="lessons", on_delete=models.CASCADE)
    
    def __str__(self):
        return self.title
```

2. **Progress Model**:

```python
class Progress(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)
    completion_date = models.DateTimeField(null=True, blank=True)

    def __str__(self):
        return f'{self.user.username} progress on {self.lesson.title}'
```

3. **Certificate Generation Example (WeasyPrint)**:

```python
from weasyprint import HTML
from django.template.loader import render_to_string

def generate_certificate(user, course):
    context = {
        'user': user,
        'course': course,
        'completion_date': timezone.now().date(),
    }
    html_string = render_to_string('certificate_template.html', context)
    pdf = HTML(string=html_string).write_pdf()
    return pdf
```

---

### **Assessment**:

* **Practical Application**:
  Ensure you complete the tasks of creating the lesson management system, progress tracking, and course completion features as described. Make sure you can generate a certificate after completing the course.

* **Quiz**:
  At the end of Day 3, a quiz will be provided to assess your understanding of the concepts like lesson management, progress tracking, and course completion.

---

### **Next Steps**:

After completing Day 3, the focus will shift towards enhancing the LMS with **Quizzes**, **Assignments**, and **Grading Systems** on Day 4, where students will have the opportunity to be assessed within the LMS.

---

### **Conclusion**:

Day 3's focus on **Lesson Management** and **Progress Tracking** equips you with the tools needed to build core educational features in the LMS. You will be able to manage lessons, track student progress, and issue completion certificates. These features lay the foundation for interactive learning and user engagement in your LMS.
