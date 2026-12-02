# Books REST API
A RESTful backend application for managing a collection of
books, developed using Node.js and Express.js as part of
the Elevate Labs development tasks.
## Features
- Create, retrieve, update and delete book records
- Search books by title and author
- Automatic sequential ID generation
- Duplicate record detection
- JSON request processing
- HTTP status codes and error handling
- Request logging middleware
## Technology Stack
- Node.js
- Express.js
- JavaScript
- REST API
- JSON
- Git and GitHub
## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /books | Retrieve all books |
| GET | /books/search | Search by title or author |
| POST | /books | Create a book |
| PUT | /books/:id | Update a book |
| DELETE | /books/:id | Delete a book |
## Installation
```bash
git clone https://github.com/sagar874-btech/books-rest-api.git
cd books-rest-api
npm ci
node server.js
```
The API runs at http://localhost:3000.
## Example Request
POST /books
```json
{
  "title": "Clean Code",
  "author": "Robert C. Martin"
}
```
## HTTP Status Codes
| Code | Description |
|------|-------------|
| 200 | Successful request |
| 201 | Book created |
| 400 | Missing required fields |
| 404 | Book not found |
| 409 | Duplicate record |
| 500 | Internal server error |
## Project Structure
```text
books-rest-api/
├── server.js
├── package.json
├── package-lock.json
└── README.md
```
## Current Limitations
- Records are stored in memory.
- Data resets when the server restarts.
- Authentication is not implemented.
- Input validation can be improved.
## Future Enhancements
- Persistent database integration
- Authentication and authorization
- Automated API testing
- Swagger API documentation
- Enhanced input validation
## Author
Sagar P
GitHub: https://github.com/sagar874-btech