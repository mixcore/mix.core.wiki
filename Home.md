# Welcome to Mixcore CMS Documentation

Welcome to the official documentation for Mixcore CMS, an enterprise-grade .NET Core CMS & API Platform built on a modern microservices architecture.

## Core Architecture

Mixcore CMS is built on a modular microservices architecture with the following main components:

### Applications Layer
- **Main Application** (`mixcore`) - Core CMS functionality
- **API Gateway** (`mixcore.gateway`) - API routing and management
- **Service Host** (`mixcore.host.aspire`) - Service orchestration

### Platform Services
- **Authentication & Identity**
  - `mix.auth` - Authentication services
  - `mix.identity` - Identity management
- **Database & Storage**
  - `mix.database` - Core database operations
  - `mix.scylladb` - NoSQL database integration
  - `mix.storage.lib` - Storage services
  - `mix.repodb` - Repository pattern implementation
- **Communication**
  - `mix.signalr` - Real-time communication
  - `mix.signalr.hub` - SignalR hub implementation
  - `mix.communicator` - Messaging services
- **Core Services**
  - `mix.service` - Service infrastructure
  - `mix.queue` - Queue management
  - `mix.quartz` - Job scheduling
- **Shared Components**
  - `mix.shared` - Shared utilities
  - `mix.constant` - Constants and configurations
  - `mix.library` - Core libraries
  - `mix.log` - Logging services

## Quick Start

- [Installation Guide](Installation)
- [Development Environment](Getting-Started/Development-Environment)
- [First Application](Getting-Started/First-Application)
- [Quick Start Guide](Getting-Started/Quick-Start)

## Development

- [Platform Overview](Architecture/Platform-Overview)
- [Services](Development/Services)
- [Modules](Development/Modules)
- [Database Design](Development/Database-Design)
- [Testing](Development/Testing)
- [Best Practices](Development/Best-Practices)

## Deployment

- [Docker](Deployment/Docker)
- [Kubernetes](Deployment/Kubernetes)
- [Cloud Providers](Deployment/Cloud-Providers)
- [Infrastructure as Code](Deployment/Infrastructure-as-Code)
- [Overview](Deployment/Overview)

## Resources

- [API Reference](https://api.mixcore.org)
- [Community Forum](https://github.com/mixcore/mix.core/discussions)
- [Issue Tracker](https://github.com/mixcore/mix.core/issues)
- [Contributing Guide](https://github.com/mixcore/mix.core/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/mixcore/mix.core/blob/main/CODE_OF_CONDUCT.md)

## Version Information

### Current Version

Mixcore CMS is currently built on .NET 9.0 with the following key technologies:
- ASP.NET Core 9.0.2
- Entity Framework Core 9.0.2
- gRPC 2.70.0
- GraphQL 8.4.1
- SignalR 9.0.2

## Troubleshooting

- [Troubleshooting Guide](Troubleshooting)
- [FAQ](FAQ)
