# Design Patterns Used
## Model View Controller Architecture


The **Student Conduct Tracker** follows the **Model-View-Controller (MVC)** design pattern, which helps separate concerns within the application, making it easier to maintain and scale.

### Model

The **Model** represents the core data and business logic of the application. In our project, models are defined using **SQLAlchemy** and directly map to database tables. Each model class represents an entity such as:

- `User` – Represents both admin and staff via polymorphism.
- `Student` – Holds student record data.
- `Staff` – Holds student record data.
- `Review` – Represents a review submitted by a staff member on a student's conduct.
- `Comment` – Stores staff comments on a specific review.
- `Reply` – Stores staff replies on a specific comment.
- `Karma` – Tracks the karma score of a student.

These models are responsible for querying the database, performing validations, and maintaining relationships between entities.

### View

The **View** handles the front-end and presentation logic

- Views are delivered using **Flask's Jinja2 templates**, which dynamically render HTML pages based on user data and interactions.
- Pages include the Home page, student profiles, staff profiles, student leaderboard, student page and the create review page.

These templates interact with the controller to receive data from the model and present it to the user in a readable and interactive format.

### Controller

The **Controller** manages the application's flow. Controllers act as an intermediary between the models and views to allow for querying and integration.


Examples include:
- `createReview()` – Handles creation of a new student review.
- `getKarmaHistory()` – Returns the change in student karma progression.
- `like_review()` – Handles the logic to like a review.


# Class Diagram
![Class Diagram](https://github.com/500BrainNotWorking/Student-Conduct-Tracker-1/blob/main/images/classdiagram.png)

# Entity Relationship Diagram
![ERD](https://github.com/500BrainNotWorking/Student-Conduct-Tracker-1/blob/main/images/Student_Conduct_Tracker_ERD.png)

# Figma Prototype 
* [Figma](https://www.figma.com/design/04sjRAJ1rv6S3q3Z2oP0Bq/Untitled?node-id=17-50&p=f&t=HvIIiY6XDiYxNcZ7-0)
