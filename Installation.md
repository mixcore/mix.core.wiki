# Installing Mixcore CMS

Mixcore CMS is an enterprise-grade .NET Core CMS & API Platform. This guide will help you install and set up Mixcore CMS.

## Prerequisites

Before you begin, ensure you have:

- .NET 9.0 SDK or Runtime
- SQL Server 2019 or later
- A code editor (Visual Studio, VS Code, or Rider)
- Git (for source code installation)
- Docker (optional, for containerized deployment)

## Installation Options

### 1. Using Docker (Recommended)

```bash
# Pull the latest image
docker pull mixcore/mixcore:latest

# Run the container
docker run -d -p 80:80 -p 443:443 \
  -e "ConnectionStrings__DefaultConnection=Server=host.docker.internal;Database=mixcore;User Id=sa;Password=your_password;" \
  mixcore/mixcore:latest
```

### 2. From Source Code

```bash
# Clone the repository
git clone https://github.com/mixcore/mix.core.git

# Navigate to the project directory
cd mix.core

# Restore dependencies
dotnet restore

# Build the solution
dotnet build

# Run the application
dotnet run --project src/applications/mix.spa.portal
```

### 3. Using NuGet Package

```bash
# Create a new .NET Web Application
dotnet new webapp -n MyMixcoreApp

# Add Mixcore CMS package
dotnet add package Mixcore.Cms
```

## Configuration

### Database Setup

1. Create a new SQL Server database
2. Update the connection string in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=mixcore;User Id=sa;Password=your_password;"
  }
}
```

### Environment Configuration

Create an `appsettings.Development.json` file for development settings:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}
```

## Initial Setup

1. Navigate to the application URL (default: https://localhost:5001)
2. Follow the setup wizard to:
   - Create an admin account
   - Configure basic settings
   - Initialize the database

## Post-Installation

### Security Configuration

1. Update the default admin password
2. Configure SSL/TLS certificates
3. Set up authentication providers

### Performance Optimization

1. Configure caching
2. Set up CDN for static files
3. Optimize database indexes

## Troubleshooting

Common issues and solutions:

1. **Database Connection Issues**
   - Verify connection string
   - Check SQL Server is running
   - Ensure proper permissions

2. **Port Conflicts**
   - Check if ports 80/443 are available
   - Update port configuration if needed

3. **SSL/TLS Issues**
   - Verify certificate installation
   - Check certificate permissions

## Next Steps

- [Quick Start Guide](https://github.com/mixcore/mix.core/wiki/Getting-Started/Quick-Start)
- [Development Environment Setup](https://github.com/mixcore/mix.core/wiki/Getting-Started/Development-Environment)
- [First Application](https://github.com/mixcore/mix.core/wiki/Getting-Started/First-Application)

## Need Help?

- [Community Forum](https://github.com/mixcore/mix.core/discussions)
- [Issue Tracker](https://github.com/mixcore/mix.core/issues)
