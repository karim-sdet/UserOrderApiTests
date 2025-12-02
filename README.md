# UserOrderApiTests

C# NUnit API tests against the public [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API.

## Tech Stack

- C# / .NET 8
- NUnit
- HttpClient
- JSON (System.Text.Json)
- Git & GitHub

## What this project tests

**Users API**
- `GET /users` → returns 200 OK and a non-empty list of users.
- `GET /users/{id}` → returns 200 OK and the correct user for a given id.

**Posts API**
- `POST /posts` → sends a JSON body and verifies `201 Created` and a non-empty response body.

## How to run

1. Clone the repo  
   `git clone https://github.com/karim-sdet/UserOrderApiTests.git`
2. Open in Visual Studio or run from CLI:
   ```bash
   dotnet test
