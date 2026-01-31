# Module 8 – Lab 3: SQL Database (MySQL)

## Overview
This lab implements a MySQL database for a general Blogging application.
The database design is based on the logical and physical models created in Lab 1.

---

## Database Design

The database contains the following tables:

- users
- posts
- comments
- likes

Relationships:
- Users can create many posts
- Users can write comments on posts
- Users can like posts
- Posts can have many comments and likes

This structure follows the physical model defined in Lab 1.

---

## Terminal Commands to Recreate the Database

### 1. Start MySQL

bash
mysql -u root -p.

---

### 2. Create Database

CREATE DATABASE blogging_app;
USE blogging_app;

### 3. Create Tables 

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  password_hash VARCHAR(255) NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE posts (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  image_url VARCHAR(255),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE comments (
  id INT AUTO_INCREMENT PRIMARY KEY,
  post_id INT NOT NULL,
  user_id INT NOT NULL,
  content TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (post_id) REFERENCES posts(id),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

CREATE TABLE likes (
  id INT AUTO_INCREMENT PRIMARY KEY,
  post_id INT NOT NULL,
  user_id INT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  UNIQUE (post_id, user_id),
  FOREIGN KEY (post_id) REFERENCES posts(id),
  FOREIGN KEY (user_id) REFERENCES users(id)
);

### 4. Insert Sample Date

INSERT INTO users (name, email, password_hash)
VALUES
  ('Alice', 'alice@example.com', 'hashed_password_1'),
  ('Bob', 'bob@example.com', 'hashed_password_2');

INSERT INTO posts (user_id, title, description, image_url)
VALUES
  (1, 'My First Blog Post', 'This is my first post using MySQL.', 'https://example.com/image1.jpg');

INSERT INTO comments (post_id, user_id, content)
VALUES
  (1, 2, 'Great post!'),
  (1, 1, 'Thanks for reading!');

INSERT INTO likes (post_id, user_id)
VALUES
  (1, 2),
  (1, 1);

### 5. Verify Data

SELECT * FROM users;
SELECT * FROM posts;
SELECT * FROM comments;
SELECT * FROM likes;

Summary

This lab demonstrates the creation of a MySQL database for a blogging application.
The database follows the logical and physical models from Lab 1 and includes tables
for users, posts, comments, and likes. Sample data was inserted into each table
to verify that the database structure works as intended.