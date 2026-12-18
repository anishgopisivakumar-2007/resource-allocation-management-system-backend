Resource Allocation Management System – Backend

About the Project

The Resource Allocation Management System (RAMS) is a backend application developed as part of the T.I.M.E. Full Stack Development Assignment (FSD-01).
The main purpose of this project is to make resource allocation easier to manage. In places where resources such as computer labs, seminar halls and other facilities are shared, keeping track of availability and handling requests manually can become difficult.
To solve this, I developed a backend system where users can register, log in, view available resources and request allocations. Administrators can manage resources, view allocation requests and approve or reject them.
The backend handles authentication, authorization, resource management and allocation-related operations. All important data is stored in MongoDB so that the system always works with the actual database records.

Tech Stack Used

The following technologies were used to develop the backend:
- **Node.js** – JavaScript runtime environment.
- **Express.js** – Used to build the REST APIs and handle server-side operations.
- **MongoDB** – Database used to store application data.
- **Mongoose** – Used for defining schemas and interacting with MongoDB.
- **JWT (JSON Web Token)** – Used for user authentication.
- **bcryptjs** – Used to hash passwords before storing them.
- **Cookie-parser** – Used to read authentication cookies.
- **CORS** – Used to allow communication between the frontend and backend.
- **dotenv** – Used to manage environment variables.
- **Nodemon** – Used during development to automatically restart the server.

## User Roles and Permissions

The application has two roles: USER and ADMIN. Each role has different permissions.

1. USER

A normal user can:
- Register and log in to the application.
- View the available resources.
- Submit a request for a resource.
- View their own allocation requests.
- Check whether a request is pending, approved or rejected.
- View their active allocations.

2. ADMIN

An administrator can:
- Log in to the application.
- Create new resources.
- View and manage existing resources.
- Update resource details.
- Delete resources when permitted.
- View all allocation requests submitted by users.
- Approve or reject allocation requests.
- View the current allocation status of resources.
Role-based authorization is implemented on the backend to prevent users from accessing operations that are not permitted for their role.

Authentication and Authorization

JWT-based authentication is used to secure the backend APIs.
When a user successfully logs in, the server generates a JWT and stores it in an HTTP-only cookie named `token`.
The authentication middleware checks the cookie and verifies the token before allowing access to protected routes.
Separate authorization checks are also implemented for USER and ADMIN roles.
Passwords are hashed using bcryptjs before being stored in the database. During logout, the token is revoked and the authentication cookie is cleared.

API Endpoints

The backend provides REST API endpoints for authentication, resource management and allocation management.
**Base URL (Local):** `http://localhost:3000`
**Live Backend URL:** https://resource-allocation-management-system-ixia.onrender.com

1. Authentication Routes

Base route: `/api/auth`
| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register a new user | Public |
| POST | `/api/auth/login` | Log in to the application | Public |
| GET | `/api/auth/me` | Get the currently logged-in user | Protected |
| POST | `/api/auth/logout` | Log out and revoke the token | Protected |

2. Resource Management Routes

Base route: `/api/resources`
| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/resources` | Create a new resource | ADMIN |
| GET | `/api/resources` | Get all resources | Protected |
| PUT | `/api/resources/:id` | Update a resource | ADMIN |
| DELETE | `/api/resources/:id` | Delete a resource | ADMIN |

3. Allocation Routes

Base route: `/api/allocations`
| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/allocations/request` | Submit a resource allocation request | USER |
| GET | `/api/allocations/my-requests` | View the user's own requests | USER |
| GET | `/api/allocations/requests` | View all allocation requests | ADMIN |
| PATCH | `/api/allocations/requests/:id/approve` | Approve an allocation request | ADMIN |
| PATCH | `/api/allocations/requests/:id/reject` | Reject an allocation request | ADMIN |
| GET | `/api/allocations/my-allocations` | View the user's active allocations | USER |
| GET | `/api/allocations/current` | View current allocations | ADMIN |
All protected endpoints require valid authentication through the HTTP-only cookie.

Database Structure

MongoDB is used as the database, and Mongoose is used to define and manage the collections.
The backend contains the following main collections:

1. USERS

Stores registered user information.
- Name
- Email
- Password hash
- Role (USER / ADMIN)
- Account status
- Last login time
- Created and updated timestamps

2. RESOURCES

Stores the details of resources managed by administrators.
- Resource name
- Description
- Category
- Availability status (AVAILABLE / ALLOCATED)
- Created by (Admin reference)
- Created and updated timestamps

3. ALLOCATION_REQUESTS

Stores resource allocation requests submitted by users.
- User ID
- Resource ID
- Purpose of the request
- Request status (PENDING / APPROVED / REJECTED)
- Reviewing administrator
- Rejection reason
- Allocation reference
- Request and review timestamps
- Request history and review details

4. ALLOCATIONS

Stores the actual allocation records created after approval.
- Resource ID
- User ID
- Request ID
- Allocation status (ACTIVE / RELEASED)
- Allocation date
- Release date
- Released by

5. AUDIT_LOGS

Stores records of important actions performed in the application.
- User ID
- Action
- Entity type
- Entity ID
- Additional details
- IP address
- Timestamp

6. REVOKED_TOKENS

Stores revoked JWT tokens to prevent their further use after logout.
- Token
- User ID
- Revoked date
- Expiry date

Important Business Rule
One of the main rules implemented in this project is that a resource can only be allocated to one user at a time.
If a resource has already been allocated, another request for the same resource must not be approved until it becomes available again.
The resource availability status is updated based on allocation activity, and the allocation information is maintained in the database.

Project Folder Structure

The backend is organised into separate folders to keep the code manageable and make it easier to maintain.
```text
backend/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authcontroller.js
│   ├── resourcecontroller.js
│   └── allocationcontroller.js
│
├── middleware/
│   └── authmiddleware.js
│
├── models/
│   ├── user.js
│   ├── resource.js
│   ├── allocationrequest.js
│   ├── allocation.js
│   ├── auditlog.js
│   └── revokedtoken.js
│
├── routes/
│   ├── authroutes.js
│   ├── resourceroutes.js
│   └── allocationroutes.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

Running the Backend Locally

Follow these steps to run the backend on your local system.

Prerequisites

Make sure the following are installed:
- Node.js
- npm
- MongoDB (local MongoDB or a MongoDB connection URI)
- Git

Step 1: Clone the Repository

```bash
git clone https://github.com/anishgopisivakumar-2007/resource-allocation-management-system-backend.git
```

Step 2: Navigate to the Project Folder

```bash
cd resource-allocation-management-system-backend
```

Step 3: Install Dependencies

```bash
npm install
```

Step 4: Configure Environment Variables

Create a `.env` file in the root directory and add the following variables:
```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```
Replace the MongoDB connection string and JWT secret with your own values.
Make sure the `.env` file is not pushed to GitHub.

Step 5: Start the Server

For development:
```bash
npm run dev
```
To start the server normally:
```bash
npm start
```
Once the database connection is successful, the backend server starts running on the configured port.

Step 6: Check the Server

Open the following URL in your browser or Postman:
```text
http://localhost:3000/
```
If everything is working correctly, the server returns:
```json
{
  "message": "Resource Allocation Management System API is running!"
}
```
**Note:** Newly registered users receive the USER role by default. An administrator account must be assigned the ADMIN role in the database before accessing administrator-only operations.

Deployment

The backend application has been deployed using Render.
**Live Backend:** https://resource-allocation-management-system-ixia.onrender.com/
The deployed backend uses environment variables for its configuration, and the frontend communicates with it through the REST APIs.

Testing

The backend APIs were tested using Postman during development.
The main functionalities tested include:
- User registration and login.
- Password hashing and authentication.
- Access to protected routes.
- Role-based authorization.
- Resource creation, updating and deletion.
- Submitting allocation requests.
- Approving and rejecting requests.
- Updating resource availability.
- Checking allocation status.
- Logout and token revocation.

