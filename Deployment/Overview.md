# Deployment Overview

This guide provides an overview of deployment options and best practices for Mixcore CMS applications.

## Deployment Options

### 1. Docker Deployment

```dockerfile
# Dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY ["MyApp/MyApp.csproj", "MyApp/"]
RUN dotnet restore "MyApp/MyApp.csproj"
COPY . .
WORKDIR "/src/MyApp"
RUN dotnet build "MyApp.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "MyApp.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### 2. Kubernetes Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mixcore-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mixcore-app
  template:
    metadata:
      labels:
        app: mixcore-app
    spec:
      containers:
      - name: mixcore-app
        image: mixcore/mixcore-app:latest
        ports:
        - containerPort: 80
        env:
        - name: ASPNETCORE_ENVIRONMENT
          value: "Production"
        - name: ConnectionStrings__DefaultConnection
          valueFrom:
            secretKeyRef:
              name: mixcore-secrets
              key: connection-string
---
apiVersion: v1
kind: Service
metadata:
  name: mixcore-app
spec:
  selector:
    app: mixcore-app
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
```

### 3. Azure App Service Deployment

```yaml
# azure-pipelines.yml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

variables:
  buildConfiguration: 'Release'

steps:
- task: DotNetCoreCLI@2
  inputs:
    command: 'build'
    projects: '**/*.csproj'
    arguments: '--configuration $(buildConfiguration)'

- task: DotNetCoreCLI@2
  inputs:
    command: 'publish'
    projects: '**/*.csproj'
    arguments: '--configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)'

- task: AzureWebApp@1
  inputs:
    azureSubscription: 'Azure Subscription'
    appType: 'webApp'
    appName: 'mixcore-app'
    package: '$(Build.ArtifactStagingDirectory)'
```

## Configuration Management

### 1. Environment Variables

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "${DB_CONNECTION_STRING}"
  },
  "Logging": {
    "LogLevel": {
      "Default": "${LOG_LEVEL}"
    }
  },
  "AllowedHosts": "*"
}
```

### 2. Secrets Management

```bash
# Store secrets
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=mixcore;Trusted_Connection=True;"

# List secrets
dotnet user-secrets list
```

## Database Deployment

### 1. Entity Framework Migrations

```bash
# Create migration
dotnet ef migrations add InitialCreate

# Apply migration
dotnet ef database update
```

### 2. Database Backup

```sql
-- Create backup
BACKUP DATABASE [mixcore] TO DISK = 'C:\Backups\mixcore.bak'

-- Restore backup
RESTORE DATABASE [mixcore] FROM DISK = 'C:\Backups\mixcore.bak'
```

## Monitoring and Logging

### 1. Application Insights

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddApplicationInsightsTelemetry(Configuration["APPINSIGHTS_INSTRUMENTATIONKEY"]);
}
```

### 2. Logging Configuration

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "System": "Warning"
    },
    "ApplicationInsights": {
      "LogLevel": {
        "Default": "Information"
      }
    }
  }
}
```

## Security Considerations

### 1. SSL/TLS Configuration

```csharp
public void Configure(IApplicationBuilder app)
{
    app.UseHttpsRedirection();
    app.UseHsts();
}
```

### 2. Security Headers

```csharp
public void Configure(IApplicationBuilder app)
{
    app.Use(async (context, next) =>
    {
        context.Response.Headers.Add("X-Content-Type-Options", "nosniff");
        context.Response.Headers.Add("X-Frame-Options", "DENY");
        context.Response.Headers.Add("X-XSS-Protection", "1; mode=block");
        await next();
    });
}
```

## Performance Optimization

### 1. Caching

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddMemoryCache();
    services.AddResponseCaching();
}

public void Configure(IApplicationBuilder app)
{
    app.UseResponseCaching();
}
```

### 2. Compression

```csharp
public void ConfigureServices(IServiceCollection services)
{
    services.AddResponseCompression(options =>
    {
        options.EnableForHttps = true;
    });
}

public void Configure(IApplicationBuilder app)
{
    app.UseResponseCompression();
}
```

## Backup and Recovery

### 1. Database Backup Strategy

```sql
-- Full backup
BACKUP DATABASE [mixcore] TO DISK = 'C:\Backups\mixcore_full.bak'

-- Differential backup
BACKUP DATABASE [mixcore] TO DISK = 'C:\Backups\mixcore_diff.bak' WITH DIFFERENTIAL

-- Transaction log backup
BACKUP LOG [mixcore] TO DISK = 'C:\Backups\mixcore_log.trn'
```

### 2. Disaster Recovery

```yaml
# disaster-recovery.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: disaster-recovery
data:
  backup-schedule: "0 0 * * *"
  retention-days: "7"
  backup-location: "s3://backups/mixcore"
```

## Next Steps

- [Docker Deployment](Docker)
- [Kubernetes Deployment](Kubernetes)
- [Cloud Providers](Cloud-Providers)
- [Infrastructure as Code](Infrastructure-as-Code)

## Need Help?

- Visit our [Community Forum](https://github.com/mixcore/mix.core/discussions)
- Check the [Troubleshooting Guide](Troubleshooting/Common-Issues)
- [Contact Support](Enterprise-Support/Overview) for enterprise assistance 