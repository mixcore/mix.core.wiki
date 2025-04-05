# Quick Start Guide

This guide will help you get started with Mixcore CMS quickly. We'll cover the basic setup and create your first application.

## Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)
- [Docker](https://www.docker.com/get-started) (optional, for containerized deployment)
- [Git](https://git-scm.com/downloads)
- A code editor (Visual Studio, VS Code, or Rider recommended)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/mixcore/mix.core.git
   cd mix.core
   ```

2. Restore dependencies:
   ```bash
   dotnet restore
   ```

3. Build the solution:
   ```bash
   dotnet build
   ```

## Running the Application

1. Start the development server:
   ```bash
   dotnet run --project src/applications/mix.spa.portal
   ```

2. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

## Creating Your First Application

1. Create a new application using the Mixcore CLI:
   ```bash
   dotnet new mixcore-app -n MyFirstApp
   ```

2. Navigate to your new application:
   ```bash
   cd MyFirstApp
   ```

3. Add the application to the solution:
   ```bash
   dotnet sln add MyFirstApp/MyFirstApp.csproj
   ```

4. Build and run your application:
   ```bash
   dotnet build
   dotnet run --project MyFirstApp
   ```

## Basic Configuration

1. Open `appsettings.json` in your application:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=mixcore;Trusted_Connection=True;"
     },
     "Logging": {
       "LogLevel": {
         "Default": "Information",
         "Microsoft": "Warning",
         "Microsoft.Hosting.Lifetime": "Information"
       }
     }
   }
   ```

2. Configure your database connection string according to your environment.

## Next Steps

- [Development Environment Setup](Development-Environment)
- [First Application Tutorial](First-Application)
- [Architecture Overview](Architecture/Overview)

## Need Help?

- Visit our [Community Forum](https://github.com/mixcore/mix.core/discussions)
- Check the [Troubleshooting Guide](Troubleshooting/Common-Issues)
- [Contact Support](Enterprise-Support/Overview) for enterprise assistance 