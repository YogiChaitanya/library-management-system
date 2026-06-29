# Library Management System 

#  1.Objective 
The library management system is a backend application that helps manage blocks, members, and borrowing activities in a library.

The system has two types of users:

# Librarian 
* Manages books 
* Manages members
* Can add, update, delete books

# Member 
* Registers and logs in
* Views books
* Borrows books
* Returns books 


# Final Outcome 
At the end of the project, you should have:
- Secure authentication using JWT 
- Role-based access control
- CRUD APIs for books 
- Member management APIs
- Borrow and return functionality
- Database integration
- API documentation
- Deployed backend service 

# 2.Technical Requirements
## Backend
* Node.js(v18+ recommended)
* Express 

# Database 
* MongoDB(Recommended for beginners)
* PostgreSQL
* MySQL 

# Authentication
* JWT(JSON Web Token)

# Password Security
* bcrypt

# Development Tools 
* VS Code 
* Postman 
* Git
* GitHub 

# Useful Packages 
* express 
* mongoose 
* jsonwebtoken
* bcrypt 
* dotenv
* cors 
* nodemon
* express-validator 

# 3.Understanding the system before coding
before writing code, understand the flow.

User Journey

# Member 
Register -> Login -> View Books -> Borrow Book -> Return Book 

# Librarian 
Login -> Manage Members -> Manage Books 

# Database Design
You will mainly need three collections/ tables.

# User 
Stores members and librarians.

## Fields:
* id
* name 
* email
* password 
* role 
* createdAt 

## Role can be:
* member 
* librarian

# Books 
sotres library books
Fields: 
* id
* title 
* author
* isbn
* category 
* quantity
* availableQuantity
* createdAt

# Borrow Record
stores borrowing history.
Fields:
* id
* memberid
* bookid
* borrowDate
* returnDate
* status 

# Status:
* borrowed
* returned

# 4.Step-by-step implementation guide
## step1: Create Project
Create a new Node.js project

## step2: Install Required Packages
install Express and other dependencies.

---------------------------------------------
| package           | Purpose               |
---------------------------------------------
| Express           | API server            |
| Mongoose          | Database connection   |
| JWT               | Authenticaton         |
| bcrypt            | Password hashing      |
| dotenv            | Environment variables |
| express-validator | validation            |
---------------------------------------------

## step3: Create Folder Structure
Create folder for:
* controllers
* routes
* models
* middleware
* config 
* validators

## step4: Configure Environment variables
create .env file.

example:

PORT=5000
DATEBASE_URL=your_database_connection_string
JWT_SECRET=your_jwt_secret_key

## step5: Connect database
create database connection logic.

## step6: Create user Model
Design the user schema.

include:
* name
* email
* password
* role 

## step7: Create book model
design book schema.

include:
* title
* author 
* isbn
* category
* quantity
* availableQuantity

books can be created and stored.

## step8: Create Borrow model
design borrow schema.

include:
* memberid
* bookid
* borrowDate
* returnDate
* status

## step9: Implement Registration API
EndPoint: `POST / api/auth/register`

Flow: 
1. Validate request
2. Check duplicate email
3. Hash password
4. Save user

## step10: implement Login API
EndPoint: `POST/api/auth/login`

Flow:
1. Find user
2. Verify password
3. Generate JWT token
4. Return token

## step11: Create Authentication Middleware
purpose: Verify JWT token on protected routes.

Flow:
Request -> Token Validation -> User Verification -> Access Granted

## step12: Create Role-based Authorization
Purpose: Restrict actions based on roles.

examples:
* Librarian -> Add Books
* Memeber -> Borrow Books

# step13: implement book management APIs

## Add book
`POST/api/books` (Librarian only)
- purpose: Add new books to inventory.

## Get all books
`GET/api/books`(Accessible by all authenticated users)
- purpose: view available books.

## Get book details
`GET/api/books/:id`
- purpose: view specific book information.

## update book
`PUT/api/books/:id`(Librarian only)
- purpose: modify book details.

## delete book
`DELETE/api/books/:id` (Librarian only)
- purpose: remove books.

## step14: implement member APIs

# Get Members
`GET/api/members`(Librarian only)
- purpose: view all registered  members.

# Delete Member
`DELETE/api/members/:id`(Librarian only)
- purpose: remove member accounts.

## step15: implement borrow book API
EndPoint: `POST/api/books/:id/borrow` 
Validation Rules:
* Book must exit
* Book must be available
* User should not already have same book

Progress: 
Check Book -> check availability -> create borrow record -> decrease availableQuantity.

## step16: implement return book API
EndPoint: `POST/api/books/:id/return`
Validation Rules:
* User must have borrowed the book
* Book should not already be returned

Process:
Find Borrow Record -> Update Status -> Increase availableQuantity.

## step17: My borrowed books API
EndPoint: `GET/api/members/me/books`
Purpose: Show books currently borrowed by logged-in member.

## step18: Add Validation
Validate:
* Email: Must be valid email format
* Password: Minimum 6 characters
* Quantity: Cannot be negative
* Required Fields: Title, Author, and ISBN required

## step19: Error Handling
Create centralized error handling.
Examples:
{
    "success": false,
    "message": "Book not found"
}

{
    "success": false,
    "message": "Book is currently unavailable"
}

## step20: API Testing
Use Postman.

Test: 
* Authentication: Register, Login
* Books: Add, Update, Delete, Fetch
* Borrowing: Borrow, Return
Authorization Verification:
* verify members cannot add books
* verify librarins cannot borrow books.

# step21: Deployment
Popular options:
* Render
* Railway
* Cyclic

Deployment steps:
1. Push code to GitHub
2. Connect repository
3. Configure environment variables.
4. Deploy.

# 5. project folder structure
library-management-system/
│
├── config/
│   └── db.js
│
├── controllers/
│   ├── authController.js
│   ├── bookController.js
│   └── memberController.js
│
├── middleware/
│   ├── authMiddleware.js
│   ├── roleMiddleware.js
│   └── errorMiddleware.js
│
├── models/
│   ├── User.js
│   ├── Book.js
│   └── Borrow.js
│
├── routes/
│   ├── authRoutes.js
│   ├── bookRoutes.js
│   └── memberRoutes.js
│
├── validators/
│   └── validationRules.js
│
├── .env
├── server.js
├── package.json
└── README.md

# 6.Example code snippets
password hasing

const hasedPassword = await bcrypt.hash(password, 10)
* purpose: store encrypted passwords instead of plain text 

# JWT Token Generation

const token = jwt.sing(
    {id: user._id, role: user.role},
    process.env.JWT_SECRET,
    {expressIn: "id"}
)
* purpose: Generate secure login token.

# Authorization check
if(user.role !== "librarian"){
    return res.status(403).json({
        message: "Access denied"
    })
}
* purpose: restrict librarian-only APIs

# Borrow Validation
if(book.availableQuantity <= 0){
    throw new Error("Book unavailable")
}
* purpose: Prevent borrowing unavailable books.

# Validation example
if(!email.includes("@")){
    throw new Error("Invalid Email")
}
* purpose: ensure correct input format.

# 7. Bonus Features(Optional)
# Pagination 
Example: `GET/api/books?page=1&limit=10`
* Benifit: Faster loading for large datasets.

# Search books
Example: `GET/api/books?search=java`
* Benifit: Find books quickly.

# Category Filter
Example: `GET/api/books?category=Programming`
* Benifit: View books by category.

# Refresh Token
* Benifit: More secure authentication system.

# 8.README checklist
Include:
- Project Overview
- Technologies Used
- Installation Steps
- Environment Variables
- Database Setup
- API Endpoints
- Authentication Flow
- Deployment URL
- Postman Collection

# 9.Submission Requirements
You must submit **all three** of the following:
1. **GitHub Repository Link** — A public repo containing the complete project source code and the analysis document in the `README.md`.
2. **Published / Deployed Project Link** — A live, working URL
3. **Screen Recording Link** — A short video (3–5 minutes) explaining your project, its features, and a brief walkthrough of the code. Upload to Google Drive, Loom, or YouTube (unlisted is fine).

