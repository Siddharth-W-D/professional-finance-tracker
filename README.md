# Personal Finance Manager

A full-stack personal finance manager for tracking income, expenses, categories, and savings — with a dashboard, monthly and category-wise insights, reports, and CSV export.

Built by [Siddharth Kumar](https://github.com/Siddharth-W-D).

## Features

- **Authentication** — register and log in with JWT-based authentication; protected frontend routes and API endpoints
- **Dashboard** — total income, total expenses, and savings summary, with monthly trends and category-wise expense breakdowns
- **Transactions** — create, view, update, and delete income/expense transactions, including bulk delete
- **Categories** — create, view, update, and delete transaction categories
- **Reports** — net savings, income, and expense totals with a transaction summary table and **CSV export**
- **Settings** — account settings page

## Tech Stack

### Backend
- Java 21
- Spring Boot 4.2 (Web, Data JPA, Security, Validation)
- MySQL with Hibernate/JPA
- JWT authentication (JJWT)
- Maven
- Docker

### Frontend
- React 19 with Vite
- React Router
- Axios
- Recharts (charts)
- Lucide React (icons)

## Project Structure

```text
Personal-Finance-Manager/
├── backend/    # Spring Boot REST API
│   ├── src/main/java/com/finance/finance_manager/
│   │   ├── config/       # Security and password configuration
│   │   ├── controller/   # REST controllers
│   │   ├── dto/          # Request/response DTOs
│   │   ├── entity/       # JPA entities (User, Category, Transaction)
│   │   ├── repository/   # Spring Data JPA repositories
│   │   ├── security/     # JWT authentication filter
│   │   └── service/      # Business logic
│   ├── Dockerfile
│   └── pom.xml
└── frontend/   # React + Vite app
    └── src/
        ├── components/   # Shared UI (Sidebar)
        ├── pages/        # Dashboard, Transactions, Categories, Reports, Settings, Login, Register
        └── services/     # API client and service calls
```

## API Overview

Base path: `/api/v1`

| Area | Endpoints |
| --- | --- |
| Auth | `POST /auth/register`, `POST /auth/login` |
| Transactions | `POST /transactions`, `GET /transactions`, `GET /transactions/{id}`, `PUT /transactions/{id}`, `DELETE /transactions/{id}`, `POST /transactions/bulk`, `DELETE /transactions/bulk` |
| Categories | `POST /categories`, `GET /categories`, `GET /categories/{id}`, `PUT /categories/{id}`, `DELETE /categories/{id}` |
| Dashboard | `GET /dashboard/summary`, `GET /dashboard/monthly`, `GET /dashboard/category-expenses` |

All endpoints except auth require a JWT bearer token.

## Running Locally

### Prerequisites
- Java 21
- MySQL
- Node.js and npm

### Backend

Set the environment variables used by `application-prod.properties`:

```bash
DB_URL=jdbc:mysql://localhost:3306/finance_manager
DB_USERNAME=your_mysql_username
DB_PASSWORD=your_mysql_password
JWT_SECRET=your_jwt_secret
```

Then run:

```bash
cd Personal-Finance-Manager/backend
./mvnw spring-boot:run -Dspring-boot.run.profiles=prod
```

The API runs on port `8080` by default.

### Frontend

```bash
cd Personal-Finance-Manager/frontend
npm install
npm run dev
```

> Note: the frontend API client in `src/services/api.js` currently points to the deployed backend. Update `apiBaseUrl` there if you want it to call your local backend instead.

## Deployment

- **Backend:** Dockerized (`Personal-Finance-Manager/backend/Dockerfile`) and deployed on Render
- **Frontend:** Vite build with a Vercel configuration (`vercel.json`)

## Skills Demonstrated

Java · Spring Boot · Spring Security · JWT · REST APIs · Spring Data JPA · Hibernate · MySQL · React · Vite · React Router · Axios · Recharts · Docker · Maven

## Author

**Siddharth Kumar** — [GitHub](https://github.com/Siddharth-W-D) · [LinkedIn](https://www.linkedin.com/in/siddharth-kumar-cse/)
