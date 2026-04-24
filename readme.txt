# Student Management System (MVC)

## Aim

To develop a Student Management System using MVC architecture.

## Objectives

* Create MVC structure
* Implement RESTful routes
* Add validation middleware
* Use EJS templates
* Handle errors

## Features

* Add, edit, delete students
* View all students
* Basic validation

## Technologies

* Node.js
* Express.js
* EJS

## Project Structure

```
student-mvc/
│
├── app.js
├── package.json
├── models/
├── controllers/
├── routes/
├── views/
└── middleware/
```

## Setup

1. Clone

```
git clone https://github.com/your-username/student-mvc.git
cd student-mvc
```

2. Install

```
npm install
```

3. Run

```
npm start
```

4. Open

```
http://localhost:3000
```

## Routes

GET / - Show all students
GET /add - Add form
POST /add - Add student
GET /edit/:id - Edit form
POST /edit/:id - Update student
GET /delete/:id - Delete student

## Validation

* All fields required
* Age > 0

## Error Handling

* 404 for unknown routes

## Developer

Name: Sujal Thakur
UID: 24BCY70030
