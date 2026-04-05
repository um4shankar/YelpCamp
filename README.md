# 🌍 YelpCamp - Full Stack Campground Review Platform

## 📌 Overview

**YelpCamp** is a full-stack web application where users can explore, create, and review campgrounds. It provides an interactive platform for outdoor enthusiasts to discover new places and share their experiences.

Users can browse campgrounds without logging in, but creating campgrounds or posting reviews requires authentication. The platform also includes map-based discovery to help users find campgrounds based on location.

---

## 🚀 Features

* 🌐 **Public Access**

  * View all campgrounds without signing in

* 🔐 **Authentication & Authorization**

  * User registration and login system
  * Secure authentication using PassportJS

* 🏕️ **Campground Management**

  * Create new campgrounds
  * Edit and delete only your own campgrounds

* ⭐ **Reviews & Comments**

  * Add reviews to campgrounds
  * Edit/delete only your own reviews

* 🗺️ **Map Integration**

  * Explore campgrounds based on location
  * Cluster maps and pin markers using MapBox

* ☁️ **Cloud Storage**

  * Images stored on Cloudinary
  * Data stored in MongoDB Atlas

* 💾 **Persistent Data**

  * All user, campground, and review data is stored securely in the cloud

---

## 🛠️ Tech Stack

### Frontend

* **HTML5** – Structure of web pages
* **CSS3** – Styling and layout
* **Bootstrap** – Responsive UI design
* **jQuery** – Simplified DOM manipulation

### Backend

* **Node.js** – Server-side runtime environment
* **Express.js** – Web framework for building APIs and handling routes
* **RESTful APIs** – Structured communication between client and server

### Database & Cloud Services

* **MongoDB** – NoSQL database for storing application data
* **MongoDB Atlas** – Cloud-hosted database service
* **Cloudinary** – Image storage and management

### Authentication

* **PassportJS** – User authentication middleware

### Maps & Deployment

* **MapBox** – Interactive maps and location services
* **Render** – Cloud platform for deployment

---

## 🔗 Key Concepts Used

* **RESTful Routing**
* **Authentication & Authorization**
* **MVC Architecture**
* **Data Associations**

  * Linking users, campgrounds, and reviews
* **CRUD Operations**
* **Middleware in Express**
* **Cloud-based Storage**

---

## 📂 Database Collections

* **Users**
* **Campgrounds**
* **Reviews**

---

## ⚙️ Installation & Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/yelpcamp.git
   ```

2. Navigate to the project folder:

   ```bash
   cd yelpcamp
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Set up environment variables:

   * MongoDB Atlas URI
   * Cloudinary credentials
   * MapBox API key
   * Session secret

5. Run the application:

   ```bash
   npm start
   ```

6. Open in browser:

   ```
   http://localhost:3000
   ```

---

## 📸 Screenshots (Optional)

*Add screenshots of your project here for better presentation*

---

## 📈 Future Improvements

* 🔍 Advanced search and filtering
* ❤️ Like/Favorite campgrounds
* 📱 Mobile optimization improvements
* 🔔 Notifications system
* 🌐 Social sharing features

---

## 🙌 Acknowledgements

* Inspired by modern campground discovery platforms
* Built as a full-stack learning project

---

