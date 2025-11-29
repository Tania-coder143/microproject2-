# Microproject #2 – MEN Stack Student Record Creator

This project is a small demonstration of the **MEN stack (MongoDB, Express, Node.js)**.  
The goal is to show how to connect a Node.js application to MongoDB Atlas and perform a **CREATE** operation using Express routes.

Only the **CREATE** part of CRUD is implemented, as required for the microproject.

---

## 📚 Overview

The application allows users to insert student records into a MongoDB Atlas database through a simple API endpoint. It uses:

- **Express** to handle routes  
- **Mongoose** for schema modeling  
- **dotenv** for environment variables  
- **Nodemon** for automatic restarts during development  

The project follows the MEN folder structure introduced in class.

---

## 📂 Directory Layout

src/
├── config/
│ └── db.js
├── controllers/
│ └── studentController.js
├── models/
│ └── studentModel.js
├── routes/
│ └── studentRoutes.js
└── server.js


Each folder has a dedicated purpose:
- `config` → database connection  
- `models` → Mongoose schemas  
- `controllers` → logic for handling API requests  
- `routes` → API endpoints  
- `server.js` → main server file  

---

## ⚙️ How to Set Up the Project

### 1️⃣ Install dependencies
Clone the repository and run:

```bash
npm install
npm run dev

If everything is configured correctly, you will see:

Server running on http://localhost:5000
MongoDB connected: ...

Testing the Endpoint with Postman

Open Postman Desktop App

Create a new request

Select POST

Use this URL:

http://localhost:5000/api/students


Go to Body → raw → JSON

Paste the example JSON

Press Send

If the request is valid, the record will appear in your MongoDB Atlas collection.

