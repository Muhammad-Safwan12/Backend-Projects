# 🚀 Backend Projects Repository  

Welcome to the **Backend Projects** repository! 🎉  
This repo contains all the backend code I built while learning from [this YouTube playlist](https://www.youtube.com/playlist?list=PLu71SKxNbfoBGh_8p_NS-ZAh6v7HhYqHW).  
It covers everything from **database connections** to **authentication**, **file uploads**, and more! 💻🔥  

---

## 📂 Project Structure  

```

src/ Business logic (authentication, uploads, etc.)
│── app.js Express app setup
│── constants.js App constants
│── index.js Entry point
│
├── controllers/
│   └── user.controller.js
│
├── db/
│   └── index.js
│
├── middlewares/ Authentication & file upload handling
│   ├── auth.middleware.js
│   └── multer.middleware.js
│
├── models/ Mongoose models (User, Comment, Like, Video, etc.)
│   ├── user.model.js
│   ├── comment.model.js
│   ├── like.model.js
│   ├── playlist.model.js
│   ├── subscription.model.js
│   ├── tweet.model.js
│   └── video.model.js
│
├── routes/
│   └── users.routes.js
│
└── utils/ Helper utilities (Cloudinary, Async handler, Error/Response handling)
    ├── ApiError.js
    ├── ApiResponse.js
    ├── asyncHandler.js
    └── cloudinary.js


````

---

## 📌 Model Diagram [(https://app.eraser.io/workspace/OVnbG5ImPc2sUkQmo40R)](https://app.eraser.io/workspace/OVnbG5ImPc2sUkQmo40R?origin=share)

----

## ⚙️ Features Implemented  

✅ **Database Connection** using MongoDB & Mongoose  
✅ **Authentication System** (JWT-based)  
✅ **File Uploads** with Multer & Cloudinary  
✅ **Custom Middlewares** (auth & multer)  
✅ **Error & Response Handling** with `ApiError` & `ApiResponse`  
✅ **Reusable Utility Functions** (`asyncHandler`, `cloudinary`, etc.)  
✅ **REST API Routes & Controllers**  
✅ **Multiple Models**:  
- `user.model.js` 👤  
- `comment.model.js` 💬  
- `like.model.js` 👍  
- `playlist.model.js` 🎵  
- `subscription.model.js` 🔔  
- `tweet.model.js` 🐦  
- `video.model.js` 🎬  

---

## 🚀 Tech Stack  

- **Node.js**  
- **Express.js**  
- **MongoDB + Mongoose**  
- **Multer** (for handling uploads)  
- **Cloudinary** (for cloud storage)  
- **JWT Authentication**  

---

# 📌 How to Run Locally  

## 1. Clone the repo:  

   ```bash
   git clone https://github.com/Muhammad-Safwan12/Backend-Projects.git
```

## 2. Navigate into the folder:

   ```bash
   cd Backend-Projects
```

## 3. Install dependencies:

   ```bash
   npm install
```

## 4. Create a `.env` file and add your credentials:

   ```env
   MONGO_URI=your_mongo_db_connection
   CLOUDINARY_API_KEY=your_cloudinary_key
   CLOUDINARY_SECRET=your_cloudinary_secret
   JWT_SECRET=your_secret_key
   PORT=5000
   ```

## 5. Run the project:

   ```bash
   npm start
   ```
---

## 🌟 Learning Journey

This project reflects my **backend learning journey**, where I explored:

* Connecting to databases
* Writing **controllers** for real-world APIs
* Implementing **middlewares** for auth & file uploads
* Structuring backend projects professionally

## 🤝 Contribution

This repo is for learning purposes, but feel free to fork and experiment with it. 🚀

## 📬 Contact

👤 **Muhammad Safwan**
🔗 [GitHub](https://github.com/Muhammad-Safwan12)
