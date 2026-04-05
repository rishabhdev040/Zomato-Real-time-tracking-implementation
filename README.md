🍔 Zomato Clone (Food Delivery Platform)

A scalable, production-ready food delivery web application inspired by Zomato — built using the MERN stack, powered by asynchronous microservices with RabbitMQ, containerized via Docker, and deployed on Amazon Web Services.

🚀 Live Demo

👉 (Add your deployed link here)
👉 (Optional: Add demo video / Loom link)

🧠 Key Highlights
🔥 Full-stack MERN application (MongoDB, Express, React, Node.js)
⚡ Event-driven architecture using RabbitMQ (decoupled services)
🐳 Containerized microservices with Docker
☁️ Cloud deployment on AWS (EC2 / S3 / RDS / ECS optional)
🔐 Secure authentication with JWT & role-based access
📦 Scalable backend design (ready for high traffic systems)
🧾 Real-world features like ordering, payments, restaurant listings
🏗️ System Architecture
Client (React)
   ↓
API Gateway (Node.js / Express)
   ↓
Microservices (User, Order, Restaurant, Payment)
   ↓
RabbitMQ (Message Queue)
   ↓
Database (MongoDB)
Why this architecture?
Improves scalability
Handles async operations (orders, payments)
Makes system fault-tolerant and production-ready
⚙️ Tech Stack
🖥️ Frontend
React.js
Redux / Context API
Tailwind CSS / Material UI
🧩 Backend
Node.js
Express.js
MongoDB + Mongoose
⚡ Messaging Queue
RabbitMQ (for async communication between services)
🐳 DevOps & Deployment
Docker (containerization)
AWS (EC2, S3, Load Balancer)
NGINX (optional reverse proxy)
✨ Features
👤 User
Signup/Login (JWT Authentication)
Browse restaurants & menus
Add to cart & place orders
Order tracking
🍽️ Restaurant
Add / update menu
Manage orders
💳 Payment
Simulated / integrated payment gateway
Async order confirmation via RabbitMQ
📊 Admin (Optional)
Dashboard for analytics
Manage users & restaurants
🔄 How RabbitMQ is Used
Order service publishes events → order_created
Payment service consumes → processes payment
Notification service listens → sends updates

👉 This ensures loose coupling & high scalability

🐳 Running with Docker
# Clone repo
git clone https://github.com/your-username/zomato-clone.git

# Navigate
cd zomato-clone

# Run all services
docker-compose up --build
☁️ Deployment (AWS)
Frontend → S3 + CloudFront
Backend → EC2 / ECS
MongoDB → Atlas / AWS RDS (optional)
RabbitMQ → Cloud-hosted / EC2 instance
📁 Folder Structure
/client        → React frontend
/server        → API Gateway
/services
   /user
   /order
   /restaurant
   /payment
/config        → DB & RabbitMQ setup
/docker        → Docker configs
🔐 Environment Variables

Create .env file:

PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret
RABBITMQ_URL=your_rabbitmq_url
AWS_ACCESS_KEY=your_key
AWS_SECRET_KEY=your_secret
📈 Future Improvements
🔴 Real-time order tracking (WebSockets)
🤖 AI-based food recommendations
📍 Geo-location services
📱 Mobile app (React Native)
👨‍💻 Author

Rishabh Singh

Aspiring Software Engineer | MERN | System Design
Focused on building scalable, production-grade applications
⭐ Why This Project Matters

This project demonstrates:

Real-world system design (like Zomato/Swiggy)
Microservices & event-driven architecture
DevOps + cloud deployment skills

👉 Not just a CRUD app — this is a scalable distributed system

🙌 Contributions

Contributions are welcome! Feel free to fork and improve.

📜 License

MIT License
