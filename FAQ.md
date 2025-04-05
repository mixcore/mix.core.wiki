# Frequently Asked Questions

> **Note:** This FAQ is currently under development and will be expanded with more questions and detailed answers soon.

This page provides answers to frequently asked questions about Mixcore CMS. If you don't find your question here, please check our [Community Forum](https://github.com/mixcore/mix.core/discussions).

## General Questions

### What is Mixcore CMS?
Mixcore CMS is an enterprise-grade .NET Core CMS & API Platform built on a modern microservices architecture. It provides a flexible, scalable solution for content management and API development using the latest .NET technologies.

### Is Mixcore CMS open source?
Yes, Mixcore CMS is open source and licensed under the MIT License. This allows you to use, modify, and distribute it freely, including for commercial purposes.

### What are the system requirements for running Mixcore CMS?
To run Mixcore CMS, you need:
- .NET 9.0 SDK or Runtime
- SQL Server, MySQL, or another supported database
- Docker (optional, for containerized deployment)
- Minimum 4GB RAM (8GB recommended)
- 2 CPU cores (4 cores recommended)

## Features and Capabilities

### What database systems does Mixcore CMS support?
Mixcore CMS supports multiple database systems including:
- SQL Server
- MySQL
- SQLite
- PostgreSQL
- ScyllaDB (NoSQL)

### Can Mixcore CMS be deployed to the cloud?
Yes, Mixcore CMS is designed for cloud deployment. It includes deployment configurations for:
- AWS
- Azure
- Google Cloud Platform
- Any Kubernetes environment

### Does Mixcore CMS support multi-tenancy?
Yes, Mixcore CMS supports multi-tenancy, allowing you to host multiple sites or applications on a single instance while maintaining separation of content and users.

### How does Mixcore CMS handle user authentication?
Mixcore CMS provides comprehensive authentication options:
- Local user accounts
- OAuth 2.0 / OpenID Connect
- JWT-based authentication
- Social authentication (Google, Facebook, Twitter, Microsoft)
- Custom authentication providers

## Development

### How can I extend Mixcore CMS with custom functionality?
You can extend Mixcore CMS by:
- Creating custom modules
- Developing custom services
- Using the API for headless CMS scenarios
- Implementing custom database repositories
- Creating custom UI components

### Does Mixcore CMS support headless CMS scenarios?
Yes, Mixcore CMS is designed with API-first architecture, making it perfect for headless CMS scenarios. It provides both RESTful APIs and GraphQL endpoints.

### How can I contribute to Mixcore CMS?
You can contribute to Mixcore CMS by:
- Submitting pull requests on GitHub
- Reporting issues
- Improving documentation
- Participating in discussions
- Creating or enhancing modules

## Deployment and Performance

### Can Mixcore CMS be deployed using containers?
Yes, Mixcore CMS provides Docker configurations for containerized deployment, making it easy to deploy in any container orchestration environment like Kubernetes.

### How does Mixcore CMS handle high-traffic scenarios?
Mixcore CMS is designed for scalability:
- Microservices architecture allows independent scaling
- Support for distributed caching with Redis
- Database performance optimizations
- API Gateway for request management
- Support for load balancing

### Is there a recommended update strategy?
For updating Mixcore CMS, we recommend:
- Following semantic versioning for predictable updates
- Using CI/CD pipelines for automated testing
- Maintaining separate environments for testing updates
- Backing up data before major version updates

## Support and Community

### Where can I get help with Mixcore CMS?
You can get help from:
- [Official Documentation](https://github.com/mixcore/mix.core/wiki)
- [Community Forum](https://github.com/mixcore/mix.core/discussions)
- [Issue Tracker](https://github.com/mixcore/mix.core/issues)
- [Community Discord/Slack] (coming soon)

### Is commercial support available?
We are planning to offer commercial support options for enterprises and agencies. Details will be announced soon.

---

This FAQ will be regularly updated based on common questions from our community. If you have suggestions for additional questions, please let us know on our [Community Forum](https://github.com/mixcore/mix.core/discussions). 