ChatRoom Project
Welcome to ChatRoom, a web-based chat application. This project allows users to register, log in, and send messages in a shared chatroom. It features user authentication, session management, and real-time message updates via polling.

✨ Features
User Authentication: Secure user registration and login system using bcrypt for password hashing.

Session Management: Uses express-session with connect-session-sequelize to store sessions in the database.

Real-time Messaging: Send and receive messages. The chat feed updates automatically by polling the server for new messages.

Message Management: Users can edit and delete their own messages.

Message Search: Ability to search for messages by text content.

🛠️ Tech Stack
Backend
Node.js

Express.js

Sequelize (ORM)

SQLite (Database)

EJS (Embedded JavaScript) (Template Engine)

express-session & connect-session-sequelize (Session Management)

bcrypt (Password Hashing)

cookies

Frontend
JavaScript (ES6+ Modules)

Bootstrap 5

🚀 How to Run
1. Prerequisites
Node.js (v16 or later recommended)

npm (Node Package Manager)

2. Install Dependencies
You will need to install the project's dependencies. Based on the files, these include:

Bash

npm install express sequelize sqlite3 ejs express-session connect-session-sequelize bcrypt cookies
3. Database Setup
The project is configured to use SQLite. No manual database setup is required! When you first run the application, Sequelize will automatically create a file named database.sqlite3 in the root directory and build all the necessary tables (Users, Messages, Sessions) as defined in the models.

4. Run the Application
You will need an entry file (e.g., app.js or index.js, which was not provided) to initialize the Express app, set up the middleware, use the routes, and call the syncDatabase function.

Assuming your main file is named app.js:

Bash

node app.js
The server will start, and you can access the application in your browser, typically at http://localhost:3000.

📁 Project Structure
/
├── controllers/        # (Logic)
│   ├── login.js        # - Handles user login
│   ├── register.js     # - Handles user registration
│   ├── messages.js     # - Handles message-related API logic
│   ├── chat.js         # - Renders the chat page
│   └── ...
├── middlewares/        # (Middleware functions)
│   └── auth.js         # - Checks user session/authentication
├── models/             # (Database)
│   ├── User.js         # - User database model
│   ├── Message.js      # - Message database model
│   ├── database.js     # - Sequelize connection setup (SQLite)
│   └── index.js        # - Initializes models and syncs DB
├── public/             # (Static files)
│   └── javascripts/    # - Client-side scripts
│       ├── messages.js # - Logic for chat page (fetch, send, edit, delete)
│       └── ...
├── routes/             # (Routing)
│   ├── authRoutes.js   # - Routes for login, register, logout
│   ├── chatRoutes.js   # - Route for the main chat page
│   └── messagesAPI.js  # - API routes for messages (CRUD)
├── views/              # (Templates)
│   ├── includes/       # - Reusable partials (head, navigation)
│   ├── login.ejs       # - Login page template
│   ├── register.ejs    # - Register page template
│   ├── chat.ejs        # - Chat page template
│   └── ...
└── app.js