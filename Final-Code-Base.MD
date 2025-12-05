### **1. Project Structure**

```
LMS/
│
├── lms_project/            # Main project folder
│   ├── __init__.py
│   ├── settings.py         # Django settings configuration
│   ├── urls.py             # Main routing file
│   ├── wsgi.py
│   └── asgi.py
│
├── courses/                # App for managing courses, lessons, and enrollment
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py            # Admin panel configuration
│   ├── apps.py
│   ├── models.py           # Database models for courses, lessons, enrollment
│   ├── views.py            # Views for handling requests
│   ├── urls.py             # App-specific URL routing
│   ├── forms.py            # Forms for course creation and enrollment
│   └── templates/
│       ├── courses/
│           ├── course_list.html
│           ├── course_detail.html
│           └── enrollment_form.html
│
├── users/                  # App for user registration, roles, and authentication
│   ├── migrations/
│   ├── __init__.py
│   ├── admin.py
│   ├── models.py           # User model extension for Student, Instructor, Admin roles
│   ├── views.py            # Registration, login views
│   ├── urls.py             # User-specific routing
│   └── forms.py            # Forms for user registration and login
│
└── templates/              # Base templates for the project
    └── base.html           # Base template used for shared layout across pages
```

---

### **2. Models**

The core models for the **User**, **Course**, **Lesson**, and **Enrollment** in the LMS:

```python
# users/models.py
from django.contrib.auth.models import AbstractUser
from django.db import models

class User(AbstractUser):
    is_instructor = models.BooleanField(default=False)
    is_student = models.BooleanField(default=True)

    def __str__(self):
        return self.username


# courses/models.py
from django.db import models
from users.models import User

class Course(models.Model):
    title = models.CharField(max_length=100)
    description = models.TextField()
    instructor = models.ForeignKey(User, on_delete=models.CASCADE, related_name="courses")
    category = models.CharField(max_length=50)
    price = models.DecimalField(max_digits=8, decimal_places=2, default=0)
    
    def __str__(self):
        return self.title


class Lesson(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
    course = models.ForeignKey(Course, related_name='lessons', on_delete=models.CASCADE)
    
    def __str__(self):
        return self.title


class Enrollment(models.Model):
    student = models.ForeignKey(User, on_delete=models.CASCADE, related_name="enrollments")
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    date_enrolled = models.DateTimeField(auto_now_add=True)
    status = models.CharField(max_length=20, choices=[("active", "Active"), ("completed", "Completed")], default="active")
    
    def __str__(self):
        return f"{self.student.username} enrolled in {self.course.title}"
```

---

### **3. Views**

Here’s a basic view setup for handling course listing, enrollment, and registration.

```python
# courses/views.py
from django.shortcuts import render, redirect
from .models import Course, Enrollment
from .forms import EnrollmentForm
from django.contrib.auth.decorators import login_required

def course_list(request):
    courses = Course.objects.all()
    return render(request, 'courses/course_list.html', {'courses': courses})

def course_detail(request, course_id):
    course = Course.objects.get(id=course_id)
    lessons = course.lessons.all()
    return render(request, 'courses/course_detail.html', {'course': course, 'lessons': lessons})

@login_required
def enroll_in_course(request, course_id):
    course = Course.objects.get(id=course_id)
    if request.method == "POST":
        form = EnrollmentForm(request.POST)
        if form.is_valid():
            enrollment = form.save(commit=False)
            enrollment.student = request.user
            enrollment.course = course
            enrollment.save()
            return redirect('course_list')
    else:
        form = EnrollmentForm()
    return render(request, 'courses/enrollment_form.html', {'form': form})
```

---

### **4. Forms**

Forms for course enrollment and user registration.

```python
# courses/forms.py
from django import forms
from .models import Enrollment

class EnrollmentForm(forms.ModelForm):
    class Meta:
        model = Enrollment
        fields = ['status']

# users/forms.py
from django import forms
from django.contrib.auth.forms import UserCreationForm
from .models import User

class UserRegistrationForm(UserCreationForm):
    email = forms.EmailField()

    class Meta:
        model = User
        fields = ['username', 'email', 'password1', 'password2']
```

---

### **5. URLs**

Routing URLs to appropriate views.

```python
# courses/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('', views.course_list, name='course_list'),
    path('course/<int:course_id>/', views.course_detail, name='course_detail'),
    path('enroll/<int:course_id>/', views.enroll_in_course, name='enroll_in_course'),
]

# users/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path('register/', views.register, name='register'),
    path('login/', views.login_user, name='login'),
    path('logout/', views.logout_user, name='logout'),
]
```

---

### **6. Templates**

**base.html** — Base layout used across pages:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LMS - {% block title %}Home{% endblock %}</title>
</head>
<body>
    <header>
        <h1>LMS Platform</h1>
        <nav>
            <ul>
                <li><a href="{% url 'course_list' %}">Courses</a></li>
                <li><a href="{% url 'register' %}">Register</a></li>
                <li><a href="{% url 'login' %}">Login</a></li>
            </ul>
        </nav>
    </header>

    <main>
        {% block content %}
        {% endblock %}
    </main>
</body>
</html>
```

**course_list.html** — Displays all available courses:

```html
{% extends 'base.html' %}

{% block content %}
    <h2>Available Courses</h2>
    <ul>
        {% for course in courses %}
            <li>
                <a href="{% url 'course_detail' course.id %}">{{ course.title }}</a>
            </li>
        {% endfor %}
    </ul>
{% endblock %}
```

---

### **7. User Registration and Login Views**

```python
# users/views.py
from django.shortcuts import render, redirect
from .forms import UserRegistrationForm
from django.contrib.auth import login, authenticate

def register(request):
    if request.method == 'POST':
        form = UserRegistrationForm(request.POST)
        if form.is_valid():
            user = form.save()
            login(request, user)
            return redirect('course_list')
    else:
        form = UserRegistrationForm()
    return render(request, 'users/register.html', {'form': form})

def login_user(request):
    if request.method == 'POST':
        username = request.POST['username']
        password = request.POST['password']
        user = authenticate(request, username=username, password=password)
        if user is not None:
            login(request, user)
            return redirect('course_list')
        else:
            return render(request, 'users/login.html', {'error': 'Invalid credentials'})
    return render(request, 'users/login.html')

def logout_user(request):
    logout(request)
    return redirect('course_list')
```

---

### **8. Final Touches**

After creating the models, views, and templates, this **LMS** will have basic functionality for:

1. **User Authentication**: Register, log in, and manage users.
2. **Course Management**: Instructors can create courses, and students can enroll in them.
3. **Lesson Tracking**: Students can track their lessons within each course.

### **Deployment**

* The **SQLite** database is configured for local development. For production, consider migrating to **PostgreSQL**.
* The **static** and **media files** need to be configured for deployment, and **security settings** need to be enhanced for production.

