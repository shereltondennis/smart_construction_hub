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

The app and API no longer have a login. Every API route is reachable without an account, so use this setup only on a trusted private network unless you add access controls in front of the API.

1. Create Azure SQL Database and an Azure App Service for .NET 10. Set `ASPNETCORE_ENVIRONMENT=Production`.
2. Configure App Service settings (or Azure Key Vault references):
   - `ConnectionStrings__ConstructionDatabase`: Azure SQL connection string **without** a password.
   - `SCH_SQL_PASSWORD`: SQL login password.
   - `Frontend__Origins__0`: exact frontend origin, such as `https://your-app.azurestaticapps.net` (no trailing slash).
3. Set Azure SQL firewall/network rules to allow the App Service, and use a least-privilege database login. Ensure the schema is initialized using a controlled database migration/deployment step.
4. Publish the frontend over HTTPS. Set the GitHub repository variable `SCH_API_BASE_URL` to `https://your-api-host/api`; the Pages workflow injects it before `app.js` loads. If using Azure Static Web Apps, configure the equivalent build-time API base URL in that deployment instead.
5. Host both services over HTTPS and configure the exact frontend origin. Add a gateway, VPN, or other access control before making this API public.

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
