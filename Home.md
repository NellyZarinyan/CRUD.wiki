Welcome to the CRUD wiki!
To-Do App Technical Documentation
Table of Contents
[Overview](https://github.com/NellyZarinyan/CRUD/wiki/_new#overview)
[Technologies Used](https://github.com/NellyZarinyan/CRUD/wiki/_new#technologies-used)
[Architecture](https://github.com/NellyZarinyan/CRUD/wiki/_new#architecture)
[Setup Instructions](https://github.com/NellyZarinyan/CRUD/wiki/_new#setup-instructions)
[Database Configuration](https://github.com/NellyZarinyan/CRUD/wiki/_new#database-configuration)
[API Endpoints](https://github.com/NellyZarinyan/CRUD/wiki/_new#api-endpoints)
[Frontend Overview](https://github.com/NellyZarinyan/CRUD/wiki/_new#frontend-overview)
[Usage](https://github.com/NellyZarinyan/CRUD/wiki/_new#usage)
[Contributing](https://github.com/NellyZarinyan/CRUD/wiki/_new#contributing)
[License](https://github.com/NellyZarinyan/CRUD/wiki/_new#license)
Overview
The To-Do App is a simple web application that allows users to manage tasks. It provides a user-friendly interface for creating, reading, updating, and deleting tasks, utilizing a MongoDB database for data storage.

Technologies Used
Node.js: Server-side JavaScript runtime.
Express.js: Web framework for building RESTful APIs.
MongoDB: NoSQL database for data storage.
Mongoose: ODM (Object Data Modeling) library for MongoDB and Node.js.
HTML/CSS/JavaScript: Frontend technologies for building the user interface.
Architecture
The application follows the Model-View-Controller (MVC) pattern:

Model: Represents the data structure (tasks).
View: The frontend HTML/CSS/JavaScript interface.
Controller: Handles the logic for CRUD operations on tasks.
Setup Instructions
Clone the Repository:

bash
Copy code
git clone <repository-url>
cd toDoList_PDP
Install Dependencies:

bash
Copy code
npm install
Set Up Environment Variables: Create a .env file in the root directory and add your MongoDB connection string:

env
Copy code
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/toDoList?retryWrites=true&w=majority
Start the Application:

bash
Copy code
npm start
Open Your Browser: Navigate to http://localhost:3000 to access the application.

Database Configuration
Database: MongoDB Atlas
Collection: tasks
Schema: Each task document contains the following fields:
title: String - The title of the task.
completed: Boolean - Status of the task (default: false).
createdAt: Date - Timestamp of when the task was created.
API Endpoints
GET /api/tasks: Retrieve all tasks.
POST /api/tasks: Create a new task. Requires a JSON body with the title.
PUT /api/tasks/
: Update an existing task by ID. Requires a JSON body with the title.
DELETE /api/tasks/
: Delete a task by ID.
Example Request
Create Task:
json
Copy code
POST /api/tasks
{
    "title": "My new task"
}
Frontend Overview
The frontend is built using HTML, CSS, and JavaScript. It communicates with the backend API to perform CRUD operations and dynamically updates the UI based on user interactions.

Key Components
Form: Input field and button for adding new tasks.
Task List: Displays all tasks with options to edit and delete.
Usage
Adding a Task: Enter a task title in the input field and click "Add Task".
Editing a Task: Click the "Edit" button next to a task, modify the title, and save changes.
Deleting a Task: Click the "Delete" button next to a task to remove it from the list.
Contributing
Contributions are welcome! Please follow these steps:

Fork the repository.
Create a new branch (git checkout -b feature-branch).
Make your changes and commit them (git commit -m 'Add new feature').
Push to the branch (git push origin feature-branch).
Create a pull request.