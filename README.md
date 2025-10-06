# Fullstack Docker App

This project is a full-stack application using **React** for the frontend, **Node.js + Express** for the backend, and **PostgreSQL** as the database. The project is designed to be **Docker-ready**, so each service can run in its own container.

---

## Project Structure
```
fullstack-docker-app/
├── backend/
│ ├── app.js # Express backend server
│ └── package.json # Backend dependencies
├── frontend/
│ ├── package.json # Frontend dependencies
│ └── src/
│ └── App.js # React main component
├── db-data/ # Database volume storage
├── docker-compose.yml # Docker Compose configuration
├── .env # Environment variables (empty for now)
└── README.md # Project documentation
```

---

```yaml
## Features

- **Frontend:** React app that fetches data from the backend.
- **Backend:** Express server connected to PostgreSQL.
- **Database:** PostgreSQL for persistent data storage.
- **Docker-ready:** Each service can be containerized and run independently.

---

## Getting Started

### 1. Install Dependencies

#### Backend:

```bash
cd backend
npm install

```

## **Frontend:**
```bash
cd frontend
npm install
```



## **2. Run the Application**

Run backend and frontend locally:
```bash
# Start backend
cd backend
npm start

# Start frontend
cd frontend
npm start
```
- Frontend runs on http://localhost:3000

- Backend runs on http://localhost:5000

## **Environment Variables**

- .env file is provided for future use.

- Example variables for backend:

```ini
DB_HOST=localhost
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=testdb
DB_PORT=5432
```