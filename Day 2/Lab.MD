### **Day 2: Lab Exercise - Course Management, Enrollment, and Dashboards**

---

### **Objective:**

In this lab, you will implement the core functionalities for course management, student enrollment, and user dashboards. You’ll be working with Django’s models, views, templates, and forms to ensure that the LMS works seamlessly for both instructors and students.

By the end of the lab, you should be able to:

1. Allow **instructors** to create, edit, and delete courses.
2. Enable **students** to browse courses and enroll.
3. Implement **user dashboards** to show relevant data for both instructors and students.

---

### **Lab Tasks Overview:**

1. **Create a Course Management System**
2. **Build the Enrollment System**
3. **Design User Dashboards (Instructor and Student)**

---

### **Task 1: Course Management System**

#### **Goal:**

Allow instructors to create, edit, and manage courses, and display them to students.

**Step-by-Step Instructions:**

1. **Create Course Model**:
   Open your `models.py` file in the `core` app and define the `Course` model. The model should include:

   * `title`: CharField, to store the course title.
   * `description`: TextField, to store a detailed course description.
   * `price`: DecimalField, to store the price (can be left optional for free courses).
   * `category`: CharField or ChoiceField, to categorize courses.
   * `instructor`: ForeignKey to the `User` model, to associate the course with an instructor.
   * `thumbnail`: ImageField, to store a thumbnail for the course.
   * `is_active`: BooleanField, to mark whether the course is active or inactive.
   * `created_at`: DateTimeField to store when the course was created.
   * `updated_at`: DateTimeField to store the last time the course was updated.

   **Example:**

   ```python
   class Course(models.Model):
       title = models.CharField(max_length=255)
       description = models.TextField()
       price = models.DecimalField(max_digits=6, decimal_places=2, blank=True, null=True)
       category = models.CharField(max_length=100)
       instructor = models.ForeignKey(User, on_delete=models.CASCADE)
       thumbnail = models.ImageField(upload_to='course_thumbnails/')
       is_active = models.BooleanField(default=True)
       created_at = models.DateTimeField(auto_now_add=True)
       updated_at = models.DateTimeField(auto_now=True)

       def __str__(self):
           return self.title
   ```

2. **Course Creation Form**:

   * Create a form in `forms.py` for instructors to create new courses. The form should include fields for all the attributes above.
   * Use Django’s `ModelForm` to easily create the form.

   **Example:**

   ```python
   class CourseForm(forms.ModelForm):
       class Meta:
           model = Course
           fields = ['title', 'description', 'price', 'category', 'thumbnail', 'is_active']
   ```

3. **Create Views for Course Management**:

   * In `views.py`, create a view to allow instructors to create courses. This should display the course creation form and handle saving the course data.

   **Example:**

   ```python
   def create_course(request):
       if not request.user.is_instructor:
           return redirect('home')  # Prevent non-instructors from accessing this page
       
       if request.method == 'POST':
           form = CourseForm(request.POST, request.FILES)
           if form.is_valid():
               course = form.save(commit=False)
               course.instructor = request.user
               course.save()
               return redirect('course_list')
       else:
           form = CourseForm()
       return render(request, 'core/create_course.html', {'form': form})
   ```

4. **Course List Page**:

   * Display a list of all active courses on the homepage or a dedicated page. Create a view to fetch and pass courses to the template.

   **Example View:**

   ```python
   def course_list(request):
       courses = Course.objects.filter(is_active=True)
       return render(request, 'core/course_list.html', {'courses': courses})
   ```

---

### **Task 2: Student Enrollment System**

#### **Goal:**

Allow students to browse available courses and enroll in them.

1. **Create an Enrollment Model**:

   * Create an `Enrollment` model in `models.py` that links students to courses. The model should include:

     * `user`: ForeignKey to the `User` model to store the student.
     * `course`: ForeignKey to the `Course` model to store the enrolled course.
     * `date_enrolled`: DateTimeField to store when the student enrolled.
     * `status`: CharField or BooleanField to mark if the student has completed the course or not.

   **Example:**

   ```python
   class Enrollment(models.Model):
       user = models.ForeignKey(User, on_delete=models.CASCADE)
       course = models.ForeignKey(Course, on_delete=models.CASCADE)
       date_enrolled = models.DateTimeField(auto_now_add=True)
       status = models.BooleanField(default=False)  # False = In Progress, True = Completed

       def __str__(self):
           return f"{self.user.username} enrolled in {self.course.title}"
   ```

2. **Enrollment View**:

   * Create a view to handle student enrollment. The view should:

     * Check if the student is already enrolled.
     * If not, enroll the student in the course and create an `Enrollment` record.

   **Example:**

   ```python
   def enroll(request, course_id):
       course = get_object_or_404(Course, id=course_id)
       if Enrollment.objects.filter(user=request.user, course=course).exists():
           messages.warning(request, "You are already enrolled in this course.")
       else:
           Enrollment.objects.create(user=request.user, course=course)
           messages.success(request, "You have been enrolled in the course!")
       return redirect('course_list')
   ```

3. **Enrollment Button**:

   * On the course detail page, add an "Enroll" button that triggers the enrollment process for students.

   **Example HTML:**

   ```html
   <form method="POST" action="{% url 'enroll' course.id %}">
       {% csrf_token %}
       <button type="submit">Enroll</button>
   </form>
   ```

---

### **Task 3: User Dashboards**

#### **Goal:**

Create personalized dashboards for instructors and students to view relevant information.

1. **Instructor Dashboard**:

   * Create a view to display all courses that the instructor has created, along with the number of enrolled students.

   **Example View:**

   ```python
   def instructor_dashboard(request):
       courses = Course.objects.filter(instructor=request.user)
       return render(request, 'core/instructor_dashboard.html', {'courses': courses})
   ```

2. **Student Dashboard**:

   * Create a view to display all courses the student is enrolled in, along with their progress (you can calculate this based on completed lessons later).

   **Example View:**

   ```python
   def student_dashboard(request):
       enrollments = Enrollment.objects.filter(user=request.user)
       return render(request, 'core/student_dashboard.html', {'enrollments': enrollments})
   ```

3. **Dashboard Pages**:

   * Create templates (`instructor_dashboard.html` and `student_dashboard.html`) to display the course data for the instructor and student.

---

### **Additional Validation and Features**

1. **Prevent Duplicate Enrollment**:
   As mentioned earlier, ensure that a student cannot enroll in the same course more than once.

2. **Progress Tracking**:
   For students, implement a way to track and show their progress based on lessons completed. This can be added in future days.

---

### **What to Submit for the Lab**

1. **Course Model**: Implement the course model and form.
2. **Enrollment System**: Implement the enrollment system and validation logic.
3. **Instructor & Student Dashboards**: Implement views and templates for both dashboards.
4. **Basic Validation**: Prevent duplicate enrollment and display messages for invalid actions.

---

### **Lab Tips and Troubleshooting**

* **If the enrollment system isn’t working**:
  Check the `Enrollment` model and make sure you’re correctly filtering and saving enrollment records. Ensure the relationships between `User` and `Course` are correctly set.

* **If the dashboard isn’t showing the correct data**:
  Check if you're correctly filtering by `request.user` to display only the relevant courses for the instructor or student.

* **If course creation isn’t working**:
  Ensure that you’ve correctly implemented the form and the view to save the course data. Verify that only instructors can access the course creation page.

---

### **End of Day 2 Lab!**

Once you’ve completed the tasks, test the functionality by creating courses, enrolling students, and reviewing the dashboards. We’ll cover additional features like progress tracking and certificates in the next sessions!
