# ToDoStarter

A full-stack Blazor Web App (Auto render mode) built with .NET 9, PostgreSQL, and Entity Framework Core. Serves as a starter template demonstrating Blazor's hybrid server/WebAssembly architecture with a REST API backend.

## Architecture

The solution contains two projects:

| Project | Role |
|---|---|
| `ToDoStarter` | ASP.NET Core host — EF Core, REST API, Blazor SSR |
| `ToDoStarter.Client` | Blazor WebAssembly — runs in browser, calls the REST API |

The `/todo` page runs entirely client-side (`InteractiveWebAssembly` render mode) and communicates with the server only through the REST API.

## Features

- Full CRUD for todo items (create, read, toggle completion, delete)
- Client-side WebAssembly UI — no server round-trips for rendering
- Loading and saving state indicators
- Inline error messages on API failures
- 404 handling via `/not-found` page

## Tech Stack

- **.NET 9** / ASP.NET Core
- **Blazor Web App** (Auto render mode)
- **Entity Framework Core 9** with **Npgsql** (PostgreSQL)
- **Bootstrap** (included in `wwwroot/lib/`)

## REST API

All endpoints are under `/api/todo`:

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/todo` | Get all todo items |
| `POST` | `/api/todo` | Create a new todo item |
| `PUT` | `/api/todo/{id}` | Update title, description, and completion status |
| `DELETE` | `/api/todo/{id}` | Delete a todo item |

## Database Schema

Table: `TodoItems`

| Column | Type | Notes |
|---|---|---|
| `ID` | `integer` | Primary key, auto-increment |
| `Title` | `text` | Not null |
| `Description` | `text` | Not null |
| `IsCompleted` | `boolean` | Not null |

## Getting Started

### Prerequisites

- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- PostgreSQL running locally on port `5432`

### Database Setup

1. Ensure PostgreSQL is running with:
   - **User**: `postgres`
   - **Password**: `admin`
   - **Database**: `ToDoStarterDb`

2. Apply migrations:
   ```bash
   cd ToDoStarter
   dotnet ef database update
   ```

### Run

```bash
cd ToDoStarter
dotnet run
```

The app will be available at:
- HTTP: `http://localhost:5114`
- HTTPS: `https://localhost:7226`

## Project Structure

```
ToDoStarter/
├── ToDoStarter/                  # Server project
│   ├── Controllers/
│   │   └── TodoController.cs     # REST API controller
│   ├── Data/
│   │   ├── AddDbContext.cs       # EF Core DbContext
│   │   └── TodoItem.cs           # Server-side model
│   ├── Migrations/               # EF Core migrations
│   ├── Components/
│   │   ├── Layout/               # MainLayout, ReconnectModal
│   │   └── Pages/
│   │       ├── Home.razor        # Landing page
│   │       ├── Error.razor       # Error page
│   │       └── NotFound.razor    # 404 page
│   └── Program.cs                # App entry point
└── ToDoStarter.Client/           # WASM client project
    ├── Models/
    │   └── TodoItem.cs           # Client-side model
    └── Pages/
        └── Todo.razor            # Todo UI (runs in browser)
```

## Configuration

The default connection string in `appsettings.json`:

```json
"ConnectionStrings": {
  "DefaultConnection": "Host=localhost;Port=5432;Database=ToDoStarterDb;Username=postgres;Password=admin"
}
```

For production, replace credentials with environment variables or [.NET user secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets).
