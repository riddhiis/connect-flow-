# ConnectFlow - Personal CRM System

Personal CRM System is a web application that helps users manage and strengthen their personal and professional relationships. The system allows users to store contact information, track interactions such as calls, meetings, and emails, maintain conversation notes, and set follow-up reminders. 

It provides a centralized dashboard where users can view important contacts, upcoming follow-ups, recent activities, and relationship insights. 

The website includes features like:
- Contact management
- Interaction history
- Reminder scheduling
- Analytics
- Relationship health tracking

Built using React, Node.js, Express, Prisma (SQLite/MySQL compatible), and Chart.js, the project demonstrates real-world skills such as authentication, database management, CRUD operations, dashboard development, and data visualization. 

The goal is to help users stay organized, maintain meaningful connections, and improve networking efficiency through a modern and professional SaaS-style platform.

## 🚀 Tech Stack

- **Frontend:** React.js, TypeScript, Vite, Tailwind CSS v4, React Router, Axios, Chart.js
- **Backend:** Node.js, Express.js, TypeScript, Prisma ORM, JSON Web Tokens (JWT), bcrypt
- **Database:** SQLite (Default for local development, easily switchable to MySQL)

## 📦 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### 1. Clone & Setup Workspace
Navigate to the project directory containing both frontend and backend codebases.

### 2. Backend Setup
```bash
cd connectflow-backend
npm install

# Initialize the database and Prisma client
npx prisma db push

# Start the development server
npm run dev
```
The backend server will start on `http://localhost:5000`.

### 3. Frontend Setup
Open a new terminal window:
```bash
cd connectflow-frontend
npm install

# Start the React development server
npm run dev
```
The frontend application will be available at `http://localhost:5173`.

## 🛠️ Features Implemented

- **Authentication System:** Secure registration and login flow using JWT.
- **Dynamic Dashboard:** View network growth charts, KPI metrics, and upcoming follow-ups.
- **Contact Management:** Full CRUD capabilities with relationship scoring and categorized tagging.
- **Interaction Timeline:** Log and review the history of conversations (emails, calls, meetings) for individual contacts.
- **Visual Analytics:** Understand your networking distribution and engagement rates using interactive Chart.js visualizations.

---
*Designed to look and feel like a modern, premium SaaS product.*
