CampusStore 24/7

A full-stack marketplace platform built for college students to securely buy and sell products within their campus community.

Features
Buyer & Seller Portals — Separate, dedicated portals for buyers and sellers with OTP-based verification for secure onboarding.
Product Search — Search functionality by product name, category, and price for quick product discovery.
Real-Time Updates — Real-time features powered by Socket.io for a responsive, live marketplace experience.
REST API Backend — Well-structured backend schemas, routes, and middleware for efficient and secure request handling.
Tech Stack
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB
Real-Time Communication: Socket.io
Authentication: OTP-based verification
How It Works
Students register as a Buyer or Seller and verify their account via OTP.
Sellers list products with details like name, category, and price.
Buyers search and filter listings to find what they need quickly.
Real-time updates keep both buyers and sellers in sync during transactions.
Getting Started
bash
# Clone the repository
git clone https://github.com/Chanchal82/Campusstore.git
cd Campusstore

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Set up environment variables (.env)
# MONGO_URI=your_mongodb_connection_string
# JWT_SECRET=your_jwt_secret

# Run backend
cd ../backend
npm start

# Run frontend
cd ../frontend
npm start
Author

Chanchal Choudhary GitHub · LinkedIn
