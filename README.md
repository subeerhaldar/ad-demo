# AD Authentication Full-Stack Application

A full-stack web application demonstrating Azure Active Directory authentication with .NET 8 backend and Angular 20 frontend.

## Architecture

- **Backend**: ASP.NET Core 8 Web API with Microsoft.Identity.Web
- **Frontend**: Angular 20 SPA with MSAL Angular
- **Authentication**: Azure Active Directory (OAuth2)

## Prerequisites

- .NET 8 SDK
- Node.js 18+
- Angular CLI
- Azure AD tenant with app registration

## Azure AD Setup

1. Register an application in Azure AD
2. Configure redirect URIs:
   - Backend: `https://localhost:5001/signin-oidc`
   - Frontend: `http://localhost:4200`
3. Note the following values:
   - Tenant ID
   - Client ID
   - Client Secret (for backend if needed)

## Configuration

### Backend Configuration

Update `backend/appsettings.json`:

```json
{
  "AzureAd": {
    "Instance": "https://login.microsoftonline.com/",
    "Domain": "yourdomain.onmicrosoft.com",
    "TenantId": "your-tenant-id",
    "ClientId": "your-client-id"
  }
}
```

### Frontend Configuration

Update `frontend/frontend/src/app/auth-config.ts`:

```typescript
export const msalConfig: Configuration = {
  auth: {
    clientId: 'your-client-id',
    authority: 'https://login.microsoftonline.com/your-tenant-id',
    redirectUri: 'http://localhost:4200'
  }
};
```

## Local Development

### Backend

```bash
cd backend
dotnet restore
dotnet run
```

The API will be available at `https://localhost:5001`

### Frontend

```bash
cd frontend/frontend
npm install
ng serve
```

The app will be available at `http://localhost:4200`

## API Endpoints

- `GET /weatherforecast` - Protected weather forecast endpoint
- `GET /swagger` - API documentation with OAuth2 authentication

## Deployment

### Backend Deployment

1. Build the application:
   ```bash
   cd backend
   dotnet publish -c Release -o ./publish
   ```

2. Deploy to your hosting platform (Azure App Service, etc.)

3. Set environment variables:
   - `AzureAd__TenantId`
   - `AzureAd__ClientId`
   - `AzureAd__ClientSecret` (if using confidential client)

### Frontend Deployment

1. Build the application:
   ```bash
   cd frontend/frontend
   ng build --configuration production
   ```

2. Deploy the `dist/frontend` folder to your hosting platform

## CI/CD Pipeline Example

### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [ main ]

jobs:
  build-backend:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 8.0.x
    - name: Restore dependencies
      run: dotnet restore ./backend
    - name: Build
      run: dotnet build ./backend --no-restore
    - name: Test
      run: dotnet test ./backend --no-build --verbosity normal
    - name: Publish
      run: dotnet publish ./backend -c Release -o ./backend/publish

  build-frontend:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
    - name: Install dependencies
      run: npm ci
      working-directory: ./frontend/frontend
    - name: Build
      run: npm run build -- --configuration production
      working-directory: ./frontend/frontend
```

## Security Notes

- Always use HTTPS in production
- Store secrets securely (Azure Key Vault, environment variables)
- Configure proper CORS policies for production domains
- Implement proper error handling and logging

## Troubleshooting

- Ensure Azure AD app registration has correct redirect URIs
- Check that client IDs match between backend and frontend
- Verify CORS settings allow your frontend domain
- Use browser developer tools to inspect authentication flows