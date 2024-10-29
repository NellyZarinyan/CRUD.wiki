## To-Do App Technical Documentation
### Overview
The To-Do App is a simple web application for managing tasks, allowing users to create, read, update, and delete tasks using a MongoDB database for data storage.

### Technologies Used
*** Node.js**: JavaScript runtime for the server-side.
* **Express.js**: Framework for building RESTful APIs.
* **MongoDB**: NoSQL database for storing tasks.
* **Mongoose**: ODM library for MongoDB and Node.js.
* **HTML/CSS/JavaScript**: Frontend technologies for user interface.

### Architecture
This application follows the Model-View-Controller (MVC) pattern:

* **Model**: Represents the task data structure.
* **View**: The user interface built with HTML/CSS/JavaScript.
* **Controller**: Contains the logic for handling CRUD operations.

### Setup Instructions
1. **Clone the Repository:**


`git clone <repository-url>`
`cd toDoList_PDP`

2. **Install Dependencies:**

`npm install`

3. **Environment Variables:** Create a `.env` file with your MongoDB connection string:

`MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/toDoList?retryWrites=true&w=majority`

4. Start the Application:

`npm start`

5. **Access the Application:** Open your browser and go to `http://localhost:3000`.

### Database Configuration
* **Database**: MongoDB Atlas
* **Collection**: tasks
* **Schema**: Each task document includes:
* * **title**: String - The title of the task.
* * **completed**: Boolean - Status of the task (default: false).
* * **createdAt**: Date - Creation timestamp.

**API Endpoints**
* **GET /api/tasks**: Retrieve all tasks.
* **POST /api/tasks**: Create a new task (JSON body with title).
* **PUT /api/tasks/**
  : Update a task by ID (JSON body with title).
* **DELETE /api/tasks/**
  : Delete a task by ID.

**Frontend Overview**
The frontend is built using HTML, CSS, and JavaScript, interacting with the backend API for task management.

**Key Components**
* **Task Form**: Input field and button for adding tasks.
* **Task List**: Displays all tasks with options to edit and delete.

**Usage**
1. **Add a Task:** Enter a task title and click "Add Task".
2. **Edit a Task**: Click "Edit", modify the title, and save changes.
3. **Delete a Task**: Click "Delete" next to a task to remove it.

### Contributing
Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a new branch (git checkout -b feature-branch).
3. Make changes and commit them (git commit -m 'Add new feature').
4. Push to the branch (git push origin feature-branch).
5. Create a pull request.

