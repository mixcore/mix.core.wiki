# Installing Mixcore CMS

Mixcore CMS is an enterprise-grade .NET Core CMS & API Platform. This guide will help you install and set up Mixcore CMS.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Installation Options](#installation-options)
- [Configuration](#configuration)
- [Initial Setup](#initial-setup)
- [Post-Installation](#post-installation)
- [Troubleshooting](#troubleshooting)
- [Next Steps](#next-steps)

## Prerequisites

Before you begin, ensure you have:

### Required Software
- .NET 9.0 SDK or Runtime
- SQL Server 2019 or later
- A code editor (Visual Studio, VS Code, or Rider)
- Git (for source code installation)
- Docker (optional, for containerized deployment)

### System Requirements
- Windows 10/11, Linux, or macOS
- Minimum 4GB RAM (8GB recommended)
- 2 CPU cores (4 cores recommended)
- 10GB free disk space

## Installation Options

### 1. Using Docker (Recommended)

```bash
# Pull the latest image
docker pull mixcore/mixcore:latest

# Run the container
docker run -d -p 80:80 -p 443:443 \
  -e "ConnectionStrings__DefaultConnection=Server=host.docker.internal;Database=mixcore;User Id=sa;Password=your_password;" \
  -e "ASPNETCORE_ENVIRONMENT=Production" \
  mixcore/mixcore:latest
```

For more detailed Docker configuration, see [Docker Deployment Guide](Deployment/Docker).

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
    "DefaultConnection": "Server=localhost;Database=mixcore;User Id=sa;Password=your_password;TrustServerCertificate=True"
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
  "AllowedHosts": "*",
  "Cors": {
    "Origins": ["http://localhost:3000", "http://localhost:5000"]
  }
}
```

## Initial Setup

1. Navigate to the application URL (default: https://localhost:5001)
2. Follow the setup wizard to:
   - Create an admin account
   - Configure basic settings
   - Initialize the database
   - Set up initial content

## Post-Installation

### Security Configuration

1. Update the default admin password
2. Configure SSL/TLS certificates
3. Set up authentication providers
4. Configure CORS policies
5. Set up API security

### Performance Optimization

1. Configure caching
2. Set up CDN for static files
3. Optimize database indexes
4. Configure compression
5. Set up load balancing

## Troubleshooting

### Common Issues

1. **Database Connection Issues**
   - Verify connection string
   - Check SQL Server is running
   - Ensure proper permissions
   - Check firewall settings

2. **Port Conflicts**
   - Check if ports 80/443 are available
   - Update port configuration if needed
   - Check for other services using the ports

3. **SSL/TLS Issues**
   - Verify certificate installation
   - Check certificate permissions
   - Ensure proper certificate chain

4. **Performance Issues**
   - Check system resources
   - Review database queries
   - Monitor application logs

For more detailed troubleshooting, see the [Troubleshooting Guide](Troubleshooting).

## Next Steps

- [Quick Start Guide](Getting-Started/Quick-Start)
- [Development Environment Setup](Getting-Started/Development-Environment)
- [First Application](Getting-Started/First-Application)
- [Best Practices](Development/Best-Practices)

## Need Help?

- [Community Forum](https://github.com/mixcore/mix.core/discussions)
- [Issue Tracker](https://github.com/mixcore/mix.core/issues)
- [Enterprise Support](https://github.com/mixcore/mix.core/wiki/Enterprise-Support)
