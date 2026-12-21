# Media_Library_Project

A work-in-progress full-stack web application built with React and ASP.NET Core.

## Overview

Digital Library is an experimental project exploring the integration of a React frontend with an ASP.NET Core Web API backend. The current focus is establishing communication between the two, retrieving data through API endpoints, and building the foundation for a larger media library.

The application currently includes a basic interface for browsing different media categories, alongside API endpoints for testing frontend-to-backend communication and retrieving available media types.

## Running Locally

### Prerequisites

Install [Git](https://git-scm.com/downloads), the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), and [Node.js](https://nodejs.org/) with npm. The locked Vite version requires Node 20.19 or newer within 20.x, or 22.12 or newer. The SDK includes ASP.NET Core.

Open a new terminal and check `git --version`, `dotnet --list-sdks`, `node --version`, and `npm --version`. The SDK list should include 10.0.

Clone the repository:

```sh
git clone https://github.com/brookewilkinson173-droid/Media_Library_Project.git
cd Media_Library_Project
```

The commands below work in Windows PowerShell and macOS Terminal. Run the backend and frontend in separate terminals.

### Backend

From the repository root, start the backend:

```sh
cd Media_Library_Project/Backend
dotnet run --launch-profile https
```

`dotnet run` restores the project's NuGet dependencies. The HTTPS profile listens at `https://localhost:7061`, which is also the target of the Vite `/api` proxy.

If the browser does not trust the local HTTPS certificate, run `dotnet dev-certs https --trust` and follow the OS prompt. On macOS this may ask for Keychain authorization; on Windows it asks to trust the certificate.

### Frontend

In a second terminal, from the repository root:

```sh
cd Media_Library_Project
npm ci
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`) and keep both terminals running. If an API request fails, check that the backend is listening on port 7061 and that the proxy target in `vite.config.js` matches it. For direct browser requests to the backend, the CORS policy in `Backend/Program.cs` allows `http://localhost:5173`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/media-attributes/media-types` | Retrieves available media categories. |
| POST | `api/test-connection` | Tests communication between React and ASP.NET. |

## Future Development

The longer-term goal is to connect the application to an external database containing a large collection of media items.

Planned functionality includes:

- Storing and retrieving media records through the ASP.NET backend.
- Supporting multiple media types within a centralized library.
- Implementing search functionality across the collection.
- Adding sorting and filtering based on attributes such as title, genre, author, release date, and media type.
- Handling search and sorting operations on the backend to support larger datasets efficiently.

The project is currently focused on establishing the full-stack architecture before moving into database integration and more advanced library functionality.
