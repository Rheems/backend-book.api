BookAPI
A RESTful API built with Django REST Framework that allows users to manage books with full authentication support.
 Features

User Registration & Authentication
JWT Token Authentication
Full CRUD operations for Books
Search books by title or author
View only your own books
Each book linked to its creator

 Tech Stack

Backend: Python, Django 4.2
API: Django REST Framework
Authentication: JWT (djangorestframework-simplejwt)
Database: SQLite
Testing: Postman

 API Endpoints
MethodURLDescriptionAuthPOST/api/register/Register a new userPublicPOST/api/token/Get JWT tokenPublicPOST/api/token/refresh/Refresh JWT tokenPublicGET/api/books/List all booksRequiredPOST/api/books/Create a bookRequiredGET/api/books/{id}/Get a bookRequiredPUT/api/books/{id}/Update a bookRequiredDELETE/api/books/{id}/Delete a bookRequiredGET/api/books/my_books/List your booksRequiredGET/api/books/search/?q=Search booksRequired

 Installation
1. Clone the repository
bashgit clone https://github.com/Rheems/backend-book.api.git
cd bookapi
2. Create virtual environment
bashpython -m venv venv
venv\Scripts\activate
3. Install dependencies
bashpip install -r requirements.txt
4. Run migrations
bashpython manage.py migrate
5. Start server
bashpython manage.py runserver

🧪 Testing with Postman
Register a user:
jsonPOST /api/register/
{
    "username": "kareemah",
    "password": "test123",
    "email": "kareemah@example.com"
}
Get token:
jsonPOST /api/token/
{
    "username": "kareemah",
    "password": "test123"
}
Create a book:
jsonPOST /api/books/
Authorization: Bearer <token>
{
    "title": "Things Fall Apart",
    "author": "Chinua Achebe",
    "isbn": "9780141439518",
    "published_date": "1958-06-17",
    "description": "A classic African novel",
    "pages": 256
}
 Author
Kareemah Ahmad

 Notes

This project was built as part of the Africa Agility Backend Development curriculum. It uses SQLite for local development due to Python 3.14 compatibility constraints with djongo.


