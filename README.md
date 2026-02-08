# FastAPI Blog API

A full-featured Blog API built with [FastAPI](https://fastapi.tiangolo.com/), handling user authentication, blog creation, and management with a robust SQLite database backend.

## 🚀 Features

*   **User Authentication**: Secure sign-up and login using JWT (JSON Web Tokens) with OAuth2 password flow.
*   **Blog Management**: Create, Read, Update, and Delete (CRUD) operations for blog posts.
*   **User Management**: create new user and view user profiles.
*   **Relationship Mapping**: Efficiently handles relationships between users and their blog posts.
*   **Secure Password Hashing**: Uses `passlib` with generic hashing for secure password storage.
*   **Interactive API Docs**: Automatically generated interaction documentation via Swagger UI.

## 🛠️ Tech Stack

*   **Language**: Python 3.9+
*   **Framework**: FastAPI
*   **Database**: SQLite (via SQLAlchemy)
*   **Authentication**: OAuth2 with JWT
*   **Validation**: Pydantic schemas

## 📦 Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/fastapi-blog-api.git
    cd fastapi-blog-api
    ```

2.  **Create a virtual environment**
    ```bash
    # using standard python venv
    python -m venv .venv
    
    # activate on windows
    .venv\Scripts\activate
    
    # activate on mac/linux
    source .venv/bin/activate
    ```
    
    *Alternatively, if you are using `uv`:*
    ```bash
    uv venv
    ```

3.  **Install dependencies**
    ```bash
    pip install fastapi "uvicorn[standard]" sqlalchemy python-multipart pyjwt passlib bcrypt
    # or if using uv
    uv sync
    ```

## 🏃‍♂️ Usage

1.  **Run the server**
    ```bash
    uvicorn blog.main:app --reload
    ```
    
2.  **Access the API**
    Open your browser and navigate to:
    *   **http://127.0.0.1:8000/docs** - Interactive Swagger UI
    *   **http://127.0.0.1:8000/redoc** - ReDoc documentation

## 🔑 Key Endpoints

### Authentication
*   `POST /login`: Get an access token (Username/Password)

### Users
*   `POST /user/`: Register a new user
*   `GET /user/{id}`: Get user details

### Blogs
*   `GET /blog/`: List all blog posts
*   `POST /blog/`: Create a new blog post (Requires Auth)
*   `GET /blog/{id}`: Get a specific blog post
*   `PUT /blog/{id}`: Update a blog post (Requires Auth)
*   `DELETE /blog/{id}`: Delete a blog post (Requires Auth)

## 🛡️ Project Structure

```
blog/
├── routers/          # API route handlers (blog, user, auth)
├── repository/       # Database CRUD operations
├── database.py       # Database connection & session
├── models.py         # SQLAlchemy database models
├── schemas.py        # Pydantic data validation schemas
├── oauth2.py         # Authentication logic
├── token.py          # JWT token generation
├── hashing.py        # Password hashing utility
└── main.py           # Application entry point
```
