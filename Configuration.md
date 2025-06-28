# Configuration

This guide covers how to configure the Qutora .NET SDK for different environments and scenarios, including the built-in caching system.

## 📦 Basic Configuration

### Simple Client Setup

```csharp
var client = new QutoraClient("http://localhost:5099/api", "your-api-key", "your-api-secret");
```

### Using Configuration Options

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "http://localhost:5099/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    TimeoutSeconds = 30,
    MaxRetryAttempts = 3,
    UserAgent = "MyApp/1.0.0",
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Memory,
        DefaultDuration = TimeSpan.FromMinutes(15)
    }
};

var client = new QutoraClient(options);
```

## 🔧 Configuration Properties

### Required Properties

- **BaseUrl**: Base URL of the Qutora API (e.g., "http://localhost:5099/api")
- **ApiKey**: API Key for authentication
- **ApiSecret**: API Secret for authentication

### Optional Properties

- **TimeoutSeconds**: Request timeout in seconds (default: 30)
- **MaxRetryAttempts**: Maximum retry attempts for failed requests (default: 3)
- **UserAgent**: User agent string for requests (default: "Qutora.SDK/1.0.1")
- **DefaultHeaders**: Additional headers to include in all requests
- **Cache**: Cache configuration settings

## 🚀 Cache Configuration

### Cache Configuration Options

```csharp
var cacheConfig = new QutoraCacheConfiguration
{
    Enabled = true,                                    // Enable/disable caching
    ProviderType = CacheProviderType.Memory,          // Cache provider type
    DefaultDuration = TimeSpan.FromMinutes(15),       // Default cache duration
    KeyPrefix = "qutora",                             // Cache key prefix
    EnableMetrics = false                             // Enable cache metrics
};
```

### Cache Provider Types

```csharp
public enum CacheProviderType
{
    None,         // No caching
    Memory,       // In-memory caching (default)
    Distributed   // Distributed caching (Redis, SQL Server, etc.)
}
```

### Memory Cache Configuration

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "http://localhost:5099/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Memory,
        DefaultDuration = TimeSpan.FromMinutes(30)  // Cache for 30 minutes
    }
};
```

### Distributed Cache Configuration

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "http://localhost:5099/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Distributed,
        DefaultDuration = TimeSpan.FromHours(1),     // Cache for 1 hour
        KeyPrefix = "myapp_qutora"                   // Custom key prefix
    }
};
```

## 🏗️ Dependency Injection Configuration

### Simple Setup

```csharp
services.AddQutoraSDK(
    baseUrl: "https://api.example.com",
    apiKey: "your-api-key",
    apiSecret: "your-api-secret"
);
```

### Custom Cache Duration

```csharp
services.AddQutoraSDK(
    baseUrl: "https://api.example.com",
    apiKey: "your-api-key",
    apiSecret: "your-api-secret",
    cacheMinutes: 45  // Cache for 45 minutes
);
```

### Redis Distributed Cache

```csharp
// Add Redis cache
services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "localhost:6379";
    options.InstanceName = "MyApp";
});

// Add Qutora SDK with distributed cache
services.AddQutoraSDK(
    baseUrl: "https://api.example.com",
    apiKey: "your-api-key",
    apiSecret: "your-api-secret",
    useDistributedCache: true,
    cacheMinutes: 60
);
```

### SQL Server Distributed Cache

```csharp
// Add SQL Server cache
services.AddDistributedSqlServerCache(options =>
{
    options.ConnectionString = connectionString;
    options.SchemaName = "dbo";
    options.TableName = "QutoraCache";
});

// Add Qutora SDK with distributed cache
services.AddQutoraSDK(
    baseUrl: "https://api.example.com",
    apiKey: "your-api-key",
    apiSecret: "your-api-secret",
    useDistributedCache: true
);
```

### Advanced Configuration

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "https://api.example.com",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    TimeoutSeconds = 60,
    MaxRetryAttempts = 5,
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Distributed,
        DefaultDuration = TimeSpan.FromMinutes(30),
        KeyPrefix = "production_qutora",
        EnableMetrics = true
    }
};

services.AddQutoraSDK(options);
```

## 🌍 Environment-Specific Configuration

### Development Environment

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "http://localhost:5099/api",
    ApiKey = "dev-api-key",
    ApiSecret = "dev-api-secret",
    TimeoutSeconds = 60,        // Longer timeout for debugging
    MaxRetryAttempts = 1,       // Fewer retries for faster feedback
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Memory,
        DefaultDuration = TimeSpan.FromMinutes(5)  // Short cache for development
    }
};
```

### Production Environment

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "https://api.yourcompany.com/api",
    ApiKey = Environment.GetEnvironmentVariable("QUTORA_PROD_API_KEY"),
    ApiSecret = Environment.GetEnvironmentVariable("QUTORA_PROD_API_SECRET"),
    TimeoutSeconds = 30,
    MaxRetryAttempts = 3,
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Distributed,
        DefaultDuration = TimeSpan.FromHours(1),   // Longer cache for production
        KeyPrefix = "prod_qutora"
    }
};
```

## 📄 Configuration from appsettings.json

### appsettings.json

```json
{
  "Qutora": {
    "BaseUrl": "http://localhost:5099/api",
    "TimeoutSeconds": 60,
    "MaxRetryAttempts": 5,
    "UserAgent": "MyApp/1.0.0",
    "Cache": {
      "Enabled": true,
      "ProviderType": "Memory",
      "DefaultDurationMinutes": 30,
      "KeyPrefix": "myapp_qutora",
      "EnableMetrics": false
    }
  },
  "ConnectionStrings": {
    "Redis": "localhost:6379"
  }
}
```

### Loading Configuration

```csharp
var configuration = new ConfigurationBuilder()
    .AddJsonFile("appsettings.json")
    .AddEnvironmentVariables()
    .Build();

var qutoraSection = configuration.GetSection("Qutora");
var cacheSection = qutoraSection.GetSection("Cache");

var options = new QutoraClientOptions
{
    BaseUrl = qutoraSection["BaseUrl"],
    ApiKey = Environment.GetEnvironmentVariable("QUTORA_API_KEY"),
    ApiSecret = Environment.GetEnvironmentVariable("QUTORA_API_SECRET"),
    TimeoutSeconds = int.Parse(qutoraSection["TimeoutSeconds"] ?? "30"),
    MaxRetryAttempts = int.Parse(qutoraSection["MaxRetryAttempts"] ?? "3"),
    UserAgent = qutoraSection["UserAgent"] ?? "Qutora.SDK/1.0.1",
    Cache = new QutoraCacheConfiguration
    {
        Enabled = bool.Parse(cacheSection["Enabled"] ?? "true"),
        ProviderType = Enum.Parse<CacheProviderType>(cacheSection["ProviderType"] ?? "Memory"),
        DefaultDuration = TimeSpan.FromMinutes(int.Parse(cacheSection["DefaultDurationMinutes"] ?? "15")),
        KeyPrefix = cacheSection["KeyPrefix"] ?? "qutora",
        EnableMetrics = bool.Parse(cacheSection["EnableMetrics"] ?? "false")
    }
};

var client = new QutoraClient(options);
```

## 🔒 Security Configuration

### Environment Variables

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = Environment.GetEnvironmentVariable("QUTORA_BASE_URL") ?? "http://localhost:5099/api",
    ApiKey = Environment.GetEnvironmentVariable("QUTORA_API_KEY") ?? throw new InvalidOperationException("QUTORA_API_KEY not set"),
    ApiSecret = Environment.GetEnvironmentVariable("QUTORA_API_SECRET") ?? throw new InvalidOperationException("QUTORA_API_SECRET not set")
};
```

### Custom Headers

```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "http://localhost:5099/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret",
    DefaultHeaders = new Dictionary<string, string>
    {
        { "X-Custom-Header", "CustomValue" },
        { "X-App-Version", "1.0.0" }
    }
};
```

## 🧪 Connection Testing

### Test API Connection

```csharp
var client = new QutoraClient(options);

// Test connection
var isConnected = await client.TestConnectionAsync();
if (isConnected)
{
    Console.WriteLine("Successfully connected to Qutora API");
}
else
{
    Console.WriteLine("Failed to connect to Qutora API");
}
```

### Test Cache Performance

```csharp
var stopwatch = Stopwatch.StartNew();

// First call - will hit API
var categories1 = await client.Categories.GetCategoriesAsync();
var firstCallTime = stopwatch.ElapsedMilliseconds;

stopwatch.Restart();

// Second call - will use cache
var categories2 = await client.Categories.GetCategoriesAsync();
var secondCallTime = stopwatch.ElapsedMilliseconds;

Console.WriteLine($"First call: {firstCallTime}ms");
Console.WriteLine($"Second call: {secondCallTime}ms");
Console.WriteLine($"Cache improvement: {firstCallTime / (double)secondCallTime:F1}x faster");
```

## ✅ Configuration Validation

### Manual Validation

```csharp
try
{
    var options = new QutoraClientOptions
    {
        BaseUrl = "http://localhost:5099/api",
        ApiKey = "your-api-key",
        ApiSecret = "your-api-secret"
    };
    
    options.Validate(); // Throws ArgumentException if invalid
    var client = new QutoraClient(options);
}
catch (ArgumentException ex)
{
    Console.WriteLine($"Configuration error: {ex.Message}");
}
```

## 🎯 Best Practices

1. **Environment Variables**: Store sensitive configuration in environment variables
2. **Configuration Files**: Use appsettings.json for non-sensitive settings
3. **Validation**: Always validate configuration before use
4. **Caching**: Enable caching for better performance
5. **Cache Duration**: Set appropriate cache duration for your use case
6. **Distributed Cache**: Use distributed cache for multi-instance applications
7. **Timeouts**: Set appropriate timeouts for your network conditions
8. **Retry Logic**: Configure retry attempts for transient failures
9. **Resource Disposal**: Always dispose the client when done

## 📊 Cache Performance

### Expected Performance Improvements

- **Categories**: 75x faster (from 150ms to 2ms)
- **Metadata Schemas**: 67x faster (from 200ms to 3ms)
- **Storage Providers**: 100x faster (from 100ms to 1ms)
- **Overall**: 2-5x application performance improvement

### Cache Hit Ratios

- **Categories**: 90%+ hit ratio (rarely change)
- **Metadata Schemas**: 85%+ hit ratio (stable structure)
- **Storage Providers**: 95%+ hit ratio (very stable)

---

**Next Steps:** [Quick Start Guide](Quick-Start) | [Document Operations](Document-Operations) 