# Docker Deployment

This guide explains how to deploy Mixcore CMS using Docker containers for development, testing, and production environments.

## Prerequisites

- [Docker](https://www.docker.com/get-started) installed on your system
- [Docker Compose](https://docs.docker.com/compose/install/) installed on your system
- Basic familiarity with Docker concepts
- Git for cloning the repository

## Quick Start

1. Clone the Mixcore CMS repository:
   ```bash
   git clone https://github.com/mixcore/mix.core.git
   cd mix.core
   ```

2. Build and start the containers:
   ```bash
   docker-compose up -d
   ```

3. Access Mixcore CMS at `http://localhost:8080`

## Docker Compose Setup

The repository includes a `docker-compose.yml` file configured for development:

```yaml
version: '3.8'

services:
  mixcore-app:
    image: mixcore/mix.core:latest
    container_name: mixcore-app
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Development
      - ConnectionStrings__DefaultConnection=Server=db;Database=mixcore;User=sa;Password=P@ssw0rd;TrustServerCertificate=true
    depends_on:
      - db
    restart: always

  db:
    image: mcr.microsoft.com/mssql/server:2019-latest
    container_name: mixcore-db
    environment:
      - ACCEPT_EULA=Y
      - SA_PASSWORD=P@ssw0rd
    ports:
      - "1433:1433"
    volumes:
      - mixcore-data:/var/opt/mssql
    restart: always

volumes:
  mixcore-data:
```

## Custom Dockerfile

For production deployments, you may need a custom Dockerfile:

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY ["MixCore.sln", "./"]
COPY ["src/*", "./src/"]
RUN dotnet restore "MixCore.sln"
WORKDIR "/src"
RUN dotnet build "MixCore.sln" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "MixCore.sln" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "Mix.Cms.Web.dll"]
```

## Environment Configuration

### Development Environment

For development, use the default configuration in docker-compose.yml.

### Production Environment

For production deployments:

1. Create a `docker-compose.prod.yml` file:
   ```yaml
   version: '3.8'
   
   services:
     mixcore-app:
       image: mixcore/mix.core:latest
       ports:
         - "80:80"
         - "443:443"
       environment:
         - ASPNETCORE_ENVIRONMENT=Production
         - ConnectionStrings__DefaultConnection=Server=db;Database=mixcore;User=sa;Password=YourStrongPassword;TrustServerCertificate=true
       volumes:
         - ./appsettings.Production.json:/app/appsettings.Production.json
         - ./certs:/app/certs
         - mixcore-media:/app/wwwroot/media
       depends_on:
         - db
       restart: always
   
     db:
       image: mcr.microsoft.com/mssql/server:2019-latest
       environment:
         - ACCEPT_EULA=Y
         - SA_PASSWORD=YourStrongPassword
       volumes:
         - mixcore-data:/var/opt/mssql
       restart: always
   
   volumes:
     mixcore-data:
     mixcore-media:
   ```

2. Deploy with:
   ```bash
   docker-compose -f docker-compose.prod.yml up -d
   ```

## Database Migration

To run database migrations inside the container:

```bash
docker exec -it mixcore-app bash
dotnet ef database update
```

## SSL Configuration

For secure HTTPS connections:

1. Generate SSL certificates:
   ```bash
   mkdir certs
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout certs/server.key -out certs/server.crt
   ```

2. Update Dockerfile:
   ```dockerfile
   # Add to the final stage
   COPY certs/server.crt /app/certs/
   COPY certs/server.key /app/certs/
   ```

3. Update docker-compose with SSL ports:
   ```yaml
   ports:
     - "80:80"
     - "443:443"
   ```

## Scaling with Docker Swarm

For high availability:

1. Initialize Docker Swarm:
   ```bash
   docker swarm init
   ```

2. Create a `docker-stack.yml` file:
   ```yaml
   version: '3.8'
   
   services:
     mixcore-app:
       image: mixcore/mix.core:latest
       deploy:
         replicas: 3
       ports:
         - "80:80"
         - "443:443"
       environment:
         - ASPNETCORE_ENVIRONMENT=Production
         - ConnectionStrings__DefaultConnection=Server=db;Database=mixcore;User=sa;Password=YourStrongPassword;
       depends_on:
         - db
   
     db:
       image: mcr.microsoft.com/mssql/server:2019-latest
       environment:
         - ACCEPT_EULA=Y
         - SA_PASSWORD=YourStrongPassword
       volumes:
         - mixcore-data:/var/opt/mssql
   
   volumes:
     mixcore-data:
   ```

3. Deploy the stack:
   ```bash
   docker stack deploy -c docker-stack.yml mixcore
   ```

## Troubleshooting

### Common Issues

1. **Connection issues with SQL Server**:
   - Ensure SQL Server has started before the application
   - Verify connection string in environment variables

2. **Container fails to start**:
   - Check container logs: `docker logs mixcore-app`
   - Ensure ports aren't already in use

3. **Permission issues**:
   - Check volume mounts and file permissions
   - Run with appropriate user permissions

## Next Steps

- [Kubernetes Deployment](Kubernetes) for orchestrated containerization
- [Infrastructure as Code](Infrastructure-as-Code) for automated deployments
- [Cloud Providers](Cloud-Providers) for managed hosting options

## Need Help?

- Visit our [Community Forum](https://github.com/mixcore/mix.core/discussions)
- Check the [Troubleshooting Guide](Common-Issues)
- [Contact Support](Overview) for enterprise assistance 