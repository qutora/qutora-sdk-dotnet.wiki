# Installation Guide

This guide will help you install and setup the Qutora .NET SDK in your project.

## 📦 Package Installation

### NuGet Package Manager (Visual Studio)

1. Right-click on your project in Solution Explorer
2. Select "Manage NuGet Packages"
3. Go to the "Browse" tab
4. Search for `Qutora.SDK`
5. Click "Install"

### Package Manager Console

```powershell
Install-Package Qutora.SDK -Version 1.0.3
```

### .NET CLI

```bash
dotnet add package Qutora.SDK --version 1.0.3
```

### PackageReference (Manual)

Add this to your `.csproj` file:

```xml
<PackageReference Include="Qutora.SDK" Version="1.0.3" />
```

## 🔧 Prerequisites

### .NET Version
- **.NET 8.0** or higher
- Compatible with .NET 8.0, .NET 9.0+

### Qutora API Instance
You need a running Qutora API instance to use this SDK. The SDK connects to:
- Qutora API backend
- Requires API key and secret for authentication

## ⚙️ Basic Setup

### 1. Add Using Statements

```csharp
using Qutora.SDK;
using Qutora.SDK.Models;
using Qutora.SDK.Extensions; // For DI registration
```

### 2. Simple Client Setup

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "https://your-qutora-instance.com/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret"
};

var client = new QutoraClient(options);
```

### 3. Test Connection

```csharp
var isConnected = await client.TestConnectionAsync();
if (isConnected)
{
    Console.WriteLine("Successfully connected to Qutora API!");
}
```

## 🏗️ Dependency Injection Setup (Recommended)

### ASP.NET Core / .NET Generic Host

#### Program.cs - Simple Setup

```csharp
using Qutora.SDK.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Add Qutora SDK with automatic caching (15 minutes)
builder.Services.AddQutoraSDK(
    baseUrl: "https://your-qutora-instance.com/api",
    apiKey: "your-api-key",
    apiSecret: "your-api-secret"
);

var app = builder.Build();
```

#### Program.cs - Custom Configuration

```csharp
using Qutora.SDK.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Custom cache configuration
builder.Services.AddQutoraSDK(
    baseUrl: builder.Configuration["Qutora:BaseUrl"]!,
    apiKey: Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
    apiSecret: Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!,
    enableCache: true,        // Enable caching
    cacheMinutes: 30         // Cache for 30 minutes
);

var app = builder.Build();
```

#### Program.cs - Distributed Cache

```csharp
using Qutora.SDK.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Add any IDistributedCache implementation (Redis example)
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
});

// Add Qutora SDK with distributed caching
builder.Services.AddQutoraSDK(
    baseUrl: builder.Configuration["Qutora:BaseUrl"]!,
    apiKey: Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
    apiSecret: Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!,
    useDistributedCache: true,  // Use any registered IDistributedCache
    cacheMinutes: 60           // Cache for 1 hour
);

var app = builder.Build();
```

#### appsettings.json

```json
{
  "Qutora": {
    "BaseUrl": "https://your-qutora-instance.com/api"
  },
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

#### Usage in Controllers/Services

```csharp
public class DocumentController : ControllerBase
{
    private readonly QutoraClient _qutoraClient;

    public DocumentController(QutoraClient qutoraClient)
    {
        _qutoraClient = qutoraClient;
    }

    [HttpGet]
    public async Task<IActionResult> GetDocuments()
    {
        // Automatically uses cache if enabled
        var documents = await _qutoraClient.Documents.GetDocumentsAsync();
        return Ok(documents);
    }
}
```

## 🚀 Cache Configuration Options

### Memory Cache (Default)
```csharp
services.AddQutoraSDK(baseUrl, apiKey, apiSecret); // 15 min cache
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, cacheMinutes: 30); // 30 min cache
```

### Distributed Cache (Any IDistributedCache Provider)
```csharp
// Redis example
services.AddStackExchangeRedisCache(options => 
    options.Configuration = "localhost:6379");
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, useDistributedCache: true);

// SQL Server example
services.AddDistributedSqlServerCache(options => {
    options.ConnectionString = connectionString;
    options.SchemaName = "dbo";
    options.TableName = "QutoraCache";
});
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, useDistributedCache: true);

// In-Memory Distributed Cache example (for testing)
services.AddDistributedMemoryCache();
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, useDistributedCache: true);
```

### Disable Cache
```csharp
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, enableCache: false);
```

## 🔑 Authentication Setup

### Environment Variables (Recommended)
```bash
# Set environment variables
export QUTORA_API_KEY="your-api-key"
export QUTORA_API_SECRET="your-api-secret"
```

### API Key Generation

1. Access your Qutora API instance
2. Navigate to API Keys section
3. Create a new API key with appropriate permissions
4. Copy the **API Key** and **API Secret**

### Required Permissions

For this SDK to work properly, your API key needs these permissions:
- **Documents**: Read, Write
- **Categories**: Read, Write  
- **Metadata**: Read, Write
- **Storage**: Read

## 🧪 Verify Installation

Create a simple test to verify everything is working:

```csharp
using Qutora.SDK;

class Program
{
    static async Task Main(string[] args)
    {
        var options = new QutoraClientOptions
        {
            BaseUrl = "https://your-qutora-instance.com/api",
            ApiKey = "your-api-key",
            ApiSecret = "your-api-secret"
        };

        using var client = new QutoraClient(options);
        
        try
        {
            // Test connection
            var isConnected = await client.TestConnectionAsync();
            Console.WriteLine($"Connection: {(isConnected ? "✅ Success" : "❌ Failed")}");

            // Get categories (will be cached automatically)
            var categories = await client.Categories.GetCategoriesAsync();
            Console.WriteLine($"Categories found: {categories.Count}");
            
            // Second call will use cache
            var cachedCategories = await client.Categories.GetCategoriesAsync();
            Console.WriteLine($"Cached categories: {cachedCategories.Count}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}
```

## 🚨 Common Installation Issues

### Issue: Package Not Found
**Solution**: Make sure you're using the correct package name `Qutora.SDK` and include preview versions:
```bash
dotnet add package Qutora.SDK --version 1.0.1-preview --prerelease
```

### Issue: .NET Version Compatibility
**Solution**: Ensure you're using .NET 8.0 or higher:
```xml
<TargetFramework>net8.0</TargetFramework>
```

### Issue: Connection Failures
**Solution**: 
1. Verify your Qutora API instance is running
2. Check BaseUrl format (should end with `/api`)
3. Validate API key and secret
4. Check network connectivity and firewall settings

### Issue: Distributed Cache Error
**Solution**: Ensure any IDistributedCache implementation is registered before adding Qutora SDK:
```csharp
// Add any IDistributedCache provider first
services.AddStackExchangeRedisCache(options => ...);        // Redis
// OR
services.AddDistributedSqlServerCache(options => ...);      // SQL Server  
// OR
services.AddDistributedMemoryCache();                       // In-Memory (testing)

// Then add Qutora SDK
services.AddQutoraSDK(..., useDistributedCache: true);
```

## ✅ Next Steps

Once installed successfully:

1. **[Quick Start](Quick-Start)** - Build your first integration
2. **[Configuration](Configuration)** - Advanced configuration options
3. **[Document Operations](Document-Operations)** - Start managing documents

---

**Installation complete?** → [Quick Start Guide](Quick-Start) 