### **Day 3: Lesson Management & Progress Tracking**

**Objective**: Implement **lesson management functionality** for instructors and **progress tracking** for students. By the end of the day, learners should be able to create and manage lessons, track student progress, and generate certificates.

---

#### **Morning Session: Lesson Creation & Management**

**Duration**: 3 hours

**Objective**: Teach students how to build and manage lessons within the LMS, including adding content (text, video, files) and displaying lessons for students.

---

**1. Introduction to Lesson Management (20 minutes)**

* Discuss the importance of organizing lessons for both instructors and students.
* Explain the key components of a lesson: Title, Description, Content, and Media (Video/Files).
* Show examples of lesson displays in existing LMS platforms (e.g., Udemy, Coursera).

---

**2. Building the Lesson Model & Forms (60 minutes)**

* **Lesson Model**: Walk students through creating the `Lesson` model.

  * Fields: `title`, `description`, `content` (text), `video_url`, `file_upload`, etc.
  * Use Django’s `FileField` for uploading course materials and `URLField` for embedding videos.
* **Lesson Form**: Demonstrate how to create a ModelForm for lesson creation.

  * Use Django’s built-in `ModelForm` to generate forms for instructors to input lesson data.
  * Ensure validation for required fields like title and description.

**Example Code**:

```python
from django import forms
from .models import Lesson

class LessonForm(forms.ModelForm):
    class Meta:
        model = Lesson
        fields = ['title', 'description', 'content', 'video_url', 'file_upload']
```

---

**3. Creating Lesson Views (40 minutes)**

* Guide students through building views for creating, updating, and displaying lessons.

  * Use Django’s **CreateView** and **UpdateView** for handling lesson creation and editing.
  * Show how to pass data to the template and render it dynamically.

**Example Code for Lesson CreateView**:

```python
from django.views.generic.edit import CreateView
from .models import Lesson
from .forms import LessonForm

class LessonCreateView(CreateView):
    model = Lesson
    form_class = LessonForm
    template_name = 'lesson_create.html'
    success_url = '/lessons/'
```

**4. Lesson Display Page (40 minutes)**

* Create a page where students can view lesson content.

  * Display the lesson’s title, description, media, and any downloadable resources.
  * Include navigation options (next, previous) for the lessons within the course.

**Example Code for Lesson Detail View**:

```python
from django.shortcuts import render
from .models import Lesson

def lesson_detail(request, lesson_id):
    lesson = Lesson.objects.get(id=lesson_id)
    return render(request, 'lesson_detail.html', {'lesson': lesson})
```

---

#### **Afternoon Session: Progress Tracking & Certificates**

**Duration**: 3 hours

**Objective**: Teach students how to implement a system to track student progress, display progress in a visual way, and generate completion certificates.

---

**1. Introduction to Progress Tracking (20 minutes)**

* Discuss the importance of progress tracking in an LMS.
* Explain how progress is tracked for each student (e.g., completion of lessons).
* Show examples of progress tracking visuals in popular LMS platforms (e.g., Udemy’s progress bar).

---

**2. Building the Progress Model (60 minutes)**

* **Progress Model**: Guide students in creating the `Progress` model to track student lesson completion.

  * Fields: `user` (ForeignKey to User), `lesson` (ForeignKey to Lesson), `completed` (BooleanField), `completion_date` (DateTimeField).

**Example Code for Progress Model**:

```python
from django.db import models
from django.contrib.auth.models import User
from .models import Lesson

class Progress(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)
    completion_date = models.DateTimeField(null=True, blank=True)
```

**3. Updating Progress (40 minutes)**

* **Tracking Completion**: Teach students how to update progress when a student marks a lesson as complete (via a button or AJAX call).

  * Update the `Progress` model to reflect that the student has completed the lesson.

**Example Code for Marking Completion**:

```python
def mark_complete(request, lesson_id):
    lesson = Lesson.objects.get(id=lesson_id)
    progress, created = Progress.objects.get_or_create(user=request.user, lesson=lesson)
    progress.completed = True
    progress.completion_date = timezone.now()
    progress.save()
    return redirect('course_detail', course_id=lesson.course.id)
```

---

**4. Visual Progress Bar (40 minutes)**

* **Displaying Progress**: Guide students in adding a **progress bar** on the student dashboard.

  * Use Django’s template language and JavaScript to dynamically show the student's progress in a course based on completed lessons.

**Example Code for Progress Bar**:

```html
<div class="progress-bar">
    <div style="width: {{ student_progress_percentage }}%" class="progress-bar-filled"></div>
</div>
```

**JavaScript for Dynamic Updates (optional)**:

```javascript
function updateProgressBar() {
    var completedLessons = document.querySelectorAll('.completed').length;
    var totalLessons = document.querySelectorAll('.lesson').length;
    var progress = (completedLessons / totalLessons) * 100;
    document.querySelector('.progress-bar-filled').style.width = progress + '%';
}
```

---

**5. Course Completion & Certificate Generation (60 minutes)**

* **Course Completion**: Teach how to check if a student has completed all lessons in a course and mark the course as completed.

  * Calculate the number of completed lessons for the student and compare it to the total number of lessons in the course.

**Example Code to Check Completion**:

```python
def check_course_completion(student, course):
    lessons = course.lesson_set.all()
    completed_lessons = lessons.filter(progress__user=student, progress__completed=True)
    if completed_lessons.count() == lessons.count():
        # Generate certificate
        generate_certificate(student, course)
```

* **Certificate Generation**: Walk through generating a **PDF certificate** when a student completes the course.

  * Use a library like **WeasyPrint** to generate a PDF with student details, course information, and a date of completion.

**Example Code for PDF Certificate**:

```python
from weasyprint import HTML
from django.template.loader import render_to_string

def generate_certificate(student, course):
    html = render_to_string('certificate_template.html', {'student': student, 'course': course})
    pdf = HTML(string=html).write_pdf()
    return pdf
```

---

#### **Wrap-Up & Q&A (30 minutes)**

* Review key takeaways:

  * Lesson management (creating lessons, displaying content, forms).
  * Tracking student progress (model, updating, and displaying).
  * Course completion and certificate generation.
* Address any questions or challenges from the session.

---

### **Homework / Further Exploration (Optional)**

* **Create a Discussion Feature**: Implement a comment section for each lesson where students can discuss topics or ask questions.
* **Enhance the Certificate**: Add customization options to the certificate (e.g., include the instructor’s signature, add a course logo).

---

This lesson plan ensures that your students will gain hands-on experience with key LMS features that are essential for lesson delivery and progress tracking.
