# Employee Helpdesk – React, FastAPI, PostgreSQL & Agentic AI

## 1. Project Overview

Employee Helpdesk is a full-stack application that combines traditional application development with AI-powered employee support.

Employees can manage IT tickets, access company policies, retrieve employee information and interact with an AI Helpdesk Agent.

### Technology Stack

| Technology | Purpose |
|---|---|
| React + Vite | Frontend development |
| Python 3.13 | Backend programming |
| FastAPI | REST API development |
| PostgreSQL 17 | Relational database |
| SQLAlchemy | Database ORM |
| JWT | Authentication |
| HttpOnly Cookies | Secure token storage |
| LangGraph | AI agent workflow |
| Gemini | Large Language Model |
| LangChain | RAG and tool integration |
| SentenceTransformers | Text embeddings |
| FAISS | Vector similarity search |

---

## 2. Required Software and Development Environment

Install the following software before starting the project.

| Software | Required Version | Purpose |
|---|---|---|
| Python | 3.13.x | Backend development |
| PostgreSQL | 17.x | Relational database |
| Node.js | 24.x LTS | React frontend development |
| npm | Bundled with Node.js | Frontend package management |
| Visual Studio Code | Latest stable | Code editor |
| Git | Latest stable | Version control |
| pgAdmin 4 | Compatible with PostgreSQL 17 | Database management |

### Official Download Links

1. Python 3.13 – https://www.python.org/downloads/
2. PostgreSQL 17 – https://www.postgresql.org/download/windows/
3. Node.js 24 – https://nodejs.org/en/download
4. Visual Studio Code – https://code.visualstudio.com/download
5. Git – https://git-scm.com/downloads

### Verify Software Installation

Open PowerShell and execute:

```powershell
python --version
py -3.13 --version
node --version
npm --version
git --version
psql --version
```

Expected versions:

```text
Python 3.13.x
Python 3.13.x
Node.js v24.x.x
npm <installed version>
git <installed version>
psql (PostgreSQL) 17.x
```

### Recommended VS Code Extensions

| Extension | Purpose |
|---|---|
| Python | Python development |
| Pylance | Python IntelliSense |
| Python Debugger | Python debugging |
| ES7+ React/Redux snippets | React development |
| Prettier | Code formatting |
| SQLTools | SQL query support |
| PostgreSQL | PostgreSQL integration |

---

## 3. Project Structure

The project follows a separation-of-concerns architecture.

```text
employee-helpdesk/
│
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── auth.py
│   ├── models.py
│   ├── schemas.py
│   ├── services.py
│   ├── seed.py
│   │
│   ├── agent/
│   │   ├── graph.py
│   │   └── tools.py
│   │
│   ├── rag/
│   │   └── retrieval.py
│   │
│   └── data/
│       └── documents/
│           └── company_policies.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
├── .env.example
├── requirements.txt
├── .gitignore
└── README.md
```

The exact structure may vary depending on the implementation and additional modules.

---

## 4. Backend – Class-Based Architecture

The backend business logic is organized into Python service classes.

FastAPI route functions act as HTTP controllers. They receive requests, call the appropriate service classes and return responses.

This approach separates HTTP request handling from business logic and improves maintainability and reusability.

| Class | File | Responsibility |
|---|---|---|
| `DatabaseManager` | `backend/database.py` | Database engine, session factory and session lifecycle |
| `AuthService` | `backend/auth.py` | Password verification, JWT creation, validation and cookies |
| `TicketService` | `backend/services.py` | Ticket CRUD operations and role checks |
| `EmployeeService` | `backend/services.py` | Employee and department queries |
| `DashboardService` | `backend/services.py` | Dashboard counts and recent activity |
| `DocumentService` | `backend/services.py` | Knowledge-base record management |
| `PermissionService` | `backend/services.py` | Role and permission summary |
| `HelpdeskBusinessService` | `backend/agent/tools.py` | Agent-facing employee and ticket operations |
| `HelpdeskAgentGraph` | `backend/agent/graph.py` | Executes the LangGraph single-agent workflow |
| `PolicyRAGService` | `backend/rag/retrieval.py` | Loads policy documents, builds FAISS index and retrieves relevant chunks |
| `DatabaseSeeder` | `backend/seed.py` | Initializes sample departments, users, employees and tickets |

### Python Classes vs React Components

The class-based refactoring applies to the Python backend's application and service layers.

SQLAlchemy models such as `User`, `Employee` and `Ticket` are also Python classes.

The React frontend continues to use function components and Hooks, which is the modern React approach.

---

## 5. Application Architecture

### High-Level Architecture

```text
                 React Frontend
                       |
                       | HTTP Requests
                       v
                 FastAPI Backend
                       |
                       v
              Authentication + RBAC
                       |
                       v
               Employee Helpdesk
                  AI Agent
                       |
              LangGraph Workflow
                       |
              +--------+--------+
              |        |        |
              v        v        v
            Gemini   Agent    Policy RAG
                     Tools       |
                       |         v
              +--------+       FAISS
              |        |         |
              v        v         v
          Employee   Ticket  Sentence
          Database   Database Transformers
              |
              v
          PostgreSQL
```

### AI Agent Tools

The AI agent uses the following tools:

#### 1. `search_documents()`

- Searches company policy documents.
- Reads files from `data/documents/*.txt`.
- Uses LangChain for document processing and retrieval.
- Uses SentenceTransformers for text embeddings.
- Uses FAISS as an in-memory vector index.

#### 2. `get_employee_details()`

- Retrieves employee information from PostgreSQL.
- Uses the authenticated user's identity and applicable permissions.

#### 3. `create_it_ticket()`

- Creates an actual IT support ticket in PostgreSQL.
- Applies backend authorization rules before creating the ticket.

### Gemini and Embeddings

Gemini is used for the AI agent's language-model responses.

The RAG embedding process runs locally using SentenceTransformers.

Configured embedding model:

```text
all-MiniLM-L6-v2
```

The first RAG query may download the Hugging Face model if it is not already cached locally.

A Gemini embedding API is not required for this configuration.

---

## 6. PostgreSQL Database Setup

### Step 1: Install PostgreSQL 17

Download PostgreSQL 17:

https://www.postgresql.org/download/windows/

During installation:

1. Select PostgreSQL Server 17.
2. Install pgAdmin 4.
3. Set a password for the `postgres` user.
4. Keep the default port `5432`.
5. Complete the installation.

### Step 2: Verify PostgreSQL

Open PowerShell:

```powershell
psql --version
```

Expected output:

```text
psql (PostgreSQL) 17.x
```

### Step 3: Create the Database

Open pgAdmin or PostgreSQL Query Tool.

Execute:

```sql
CREATE DATABASE employee_helpdesk;
```

### Step 4: Configure Environment Variables

Navigate to the project root directory.

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Open `.env` and configure the required values.

Example:

```env
DATABASE_URL=postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/employee_helpdesk

GOOGLE_API_KEY=YOUR_GEMINI_API_KEY

SENTENCE_TRANSFORMER_MODEL=all-MiniLM-L6-v2
```

Replace the example password and API key with your actual values.

**Important:**

- Never commit `.env` to GitHub.
- Keep `.env.example` as a template without real credentials.
- Ensure the environment variable names match the backend configuration.

---

## 7. Backend Setup – Python 3.13

### Step 1: Open the Project Root

```powershell
cd D:\ai-powered-employee-helpdesk
```

### Step 2: Navigate to the Backend Directory

```powershell
cd backend
```

### Step 3: Create a Virtual Environment

If you are creating the environment for the first time:

```powershell
py -3.13 -m venv .venv313
```

This creates an isolated Python environment using Python 3.13.

### Step 4: Activate the Virtual Environment

```powershell
.\.venv313\Scripts\Activate.ps1
```

Expected terminal:

```text
(.venv313) PS D:\ai-powered-employee-helpdesk\backend>
```

### Step 5: Verify Python Version

```powershell
python --version
```

Expected:

```text
Python 3.13.x
```

### Step 6: Upgrade pip

```powershell
python -m pip install --upgrade pip
```

### Step 7: Install Backend Dependencies

The `requirements.txt` file is located in the project root, one level above the backend directory.

Execute:

```powershell
python -m pip install -r ..\requirements.txt
```

Explanation:

| Command | Meaning |
|---|---|
| `python` | Active virtual environment's Python interpreter |
| `-m` | Execute a Python module |
| `pip` | Python package installer |
| `install` | Install packages |
| `-r` | Read dependencies from a file |
| `..\requirements.txt` | Requirements file in the parent directory |

### Step 8: Start the FastAPI Server

```powershell
python -m uvicorn main:app --reload
```

Explanation:

| Command | Meaning |
|---|---|
| `python -m uvicorn` | Run Uvicorn using the active Python environment |
| `main` | Python file `main.py` |
| `app` | FastAPI application instance |
| `--reload` | Restart server when source code changes |

### Backend URLs

FastAPI:

http://localhost:8000

Swagger API Documentation:

http://localhost:8000/docs

### Database Initialization

During application startup, the backend automatically creates database tables and seeds sample data, including:

- Departments
- Users
- Employees
- Tickets
- Knowledge records
- Announcements

---

## 8. Frontend Setup – React

Open a **second PowerShell terminal**. Keep the backend terminal running.

### Step 1: Navigate to the Project Root

```powershell
cd D:\ai-powered-employee-helpdesk
```

### Step 2: Navigate to the Frontend Directory

```powershell
cd frontend
```

### Step 3: Install Frontend Dependencies

```powershell
npm install
```

This installs the packages defined in `package.json`.

### Step 4: Start the React Development Server

```powershell
npm run dev
```

Open the application:

http://localhost:5173

---

## 9. Application Login Credentials

The following sample accounts are available after database seeding.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@helpdesk.com` | `Admin@123` |
| IT Support | `support@helpdesk.com` | `Support@123` |
| Employee | `employee@helpdesk.com` | `Employee@123` |

Use these credentials for local development and demonstration only.

Change default passwords before deploying the application.

---

## 10. AI Agent – Test Questions

After logging in, use the floating AI Helpdesk widget to test the agent.

### A. Policy RAG Questions

1. How many days can I work from home per week?
2. How many annual leave days do employees get?
3. When should I submit a travel expense claim?
4. What should I do if my company laptop is damaged?

These questions test policy document retrieval through the RAG pipeline.

### B. Employee Information Tool

1. Show my employee details.

This tests employee information retrieval from PostgreSQL.

### C. Ticket Management Tool

1. My laptop is not charging. Create a ticket for me.
2. Raise an urgent IT ticket because I cannot access my corporate email.
3. Create a ticket for EMP005 because the laptop is not starting.
4. Close ticket HD-1001.

These questions test ticket creation and closure through agent tools.

**Note:** Ticket creation and closure depend on the authenticated user's role and backend permissions.

After creating a ticket, open the Tickets page to verify that the new record has been saved in PostgreSQL.

---

## 11. Floating AI Helpdesk Widget and RBAC

The AI Helpdesk is available as a floating widget at the bottom-right corner of the application after login.

The backend identifies the authenticated user through the JWT stored in an HttpOnly cookie.

### Role-Based Permissions

| Role | Create Tickets | View Tickets | Close Tickets | Policy Chat |
|---|---|---|---|---|
| Employee | Own tickets | Own tickets | No | Yes |
| HR | Own tickets | Tickets | No | Yes |
| IT Support | Self or another employee | Tickets | Yes | Yes |
| Admin | Self or another employee | Tickets | Yes | Yes |

Additional access to employee information is controlled by backend authorization rules.

### Security Implementation

- JWT is stored in an HttpOnly cookie.
- React does not store the JWT in `localStorage` or `sessionStorage`.
- Backend services enforce role-based permissions.
- Frontend button visibility is only a UI convenience.
- Actual authorization must always be enforced on the backend.

---

## 12. Human Role vs AI Agent

It is important to distinguish between the human IT Support role and the AI Helpdesk Agent.

### IT Support

- A human user role in the RBAC system.
- Can manage IT support tickets.
- Can create tickets for other employees, subject to authorization.
- Can close tickets.

### Helpdesk Agent

- An AI-powered assistant.
- Interacts with employees through the floating chat widget.
- Uses tools to retrieve policy information and perform authorized operations.
- Does not automatically receive Admin or IT Support privileges.

The floating AI chat provides conversational access to supported operations rather than duplicating the normal ticket form.

---

## 13. Running the Project – Quick Reference

Use two separate PowerShell terminals.

### Terminal 1 – Backend

```powershell
cd D:\ai-powered-employee-helpdesk\backend

.\.venv313\Scripts\Activate.ps1

python -m uvicorn main:app --reload
```

### Terminal 2 – Frontend

```powershell
cd D:\ai-powered-employee-helpdesk\frontend

npm run dev
```

### Application URLs

| Service | URL |
|---|---|
| React Application | http://localhost:5173 |
| FastAPI Backend | http://localhost:8000 |
| Swagger Documentation | http://localhost:8000/docs |

---

## 14. Troubleshooting

### Problem 1: Python Version Is Incorrect

Check the active interpreter:

```powershell
python --version
```

Activate the correct environment:

```powershell
.\.venv313\Scripts\Activate.ps1
```

### Problem 2: Module Not Found

Install project dependencies again:

```powershell
python -m pip install -r ..\requirements.txt
```

### Problem 3: PostgreSQL Connection Failed

Check:

- PostgreSQL service is running.
- Database `employee_helpdesk` exists.
- Database username and password are correct.
- PostgreSQL port is `5432`, unless configured differently.
- `DATABASE_URL` in `.env` is correct.

### Problem 4: Gemini API Error

Check:

- Gemini API key is configured.
- Environment variable name matches the backend code.
- API key is valid.
- API access is available.

### Problem 5: FAISS or SentenceTransformers Error

Verify the packages:

```powershell
python -m pip show faiss-cpu
python -m pip show sentence-transformers
```

Test FAISS:

```powershell
python -c "import faiss; print('FAISS working')"
```

Test SentenceTransformers:

```powershell
python -c "from sentence_transformers import SentenceTransformer; print('SentenceTransformers working')"
```

---

## 15. Additional Project Requirements

| Requirement | Purpose | Installation |
|---|---|---|
| Gemini API Key | AI agent language model | Google AI Studio |
| SentenceTransformers | Local text embeddings | Python requirements |
| FAISS CPU | Vector similarity search | Python requirements |
| LangGraph | AI agent workflow | Python requirements |
| FastAPI | Backend REST API | Python requirements |
| Uvicorn | Backend application server | Python requirements |

Gemini API Key:

https://aistudio.google.com/

Python dependencies are installed using the project's `requirements.txt` inside the virtual environment. Students do not need to install each Python package individually.

---

## 16. Final Project Summary

The Employee Helpdesk application demonstrates the integration of:

1. Class-based Python backend architecture.
2. FastAPI REST API development.
3. React frontend development.
4. PostgreSQL database integration.
5. JWT-based authentication.
6. Role-Based Access Control (RBAC).
7. LangGraph-based AI agent workflow.
8. Gemini language-model integration.
9. Retrieval-Augmented Generation (RAG).
10. FAISS vector search.
11. SentenceTransformers embeddings.
12. AI agent tool calling.

The project combines traditional full-stack application development with modern Agentic AI capabilities.
