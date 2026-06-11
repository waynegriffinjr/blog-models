# Blog Database (SQLAlchemy + SQLite)
This project sets up a simple blog database using SQLAlchemy’s ORM. It includes two models — Author and Post — along with examples of creating tables, inserting data, and querying records. The goal is to provide a clean, readable starting point for working with relational data in Python.

## Features
- SQLite database (blog.db)
- Declarative Base models
- Author model with name, email, and optional bio
- Post model with title, content, publish flag, and timestamp
- Example inserts using Session
- Query examples: all authors, filter by email, published posts

## Project Structure
project/
│── blog.db
│── main.py

# Models
  # Author
  - id — primary key
  - name — required
  - email — required, unique
  - bio — optional

# Post
  - id — primary key
  - title — required
  - content — required
  - published — defaults to False
  - created_at — timestamp

# Running the Project
1. Install SQLAlchemy:
pip install sqlalchemy
2. Run the script:
python main.py
3. The database and tables will be created automatically.

# Example Queries
- Fetch all authors
- Find an author by email
- List published posts
