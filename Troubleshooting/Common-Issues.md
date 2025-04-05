# Common Issues and Solutions

This guide addresses frequently encountered issues when working with Mixcore CMS and provides step-by-step solutions.

## Installation Issues

### Database Connection Failures

**Symptoms:**
- Error messages about database connection failures
- "Cannot connect to SQL Server" errors
- Application fails to start with database-related exceptions

**Causes:**
1. Incorrect connection string
2. SQL Server not running
3. Network connectivity issues
4. Firewall blocking connections
5. Authentication failures

**Solutions:**

1. **Verify connection string:**
   ```csharp
   // Check your appsettings.json file
   "ConnectionStrings": {
     "DefaultConnection": "Server=localhost;Database=mixcore;User=sa;Password=YourPassword;TrustServerCertificate=true"
   }
   ```
   Ensure all parameters are correct, especially server name, credentials, and trust settings.

2. **Confirm SQL Server is running:**
   ```bash
   # Windows
   sc query MSSQLSERVER
   
   # Docker
   docker ps | grep sql
   ```

3. **Test connectivity:**
   ```bash
   # Using SqlCmd
   sqlcmd -S yourserver -U yourusername -P yourpassword -Q "SELECT @@VERSION"
   ```

4. **Check firewall settings:**
   - Allow SQL Server port (default 1433)
   - Check both Windows Firewall and any network firewalls

5. **Verify SQL authentication mode:**
   - Ensure SQL Server is configured for mixed authentication if using SQL credentials

### Framework Version Mismatch

**Symptoms:**
- "The specified framework version is not supported" errors
- Application fails to start with framework-related exceptions

**Solutions:**

1. **Install required .NET SDK:**
   ```bash
   # Check installed versions
   dotnet --list-sdks
   
   # Install .NET 9.0 SDK
   # Windows (download installer from Microsoft)
   # Linux
   wget https://dot.net/v1/dotnet-install.sh
   chmod +x dotnet-install.sh
   ./dotnet-install.sh --channel 9.0
   ```

2. **Verify global.json:**
   ```json
   {
     "sdk": {
       "version": "9.0.100"
     }
   }
   ```
   Update to match your installed SDK version.

## Runtime Errors

### Out of Memory Exceptions

**Symptoms:**
- Application crashes with "Out of Memory" exceptions
- Performance degradation over time
- Increasing memory usage in monitoring tools

**Solutions:**

1. **Increase memory limits:**
   ```json
   // For IIS - web.config
   <configuration>
     <system.web>
       <httpRuntime maxRequestLength="1048576" />
     </system.web>
   </configuration>
   ```

2. **Check for memory leaks:**
   - Use memory profiling tools
   - Look for unmanaged resources not being disposed
   - Review large object allocations

3. **Optimize database queries:**
   - Add pagination to large result sets
   - Use proper indexing
   - Avoid loading unnecessary data

### Slow Performance

**Symptoms:**
- Long response times
- Timeouts on API calls
- High CPU/memory usage

**Solutions:**

1. **Enable caching:**
   ```csharp
   services.AddMemoryCache();
   
   // In controller/service methods
   _cache.GetOrCreate("cacheKey", entry => {
     entry.SlidingExpiration = TimeSpan.FromMinutes(10);
     return ExpensiveOperation();
   });
   ```

2. **Optimize database access:**
   - Add appropriate indexes
   - Use EF Core optimizations:
     ```csharp
     // Use AsNoTracking for read-only data
     var results = context.Entities.AsNoTracking().ToList();
     
     // Use Include to avoid N+1 problems
     var results = context.Entities
       .Include(e => e.RelatedEntities)
       .ToList();
     ```

3. **Configure proper server settings:**
   - Increase thread pool settings
   - Adjust Kestrel limits:
     ```json
     "Kestrel": {
       "Limits": {
         "MaxConcurrentConnections": 100,
         "MaxRequestBodySize": 30000000
       }
     }
     ```

## Deployment Issues

### Docker Container Failures

**Symptoms:**
- Container exits immediately after starting
- Health checks fail
- Cannot access application in container

**Solutions:**

1. **Check container logs:**
   ```bash
   docker logs <container_id>
   ```

2. **Verify environment variables:**
   ```bash
   docker exec <container_id> env
   ```
   Ensure all required variables are set correctly.

3. **Check port mappings:**
   ```bash
   docker port <container_id>
   ```
   Verify container ports are correctly mapped to host.

4. **Inspect volume mounts:**
   ```bash
   docker inspect <container_id> --format '{{ .Mounts }}'
   ```

### Kubernetes Pod Failures

**Symptoms:**
- Pods crash-looping
- Liveness/readiness probes failing
- Application not accessible through service

**Solutions:**

1. **Check pod logs:**
   ```bash
   kubectl logs <pod_name>
   ```

2. **Inspect pod status:**
   ```bash
   kubectl describe pod <pod_name>
   ```
   Look for events and conditions.

3. **Verify ConfigMaps and Secrets:**
   ```bash
   kubectl get configmap <configmap_name> -o yaml
   kubectl get secret <secret_name> -o yaml
   ```

4. **Check networking:**
   ```bash
   # Test connectivity to services
   kubectl exec -it <pod_name> -- curl <service_name>:<port>
   ```

## Authentication Issues

### JWT Token Validation Failures

**Symptoms:**
- "Invalid token" errors
- 401 Unauthorized responses
- Authentication appears to work but authorization fails

**Solutions:**

1. **Check token configuration:**
   ```csharp
   services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
     .AddJwtBearer(options =>
     {
       options.TokenValidationParameters = new TokenValidationParameters
       {
         ValidateIssuer = true,
         ValidateAudience = true,
         ValidateLifetime = true,
         ValidateIssuerSigningKey = true,
         ValidIssuer = Configuration["Jwt:Issuer"],
         ValidAudience = Configuration["Jwt:Audience"],
         IssuerSigningKey = new SymmetricSecurityKey(
           Encoding.UTF8.GetBytes(Configuration["Jwt:Key"]))
       };
     });
   ```

2. **Verify token values:**
   - Decode JWT token at [jwt.io](https://jwt.io/)
   - Check expiration, issuer, audience values

3. **Time synchronization:**
   - Ensure server clocks are synchronized
   - Consider adding clock skew tolerance:
     ```csharp
     options.TokenValidationParameters.ClockSkew = TimeSpan.FromMinutes(5);
     ```

### Identity Server Issues

**Symptoms:**
- Cannot log in
- Redirect loops
- Consent screens not appearing correctly

**Solutions:**

1. **Check client configuration:**
   ```csharp
   new Client
   {
     ClientId = "mixcore_client",
     AllowedGrantTypes = GrantTypes.Code,
     ClientSecrets = { new Secret("secret".Sha256()) },
     RedirectUris = { "https://localhost:5001/signin-oidc" },
     PostLogoutRedirectUris = { "https://localhost:5001/signout-callback-oidc" },
     AllowedScopes = new List<string>
     {
       IdentityServerConstants.StandardScopes.OpenId,
       IdentityServerConstants.StandardScopes.Profile,
       "mixcore_api"
     }
   }
   ```

2. **Verify CORS settings:**
   ```csharp
   services.AddCors(options =>
   {
     options.AddPolicy("CorsPolicy", builder =>
     {
       builder.WithOrigins("https://localhost:5001")
         .AllowAnyMethod()
         .AllowAnyHeader();
     });
   });
   ```

3. **Check logs for detailed errors:**
   - Enable Identity Server diagnostics:
     ```json
     "Logging": {
       "LogLevel": {
         "Default": "Information",
         "IdentityServer4": "Debug"
       }
     }
     ```

## Module and Plugin Issues

### Module Loading Failures

**Symptoms:**
- Modules not appearing in admin interface
- "Could not load module" errors
- Features missing that should be provided by modules

**Solutions:**

1. **Check module registration:**
   ```csharp
   services.AddMixcoreModule<MyModule>();
   ```

2. **Verify assembly loading:**
   - Ensure module DLLs are in the correct location
   - Check for assembly version conflicts
   
3. **Enable module diagnostics:**
   ```csharp
   services.AddMixcoreModules(options =>
   {
     options.EnableDiagnostics = true;
   });
   ```

### Plugin Dependency Conflicts

**Symptoms:**
- Plugin fails to load
- Runtime exceptions about missing or conflicting dependencies
- Method not found exceptions

**Solutions:**

1. **Check for version conflicts:**
   - Use assembly binding redirects if needed:
     ```xml
     <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
       <dependentAssembly>
         <assemblyIdentity name="Newtonsoft.Json" />
         <bindingRedirect oldVersion="0.0.0.0-13.0.0.0" newVersion="13.0.0.0" />
       </dependentAssembly>
     </assemblyBinding>
     ```

2. **Use dependency injection properly:**
   ```csharp
   public class MyPlugin : IMixcorePlugin
   {
     private readonly ILogger<MyPlugin> _logger;
     
     public MyPlugin(ILogger<MyPlugin> logger)
     {
       _logger = logger;
     }
     
     // Plugin implementation
   }
   ```

3. **Implement proper plugin lifecycle:**
   ```csharp
   public void Initialize()
   {
     // Safe initialization code
     try
     {
       // Plugin initialization
     }
     catch (Exception ex)
     {
       _logger.LogError(ex, "Plugin initialization failed");
     }
   }
   ```

## Database Migration Issues

### Migration Failures

**Symptoms:**
- "Pending model changes" warnings
- Database update fails
- "The model backing the context has changed"

**Solutions:**

1. **Update database with migrations:**
   ```bash
   dotnet ef database update
   ```

2. **Create a new migration:**
   ```bash
   dotnet ef migrations add MigrationName
   ```

3. **For major issues, consider resetting:**
   ```bash
   # Remove all migrations (development only)
   dotnet ef database drop
   dotnet ef migrations remove
   dotnet ef migrations add Initial
   dotnet ef database update
   ```

### Data Consistency Problems

**Symptoms:**
- Missing or incorrect data
- Foreign key constraint failures
- Unexpected query results

**Solutions:**

1. **Check data integrity:**
   ```sql
   -- Find orphaned records
   SELECT c.* FROM ChildTable c
   LEFT JOIN ParentTable p ON c.ParentId = p.Id
   WHERE p.Id IS NULL
   ```

2. **Repair constraints:**
   ```sql
   -- Delete orphaned records
   DELETE FROM ChildTable
   WHERE ParentId NOT IN (SELECT Id FROM ParentTable)
   
   -- Alternative: Set to NULL if allowed
   UPDATE ChildTable
   SET ParentId = NULL
   WHERE ParentId NOT IN (SELECT Id FROM ParentTable)
   ```

3. **Implement proper constraints in EF:**
   ```csharp
   modelBuilder.Entity<ChildEntity>()
     .HasOne(c => c.Parent)
     .WithMany(p => p.Children)
     .HasForeignKey(c => c.ParentId)
     .OnDelete(DeleteBehavior.Cascade);
   ```

## Need More Help?

If you're still experiencing issues:

1. **Check our detailed logs:**
   ```csharp
   // Add to Program.cs or Startup.cs
   builder.Logging.AddFile("logs/mixcore-{Date}.log");
   
   // In any class with dependency injection
   private readonly ILogger<MyClass> _logger;
   
   // Log with different levels
   _logger.LogInformation("Operation completed");
   _logger.LogWarning("Something might be wrong");
   _logger.LogError(exception, "An error occurred");
   ```

2. **Join our community:**
   - [Community Forum](https://github.com/mixcore/mix.core/discussions)
   - Share error logs and detailed environment information

3. **Search existing issues:**
   - [GitHub Issues](https://github.com/mixcore/mix.core/issues)
   - Check if your problem has already been reported

4. **For urgent enterprise assistance:**
   - [Contact Support](Overview)
   - Provide detailed error information and environment details 