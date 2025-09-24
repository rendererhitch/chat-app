### Real-Time Chat Application

This is a **full-stack, real-time chat application** built to provide a modern messaging experience. The app allows users to create accounts, chat with other users in real-time, and see who is currently online.

### 🌟 Features

* **User Authentication:** Secure signup and login functionality.
* **Real-Time Messaging:** Instantly send and receive messages with no delays.
* **Live Online Status:** See which users are currently active on the platform.
* **Profile Management:** Update user profiles and profile pictures.
* **Image Sharing:** Send images in chat conversations.
* **Secure Data:** Passwords are encrypted and communication is protected.
* **Message History:** All chat messages are stored persistently in the database.

### 💻 Tech Stack

* **Frontend:**
    * **React:** For building the user interface.
    * **Context API:** For global state management.
    * **Socket.io Client:** For real-time, bidirectional communication.
    * **React Router:** For client-side routing and navigation.
    * **Tailwind CSS & DaisyUI:** For styling and UI components.
* **Backend:**
    * **Node.js & Express.js:** The server environment and framework.
    * **Socket.io:** For handling WebSocket connections.
    * **MongoDB & Mongoose:** For the database and data modeling.
    * **JWT & bcryptjs:** For secure user authentication and password hashing.
    * **Cloudinary:** For cloud-based image storage.
    * **CORS & dotenv:** For handling cross-origin requests and environment variables.

### 🚀 Getting Started

1.  **Backend Setup:**
    * Navigate to the `server` directory and install the dependencies.
        ```bash
        cd server
        npm install
        ```
    * Create a `.env` file and add your environment variables.
        ```env
        PORT=5000
        JWT_SECRET="your-secret-jwt-key"
        MONGODB_URI="your-mongodb-connection-string"
        CLOUDINARY_CLOUD_NAME='your-cloud-name'
        CLOUDINARY_API_KEY='your-api-key'
        CLOUDINARY_API_SECRET='your-api-secret'
        ```
    * Start the backend server.
        ```bash
        npm run server
        ```
2.  **Frontend Setup:**
    * In a new terminal, navigate to the `client` directory and install the dependencies.
        ```bash
        cd client
        npm install
        ```
    * Create a `.env` file and add your backend URL.
        ```env
        VITE_BACKEND_URL=http://localhost:5000
        ```
    * Start the frontend development server.
        ```bash
        npm run dev
        ```

The application should now be running at **http://localhost:5173** (or a similar port).
