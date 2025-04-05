# Creating Your First Application

This tutorial will guide you through creating your first Mixcore CMS application from scratch.

## Prerequisites

- Completed [Development Environment Setup](Development-Environment)
- Basic understanding of C# and .NET
- SQL Server installed and running

## Step 1: Create a New Application

1. Open your terminal and navigate to your workspace:
   ```bash
   mkdir MyFirstMixcoreApp
   cd MyFirstMixcoreApp
   ```

2. Create a new Mixcore application:
   ```bash
   dotnet new mixcore-app -n MyFirstApp
   ```

3. Add the application to the solution:
   ```bash
   dotnet sln add MyFirstApp/MyFirstApp.csproj
   ```

## Step 2: Configure the Application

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
     },
     "AllowedHosts": "*"
   }
   ```

2. Update the database connection string to match your environment.

## Step 3: Create Your First Module

1. Create a new module using the Mixcore CLI:
   ```bash
   dotnet new mixcore-module -n MyFirstModule
   ```

2. Add the module to your application:
   ```bash
   dotnet add MyFirstApp/MyFirstApp.csproj reference MyFirstModule/MyFirstModule.csproj
   ```

3. Register the module in `Startup.cs`:
   ```csharp
   public void ConfigureServices(IServiceCollection services)
   {
       // ... existing code ...
       services.AddMixcoreModule<MyFirstModule>();
   }
   ```

## Step 4: Create a Simple Page

1. Create a new page in your module:
   ```csharp
   // MyFirstModule/Pages/Index.cshtml.cs
   public class IndexModel : PageModel
   {
       public void OnGet()
       {
           ViewData["Title"] = "My First Mixcore Page";
       }
   }
   ```

2. Create the corresponding view:
   ```html
   @* MyFirstModule/Pages/Index.cshtml *@
   @page
   @model MyFirstModule.Pages.IndexModel
   @{
       ViewData["Title"] = "My First Mixcore Page";
   }

   <div class="container">
       <h1>Welcome to My First Mixcore Application!</h1>
       <p>This is your first custom page in Mixcore CMS.</p>
   </div>
   ```

## Step 5: Add Custom Functionality

1. Create a service interface:
   ```csharp
   // MyFirstModule/Services/IMyService.cs
   public interface IMyService
   {
       string GetWelcomeMessage();
   }
   ```

2. Implement the service:
   ```csharp
   // MyFirstModule/Services/MyService.cs
   public class MyService : IMyService
   {
       public string GetWelcomeMessage()
       {
           return "Hello from MyService!";
       }
   }
   ```

3. Register the service in your module:
   ```csharp
   // MyFirstModule/Module.cs
   public class Module : IMixcoreModule
   {
       public void ConfigureServices(IServiceCollection services)
       {
           services.AddScoped<IMyService, MyService>();
       }
   }
   ```

4. Use the service in your page:
   ```csharp
   // MyFirstModule/Pages/Index.cshtml.cs
   public class IndexModel : PageModel
   {
       private readonly IMyService _myService;

       public IndexModel(IMyService myService)
       {
           _myService = myService;
       }

       public string WelcomeMessage { get; set; }

       public void OnGet()
       {
           WelcomeMessage = _myService.GetWelcomeMessage();
           ViewData["Title"] = "My First Mixcore Page";
       }
   }
   ```

5. Update the view to display the message:
   ```html
   @* MyFirstModule/Pages/Index.cshtml *@
   <div class="container">
       <h1>Welcome to My First Mixcore Application!</h1>
       <p>@Model.WelcomeMessage</p>
   </div>
   ```

## Step 6: Run and Test

1. Build the application:
   ```bash
   dotnet build
   ```

2. Run the application:
   ```bash
   dotnet run --project MyFirstApp
   ```

3. Open your browser and navigate to:
   ```
   http://localhost:5000
   ```

## Next Steps

- [Architecture Overview](Architecture/Overview)
- [Module Development](Development/Modules)
- [Service Development](Development/Services)

## Need Help?

- Visit our [Community Forum](https://github.com/mixcore/mix.core/discussions)
- Check the [Troubleshooting Guide](Troubleshooting/Common-Issues)
- [Contact Support](Enterprise-Support/Overview) for enterprise assistance 