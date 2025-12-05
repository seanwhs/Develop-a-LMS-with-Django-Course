### **Day 3 Lab: Lesson Management, Content Delivery & Progress Tracking**

---

#### **Objective**:

This lab is designed to help you implement **Lesson Management**, **Content Delivery**, and **Progress Tracking** within the LMS. By the end of the session, you will have built the core components for lesson creation, content delivery, student progress tracking, and certificate generation.

---

### **Lab Setup**

1. **Ensure Your Environment is Ready**:

   * Verify that the Django project from Day 1 and Day 2 is still running.
   * Ensure your models for **Course** and **Enrollment** are already set up.
   * Confirm that you have the necessary tools installed (e.g., **WeasyPrint** for certificate generation).

2. **Download the Template** (if provided) for the lesson detail page and certificate template.

---

### **Lab Task 1: Create the `Lesson` Model and `LessonForm`**

1. **Create the `Lesson` Model**:

   In the `models.py` of your `core` app, create a model to represent lessons. Each lesson will have a title, content, video URL, and be related to a course.

   ```python
   from django.db import models
   from django.contrib.auth.models import User

   class Course(models.Model):
       title = models.CharField(max_length=200)
       description = models.TextField()
       instructor = models.ForeignKey(User, on_delete=models.CASCADE)
       # Other fields for course details

   class Lesson(models.Model):
       title = models.CharField(max_length=200)
       content = models.TextField()
       video_url = models.URLField(null=True, blank=True)
       course = models.ForeignKey(Course, related_name="lessons", on_delete=models.CASCADE)
       
       def __str__(self):
           return self.title
   ```

   1. **Explanation**:

      * `title`: The title of the lesson.
      * `content`: The body text for the lesson.
      * `video_url`: A URL for video-based lessons.
      * `course`: A foreign key linking the lesson to the course it belongs to.

2. **Create the `LessonForm`**:

   In the `forms.py`, create a form for instructors to add lessons:

   ```python
   from django import forms
   from .models import Lesson

   class LessonForm(forms.ModelForm):
       class Meta:
           model = Lesson
           fields = ['title', 'content', 'video_url', 'course']
   ```

   This form will handle the creation of lessons through the Django admin or views.

---

### **Lab Task 2: Display Lessons on the Student Dashboard**

1. **Create the Lesson Detail View**:

   In the `views.py`, create a view to show the details of a lesson, including the content, video, and downloadable resources.

   ```python
   from django.shortcuts import render, get_object_or_404
   from .models import Lesson

   def lesson_detail(request, lesson_id):
       lesson = get_object_or_404(Lesson, id=lesson_id)
       return render(request, 'lesson_detail.html', {'lesson': lesson})
   ```

2. **Create the `lesson_detail.html` Template**:

   In the `templates` folder, create a new template called `lesson_detail.html` to display the lesson content:

   ```html
   <h1>{{ lesson.title }}</h1>
   <div>{{ lesson.content }}</div>

   {% if lesson.video_url %}
       <div>
           <h3>Watch Video</h3>
           <iframe src="{{ lesson.video_url }}" width="560" height="315"></iframe>
       </div>
   {% endif %}
   ```

   This will display the title, content, and an embedded video if a `video_url` exists for the lesson.

---

### **Lab Task 3: Implement the `Progress` Model**

1. **Create the `Progress` Model**:

   In the `models.py`, create a model that will track the completion status of each lesson for a student.

   ```python
   class Progress(models.Model):
       user = models.ForeignKey(User, on_delete=models.CASCADE)
       lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
       completed = models.BooleanField(default=False)
       completion_date = models.DateTimeField(null=True, blank=True)

       def __str__(self):
           return f'{self.user.username} progress on {self.lesson.title}'
   ```

2. **Track Student Progress**:
   In the **views.py**, create a simple mechanism for students to mark lessons as complete.

   ```python
   def mark_complete(request, lesson_id):
       lesson = get_object_or_404(Lesson, id=lesson_id)
       progress, created = Progress.objects.get_or_create(user=request.user, lesson=lesson)
       progress.completed = True
       progress.completion_date = timezone.now()
       progress.save()
       return redirect('course_detail', course_id=lesson.course.id)
   ```

   * This view will allow students to mark lessons as completed, and the progress will be tracked in the `Progress` model.

---

### **Lab Task 4: Display a Progress Bar on the Student Dashboard**

1. **Create the Progress Calculation Function**:

   In the `views.py`, write a function to calculate the total course completion based on lessons completed.

   ```python
   def calculate_progress(user, course):
       total_lessons = course.lessons.count()
       completed_lessons = Progress.objects.filter(user=user, lesson__course=course, completed=True).count()
       return (completed_lessons / total_lessons) * 100
   ```

2. **Display the Progress Bar**:

   In your student dashboard template (e.g., `dashboard.html`), display the progress bar based on the calculated course completion:

   ```html
   <div class="progress-bar">
       <div class="progress" style="width: {{ progress_percentage }}%"></div>
   </div>
   ```

   You will need to pass the `progress_percentage` value to the template, calculated by the `calculate_progress` function.

---

### **Lab Task 5: Generate a Completion Certificate**

1. **Install `WeasyPrint` for PDF Generation**:

   * Install the library using:

     ```bash
     pip install weasyprint
     ```

2. **Create the Certificate Generation Function**:

   In the `utils.py` (or wherever you handle utility functions), create a function to generate a PDF certificate:

   ```python
   from weasyprint import HTML
   from django.template.loader import render_to_string
   from django.http import HttpResponse

   def generate_certificate(user, course):
       context = {
           'user': user,
           'course': course,
           'completion_date': timezone.now().date(),
       }
       html_string = render_to_string('certificate_template.html', context)
       pdf = HTML(string=html_string).write_pdf()
       return HttpResponse(pdf, content_type='application/pdf')
   ```

3. **Create the Certificate Template**:

   In `certificate_template.html`, design the certificate layout:

   ```html
   <h1>Certificate of Completion</h1>
   <p>This certifies that <strong>{{ user.username }}</strong> has completed the course <strong>{{ course.title }}</strong> on <strong>{{ completion_date }}</strong>.</p>
   ```

4. **Integrate the Certificate into the Completion Logic**:

   After a student completes the course, trigger the certificate generation:

   ```python
   def complete_course(request, course_id):
       course = get_object_or_404(Course, id=course_id)
       if all(lesson.completed for lesson in course.lessons.all()):
           generate_certificate(request.user, course)
           return HttpResponseRedirect(reverse('certificate_generated'))
   ```

---

### **Lab Review & Testing**

* **Test 1**:
  After creating lessons, try to access the **lesson detail page** and ensure the content and video display correctly.

* **Test 2**:
  Test the **Progress model** by marking lessons as completed and checking if they update in the database.

* **Test 3**:
  Ensure the **Progress Bar** reflects the completion percentage of the course correctly.

* **Test 4**:
  After completing a course, try generating the **Certificate** and verify if it is correctly downloaded as a PDF.

---

### **Lab Completion**

By the end of the lab, you should have successfully:

1. Created a `Lesson` model and form.
2. Displayed lessons and associated media on the student dashboard.
3. Implemented a `Progress` model to track lesson completion.
4. Created a progress bar that visually shows the student's completion of a course.
5. Generated a PDF certificate upon course completion.

These are the core functionalities needed to implement lesson management and progress tracking in your LMS.
