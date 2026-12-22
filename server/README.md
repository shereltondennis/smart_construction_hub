# Smart Construction Hub API

ASP.NET Core 10 Web API backed by SQL Server or PostgreSQL and Entity Framework Core.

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

The API validates Supabase Auth bearer tokens when `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` are configured. Production startup requires these settings.

### Neon PostgreSQL

The repository is linked to the Neon project `green-surf-63449425`. Local development loads `DATABASE_URL` and `NEON_BRANCH_ID` from `.env.local`.

1. Run `neon env pull` to refresh branch credentials.
2. Start the API from PowerShell:
   ```powershell
   .\server\start-local-api.ps1
   ```
3. Set the production host variables:
   - `Database__Provider=Postgres`
   - `DATABASE_URL`: the Neon pooled PostgreSQL URI
   - `ASPNETCORE_ENVIRONMENT=Production`
   - `SUPABASE_URL`: the project URL
   - `SUPABASE_PUBLISHABLE_KEY`: the project's publishable key
   - `Frontend__Origins__0`: the exact HTTPS origin of the frontend

The API creates its tables in the linked branch on first start. Never commit `.env.local` or database credentials.

### Supabase Free (PostgreSQL alternative)

1. Create a Supabase project on the Free plan. Its database has a 500 MB limit, may pause after a week of inactivity, and does not include downloadable automatic backups. See [current Supabase plan details](https://supabase.com/pricing).
2. In the project dashboard, open **Connect** and copy the **Session pooler** connection URI. The session pooler is reachable over IPv4, which is suitable for many hosted API services. Set these API environment variables:
   - `Database__Provider=Postgres`
   - `DATABASE_URL`: the copied PostgreSQL URI (keep it secret)
   - `ASPNETCORE_ENVIRONMENT=Production`
   - `SUPABASE_URL`: the project URL
   - `SUPABASE_PUBLISHABLE_KEY`: the project's publishable key
   - `Frontend__Origins__0`: the exact HTTPS origin of the frontend, without a trailing slash
3. Deploy the API separately as a Docker web service using `server/Dockerfile`; the container listens on port 10000. The API creates its tables on first start. The first start creates an empty database and does not copy records from a local SQL Server database. Keep database credentials in the API host's secret environment settings; never commit them.
4. For GitHub Pages, set the repository variables `SCH_API_BASE_URL` (for example, `https://your-api-host/api`), `SCH_SUPABASE_URL`, and `SCH_SUPABASE_PUBLISHABLE_KEY`. The publishable key is intended for frontend use; never put the database password or a Supabase secret/service-role key in these variables.

### Azure SQL

1. Create an Azure SQL Database and an Azure App Service for .NET 10. Set `ASPNETCORE_ENVIRONMENT=Production`.
2. Configure App Service settings (or Azure Key Vault references):
   - `ConnectionStrings__ConstructionDatabase`: Azure SQL connection string **without** a password.
   - `SCH_SQL_PASSWORD`: SQL login password.
   - `Frontend__Origins__0`: exact frontend origin, such as `https://your-app.azurestaticapps.net` (no trailing slash).
3. Set database firewall/network rules to allow the API and use a least-privilege database login.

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
