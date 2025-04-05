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
- [Development Setup](Getting-Started/Development-Environment)
- [First Application](Getting-Started/First-Application)

## Development

- [Platform Architecture](Architecture/Platform-Overview)
- [Service Development](Development/Services)
- [Module System](Development/Modules)
- [Database Design](Development/Database-Design)
- [Testing](Development/Testing)

## Deployment

- [Docker Deployment](Deployment/Docker)
- [Cloud Deployment](Deployment/Cloud-Providers)
  - [AWS](Deployment/AWS)
  - [Azure](Deployment/Azure)
  - [GCP](Deployment/GCP)
- [Infrastructure as Code](Deployment/Infrastructure-as-Code)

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

## Additional Resources

> The following resources are in development and will be available soon.

### Best Practices
Our Best Practices guide is currently being developed to provide:
- Coding standards for Mixcore development
- Performance optimization recommendations
- Security implementation guidelines
- Architectural patterns
- Error handling strategies

Coming soon: [Best Practices](Development/Best-Practices)

### Troubleshooting Guide
Our comprehensive troubleshooting guide will cover:
- Common installation issues and solutions
- Runtime error resolution
- Performance troubleshooting
- Database connection problems
- Module and service integration issues
- Deployment troubleshooting

Coming soon: [Troubleshooting Guide](Troubleshooting)

### Frequently Asked Questions
Our FAQ section will answer common questions about:
- Platform capabilities and limitations
- Licensing and usage
- Extending core functionality
- Integration with third-party systems
- Upgrading and migration
- Performance considerations

Coming soon: [FAQ](FAQ)
