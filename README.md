# Book-Store
Book Store
# 📚 Books Management API

A simple **Spring Boot REST API** for managing Authors and Books.  
It provides endpoints for CRUD operations on authors (and can be extended for books).

---

##  Features
- Manage **Authors** (add, fetch, delete).
- RESTful endpoints following best practices.
- Uses **Spring Boot**, **Spring Data JPA**, and **H2 Database/MySQL**.
- JSON-based communication.

---

##  Tech Stack
- **Java 17+**  
- **Spring Boot 3+**  
- **Spring Web** (REST API)  
- **Spring Data JPA** (database layer)  
- **H2 Database** (in-memory, for dev/testing)  
- **Postman** (for testing APIs)

---

##  Project Structure
│
├── Controller
│ └── AuthorController.java
| └── BookController.java
│
├── Entity
│ └── Authors.java
| └── Books.java
│
├── Repository
│ └── AuthorRepository.java
| └── BookRepository.java
│
├── Service
│ └── AuthorService.java
| └──BookService.java
│
└── BooksManagementApplication.java


##  API Endpoints

###  Author APIs

| Method | Endpoint              | Description                  |
|--------|-----------------------|------------------------------|
| `GET`  | `/authors/getAll`     | Get all authors              |
| `GET`  | `/getById/{id}`       | Get author by ID             |
| `POST` | `/authors`            | Add a new author             |
| `DELETE` | `/deleteById/{id}`  | Delete author by ID          |

### 🔹 Books APIs

| Method | Endpoint                   | Description                  |
|--------|----------------------------|------------------------------|
| `GET`  | `/books/getAll`            | Get all authors              |
| `GET`  | `/booksById/{id}`          | Get author by ID             |
| `POST` | `/books/book`              | Add a new author             |
| `DELETE` | `/deleteById/{id}`       | Delete author by ID          |

### Testing with Postman

Import the following endpoints into Postman:

GET http://localhost:8080/authors/getAll
GET http://localhost:8080/authors/getById/1
POST http://localhost:8080/authors/author
DELETE http://localhost:8080/authors/deleteById/1
GET http://localhost:8080/authors/getByName/purush
