# Simple Node.js HTTP Server 🚀
This is my first HTTP server built using Node.js (without any external frameworks). It handles basic GET requests and responds with simple messages.

## 📂 Project Structure
.
├── index.js        # Main server file
└── package.json    # Project metadata & scripts

## ▶️ How to Run
1. Clone or download the project.
2. Install dependencies (only if you add some later):
   npm install
3. Start the server:
   npm start
   or (directly with Node):
   node index.js

## 🌐 Available Routes
- GET /
  → Responds with:
  Hello from the server

- GET /contact-us
  → Responds with:
  Sure, This is my email and phone number

- Any other path
  → Responds with:
  You are lost boy

## 🛠️ Tech Used
- Node.js (built-in http module, no frameworks)

## 📌 Notes
- This is a basic server implementation for learning purposes.  
- Later, you can extend it with routing, middleware, static files, or frameworks like Express.
