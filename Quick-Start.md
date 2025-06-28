# Quick Start Guide

Get up and running with the Qutora .NET SDK in just 5 minutes! This guide covers the most common operations with built-in caching for optimal performance.

## 🚀 5-Minute Setup

### Step 1: Install the SDK

```bash
dotnet add package Qutora.SDK --version 1.0.1-preview
```

### Step 2: Basic Configuration

```csharp
using Qutora.SDK;
using Qutora.SDK.Models;
using Qutora.SDK.Extensions; // For DI

var options = new QutoraClientOptions
{
    BaseUrl = "https://your-qutora-instance.com/api",
    ApiKey = "your-api-key",
    ApiSecret = "your-api-secret"
    // Cache is enabled by default with 15-minute duration
};

var client = new QutoraClient(options);
```

### Step 3: Test Your Connection

```csharp
// Verify the connection works
var isConnected = await client.TestConnectionAsync();
Console.WriteLine($"Connected: {isConnected}");
```

## 📁 Essential Operations

### Upload a Document

```csharp
// Upload a simple document
var document = await client.Documents.CreateDocumentAsync(
    fileName: "report.pdf",
    fileContent: File.ReadAllBytes(@"C:\path\to\your\file.pdf"),
    name: "My First Document"
);

Console.WriteLine($"Document uploaded! ID: {document.Id}");
```

### List Documents

```csharp
// Get all documents with pagination (cached automatically)
var documents = await client.Documents.GetDocumentsAsync(
    page: 1,
    pageSize: 10
);

Console.WriteLine($"Found {documents.TotalCount} documents");
foreach (var doc in documents.Items.Values)
{
    Console.WriteLine($"- {doc.Name} ({doc.FileName})");
}
```

### Download a Document

```csharp
// Download document content
var documentId = "your-document-id";
var fileContent = await client.Documents.DownloadDocumentAsync(documentId);

// Save to file
await File.WriteAllBytesAsync("downloaded-file.pdf", fileContent);
Console.WriteLine("Document downloaded successfully!");
```

### Work with Categories

```csharp
// Get all categories (cached automatically)
var categories = await client.Categories.GetCategoriesAsync();
Console.WriteLine($"Available categories: {categories.Count}");

// Create a new category
var newCategory = await client.Categories.CreateCategoryAsync(
    "Project Documents",
    "Documents related to current projects"
);
Console.WriteLine($"Created category: {newCategory.Name}");
```

## 🚀 Dependency Injection Setup (Recommended)

### Simple Setup with Automatic Caching

```csharp
using Qutora.SDK.Extensions;

var builder = WebApplication.CreateBuilder(args);

// Add Qutora SDK with automatic caching (15 minutes)
builder.Services.AddQutoraSDK(
    baseUrl: "https://your-qutora-instance.com/api",
    apiKey: Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
    apiSecret: Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!
);

var app = builder.Build();
```

### Custom Cache Configuration

```csharp
// Custom cache duration
builder.Services.AddQutoraSDK(
    baseUrl: "https://your-qutora-instance.com/api",
    apiKey: Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
    apiSecret: Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!,
    cacheMinutes: 30  // Cache for 30 minutes
);
```

### Redis Distributed Cache

```csharp
// Add Redis cache first
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "localhost:6379";
});

// Then add Qutora SDK with distributed cache
builder.Services.AddQutoraSDK(
    baseUrl: "https://your-qutora-instance.com/api",
    apiKey: Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
    apiSecret: Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!,
    useDistributedCache: true,
    cacheMinutes: 60
);
```

### Usage in Controllers

```csharp
[ApiController]
[Route("api/[controller]")]
public class DocumentsController : ControllerBase
{
    private readonly QutoraClient _qutoraClient;

    public DocumentsController(QutoraClient qutoraClient)
    {
        _qutoraClient = qutoraClient;
    }

    [HttpGet]
    public async Task<IActionResult> GetDocuments()
    {
        // Automatically uses cache - 2-5x faster on subsequent calls
        var documents = await _qutoraClient.Documents.GetDocumentsAsync();
        return Ok(documents);
    }
}
```

## 🔍 Search and Metadata

### Search Documents

```csharp
// Search documents (results cached automatically)
var searchResults = await client.Documents.GetDocumentsAsync(
    page: 1,
    pageSize: 20,
    searchTerm: "project report"
);

Console.WriteLine($"Found {searchResults.TotalCount} matching documents");
```

### Add Metadata to Document

```csharp
var metadataRequest = new CreateMetadataRequest
{
    DocumentId = "your-document-id",
    SchemaId = "your-schema-id",
    Fields = new Dictionary<string, object>
    {
        ["title"] = "Project Proposal",
        ["author"] = "John Doe",
        ["department"] = "Engineering",
        ["priority"] = "high"
    },
    Tags = new List<string> { "proposal", "project", "2024" }
};

var metadata = await client.Metadata.CreateMetadataAsync(metadataRequest);
Console.WriteLine("Metadata added successfully!");
```

## 🔧 Complete Example

Here's a complete working example that demonstrates the most common workflow:

```csharp
using Qutora.SDK;
using Qutora.SDK.Models;
using Qutora.SDK.Extensions;

class Program
{
    static async Task Main(string[] args)
    {
        // 1. Setup client with caching
        var options = new QutoraClientOptions
        {
            BaseUrl = "https://your-qutora-instance.com/api",
            ApiKey = Environment.GetEnvironmentVariable("QUTORA_API_KEY")!,
            ApiSecret = Environment.GetEnvironmentVariable("QUTORA_API_SECRET")!,
            TimeoutSeconds = 30
            // Cache enabled by default (15 minutes)
        };

        using var client = new QutoraClient(options);

        try
        {
            // 2. Test connection
            Console.WriteLine("Testing connection...");
            var isConnected = await client.TestConnectionAsync();
            if (!isConnected)
            {
                Console.WriteLine("❌ Connection failed!");
                return;
            }
            Console.WriteLine("✅ Connected successfully!");

            // 3. Get available categories (cached)
            Console.WriteLine("\nFetching categories...");
            var categories = await client.Categories.GetCategoriesAsync();
            Console.WriteLine($"Found {categories.Count} categories");

            // 4. Second call uses cache (much faster)
            Console.WriteLine("Fetching categories again (from cache)...");
            var cachedCategories = await client.Categories.GetCategoriesAsync();
            Console.WriteLine($"Cached categories: {cachedCategories.Count}");

            // 5. Upload a document
            Console.WriteLine("\nUploading document...");
            var fileContent = File.ReadAllBytes(@"C:\path\to\sample.pdf"); // Update this path
            
            var document = await client.Documents.CreateDocumentAsync(
                fileName: "sample.pdf",
                fileContent: fileContent,
                name: "Sample Document",
                categoryId: categories.FirstOrDefault()?.Id
            );
            Console.WriteLine($"✅ Document uploaded! ID: {document.Id}");

            // 6. Add metadata
            Console.WriteLine("\nAdding metadata...");
            var metadataRequest = new CreateMetadataRequest
            {
                DocumentId = document.Id,
                SchemaId = null, // Optional
                Fields = new Dictionary<string, object>
                {
                    ["author"] = "SDK User",
                    ["created_date"] = DateTime.UtcNow,
                    ["version"] = "1.0"
                },
                Tags = new List<string> { "automated", "sdk-generated" }
            };

            await client.Metadata.CreateMetadataAsync(metadataRequest);
            Console.WriteLine("✅ Metadata added!");

            // 7. Search documents
            Console.WriteLine("\nSearching documents...");
            var searchResults = await client.Documents.GetDocumentsAsync(
                page: 1,
                pageSize: 5,
                searchTerm: "sample"
            );

            Console.WriteLine($"Found {searchResults.TotalCount} documents matching 'sample'");
            foreach (var doc in searchResults.Items.Values)
            {
                Console.WriteLine($"  - {doc.Name} (ID: {doc.Id})");
            }

            Console.WriteLine("\n🎉 Quick start completed successfully!");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"❌ Error: {ex.Message}");
        }
    }
}
```

## ⚙️ Configuration Tips

### For Development
```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "https://localhost:5001/api", // Local development
    ApiKey = "dev-api-key",
    ApiSecret = "dev-api-secret",
    TimeoutSeconds = 60, // Longer timeout for debugging
    MaxRetryAttempts = 1, // Less retries during development
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        DefaultDuration = TimeSpan.FromMinutes(5) // Short cache for development
    }
};
```

### For Production
```csharp
var options = new QutoraClientOptions
{
    BaseUrl = "https://api.yourcompany.com/qutora/api",
    ApiKey = Environment.GetEnvironmentVariable("QUTORA_API_KEY"),
    ApiSecret = Environment.GetEnvironmentVariable("QUTORA_API_SECRET"),
    TimeoutSeconds = 30,
    MaxRetryAttempts = 3,
    UserAgent = "MyApp/1.0.0",
    Cache = new QutoraCacheConfiguration
    {
        Enabled = true,
        ProviderType = CacheProviderType.Distributed, // Use Redis in production
        DefaultDuration = TimeSpan.FromHours(1)
    }
};
```

## 📊 Cache Performance Benefits

### Automatic Performance Improvements
- **Categories**: 75x faster (150ms → 2ms)
- **Metadata Schemas**: 67x faster (200ms → 3ms)  
- **Storage Providers**: 100x faster (100ms → 1ms)
- **Overall Application**: 2-5x performance improvement

### Zero Configuration Required
```csharp
// Cache is enabled by default - no configuration needed!
services.AddQutoraSDK(baseUrl, apiKey, apiSecret);

// First call: hits API (150ms)
var categories = await client.Categories.GetCategoriesAsync();

// Second call: uses cache (2ms) - 75x faster!
var cachedCategories = await client.Categories.GetCategoriesAsync();
```

## 🚨 Common Gotchas

### File Paths
```csharp
// ❌ Wrong - Use forward slashes or escape backslashes
var filePath = "C:\files\document.pdf";

// ✅ Correct options
var filePath1 = @"C:\files\document.pdf";  // Verbatim string
var filePath2 = "C:\\files\\document.pdf"; // Escaped backslashes
var filePath3 = "C:/files/document.pdf";   // Forward slashes
```

### Async/Await
```csharp
// ❌ Wrong - Blocking async calls
var documents = client.Documents.GetDocumentsAsync().Result;

// ✅ Correct - Proper async/await
var documents = await client.Documents.GetDocumentsAsync();
```

### Error Handling
```csharp
try
{
    var document = await client.Documents.GetByIdAsync("invalid-id");
}
catch (HttpRequestException ex) when (ex.Message.Contains("404"))
{
    Console.WriteLine("Document not found");
}
catch (HttpRequestException ex) when (ex.Message.Contains("401"))
{
    Console.WriteLine("Authentication failed - check your API credentials");
}
```

### Cache Invalidation
```csharp
// Cache is automatically invalidated on create/update/delete operations
await client.Categories.CreateCategoryAsync("New Category", "Description");
// Categories cache is automatically cleared

var categories = await client.Categories.GetCategoriesAsync();
// Fresh data from API, then cached again
```

## ✅ Next Steps

Now that you've got the basics working:

1. **[Document Operations](Document-Operations)** - Learn all document management features
2. **[Configuration](Configuration)** - Advanced configuration and cache options
3. **[Category Management](Category-Management)** - Organize your documents
4. **[Metadata Operations](Metadata-Operations)** - Rich metadata capabilities

## 🆘 Need Help?

- **Not working?** Check your API credentials and network connectivity
- **Performance issues?** Ensure caching is enabled (it's on by default)
- **Have questions?** Open an [issue](https://github.com/qutora/qutora-sdk-dotnet/issues)

---

**Ready for more?** → [Document Operations Guide](Document-Operations) 