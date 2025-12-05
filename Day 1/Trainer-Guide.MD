### **Day 1: Trainer Guide**

---

#### **Lesson Overview**

The objective of Day 1 is to help learners get hands-on experience setting up the foundational structure of a Django-based Learning Management System (LMS). This includes configuring the project, setting up user authentication, building database models for users, courses, and enrollments, and understanding how Django’s admin interface and version control work.

As a trainer, your goal is to guide students through the setup and ensure they understand the concepts behind each step. Encourage active participation and provide real-time feedback while they work through the lab exercises.

---

### **Trainer Preparation**

Before the class begins, ensure that:

1. **Development Environment**:

   * All participants have Python 3.x, Django, Git, and a code editor (e.g., Visual Studio Code or PyCharm) installed.
   * Have a repository set up on GitHub that the students can clone, or guide them to create their own.

2. **Learning Materials**:

   * Prepare all slides, code snippets, and any supplemental material (e.g., cheat sheets, links to documentation).

3. **Example Code**:

   * Ensure that the example code works as expected. Test the migration commands, admin registration, and GitHub integration to ensure no unexpected issues arise.

4. **Laptop Setup**:

   * Have the trainers’ laptop set up with the Django project, so they can quickly demonstrate solutions or help debug issues.

---

### **Trainer’s Role During Each Session**

---

#### **Introduction (30 minutes)**

* **Welcome & Introduction**:

  * Begin by introducing the project and explaining the importance of building a solid foundation for the LMS.
  * Provide context about what learners will build over the next 5 days and how this foundational setup (Day 1) will be expanded upon in future sessions.

* **Django Introduction**:

  * Explain what Django is and why it’s a good choice for building an LMS (speed, security, scalability).
  * Highlight Django's key features like its ORM, admin interface, and built-in user authentication.

* **Encourage Questions**:

  * Allow a few minutes for questions on Django, especially if anyone is new to it. If learners have prior Django experience, ask them what they know or expect to learn.

---

#### **Session 1: Project Setup & Initial Configuration (1 hour)**

* **Task 1: Virtual Environment and Project Setup**:

  * **Demonstration**: Show them how to create and activate a virtual environment.

    * **Tip**: Make sure to remind them that the virtual environment isolates dependencies for the project.
  * **Install Django** and explain why it's best practice to install it inside the virtual environment.
  * **Create Django Project**: Walk learners through the `django-admin startproject` and `python manage.py startapp` commands.

* **Task 2: Settings Configuration**:

  * **Demonstration**: Configure the `settings.py` file (database settings, installed apps, static files).

    * Point out how to manage the `INSTALLED_APPS` list and why it’s crucial.
    * Walk through setting up static and media files, explaining the role of these files in the LMS (images, documents).

* **Git Setup**:

  * **Demonstration**: Show how to initialize a Git repository in the project folder.

    * Explain the importance of version control and using Git in collaborative projects.
    * **Tip**: Emphasize using `.gitignore` to exclude unnecessary files like `db.sqlite3` or `*.pyc` files.
    * Encourage learners to make frequent commits and push to GitHub regularly.

* **Lab Activity**:

  * After explaining the setup, give learners 15-20 minutes to repeat the steps on their own and commit the changes to Git.
  * As learners work, walk around and provide help for any issues related to setting up the environment, creating the project, or installing dependencies.

---

#### **Session 2: Database Models & Migrations (1.5 hours)**

* **Task 1: User Model**:

  * **Demonstration**: Show learners how to extend `AbstractUser` to add custom fields for the user model (like `is_instructor` and `profile_picture`).

    * Highlight why and how extending the user model will be essential for differentiating students and instructors.
    * **Tip**: Explain the difference between the default `User` model and `AbstractUser`.

* **Task 2: Course and Lesson Models**:

  * **Demonstration**: Walk through the creation of the `Course` and `Lesson` models. Explain foreign keys and relationships in Django (one-to-many).

    * **Tip**: Show how each course can have multiple lessons, and how `ForeignKey` is used to establish these relationships.
    * Demonstrate how to define the `Enrollment` model that tracks student enrollments in a course.

* **Task 3: Running Migrations**:

  * **Demonstration**: Show the learners how to create and apply migrations (`makemigrations` and `migrate` commands).

    * **Tip**: Emphasize that migrations help manage database changes in a structured way.

* **Lab Activity**:

  * After explaining the models, give learners 30 minutes to implement the `User`, `Course`, `Lesson`, and `Enrollment` models.
  * Have them run migrations and check if the tables are created in the database.
  * **Tip**: Check that learners use `python manage.py makemigrations` and `migrate` without skipping any steps.

---

#### **Session 3: User Authentication & Admin Customization (1.5 hours)**

* **Task 1: User Registration & Login**:

  * **Demonstration**: Show how to create custom registration and login views using Django’s built-in `UserCreationForm`.

    * Walk through creating custom forms, views, and templates for user registration and login.
    * Demonstrate how to use Django's built-in authentication views to log users in.

* **Task 2: Role-based Access Control**:

  * **Demonstration**: Show how to restrict access to certain pages using decorators like `@user_passes_test` to check the user’s role.

    * **Tip**: Highlight why role-based access is important, especially for different types of users (instructor vs. student).

* **Task 3: Admin Interface Customization**:

  * **Demonstration**: Walk through how to register models (like `User`, `Course`, `Enrollment`) in the admin interface.

    * Explain how to enhance the admin interface with search fields, filters, and list displays.
    * **Tip**: Emphasize how the admin interface helps administrators efficiently manage data.

* **Lab Activity**:

  * Give learners time to implement user registration and login views on their own.
  * Ask them to customize the Django admin interface to show `Course` and `Enrollment` models.
  * Provide support as needed while they complete these tasks.

---

#### **Session 4: Version Control with Git (30 minutes)**

* **Task 1: Git Workflow**:

  * **Demonstration**: Show how to commit changes regularly during development, explaining the concept of commit messages.
  * Walk learners through the process of pushing their local repository to GitHub.

* **Task 2: Working with GitHub**:

  * **Demonstration**: Create a repository on GitHub and show learners how to link their local project to the remote repository.
  * Encourage learners to push their changes frequently, ensuring that they always have a backup of their work.

* **Lab Activity**:

  * Encourage learners to set up their own GitHub repositories if they haven’t already and push their code.
  * Give learners 15 minutes to commit and push their changes to their repositories.
  * Walk around to check if all learners have successfully set up their GitHub repositories.

---

### **Wrap-Up & Q&A (30 minutes)**

* **Recap**: Summarize the key points from Day 1, reinforcing the importance of setting up the project, configuring models, implementing user authentication, and using version control.
* **Encourage Questions**: Open the floor to any questions about the content covered.
* **Give Homework**: Suggest extending the models, adding additional fields like course start date or course duration, or customizing the user profile page.

---

### **Trainer Tips & Notes**

* **Common Issues**:

  * Ensure learners don’t forget to activate the virtual environment or install dependencies after creating it.
  * Help learners debug any migration errors by explaining the `makemigrations` and `migrate` process.
  * Watch out for learners missing or misconfiguring the `INSTALLED_APPS` or `DATABASES` settings in `settings.py`.

* **Troubleshooting**:

  * If learners run into `ModuleNotFoundError` or similar issues, make sure they activated the virtual environment and installed Django.
  * If they encounter errors related to migrations, remind them to run `makemigrations` first before `migrate`.

* **Be Patient**: Some learners may take longer to get the setup correct. Provide additional support as needed, and encourage them to ask questions.

---

### **Post-Class Activity**

* **Review**: After the class, review the students' GitHub repositories to make sure they’ve set everything up correctly.
* **Follow-Up**: Provide additional resources (e.g., links to Django documentation, tutorials) for learners to explore on their own.
