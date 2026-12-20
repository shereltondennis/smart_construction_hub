# Smart Construction Hub API

ASP.NET Core 10 Web API backed by SQL Server and Entity Framework Core.

## Prerequisites

- .NET 10 SDK
- SQL Server Express, Developer, or SQL Server LocalDB
- Optional: `dotnet-ef` CLI tool

## Local setup

1. Local development uses SQL Server Windows Authentication. The API connects as the Windows account running it; no SQL username or password is stored or required. That Windows account must be allowed to connect to the SQL Server instance and create/use the `SmartConstructionHub` database.
2. Start the API from PowerShell with:

```powershell
.\server\start-local-api.ps1
```

Keep that window open while using the app. `reset-sql-password.ps1` remains as a compatibility shortcut and now starts the API without asking for a SQL password.
3. The API creates the configured database and initializes it without adding sample project or client records. You can also create the schema manually with `Database/schema.sql`.

For a migration-based production workflow, use:

```powershell
dotnet tool install --global dotnet-ef
dotnet ef migrations add InitialCreate
dotnet ef database update
```

4. To start the API directly instead of using the helper:

```powershell
$env:ASPNETCORE_ENVIRONMENT = 'Development'
dotnet run --urls http://localhost:5050
```

Open Swagger at `http://localhost:5050/swagger`.

The site in the parent folder uses this API for its project list and project creation. By default it connects to `http://localhost:5050/api`. To use a different API host, define `window.SCH_API_BASE_URL` before `app.js` loads, for example:

```html
<script>window.SCH_API_BASE_URL = 'https://your-api-host/api';</script>
<script src="app.js"></script>
```

## Production setup

The API currently has no login, so do not expose it publicly until access control is added.

1. For PostgreSQL hosting on Render, create a Docker web service using `server/Dockerfile`. Set `Database__Provider=Postgres`, `DATABASE_URL` to the provider's private PostgreSQL connection string, `ASPNETCORE_ENVIRONMENT=Production`, `SUPABASE_URL`, and `SUPABASE_PUBLISHABLE_KEY`. The container listens on Render's default port 10000. Keep connection strings and credentials in Render's environment settings; never commit them.
2. For the existing SQL Server setup, create Azure SQL Database and an Azure App Service for .NET 10. Set `ASPNETCORE_ENVIRONMENT=Production`.
3. Configure App Service settings (or Azure Key Vault references):
   - `ConnectionStrings__ConstructionDatabase`: Azure SQL connection string **without** a password.
   - `SCH_SQL_PASSWORD`: SQL login password.
   - `Frontend__Origins__0`: exact frontend origin, such as `https://your-app.azurestaticapps.net` (no trailing slash).
4. Set database firewall/network rules to allow the API and use a least-privilege database login. Ensure the schema is initialized using a controlled database migration/deployment step.
5. Publish the frontend over HTTPS. Set the GitHub repository variable `SCH_API_BASE_URL` to `https://your-api-host/api`; the Pages workflow injects it before `app.js` loads.
6. Configure the API's exact `Frontend__Origins__0` to the GitHub Pages origin and add authentication/access control before exposing it publicly.

## Main endpoints

- `GET /api/dashboard`
- `GET|POST|PUT|DELETE /api/clients` (deletion is blocked while projects are linked)
- `GET|POST|PUT|DELETE /api/projects` (deletion is blocked when client or worker payments exist)
- `GET|POST /api/estimates`
- `GET|POST /api/payments`
- `GET|POST /api/materials`
- `GET|POST|PUT|DELETE /api/workers` (deletion is blocked when worker payments exist)
- `GET /api/worker-attendance?date=YYYY-MM-DD`
- `PUT|DELETE /api/worker-attendance/{id}`
- `GET /api/documents`
- `GET /api/photos`
