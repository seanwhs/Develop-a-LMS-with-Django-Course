### **Day 2 Notes: Course Management & Enrollment System**

---

### **1. Course Management**

The **Course Management** system will allow instructors to create and manage courses in the LMS. We'll start by building functionality for course creation, display, and listings.

#### **a) Course Creation by Instructors**

In our LMS, **instructors** will need to be able to create and manage courses. We’ll use Django’s **forms** to allow instructors to enter details such as:

* **Title**: The name of the course.
* **Description**: A brief description of what the course covers.
* **Instructor**: Automatically assigned as the logged-in instructor.
* **Category** (optional): The category or subject of the course (e.g., "Programming", "Business").
* **Price** (optional): If the course is paid, we can track this.

To implement this, we’ll need a **Course form** and a **view** for handling the creation process.

##### **Course Model Update**

Ensure that the `Course` model includes fields for **category** and **price**:

```python
class Course(models.Model):
    title = models.CharField(max_length=255)
    description = models.TextField()
    instructor = models.ForeignKey(User, on_delete=models.CASCADE, related_name='courses')
    category = models.CharField(max_length=100, blank=True, null=True)
    price = models.DecimalField(max_digits=10, decimal_places=2, null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

##### **Course Form**

Create a form in `core/forms.py` to handle course creation:

```python
from django import forms
from .models import Course

class CourseForm(forms.ModelForm):
    class Meta:
        model = Course
        fields = ['title', 'description', 'category', 'price']
```

##### **Course View**

In `core/views.py`, create a view for instructors to create courses:

```python
from django.shortcuts import render, redirect
from .forms import CourseForm
from django.contrib.auth.decorators import login_required

@login_required
def create_course(request):
    if request.method == 'POST':
        form = CourseForm(request.POST)
        if form.is_valid():
            course = form.save(commit=False)
            course.instructor = request.user  # Automatically assign logged-in user as instructor
            course.save()
            return redirect('course_list')  # Redirect to the course listing page
    else:
        form = CourseForm()
    return render(request, 'core/create_course.html', {'form': form})
```

* **`login_required`**: Ensures that only logged-in instructors can create courses.
* **`course.save(commit=False)`**: Saves the course without committing it to the database yet, allowing us to set the instructor field before saving it.

##### **Course Creation Template**

Create the `create_course.html` template in `templates/core/`:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Create a New Course</h2>
  <form method="post">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Create Course</button>
  </form>
{% endblock %}
```

This form will allow the instructor to enter course details and submit them to the backend.

#### **b) Displaying Course Listings**

Next, we need to allow users to see a list of all available courses. This will include the **course title**, **instructor name**, and **course description**.

##### **Course List View**

In `core/views.py`, create a view to display all available courses:

```python
from .models import Course

def course_list(request):
    courses = Course.objects.all()  # Retrieve all courses from the database
    return render(request, 'core/course_list.html', {'courses': courses})
```

##### **Course List Template**

Create the `course_list.html` template:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>All Courses</h2>
  <ul>
    {% for course in courses %}
      <li>
        <a href="{% url 'course_detail' course.id %}">{{ course.title }}</a> - 
        {{ course.instructor.username }}<br>
        {{ course.description|truncatewords:20 }}
      </li>
    {% endfor %}
  </ul>
{% endblock %}
```

This will display a list of courses with their titles, instructors, and short descriptions. You can also add a **link** to view the full details of each course.

#### **c) Displaying Course Details**

Now that we have a course list, we need to show more detailed information when a user clicks on a course.

##### **Course Detail View**

Create a view to show detailed information about a single course:

```python
from django.shortcuts import get_object_or_404

def course_detail(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    return render(request, 'core/course_detail.html', {'course': course})
```

##### **Course Detail Template**

Create the `course_detail.html` template:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>{{ course.title }}</h2>
  <p>Instructor: {{ course.instructor.username }}</p>
  <p>{{ course.description }}</p>
  <p>Category: {{ course.category }}</p>
  <p>Price: {% if course.price %} ${{ course.price }} {% else %} Free {% endif %}</p>
{% endblock %}
```

This template displays the course title, instructor, description, category, and price. If the course is free, it shows "Free" instead of a price.

---

### **2. Enrollment System**

The **enrollment system** allows students to enroll in courses, track their enrollment status, and see which courses they are enrolled in. We’ll also allow instructors to see which students are enrolled in their courses.

#### **a) Student Enrollment**

To allow students to enroll in courses, we need to track **which students are enrolled in which courses**. We will use the **Enrollment** model we defined earlier to handle this.

##### **Enrollment Model Recap**

```python
class Enrollment(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_at = models.DateTimeField(auto_now_add=True)
```

##### **Enrollment View**

Create a view to handle student enrollment in courses:

```python
from django.contrib.auth.decorators import login_required
from django.shortcuts import redirect

@login_required
def enroll(request, course_id):
    course = get_object_or_404(Course, id=course_id)
    if request.user.is_student:  # Ensure the user is a student
        enrollment, created = Enrollment.objects.get_or_create(
            student=request.user, course=course)
    return redirect('course_list')  # Redirect to course list or the enrolled course page
```

This view checks if the user is a student and allows them to enroll in a course. It ensures that each student can enroll in a course only once by using `get_or_create`.

##### **Enrollment Template**

Add an **Enroll** button on the course detail page. In `course_detail.html`, update the template to include the enrollment option:

```html
{% if user.is_student %}
  <form action="{% url 'enroll' course.id %}" method="post">
    {% csrf_token %}
    <button type="submit">Enroll</button>
  </form>
{% endif %}
```

This button will allow students to enroll in the course they are viewing.

#### **b) Student Dashboard**

Once students are enrolled in courses, they will need a dashboard where they can view all of their enrolled courses.

##### **Student Dashboard View**

Create a view that displays a student’s enrolled courses:

```python
@login_required
def student_dashboard(request):
    student_enrollments = Enrollment.objects.filter(student=request.user)
    return render(request, 'core/student_dashboard.html', {'enrollments': student_enrollments})
```

##### **Student Dashboard Template**

Create the `student_dashboard.html` template:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Your Enrolled Courses</h2>
  <ul>
    {% for enrollment in enrollments %}
      <li>
        <a href="{% url 'course_detail' enrollment.course.id %}">{{ enrollment.course.title }}</a>
      </li>
    {% endfor %}
  </ul>
{% endblock %}
```

This template will list all the courses that the logged-in student is enrolled in.

#### **c) Instructor Dashboard**

Instructors will need a dashboard to view their courses and see who is enrolled in them.

##### **Instructor Dashboard View**

Create a view that lists all the courses taught by the instructor and the students enrolled in those courses:

```python
@login_required
def instructor_dashboard(request):
    if request.user.is_instructor:
        courses = Course.objects.filter(instructor=request.user)
        return render(request, 'core/instructor_dashboard.html', {'courses': courses})
    else:
        return redirect('home')  # Redirect to home if the user is not an instructor
```

##### **Instructor Dashboard Template**

Create the `instructor_dashboard.html` template:

```html
{% extends 'base_generic.html' %}
{% block content %}
  <h2>Your Courses</h2>
  <ul>
    {%
```


for course in courses %} <li> <a href="{% url 'course_detail' course.id %}">{{ course.title }}</a> -
{{ course.enrollment_set.count }} students enrolled </li>
{% endfor %}

  </ul>
{% endblock %}
```

This will display a list of the instructor’s courses along with the number of students enrolled in each course.

---

### **Conclusion**

By the end of **Day 2**, you have implemented the following core features:

* **Course creation**: Instructors can create and manage their courses.
* **Course listing and details**: Students and instructors can view available courses and their details.
* **Student enrollment**: Students can enroll in courses, and their enrollment is tracked.
* **User dashboards**: Both students and instructors have dedicated dashboards to view their courses and enrollments.

These features set the stage for more advanced functionality in the coming days, such as lesson management, progress tracking, and assessments.

