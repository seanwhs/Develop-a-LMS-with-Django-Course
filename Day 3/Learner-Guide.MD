### **Day 3 Learner Guide: Lesson Management, Content Delivery & Progress Tracking**

---

#### **Overview**

Today, we will dive into **Lesson Management**, **Content Delivery**, and **Progress Tracking** in your Learning Management System (LMS). By the end of the session, you will have created core components that allow instructors to add lessons, students to view and track their progress, and automatic generation of certificates upon course completion.

---

### **Learning Objectives**

By the end of today’s lesson, you will be able to:

1. Create a **Lesson Model** and form for lesson management.
2. Implement **Lesson Detail Pages** that include text, videos, and resources.
3. Track student **Progress** on individual lessons and entire courses.
4. Display a **Progress Bar** showing course completion.
5. Automatically **Generate Certificates** upon course completion.

---

### **Lab Setup Checklist**

Before starting, ensure your environment is set up:

1. **Ensure Your Environment is Ready**:

   * Confirm that the Django project from Day 1 and Day 2 is running.
   * Make sure the **Course** and **Enrollment** models are already set up and working.
   * Ensure you have installed any necessary libraries, including **WeasyPrint** for certificate generation.

2. **Download the Template (if applicable)**:

   * If provided, download any starter templates for the **lesson detail page** and **certificate template**.

---

### **Lab Tasks**

---

#### **Lab Task 1: Create the `Lesson` Model and `LessonForm`**

**Objective**: Define a model to store lessons and a form for instructors to input lesson data.

1. **Create the `Lesson` Model**:

   * In `models.py`, create a model that includes the `title`, `content`, `video_url`, and links the lesson to a course.
   * Example:

     ```python
     class Lesson(models.Model):
         title = models.CharField(max_length=200)
         content = models.TextField()
         video_url = models.URLField(null=True, blank=True)
         course = models.ForeignKey(Course, related_name="lessons", on_delete=models.CASCADE)

         def __str__(self):
             return self.title
     ```

2. **Create the `LessonForm`**:

   * In `forms.py`, create a form to handle lesson creation for instructors.
   * Example:

     ```python
     class LessonForm(forms.ModelForm):
         class Meta:
             model = Lesson
             fields = ['title', 'content', 'video_url', 'course']
     ```

---

#### **Lab Task 2: Display Lessons on the Student Dashboard**

**Objective**: Create views and templates to display individual lessons to students, including text, video, and any downloadable resources.

1. **Create the Lesson Detail View**:

   * In `views.py`, create a view that fetches a specific lesson and displays it on the detail page.
   * Example:

     ```python
     def lesson_detail(request, lesson_id):
         lesson = get_object_or_404(Lesson, id=lesson_id)
         return render(request, 'lesson_detail.html', {'lesson': lesson})
     ```

2. **Create the `lesson_detail.html` Template**:

   * In the `templates` folder, create a `lesson_detail.html` page that displays the lesson’s content and video (if available).
   * Example:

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

---

#### **Lab Task 3: Implement the `Progress` Model**

**Objective**: Track the completion status of each lesson for each student.

1. **Create the `Progress` Model**:

   * In `models.py`, create a `Progress` model to track the completion status of each lesson for each student.
   * Example:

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

   * In `views.py`, create a view that allows students to mark a lesson as complete.
   * Example:

     ```python
     def mark_complete(request, lesson_id):
         lesson = get_object_or_404(Lesson, id=lesson_id)
         progress, created = Progress.objects.get_or_create(user=request.user, lesson=lesson)
         progress.completed = True
         progress.completion_date = timezone.now()
         progress.save()
         return redirect('course_detail', course_id=lesson.course.id)
     ```

---

#### **Lab Task 4: Display a Progress Bar on the Student Dashboard**

**Objective**: Calculate and visually display a student's progress in a course.

1. **Create the Progress Calculation Function**:

   * In `views.py`, create a function that calculates the percentage of lessons completed in a course.
   * Example:

     ```python
     def calculate_progress(user, course):
         total_lessons = course.lessons.count()
         completed_lessons = Progress.objects.filter(user=user, lesson__course=course, completed=True).count()
         return (completed_lessons / total_lessons) * 100
     ```

2. **Display the Progress Bar**:

   * In your student dashboard template (`dashboard.html`), create a progress bar that visually shows how much of the course the student has completed.
   * Example:

     ```html
     <div class="progress-bar">
         <div class="progress" style="width: {{ progress_percentage }}%"></div>
     </div>
     ```

---

#### **Lab Task 5: Generate a Completion Certificate**

**Objective**: Generate and download a certificate once a student completes a course.

1. **Install `WeasyPrint` for PDF Generation**:

   * Install the library using:

     ```bash
     pip install weasyprint
     ```

2. **Create the Certificate Generation Function**:

   * In `utils.py` (or another appropriate file), create a function to generate the PDF certificate.
   * Example:

     ```python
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

   * In `certificate_template.html`, design the layout for the certificate.
   * Example:

     ```html
     <h1>Certificate of Completion</h1>
     <p>This certifies that <strong>{{ user.username }}</strong> has completed the course <strong>{{ course.title }}</strong> on <strong>{{ completion_date }}</strong>.</p>
     ```

4. **Trigger Certificate Generation**:

   * After completing the course, generate and serve the certificate:
   * Example:

     ```python
     def complete_course(request, course_id):
         course = get_object_or_404(Course, id=course_id)
         if all(lesson.completed for lesson in course.lessons.all()):
             generate_certificate(request.user, course)
             return HttpResponseRedirect(reverse('certificate_generated'))
     ```

---

### **Testing & Review**

After completing the lab, perform the following tests:

1. **Test Lesson Creation**:

   * Add a few lessons and test if they appear on the student dashboard with correct content.

2. **Test Progress Model**:

   * Mark some lessons as completed and check if the progress is correctly tracked in the database.

3. **Test Progress Bar**:

   * Check that the progress bar dynamically updates as lessons are marked as complete.

4. **Test Certificate Generation**:

   * After completing all lessons in a course, verify if the certificate is generated correctly as a PDF.

---

### **Key Takeaways**

1. You’ve learned how to **create lessons** and display them to students.
2. You’ve implemented a **progress tracking system** that allows students to mark lessons as complete and view their course progress.
3. You’ve set up a **progress bar** that visually represents a student's course completion percentage.
4. You’ve generated a **certificate** that students can download upon course completion.

These are foundational components of any robust LMS, and you’re one step closer to having a fully functional platform.

---

Happy coding!
