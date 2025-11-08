## Freelance MarketPlace
Live: https://your-client.netlify.app

Features:
- Firebase authentication (email + Google)
- Add, update, delete jobs (only owner can edit/delete)
- Accept jobs (other users take tasks), My Accepted Tasks view
- Fully responsive UI with custom design
- Toast notifications and protected routes

## Setup (Server)
1. cd server
2. npm install
3. create .env with MONGO_URI and FIREBASE_SERVICE_ACCOUNT_PATH
4. node index.js

## Setup (Client)
1. cd client
2. npm install
3. add .env with Firebase config and VITE_API_BASE
4. npm run dev
