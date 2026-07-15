# 🚀 Task API - FlyRank Backend AI Engineering Assignment (BE-02)

A professional RESTful CRUD API built with **FastAPI** as part of the **FlyRank Backend AI Engineering Internship**.

This project demonstrates backend fundamentals including REST API design, CRUD operations, request validation, HTTP status codes, error handling, interactive API documentation, and Git/GitHub workflow.

---

# 📋 Assignment Information

| Item          | Value                  |
| ------------- | ---------------------- |
| Assignment    | BE-02                  |
| Track         | Backend AI Engineering |
| Framework     | FastAPI                |
| Language      | Python                 |
| API Type      | REST                   |
| Documentation | Swagger UI             |
| Storage       | In-Memory              |

---

# ✨ Features

* RESTful API architecture
* Create Task
* Read All Tasks
* Read Task by ID
* Update Task
* Delete Task
* Health Check endpoint
* Request validation using Pydantic
* Proper HTTP status codes
* JSON responses
* Interactive Swagger Documentation
* Clean project structure
* Git version control

---

# 🛠 Tech Stack

* Python 3
* FastAPI
* Uvicorn
* Pydantic
* Git
* GitHub

---

# 📁 Project Structure

```text
be-02-crud-api/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
└── venv/
```

---

# ⚙️ Installation

## 1. Clone Repository

```bash
git clone https://github.com/SaadAhmed9292/Flyrank-First-Assignment-be-02-crud-api.git
cd Flyrank-First-Assignment-be-02-crud-api
```

---

## 2. Create Virtual Environment

```bash
python3 -m venv venv
```

Activate it:

### Linux / macOS

```bash
source venv/bin/activate
```

### Windows

```bash
venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4. Run the API

```bash
uvicorn main:app --reload
```

Server runs on:

```
http://127.0.0.1:8000
```

---

# 📖 Interactive API Documentation

FastAPI automatically generates Swagger UI.

Open:

```
http://127.0.0.1:8000/docs
```

ReDoc:

```
http://127.0.0.1:8000/redoc
```

---

# 📡 API Endpoints

| Method | Endpoint    | Description          |
| ------ | ----------- | -------------------- |
| GET    | /           | API Information      |
| GET    | /health     | Health Check         |
| GET    | /tasks      | Get All Tasks        |
| GET    | /tasks/{id} | Get Task By ID       |
| POST   | /tasks      | Create New Task      |
| PUT    | /tasks/{id} | Update Existing Task |
| DELETE | /tasks/{id} | Delete Task          |

---

# 🧪 Example Requests

## Get All Tasks

```bash
curl http://127.0.0.1:8000/tasks
```

---

## Create Task

```bash
curl -X POST http://127.0.0.1:8000/tasks \
-H "Content-Type: application/json" \
-d '{"title":"Learn FastAPI"}'
```

Response

```json
{
    "id": 4,
    "title": "Learn FastAPI",
    "done": false
}
```

---

## Update Task

```bash
curl -X PUT http://127.0.0.1:8000/tasks/4 \
-H "Content-Type: application/json" \
-d '{"title":"Learn Docker","done":true}'
```

---

## Delete Task

```bash
curl -X DELETE http://127.0.0.1:8000/tasks/4
```

---

# 📤 Sample Responses

## Success Response

```json
{
    "status": "ok"
}
```

---

## Error Response

```json
{
    "detail": "Task 99 not found"
}
```

---

# 📌 HTTP Status Codes

| Status | Meaning     |
| ------ | ----------- |
| 200    | OK          |
| 201    | Created     |
| 204    | No Content  |
| 400    | Bad Request |
| 404    | Not Found   |

---

# 🧠 What I Learned

During this assignment I practiced:

* Building REST APIs
* CRUD operations
* FastAPI fundamentals
* Request validation
* JSON request/response handling
* HTTP status codes
* Error handling
* Swagger documentation
* Git workflow
* GitHub project management

---

# 🔮 Future Improvements

* Persistent database (PostgreSQL)
* SQLAlchemy ORM
* Authentication & Authorization (JWT)
* Docker support
* Unit Testing with Pytest
* Environment variables
* Logging
* CI/CD Pipeline
* Deployment to a cloud platform

---

# 📸 Screenshots

## Swagger UI

Add a screenshot of:

```
http://127.0.0.1:8000/docs
```

---

# 👨‍💻 Author

**Saad Ahmed**

Backend AI Engineering Intern

---

# 📄 License

This project was developed for learning purposes as part of the FlyRank Backend AI Engineering Internship assignment.
