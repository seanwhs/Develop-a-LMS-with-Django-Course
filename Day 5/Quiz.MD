### **Day 5 Quiz: Testing, Security, Deployment & Final Touches**

#### **Section 1: Testing and Debugging**

1. **What is the primary purpose of unit tests in Django?**

   * a) To check if the app’s UI looks good
   * b) To verify that each piece of code (models, views, forms) works correctly
   * c) To ensure the app runs smoothly on all devices
   * d) To optimize the database queries for performance

   **Answer**: **b)** To verify that each piece of code (models, views, forms) works correctly

2. **Which Django testing tool allows you to simulate a user interacting with the frontend?**

   * a) `pytest`
   * b) `Selenium`
   * c) `unittest`
   * d) `nose`

   **Answer**: **b)** `Selenium`

3. **Which of the following is NOT a recommended practice when testing your Django application?**

   * a) Testing user input validation on forms
   * b) Testing database models for business logic
   * c) Testing views and URL routing for access control
   * d) Testing the deployment on a staging server

   **Answer**: **d)** Testing the deployment on a staging server

4. **In Django, which command do you use to run unit tests?**

   * a) `python manage.py migrate`
   * b) `python manage.py test`
   * c) `python manage.py startapp`
   * d) `python manage.py collectstatic`

   **Answer**: **b)** `python manage.py test`

---

#### **Section 2: Security Enhancements**

5. **What does setting `DEBUG = False` in Django’s `settings.py` do?**

   * a) It improves the app's performance.
   * b) It enables the app to show error messages in the browser.
   * c) It disables sensitive debugging information from appearing in the production environment.
   * d) It activates debug logging for all requests.

   **Answer**: **c)** It disables sensitive debugging information from appearing in the production environment.

6. **What is Cross-Site Request Forgery (CSRF), and how does Django help prevent it?**

   * a) A method to attack an app by stealing login credentials; Django uses an automatic token to prevent it.
   * b) A way to inject malicious JavaScript into the app; Django sanitizes input to prevent it.
   * c) A technique used for data encryption; Django provides AES encryption.
   * d) A vulnerability related to image files; Django validates all uploaded images.

   **Answer**: **a)** A method to attack an app by stealing login credentials; Django uses an automatic token to prevent it.

7. **Which Django setting should be configured to prevent Cross-Site Scripting (XSS) attacks?**

   * a) `CSRF_COOKIE_SECURE`
   * b) `SECURE_SSL_REDIRECT`
   * c) `ALLOWED_HOSTS`
   * d) Django automatically escapes user input to prevent XSS attacks.

   **Answer**: **d)** Django automatically escapes user input to prevent XSS attacks.

8. **How can you ensure that cookies are transmitted securely in a production environment in Django?**

   * a) Set `SESSION_COOKIE_SECURE = True` in `settings.py`
   * b) Disable cookies entirely
   * c) Store cookies in a database rather than in the browser
   * d) Set `COOKIE_SESSION_IN_BROWSER = False`

   **Answer**: **a)** Set `SESSION_COOKIE_SECURE = True` in `settings.py`

---

#### **Section 3: Deployment**

9. **Which of the following is a good practice when preparing a Django app for deployment?**

   * a) Keep the `DEBUG` setting as `True` for debugging purposes.
   * b) Use the default `sqlite` database for production.
   * c) Configure `ALLOWED_HOSTS` to include the domains that will serve the app.
   * d) Keep sensitive information, such as the secret key, directly in `settings.py`.

   **Answer**: **c)** Configure `ALLOWED_HOSTS` to include the domains that will serve the app.

10. **Which hosting service can be used to deploy a Django application for free?**

    * a) AWS EC2
    * b) Heroku
    * c) Google Cloud Compute Engine
    * d) Railway.app, Render, or Fly.io

    **Answer**: **d)** Railway.app, Render, or Fly.io

11. **In Django, what is the best way to handle static files (CSS, JS, images) in production?**

    * a) Serve them directly from the Django app
    * b) Use `Whitenoise` or a similar service for static file handling
    * c) Store them in the database
    * d) Disable static files entirely in production

    **Answer**: **b)** Use `Whitenoise` or a similar service for static file handling

12. **What is a common step to secure the connection between the client and server in production?**

    * a) Use `Secure Cookies`
    * b) Set up SSL (HTTPS) for encrypted communication
    * c) Disable all cookies
    * d) Store sensitive data in plaintext in the database

    **Answer**: **b)** Set up SSL (HTTPS) for encrypted communication

---

#### **Section 4: Final Touches and Review**

13. **What is the purpose of a final review before launching a Django project?**

    * a) To test the deployment process again
    * b) To ensure all features work as expected and the app is ready for users
    * c) To look for missing database tables
    * d) To optimize the codebase for better performance

    **Answer**: **b)** To ensure all features work as expected and the app is ready for users

14. **What is a typical task to perform before deploying your app to production?**

    * a) Remove all test cases and test data from the project
    * b) Remove all files and data from `static/` and `media/` folders
    * c) Configure environment variables for production
    * d) Disable all models and views not in use

    **Answer**: **c)** Configure environment variables for production

15. **Which of the following is true about deploying to platforms like Railway.app or Render?**

    * a) They do not support Django applications.
    * b) They automatically handle SSL certificates for your app.
    * c) They require manual database setup and configuration.
    * d) They offer free hosting but limit database size to 10MB.

    **Answer**: **b)** They automatically handle SSL certificates for your app.

---

#### **Bonus Question:**

16. **What is one way to future-proof an LMS for scalability and growth?**

    * a) Use a monolithic architecture that requires no additional services
    * b) Integrate with external APIs to handle tasks like video streaming and payments
    * c) Avoid using databases entirely and store data in flat files
    * d) Keep the system on a single server, regardless of load

    **Answer**: **b)** Integrate with external APIs to handle tasks like video streaming and payments

---

### **Final Thoughts:**

This quiz assesses your understanding of testing, security, deployment, and the final stages of preparing your LMS for production. It's essential to have a clear grasp of these topics before launching a real-world application to ensure it’s secure, efficient, and scalable.

