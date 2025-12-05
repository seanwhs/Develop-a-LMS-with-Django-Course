## **Day 3: Lesson Management, Content Delivery & Progress Tracking**

*Learning Management System with Django*

---

### **Slide 1: Welcome to Day 3**

* **Title**: Lesson Management, Content Delivery, and Progress Tracking
* **Objective**:
  Learn how to create and manage lessons, deliver content to students, and track their progress throughout a course.

---

### **Slide 2: Today's Agenda**

* **Morning**:

  * Introduction to **Lesson Management**
  * Creating and Displaying Lessons
  * Lesson Forms and Admin Interface

* **Afternoon**:

  * Implementing **Progress Tracking**
  * Progress Model and Tracking Student Completion

* **Evening**:

  * **Course Completion**
  * **Certificate Generation**

---

### **Slide 3: Lesson Management Overview**

* **What is Lesson Management?**

  * Structure the learning content in individual lessons.
  * Provide students with videos, text, and downloadable files.
  * Allow instructors to create and organize lessons.

* **Key Features**:

  * Lesson Title and Content
  * Video URL for embedded video lessons
  * Upload Resources (PDFs, slides, etc.)

---

### **Slide 4: Creating the `Lesson` Model**

* **Lesson Model**:
  Define the model for storing lesson data in the database.

```python
class Lesson(models.Model):
    title = models.CharField(max_length=200)
    content = models.TextField()
    video_url = models.URLField(null=True, blank=True)
    course = models.ForeignKey(Course, related_name="lessons", on_delete=models.CASCADE)
    
    def __str__(self):
        return self.title
```

* **Explanation**:

  * **title**: The title of the lesson.
  * **content**: Text content (e.g., lesson notes).
  * **video_url**: Link to video-based lessons.
  * **course**: Relationship to the `Course` model (foreign key).

---

### **Slide 5: Creating the `LessonForm`**

* **LessonForm**:
  Form to handle lesson creation by instructors.

```python
class LessonForm(forms.ModelForm):
    class Meta:
        model = Lesson
        fields = ['title', 'content', 'video_url', 'course']
```

* **What Does It Do?**

  * Instructors can use this form to create lessons through the admin panel or frontend.
  * It ensures only valid data is saved in the database.

---

### **Slide 6: Displaying Lessons to Students**

* **Lesson Detail Page**:
  Create a page where students can access lesson content and media.

```python
def lesson_detail(request, lesson_id):
    lesson = get_object_or_404(Lesson, id=lesson_id)
    return render(request, 'lesson_detail.html', {'lesson': lesson})
```

* **Components**:

  * Lesson content displayed as text.
  * Video embedded using `<iframe>` or `<video>` tags.
  * Resource download links.

---

### **Slide 7: Progress Tracking Overview**

* **Why Track Progress?**

  * Keep students motivated by showing them their progress in the course.
  * Ensure students are completing lessons before advancing to the next.
* **Key Features**:

  * Track progress for each lesson.
  * Show overall course completion as a percentage.
  * Allow students to mark lessons as completed.

---

### **Slide 8: The `Progress` Model**

* **Progress Model**:
  Create a model to track whether a student has completed each lesson.

```python
class Progress(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)
    completion_date = models.DateTimeField(null=True, blank=True)

    def __str__(self):
        return f'{self.user.username} progress on {self.lesson.title}'
```

* **Fields**:

  * **user**: The student (foreign key to the `User` model).
  * **lesson**: The specific lesson the student is working on.
  * **completed**: Boolean field tracking completion status.
  * **completion_date**: Timestamp when the student completed the lesson.

---

### **Slide 9: Calculating Course Progress**

* **Progress Calculation**:
  Display a progress bar showing how much of the course is complete based on the lessons.

```python
def course_progress(user, course):
    total_lessons = course.lessons.count()
    completed_lessons = Progress.objects.filter(user=user, lesson__course=course, completed=True).count()
    return (completed_lessons / total_lessons) * 100
```

* **Progress Bar**:
  Use a progress bar to show the completion percentage on the student’s dashboard.

---

### **Slide 10: Course Completion**

* **What is Course Completion?**

  * A student is considered to have completed the course once all lessons have been marked as completed.

* **Logic for Course Completion**:

  * Check if all lessons in a course are marked as `completed`.
  * Generate a completion certificate when the course is finished.

---

### **Slide 11: Certificate Generation**

* **Certificate Logic**:
  Generate a **PDF Certificate** when the student completes the course.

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

* **Certificate Design**:

  * Include the student’s name, course title, completion date, and unique certificate number.

---

### **Slide 12: Lab Tasks for Day 3**

* **Lab Task 1**: Create the `Lesson` model and `LessonForm`.
* **Lab Task 2**: Display lessons on the student’s dashboard.
* **Lab Task 3**: Implement the `Progress` model and track lesson completion.
* **Lab Task 4**: Generate a certificate once the course is completed.

---

### **Slide 13: Summary of Day 3**

* **Key Concepts**:

  * **Lesson Management**: Creating and displaying lessons for students.
  * **Progress Tracking**: Tracking and displaying student progress throughout the course.
  * **Course Completion & Certificates**: Automatically issuing a certificate when students finish the course.

* **Next Steps**:
  On Day 4, we’ll dive into **Quizzes**, **Assignments**, and **Grading**, further enhancing the LMS functionality.

---

### **Slide 14: Questions & Discussion**

* Open the floor for questions from the learners.
* Encourage discussion about real-world LMS applications and best practices.

---

These slides will guide your learners through the major concepts and tasks of Day 3. You can use them as a foundation for further expansion and customization depending on the specific needs of your audience.
