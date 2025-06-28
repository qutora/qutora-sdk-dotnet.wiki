# Storage Operations

This guide covers how to work with storage providers and buckets using the Qutora .NET SDK. Storage provider information is automatically cached for optimal performance.

## Overview

The Qutora SDK provides access to storage operations including bucket management and storage provider information. These operations help you understand and manage where your documents are stored.

## Available Operations

The SDK provides the following storage-related operations:
- **Storage Providers**: Get information about available storage providers
- **Buckets**: Access and manage storage buckets

## Storage Provider Operations

### Get Accessible Storage Providers

```csharp
var storageService = client.Storage;
var providers = await storageService.GetAccessibleProvidersAsync();

foreach (var provider in providers)
{
    Console.WriteLine($"Provider: {provider.Name}");
    Console.WriteLine($"Type: {provider.Type}");
    Console.WriteLine($"Status: {provider.IsActive ? "Active" : "Inactive"}");
    Console.WriteLine($"Description: {provider.Description}");
    Console.WriteLine($"Default: {provider.IsDefault}");
    Console.WriteLine("---");
}
```

### Get Storage Provider Details

```csharp
// The SDK provides access to storage provider information
// Individual provider details are included in the list response
var providers = await storageService.GetAccessibleProvidersAsync();
var localProvider = providers.FirstOrDefault(p => p.Type == "Local");

if (localProvider != null)
{
    Console.WriteLine($"Local Storage Provider:");
    Console.WriteLine($"- Name: {localProvider.Name}");
    Console.WriteLine($"- Active: {localProvider.IsActive}");
    Console.WriteLine($"- Default: {localProvider.IsDefault}");
    Console.WriteLine($"- Configuration: {localProvider.Configuration}");
}
```

## Bucket Operations

### Get Accessible Buckets

```csharp
// Get buckets with pagination
var buckets = await storageService.GetAccessibleBucketsAsync(page: 1, pageSize: 20);

Console.WriteLine($"Total Buckets: {buckets.TotalCount}");
foreach (var bucket in buckets.Items)
{
    Console.WriteLine($"Bucket: {bucket.Name}");
    Console.WriteLine($"Provider ID: {bucket.StorageProviderId}");
    Console.WriteLine($"Provider Type: {bucket.ProviderType}");
    Console.WriteLine($"Path: {bucket.Path}");
    Console.WriteLine($"Created: {bucket.CreatedAt}");
    Console.WriteLine($"Description: {bucket.Description}");
    Console.WriteLine($"Default: {bucket.IsDefault}");
    Console.WriteLine("---");
}
```

### Find Buckets by Provider

```csharp
var buckets = await storageService.GetBucketsAsync();
var providerName = "Local Storage";

var providerBuckets = buckets.Where(b => b.StorageProviderName == providerName).ToList();

Console.WriteLine($"Buckets for {providerName}:");
foreach (var bucket in providerBuckets)
{
    Console.WriteLine($"- {bucket.Name}: {bucket.Description}");
}
```

## Document Storage Context

### Using Storage Information for Document Upload

```csharp
public async Task UploadDocumentToSpecificBucketAsync(string fileName, byte[] fileContent, string bucketName)
{
    try
    {
        // Get available buckets
        var buckets = await client.Storage.GetBucketsAsync();
        var targetBucket = buckets.FirstOrDefault(b => b.Name == bucketName);
        
        if (targetBucket == null)
        {
            Console.WriteLine($"Bucket '{bucketName}' not found");
            return;
        }
        
        // Create document with specific bucket
        var createRequest = new CreateDocumentRequest
        {
            Name = Path.GetFileNameWithoutExtension(fileName),
            BucketId = targetBucket.Id,
            ProviderId = targetBucket.StorageProviderId
        };
        
        var document = await client.Documents.CreateDocumentAsync(fileName, fileContent, createRequest);
        Console.WriteLine($"Document uploaded to bucket '{bucketName}': {document.Id}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error uploading to bucket: {ex.Message}");
    }
}
```

### Check Storage Provider Availability

```csharp
public async Task<bool> IsStorageProviderAvailableAsync(string providerType)
{
    try
    {
        var providers = await client.Storage.GetStorageProvidersAsync();
        var provider = providers.FirstOrDefault(p => 
            p.ProviderType.Equals(providerType, StringComparison.OrdinalIgnoreCase));
        
        return provider != null && provider.IsActive;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error checking provider availability: {ex.Message}");
        return false;
    }
}

// Usage
var isLocalAvailable = await IsStorageProviderAvailableAsync("Local");
var isS3Available = await IsStorageProviderAvailableAsync("S3");

Console.WriteLine($"Local Storage: {(isLocalAvailable ? "Available" : "Not Available")}");
Console.WriteLine($"S3 Storage: {(isS3Available ? "Available" : "Not Available")}");
```

## Storage Management Utilities

### Storage Summary

```csharp
public async Task DisplayStorageSummaryAsync()
{
    try
    {
        var providers = await client.Storage.GetStorageProvidersAsync();
        var buckets = await client.Storage.GetBucketsAsync();
        
        Console.WriteLine("=== Storage Summary ===");
        Console.WriteLine($"Total Providers: {providers.Count}");
        Console.WriteLine($"Active Providers: {providers.Count(p => p.IsActive)}");
        Console.WriteLine($"Total Buckets: {buckets.Count}");
        
        Console.WriteLine("\n=== Providers ===");
        foreach (var provider in providers)
        {
            var providerBuckets = buckets.Where(b => b.StorageProviderName == provider.Name).ToList();
            Console.WriteLine($"- {provider.Name} ({provider.ProviderType}): {providerBuckets.Count} buckets");
        }
        
        Console.WriteLine("\n=== Buckets ===");
        foreach (var bucket in buckets)
        {
            Console.WriteLine($"- {bucket.Name} → {bucket.StorageProviderName}");
        }
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error displaying storage summary: {ex.Message}");
    }
}
```

### Bucket Selection Helper

```csharp
public async Task<Bucket?> SelectBestBucketAsync(string preferredProviderType = "Local")
{
    try
    {
        var buckets = await client.Storage.GetBucketsAsync();
        var providers = await client.Storage.GetStorageProvidersAsync();
        
        // First, try to find a bucket from the preferred provider type
        var preferredProviders = providers.Where(p => 
            p.ProviderType.Equals(preferredProviderType, StringComparison.OrdinalIgnoreCase) && 
            p.IsActive).ToList();
        
        foreach (var provider in preferredProviders)
        {
            var bucket = buckets.FirstOrDefault(b => b.StorageProviderName == provider.Name);
            if (bucket != null)
            {
                Console.WriteLine($"Selected bucket: {bucket.Name} (Provider: {provider.Name})");
                return bucket;
            }
        }
        
        // If no preferred provider bucket found, use any active provider
        var activeBucket = buckets.FirstOrDefault();
        if (activeBucket != null)
        {
            Console.WriteLine($"Using fallback bucket: {activeBucket.Name}");
            return activeBucket;
        }
        
        Console.WriteLine("No available buckets found");
        return null;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error selecting bucket: {ex.Message}");
        return null;
    }
}
```

## Error Handling

### Safe Storage Operations

```csharp
public async Task<List<StorageProvider>> SafeGetStorageProvidersAsync()
{
    try
    {
        return await client.Storage.GetStorageProvidersAsync();
    }
    catch (HttpRequestException ex)
    {
        Console.WriteLine($"HTTP error getting storage providers: {ex.Message}");
        return new List<StorageProvider>();
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error getting storage providers: {ex.Message}");
        return new List<StorageProvider>();
    }
}

public async Task<List<Bucket>> SafeGetBucketsAsync()
{
    try
    {
        return await client.Storage.GetBucketsAsync();
    }
    catch (HttpRequestException ex)
    {
        Console.WriteLine($"HTTP error getting buckets: {ex.Message}");
        return new List<Bucket>();
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error getting buckets: {ex.Message}");
        return new List<Bucket>();
    }
}
```

## Best Practices

1. **Provider Availability**: Always check if storage providers are active before use
2. **Bucket Selection**: Implement fallback logic for bucket selection
3. **Error Handling**: Handle network and API errors gracefully
4. **Caching**: Cache storage provider and bucket information for better performance
5. **Configuration**: Don't hardcode bucket or provider names in your application
6. **Monitoring**: Monitor storage provider status and bucket availability
7. **Documentation**: Document your storage setup and bucket usage patterns

## Complete Example

```csharp
public class StorageManager
{
    private readonly QutoraClient _client;
    private readonly IStorageService _storageService;
    
    public StorageManager(QutoraClient client)
    {
        _client = client;
        _storageService = client.Storage;
    }
    
    public async Task InitializeStorageAsync()
    {
        try
        {
            Console.WriteLine("Initializing storage information...");
            
            // Get storage providers
            var providers = await SafeGetStorageProvidersAsync();
            Console.WriteLine($"Found {providers.Count} storage providers");
            
            // Get buckets
            var buckets = await SafeGetBucketsAsync();
            Console.WriteLine($"Found {buckets.Count} storage buckets");
            
            // Display summary
            await DisplayStorageSummaryAsync();
            
            // Test bucket selection
            var selectedBucket = await SelectBestBucketAsync("Local");
            if (selectedBucket != null)
            {
                Console.WriteLine($"Ready to use bucket: {selectedBucket.Name}");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error initializing storage: {ex.Message}");
        }
    }
    
    public async Task UploadWithBestStorageAsync(string fileName, byte[] fileContent, string documentName)
    {
        try
        {
            var bucket = await SelectBestBucketAsync();
            if (bucket == null)
            {
                Console.WriteLine("No available storage bucket found");
                return;
            }
            
            var createRequest = new CreateDocumentRequest
            {
                Name = documentName,
                BucketId = bucket.Id
            };
            
            var document = await _client.Documents.CreateDocumentAsync(fileName, fileContent, createRequest);
            Console.WriteLine($"Document uploaded successfully: {document.Id}");
            Console.WriteLine($"Stored in bucket: {bucket.Name}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error uploading document: {ex.Message}");
        }
    }
    
    private async Task<List<StorageProvider>> SafeGetStorageProvidersAsync()
    {
        try
        {
            return await _storageService.GetStorageProvidersAsync();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error getting storage providers: {ex.Message}");
            return new List<StorageProvider>();
        }
    }
    
    private async Task<List<Bucket>> SafeGetBucketsAsync()
    {
        try
        {
            return await _storageService.GetBucketsAsync();
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error getting buckets: {ex.Message}");
            return new List<Bucket>();
        }
    }
}

// Usage
var storageManager = new StorageManager(client);
await storageManager.InitializeStorageAsync();

// Upload a document using the best available storage
var fileContent = File.ReadAllBytes("document.pdf");
await storageManager.UploadWithBestStorageAsync("document.pdf", fileContent, "Important Document");
``` 