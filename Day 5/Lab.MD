### **Day 5 Lab: Final Touches, Security, and Deployment**

---

#### **Objective**

The objective of this lab is to:

1. **Test and debug** your Learning Management System (LMS).
2. **Enhance security** for production deployment.
3. **Deploy** the LMS to a free hosting platform (e.g., Railway, Render, or Fly.io).
4. **Perform a final review** of the project to ensure it’s fully functional, secure, and production-ready.

---

### **Lab Setup**

Before starting the lab, ensure that your environment is ready:

* Your LMS project should be fully developed up to Day 4.
* Verify all models, views, and templates from previous days are working.
* Ensure your project is under version control (Git) and is pushed to GitHub.

---

### **Lab Task 1: Write Unit Tests and Debug**

**Objective**: Test the core features of your LMS and debug any issues.

1. **Write Unit Tests for Core Features**:

   * Test the models (`Course`, `Lesson`, `Progress`) to ensure they behave as expected.
   * Test the views for different user roles (Student, Instructor).
   * Test the forms to verify correct form validation.

   Example:
   Create a test for the `Lesson` model:

   ```python
   from django.test import TestCase
   from .models import Lesson, Course
   from django.contrib.auth.models import User

   class LessonModelTest(TestCase):
       def setUp(self):
           self.user = User.objects.create_user(username='testuser', password='password')
           self.course = Course.objects.create(title="Test Course", instructor=self.user)
           self.lesson = Lesson.objects.create(title="Test Lesson", course=self.course)

       def test_lesson_creation(self):
           self.assertEqual(self.lesson.title, 'Test Lesson')
           self.assertEqual(self.lesson.course.title, 'Test Course')
   ```

2. **Test Views for Various User Roles**:

   * Test that different user roles (e.g., Student, Instructor) can access the correct pages.
   * Ensure that role-based views are properly restricted using `@user_passes_test` or other decorators.

3. **Debugging**:

   * Run tests and identify any issues.
   * Review the logs and fix any issues found during testing (e.g., incorrect queries, broken views, etc.).

---

### **Lab Task 2: Implement Security Enhancements**

**Objective**: Secure your LMS for production.

1. **Set `DEBUG=False`**:

   * In `settings.py`, set `DEBUG = False` to disable Django’s debug mode in production.
   * Set `ALLOWED_HOSTS` to include your production domain (e.g., `ALLOWED_HOSTS = ['your-lms-domain.com']`).

2. **CSRF Protection**:

   * Ensure CSRF protection is enabled by default.
   * All forms should have the `{% csrf_token %}` tag included.

3. **Secure Cookies & HTTPS**:

   * Enable secure cookies by setting:

   ```python
   CSRF_COOKIE_SECURE = True
   SESSION_COOKIE_SECURE = True
   ```

4. **XSS Protection**:

   * Ensure all user-generated content is automatically escaped in templates using Django’s built-in `{{ content }}` syntax.

5. **Password Security**:

   * Use Django’s built-in password hashing system to store passwords securely.
   * Ensure that `AUTH_PASSWORD_VALIDATORS` are set in `settings.py` to enforce strong password policies.

---

### **Lab Task 3: Prepare for Deployment**

**Objective**: Prepare your LMS for deployment to a cloud-based hosting provider.

1. **Static & Media Files Configuration**:

   * In `settings.py`, configure the static and media files handling for production:

   ```python
   STATIC_URL = '/static/'
   MEDIA_URL = '/media/'

   STATICFILES_DIRS = [
       BASE_DIR / 'static',
   ]

   MEDIA_ROOT = BASE_DIR / 'media'
   ```

2. **Set Up Environment Variables**:

   * Use environment variables to store sensitive information (e.g., `SECRET_KEY`, database credentials, etc.).
   * Install **django-environ** or **python-decouple** to manage environment variables securely.

   Example using `django-environ`:

   ```python
   import environ

   env = environ.Env()
   environ.Env.read_env()

   SECRET_KEY = env('SECRET_KEY')
   ```

---

### **Lab Task 4: Deploy the LMS to a Free Hosting Platform**

**Objective**: Deploy the LMS to a free cloud hosting platform like Railway, Render, or Fly.io.

1. **Choose a Hosting Platform**:

   * You can choose between **Railway.app**, **Render**, or **Fly.io**. Follow the platform’s deployment guide to set up your app.

   **For Railway:**

   * Go to [Railway.app](https://railway.app) and sign in with GitHub.
   * Create a new project, connect your GitHub repository, and configure the environment variables (`DATABASE_URL`, `SECRET_KEY`).
   * Deploy the project and follow the logs to ensure everything is working.

2. **Verify Deployment**:

   * Visit your deployed LMS URL and ensure that it is live.
   * Check that the course creation, enrollment, lesson viewing, and grading features work as expected.

3. **Check Logs**:

   * Review the deployment logs for any issues during the build and runtime.
   * Fix any errors, such as missing files, incorrect database configurations, or missing environment variables.

---

### **Lab Task 5: Final Review**

**Objective**: Perform a final check on your LMS to ensure everything is working correctly.

1. **Test All Features**:

   * Ensure that all features from the LMS (e.g., course creation, enrollment, lesson tracking, quizzes, and assignments) are working.
   * Check that students can enroll in courses, view lessons, and track their progress.
   * Test the instructor dashboard for course management and student tracking.

2. **Test Security**:

   * Confirm that **CSRF protection** is enabled for all forms.
   * Test for **XSS vulnerabilities** by entering malicious content into forms.
   * Check that **passwords** are securely hashed and that login functionality works as expected.

3. **Test Deployment**:

   * Verify that the application works correctly on the deployed platform.
   * Check for proper handling of static and media files.

4. **Code Review**:

   * Review your code for cleanliness and readability.
   * Ensure all models, views, and templates are well-documented and follow best practices.

---

### **Lab Completion**

By the end of the lab, you should have:

1. **Tested** the LMS and fixed any bugs.
2. **Secured** the system with appropriate security settings for production.
3. **Deployed** the LMS to a cloud-based platform like Railway, Render, or Fly.io.
4. **Reviewed** the entire project to ensure functionality and security.

You are now ready to move forward with maintaining and enhancing the LMS in a real-world environment!

---

### **Optional Enhancements (Future Tasks)**

1. **Mobile App Integration**:

   * Create APIs to allow your LMS to integrate with mobile apps.
   * You can use **Django REST Framework** (DRF) or **GraphQL** for building APIs.

2. **Gamification**:

   * Add features like badges, leaderboards, or progress tracking to engage students.

3. **Live Sessions**:

   * Integrate Zoom or other live streaming platforms to host live lessons.

4. **AI Recommendations**:

   * Use machine learning to recommend courses based on student preferences and progress.

---

**Good luck with your project!**
