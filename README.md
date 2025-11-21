# 📘 PR-8 BLOG APPLICATION (Node.js + Express + MongoDB + Passport.js)

A complete **Blog Management System** built using **Node.js, Express.js,
MongoDB, EJS, and Passport.js** with full authentication, blog
management, comments, and admin controls.

------------------------------------------------------------------------

## 📂 Project Structure

    PR-8-BLOG-PASSPORT-JS
    │── configs/
    │   ├── db.js
    │   ├── dotenv.js
    │
    │── controllers/
    │   ├── admin.controller.js
    │   ├── blog.controller.js
    │
    │── middlewares/
    │   ├── imageUpload.js
    │   ├── passport.js
    │   ├── userAuth.js
    │
    │── models/
    │   ├── blog.model.js
    │   ├── comment.model.js
    │   ├── user.model.js
    │
    │── public/
    │   ├── assets/
    │   └── dist/
    │
    │── routers/
    │   ├── admin.route.js
    │   ├── blog.route.js
    │   └── index.js
    │
    │── uploads/
    │
    │── views/
    │   ├── pages/
    │   │   ├── add-blog.ejs
    │   │   ├── blog-details.ejs
    │   │   ├── edit-blog.ejs
    │   │   ├── get-all-blogs.ejs
    │   │   ├── get-myblogs.ejs
    │   │   ├── get-all-users.ejs
    │   │   ├── login.ejs
    │   │   └── signup.ejs
    │   └── partials/
    │       ├── footer.ejs
    │       └── header.ejs
    │
    │── .env
    │── .env.example
    │── .gitignore
    │── index.js
    │── package.json

------------------------------------------------------------------------

## 🚀 Features

### 👤 Authentication (Passport.js Local Strategy)

-   User Signup & Login\
-   Password hashing with bcrypt\
-   Session-based login\
-   Protected routes using middleware

### 📝 Blog Features

-   Create blogs\
-   Edit blogs\
-   Delete blogs\
-   View all blogs & user-specific blogs\
-   Image upload using **Multer**

### 💬 Commenting

-   Add comments on blog posts\
-   Display comments below blog content

### 👨‍💼 Admin Panel

-   View all users\
-   Delete users\
-   Manage blog posts

------------------------------------------------------------------------

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

``` bash
git clone https://github.com/devanshi78/PR-8-Blog-passport-js
cd PR-8-BLOG-PASSPORT-JS
```

### 2️⃣ Install Dependencies

``` bash
npm install
```

### 3️⃣ Create `.env` File

    PORT=3000
    MONGO_URI=your_mongodb_uri
    SESSION_SECRET=your_secret_key

### 4️⃣ Start Server

``` bash
npm start
```

or dev mode:

``` bash
npm run dev
```

------------------------------------------------------------------------

## 🌐 Routes Overview

### 🔐 Authentication Routes

  Method   Route     Description
  -------- --------- -------------------
  GET      /login    Login page
  POST     /login    Authenticate user
  GET      /signup   Signup page
  POST     /signup   Create new user
  GET      /logout   Logout user

### 📝 Blog Routes

  Method   Route               Description
  -------- ------------------- ------------------
  GET      /add-blog           Add blog page
  POST     /add-blog           Create blog
  GET      /edit-blog/:id      Edit blog page
  POST     /edit-blog/:id      Update blog
  GET      /delete-blog/:id    Delete blog
  GET      /blog-details/:id   Blog detail page

### 👨‍💼 Admin Routes

  Method   Route                    Description
  -------- ------------------------ ----------------
  GET      /admin/all-users         View all users
  GET      /admin/delete-user/:id   Delete user

------------------------------------------------------------------------

## 🛠️ Technologies Used

-   Node.js\
-   Express.js\
-   MongoDB (Mongoose)\
-   Passport.js\
-   EJS Template Engine\
-   Multer\
-   bcrypt\
-   Express Session

------------------------------------------------------------------------

## 🤝 Contribution

Contributions are welcome! Feel free to open issues or submit pull
requests.

------------------------------------------------------------------------

## 📜 License

This project is licensed under the **MIT License**.

------------------------------------------------------------------------