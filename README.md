# fastapi-async-basics
My first FastAPI Student Management API
# Student Management API
## Python Async & FastAPI – Project Documentation

**Project Name:** Student Management API  
**Repository Name:** fastapi-async-basics  
**Branch:** feature/fastapi-student-api  
**Programming Language:** Python  
**Framework:** FastAPI  
**Server:** Uvicorn  
**API Version:** 1.0.0  
**Project Type:** RESTful API  

---

# 1. Introduction

The Student Management API is a beginner-level backend development project built using Python and FastAPI.

The main purpose of this project is to understand the fundamentals of API development, asynchronous programming, HTTP methods, request validation, and API testing.

The application provides basic student management functionality. Users can retrieve student records, search for individual students, filter students by department and age, and create new student records.

The project uses an in-memory Python list to store student information. A database has not yet been integrated.

# 2. Project Objectives

The primary objectives of this project are:

1. Understand the fundamentals of FastAPI.
2. Learn how RESTful APIs work.
3. Understand asynchronous programming using `async` and `await`.
4. Understand the difference between ASGI and WSGI.
5. Learn how to use path parameters.
6. Learn how to use query parameters.
7. Understand Python type hinting.
8. Implement request validation using Pydantic.
9. Handle HTTP exceptions and status codes.
10. Test API endpoints using Swagger UI and Postman.
11. Manage project files using Git and GitHub.

# 3. Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| FastAPI | Backend API framework |
| Uvicorn | ASGI server |
| Pydantic | Data validation |
| VS Code | Code editor |
| Swagger UI | Interactive API documentation and testing |
| Postman | API testing |
| Git | Version control |
| GitHub | Remote code hosting |

# 4. Project Architecture

The application follows a simple API architecture:

1. A client sends an HTTP request.
2. Uvicorn receives the request and communicates with the FastAPI application.
3. FastAPI processes the requested endpoint.
4. Pydantic validates incoming request data when applicable.
5. The application performs the requested operation.
6. FastAPI returns a JSON response to the client.

**Basic architecture:**

```text
Client (Browser / Postman)
          |
          | HTTP Request
          v
      Uvicorn Server
          |
          v
     FastAPI Application
          |
          v
    Request Validation
       (Pydantic)
          |
          v
    Application Logic
          |
          v
    In-Memory Student List
          |
          v
      JSON Response
          |
          v
Client (Browser / Postman)
```

# 5. Project Folder Structure

```text
fastapi-async-basics/
│
├── main.py
│
├── requirements.txt
│
├── README.md
│
├── .gitignore
│
└── postman/
    └── Student_API.postman_collection.json
```

### File descriptions

**main.py**

Contains the main FastAPI application, student data model, initial student records, and API endpoints.

**requirements.txt**

Contains the Python packages required to run the application.

**README.md**

Contains project documentation and setup instructions.

**.gitignore**

Specifies files and folders that Git should not upload to GitHub.

**postman/**

Contains the Postman collection used to test the API.

# 6. Installation and Environment Setup

## 6.1 Prerequisites

Before running the project, install:

- Python
- Visual Studio Code
- Git
- Postman (optional, for API testing)

## 6.2 Open the project directory

Open PowerShell or the VS Code terminal and navigate to the project folder:

```powershell
cd C:\Users\abidu\Django_Project_1\xyz\fastapi-async-basics
```

## 6.3 Create a virtual environment

```powershell
python -m venv venv
```

A virtual environment keeps project dependencies separate from other Python projects.

## 6.4 Activate the virtual environment

For PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

If PowerShell blocks script execution, you can use this temporary setting for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the environment again.

For Command Prompt:

```cmd
venv\Scripts\activate.bat
```

When activated, the terminal should display:

```text
(venv)
```

## 6.5 Install dependencies

Install FastAPI and Uvicorn:

```powershell
python -m pip install fastapi "uvicorn[standard]"
```

Alternatively, if `requirements.txt` contains the dependencies:

```powershell
python -m pip install -r requirements.txt
```

## 6.6 Start the FastAPI server

Run:

```powershell
python -m uvicorn main:app --reload
```

Explanation:

- `python -m`: Runs a Python module.
- `uvicorn`: Starts the ASGI server.
- `main`: Refers to the `main.py` file.
- `app`: Refers to the FastAPI application instance.
- `--reload`: Automatically reloads the server when source code changes.

The application runs at:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

Alternative API documentation:

```text
http://127.0.0.1:8000/redoc
```

# 7. Application Implementation

## 7.1 Importing Required Libraries

```python
from typing import Optional

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field
```

Explanation:

- `Optional`: Allows a parameter to accept a value or `None`.
- `FastAPI`: Creates the API application.
- `HTTPException`: Handles HTTP errors.
- `BaseModel`: Defines Pydantic data models.
- `Field`: Adds validation rules to model fields.

## 7.2 Creating the FastAPI Application

```python
app = FastAPI(
    title="Student Management API",
    description="My first FastAPI learning project",
    version="1.0.0"
)
```

This creates the FastAPI application instance.

The title, description, and version are displayed in the automatically generated API documentation.

## 7.3 Creating the Student Model

```python
class Student(BaseModel):
    id: int
    name: str = Field(min_length=2)
    age: int = Field(gt=0, lt=120)
    department: str
```

The Student model defines the expected structure of student information.

| Field | Type | Validation |
|---|---|---|
| id | Integer | Must be an integer |
| name | String | Minimum 2 characters |
| age | Integer | Greater than 0 and less than 120 |
| department | String | Must be a string |

Pydantic automatically validates incoming request data against this model.

## 7.4 Initial Student Records

```python
students = [
    {"id": 1, "name": "Amina", "age": 21, "department": "CSE"},
    {"id": 2, "name": "Rahim", "age": 22, "department": "EEE"},
    {"id": 3, "name": "Nadia", "age": 20, "department": "CSE"}
]
```

The application initially contains three student records.

These records are stored in a Python list rather than a database.

# 8. API Endpoint Documentation

The application contains six endpoint definitions.

## 8.1 Home Endpoint

**HTTP Method:** GET  
**Endpoint:** `/`

**Purpose:** Returns a welcome message.

Example request:

```http
GET /
```

Example response:

```json
{
    "message": "Welcome to Student Management API"
}
```

**Status Code:** 200 OK

## 8.2 Get All Students

**HTTP Method:** GET  
**Endpoint:** `/students`

**Purpose:** Returns all available student records.

Example request:

```http
GET /students
```

Example response:

```json
{
    "count": 3,
    "students": [
        {
            "id": 1,
            "name": "Amina",
            "age": 21,
            "department": "CSE"
        },
        {
            "id": 2,
            "name": "Rahim",
            "age": 22,
            "department": "EEE"
        },
        {
            "id": 3,
            "name": "Nadia",
            "age": 20,
            "department": "CSE"
        }
    ]
}
```

**Status Code:** 200 OK

## 8.3 Get Student by ID

**HTTP Method:** GET  
**Endpoint:** `/students/{student_id}`

**Purpose:** Retrieves a particular student using their unique ID.

Example request:

```http
GET /students/1
```

Example response:

```json
{
    "id": 1,
    "name": "Amina",
    "age": 21,
    "department": "CSE"
}
```

If the requested student does not exist:

```json
{
    "detail": "Student not found"
}
```

**Status Codes:**

- `200 OK`: Student found.
- `404 Not Found`: Student does not exist.

## 8.4 Create a New Student

**HTTP Method:** POST  
**Endpoint:** `/students`

**Purpose:** Adds a new student record to the student list.

Example request body:

```json
{
    "id": 4,
    "name": "Karim",
    "age": 23,
    "department": "CSE"
}
```

Example response:

```json
{
    "message": "Student created successfully",
    "student": {
        "id": 4,
        "name": "Karim",
        "age": 23,
        "department": "CSE"
    }
}
```

**Status Code:** 201 Created

If the student ID already exists:

```json
{
    "detail": "Student ID already exists"
}
```

**Status Code:** 409 Conflict

## 8.5 About Async Endpoint

**HTTP Method:** GET  
**Endpoint:** `/about-async`

**Purpose:** Demonstrates an asynchronous FastAPI endpoint.

Example response:

```json
{
    "concept": "async/await",
    "message": "This is an asynchronous endpoint"
}
```

**Status Code:** 200 OK

Note: This endpoint demonstrates the use of `async def`, but does not currently perform an asynchronous I/O operation.

## 8.6 Health Check Endpoint

**HTTP Method:** GET  
**Endpoint:** `/health`

**Purpose:** Checks whether the application is responding.

Example response:

```json
{
    "status": "ok"
}
```

**Status Code:** 200 OK

# 9. Path Parameters

A path parameter is a variable included directly in the URL.

In this project:

```python
@app.get("/students/{student_id}")
async def get_student(student_id: int):
```

Here, `student_id` is a path parameter.

Example:

```text
/students/1
/students/2
/students/3
```

The parameter identifies which student record should be retrieved.

FastAPI uses the type hint `int` to validate the parameter.

# 10. Query Parameters

Query parameters allow users to filter or customize the results returned by an API.

In this project:

```python
@app.get("/students")
async def get_students(
    department: Optional[str] = None,
    min_age: Optional[int] = None
):
```

Two optional query parameters are implemented.

### 10.1 Filter by Department

Example:

```text
/students?department=CSE
```

This returns students belonging to the CSE department.

Expected students:

- Amina
- Nadia

### 10.2 Filter by Minimum Age

Example:

```text
/students?min_age=21
```

This returns students whose age is at least 21.

Expected students:

- Amina
- Rahim

### 10.3 Combine Query Parameters

Example:

```text
/students?department=CSE&min_age=21
```

This returns students who belong to CSE and are at least 21 years old.

Expected student:

- Amina

Both query parameters are optional. If neither is provided, the API returns all students.

# 11. Asynchronous Programming: async and await

Python supports asynchronous programming using the `async` and `await` keywords.

## 11.1 What is async?

The `async` keyword defines an asynchronous function.

Example:

```python
async def home():
    return {"message": "Hello"}
```

An asynchronous function returns a coroutine when called.

## 11.2 What is await?

The `await` keyword waits for an awaitable operation to complete inside an asynchronous function.

Example:

```python
import asyncio

async def example():
    await asyncio.sleep(1)
    return "Task completed"
```

In this example, the function waits asynchronously for one second.

## 11.3 Why is asynchronous programming useful?

It is particularly useful for I/O-bound operations, such as:

- Database communication.
- External API requests.
- Network communication.
- Reading and writing files using asynchronous libraries.

It allows an application to handle other work while waiting for asynchronous operations.

**Important:** An `async def` endpoint does not automatically make every operation asynchronous. Blocking operations inside an asynchronous function can still block the event loop.

# 12. ASGI vs WSGI

ASGI and WSGI are Python application interface standards.

| Feature | WSGI | ASGI |
|---|---|---|
| Full form | Web Server Gateway Interface | Asynchronous Server Gateway Interface |
| Main approach | Traditionally synchronous | Supports asynchronous applications |
| Async support | Limited | Built for async support |
| WebSocket support | Not natively supported | Supported |
| Example server | Gunicorn with WSGI workers | Uvicorn |

FastAPI is an ASGI-compatible framework.

This project uses Uvicorn as its ASGI server.

# 13. Python Type Hinting

Type hints specify the expected data types of variables, parameters, and return values.

Example:

```python
def add(a: int, b: int) -> int:
    return a + b
```

Explanation:

- `a: int`: The first parameter is expected to be an integer.
- `b: int`: The second parameter is expected to be an integer.
- `-> int`: The function is expected to return an integer.

In this project:

```python
async def get_student(student_id: int):
```

The type hint indicates that `student_id` should be an integer.

FastAPI uses type hints to validate incoming parameters and generate API documentation.

# 14. Pydantic Validation

Pydantic is used to validate the incoming student data.

Example:

```python
class Student(BaseModel):
    id: int
    name: str = Field(min_length=2)
    age: int = Field(gt=0, lt=120)
    department: str
```

Validation examples:

**Valid data:**

```json
{
    "id": 4,
    "name": "Karim",
    "age": 23,
    "department": "CSE"
}
```

**Invalid age:**

```json
{
    "id": 5,
    "name": "Karim",
    "age": -5,
    "department": "CSE"
}
```

The invalid age does not satisfy the model's validation rule.

FastAPI normally returns `422 Unprocessable Entity` when request validation fails.

# 15. HTTP Methods and Status Codes

## HTTP Methods

| Method | Purpose | Project Usage |
|---|---|---|
| GET | Retrieve information | Get students and student details |
| POST | Create information | Add a new student |

## HTTP Status Codes

| Status Code | Meaning | Project Usage |
|---|---|---|
| 200 | OK | Successful GET request |
| 201 | Created | Student successfully created |
| 404 | Not Found | Student ID does not exist |
| 409 | Conflict | Duplicate student ID |
| 422 | Unprocessable Entity | Invalid request data |

# 16. Error Handling

FastAPI provides `HTTPException` to handle HTTP errors.

Example:

```python
raise HTTPException(
    status_code=404,
    detail="Student not found"
)
```

This returns an appropriate HTTP status code and a JSON error message.

The project handles:

- Missing student records.
- Duplicate student IDs.
- Invalid request data.

# 17. API Testing

The project can be tested using Swagger UI and Postman.

## 17.1 Swagger UI

FastAPI automatically generates interactive API documentation.

Open:

```text
http://127.0.0.1:8000/docs
```

Swagger allows users to:

1. View all available endpoints.
2. Inspect request parameters.
3. Enter path and query parameters.
4. Submit GET requests.
5. Submit POST requests.
6. View response bodies.
7. Inspect HTTP status codes.

## 17.2 Postman

Postman is another tool for sending HTTP requests and testing API responses.

Base URL:

```text
http://127.0.0.1:8000
```

Recommended test cases:

| Test Case | Method | Endpoint |
|---|---|---|
| Welcome message | GET | `/` |
| Retrieve all students | GET | `/students` |
| Retrieve student by ID | GET | `/students/1` |
| Filter by department | GET | `/students?department=CSE` |
| Filter by age | GET | `/students?min_age=21` |
| Combine filters | GET | `/students?department=CSE&min_age=21` |
| Create a student | POST | `/students` |
| Async demonstration | GET | `/about-async` |
| Health check | GET | `/health` |

For POST requests:

1. Select POST.
2. Enter `http://127.0.0.1:8000/students`.
3. Open Body.
4. Select raw.
5. Choose JSON.
6. Enter the student JSON data.
7. Click Send.

# 18. Git and GitHub Workflow

Git is used to manage source code changes, while GitHub hosts the remote repository.

Repository:

https://github.com/abidur963/fastapi-async-basics

Feature branch:

```text
feature/fastapi-student-api
```

The project follows a feature-branch workflow.

### Main workflow

1. Develop or update the project.
2. Stage the changed files.
3. Commit the changes.
4. Push the feature branch to GitHub.
5. Create a Pull Request targeting the main branch.
6. Request review before merging.

Example commands:

```powershell
git add .
git commit -m "Update project documentation"
git push origin feature/fastapi-student-api
```

Do not push directly to the main branch when following the project's feature-branch workflow.

# 19. Current Project Limitations

The current version is an introductory learning project.

Its limitations include:

1. Student records are stored in an in-memory list.
2. There is no database integration.
3. Student records do not persist after restarting the server.
4. There is no authentication or authorization.
5. The application does not have PUT or DELETE endpoints.
6. The async demonstration does not perform actual asynchronous I/O.
7. The application has basic validation and error handling.

# 20. Future Improvements

The following features can be added in future versions:

- Integrate SQLite or PostgreSQL.
- Add PUT endpoints to update student information.
- Add DELETE endpoints to remove student records.
- Implement user authentication.
- Add authorization and access control.
- Introduce asynchronous database operations.
- Add automated tests using Pytest.
- Implement pagination.
- Improve error handling and logging.
- Explore GraphQL integration.

# 21. Learning Outcomes

Through this project, the following technical concepts were explored:

- Python fundamentals.
- FastAPI application development.
- REST API fundamentals.
- HTTP methods and status codes.
- ASGI and WSGI.
- Asynchronous programming.
- Path parameters.
- Query parameters.
- Python type hints.
- Pydantic data validation.
- HTTP exception handling.
- Swagger UI.
- Postman API testing.
- Git and GitHub version control.

# 22. Conclusion

The Student Management API provides a practical introduction to backend development using Python and FastAPI.

It demonstrates how to create API endpoints, retrieve and filter data, accept new records, validate incoming requests, and handle HTTP errors.

The project also introduces important backend concepts, including asynchronous programming, ASGI, type hinting, and API testing.

It provides a foundation for more advanced backend development topics, including database integration, authentication, GraphQL, and scalable API architecture.

---

**Project Repository:**  
https://github.com/abidur963/fastapi-async-basics

**Project Status:** Basic FastAPI Student Management API developed for learning and practical backend development experience.
