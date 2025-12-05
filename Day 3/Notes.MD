### **Day 3 Notes: Lesson Management & Progress Tracking**

---

### **1. Lesson Management**

In a Learning Management System (LMS), lessons are individual units of content within a course. Each lesson can contain different types of materials, such as text, videos, quizzes, or assignments. The lesson management system will allow instructors to add lessons to their courses, while students will be able to view and interact with them.

#### **a) Lesson Model**

We need to define a model for lessons, which should contain the following fields:

* **course**: A foreign key to the `Course` model (each lesson belongs to a course).
* **title**: The title of the lesson.
* **content**: The text content or the body of the lesson.
* **video_url**: An optional URL field for a video that students can watch as part of the lesson.
* **created_at**: A timestamp when the lesson was created.

In `core/models.py`, define the `Lesson` model:

```python
class Lesson(models.Model):
    course = models.ForeignKey(Course, on_delete=models.CASCADE, related_name='lessons')
    title = models.CharField(max_length=255)
    content = models.TextField()
    video_url = models.URLField(null=True, blank=True)  # Optional URL for video
    created_at = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return self.title
```

* **`course`**: This establishes a relationship where each lesson is associated with a single course.
* **`title`**: The name of the lesson, e.g., "Introduction to Python".
* **`content`**: The main body of the lesson (can be text, images, or other content).
* **`video_url`**: An optional field for embedding video links.
* **`created_at`**: Automatically captures the timestamp when the lesson was created.

#### **b) Lesson Creation Form**

Next, we’ll create a form to allow instructors to add lessons to their courses. In `core/forms.py`, define a `LessonForm`:

```python
from django import forms
from .models import Lesson

class LessonForm(forms.ModelForm):
    class Meta:
        model = Lesson
        fields = ['title', 'content', 'video_url']
```

This form will let instructors input the title, content, and an optional video URL for the lesson.

#### **c) Lesson Creation View**

In `core/views.py`, create a view for instructors to add lessons to their courses:

```python
from django.shortcuts import get_object_or_404, render, redirect
from .models import Course
from .forms import LessonForm
from django.contrib.auth.decorators import login_required

@login_required
def create_lesson(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    
    if request.user == course.instructor:  # Ensure the user is the instructor for this course
        if request.method == 'POST':
            form = LessonForm(request.POST)
            if form.is_valid():
                lesson = form.save(commit=False)
                lesson.course = course  # Associate the lesson with the correct course
                lesson.save()
                return redirect('course_detail', course_id=course.id)
        else:
            form = LessonForm()
        
        return render(request, 'core/create_lesson.html', {'form': form, 'course': course})
    else:
        return redirect('course_list')  # Redirect if the user is not the instructor
```

* **`get_object_or_404(Course, id=course_id)`**: Fetches the course to which the lesson will belong.
* **`lesson.course = course`**: This associates the lesson with the course.

#### **d) Lesson Display for Students**

Students should be able to view the lessons within a course. We can display the lessons as a list on the course detail page. Update the `course_detail.html` template to include the list of lessons:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>{{ course.title }}</h2>
  <p>Instructor: {{ course.instructor.username }}</p>
  <p>{{ course.description }}</p>
  <p>Category: {{ course.category }}</p>
  <p>Price: {% if course.price %} ${{ course.price }} {% else %} Free {% endif %}</p>

  <h3>Lessons</h3>
  <ul>
    {% for lesson in course.lessons.all %}
      <li>
        <a href="{% url 'lesson_detail' lesson.id %}">{{ lesson.title }}</a>
      </li>
    {% endfor %}
  </ul>
{% endblock %}
```

* **`course.lessons.all`**: This retrieves all the lessons associated with the current course.

#### **e) Lesson Detail Page**

Create a view and template to display the full details of a lesson. In `core/views.py`:

```python
from django.shortcuts import render, get_object_or_404
from .models import Lesson

def lesson_detail(request, lesson_id):
    lesson = get_object_or_404(Lesson, id=lesson_id)
    return render(request, 'core/lesson_detail.html', {'lesson': lesson})
```

And in `lesson_detail.html`:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>{{ lesson.title }}</h2>
  <p>{{ lesson.content }}</p>
  {% if lesson.video_url %}
    <p><a href="{{ lesson.video_url }}" target="_blank">Watch Video</a></p>
  {% endif %}
{% endblock %}
```

This displays the lesson's title, content, and a link to the video (if provided).

---

### **2. Progress Tracking**

Progress tracking allows students to monitor their progress in a course based on the lessons they've completed. We will track progress using a **Progress** model, where each record will represent a student’s progress in a specific lesson.

#### **a) Progress Model**

Define the `Progress` model to store each student’s completion status for each lesson:

```python
class Progress(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    lesson = models.ForeignKey(Lesson, on_delete=models.CASCADE)
    completed = models.BooleanField(default=False)
    progress_timestamp = models.DateTimeField(auto_now_add=True)
    
    def __str__(self):
        return f"{self.student.username} - {self.lesson.title}"
```

* **`student`**: Links to the user (the student).
* **`lesson`**: Links to the lesson.
* **`completed`**: Boolean value to indicate whether the student has completed the lesson.
* **`progress_timestamp`**: Stores the timestamp when the progress was updated.

#### **b) Updating Progress**

Create a view that allows students to mark a lesson as complete. We’ll add a button on the lesson detail page that updates the progress when clicked.

In `core/views.py`:

```python
from django.contrib.auth.decorators import login_required
from .models import Progress, Lesson

@login_required
def mark_progress(request, lesson_id):
    lesson = get_object_or_404(Lesson, id=lesson_id)
    progress, created = Progress.objects.get_or_create(student=request.user, lesson=lesson)
    progress.completed = True
    progress.save()
    return redirect('lesson_detail', lesson_id=lesson.id)
```

#### **c) Progress Bar on Dashboard**

To give students a visual indication of their progress, we can display a **progress bar** showing the percentage of lessons they’ve completed for each course.

In `core/views.py`, calculate the progress for each student’s enrolled courses:

```python
from .models import Enrollment, Progress

@login_required
def student_dashboard(request):
    enrollments = Enrollment.objects.filter(student=request.user)
    progress_data = []

    for enrollment in enrollments:
        course = enrollment.course
        total_lessons = course.lessons.count()
        completed_lessons = Progress.objects.filter(student=request.user, lesson__course=course, completed=True).count()
        progress_percentage = (completed_lessons / total_lessons) * 100 if total_lessons > 0 else 0
        progress_data.append({
            'course': course,
            'progress_percentage': progress_percentage
        })

    return render(request, 'core/student_dashboard.html', {'progress_data': progress_data})
```

In the `student_dashboard.html` template:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Your Enrolled Courses</h2>
  <ul>
    {% for data in progress_data %}
      <li>
        <a href="{% url 'course_detail' data.course.id %}">{{ data.course.title }}</a>
        <p>Progress: {{ data.progress_percentage }}%</p>
        <div style="width: 100%; background-color: #ddd;">
          <div style="width: {{ data.progress_percentage }}%; background-color: green; height: 20px;"></div>
        </div>
      </li>
    {% endfor %}
  </ul>
{% endblock %}
```

This will display the course title, progress percentage, and a visual progress bar indicating how much of the course has been completed.

---

### **Conclusion**

By the end of **Day 3**, you’ve implemented key features that allow instructors to:

1. **Create and manage lessons** for their courses.
2.


Allow students to **view lessons** and track their **completion status**.
3. **Track progress** for each student, showing a visual progress bar to indicate how much of a course has been completed.

These functionalities lay the foundation for more advanced features, such as quizzes and assignments, which will be covered on **Day 4**.

