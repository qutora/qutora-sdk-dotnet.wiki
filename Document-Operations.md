# Document Operations

Complete guide to document management operations with the Qutora .NET SDK.

## 📋 Available Operations

The SDK provides **8 document endpoints** covering the complete document lifecycle:

- **Upload Documents** - Single and batch uploads with multipart form data
- **List Documents** - With pagination (basic filtering only)
- **Get Document Details** - Retrieve document information
- **Update Documents** - Modify document metadata
- **Download Documents** - Get document content as bytes or stream
- **Category Filtering** - Get documents by category
- **Version Management** - Create and manage document versions
- **Version History** - Access document version history

## 📤 Upload Documents

### Simple Upload (Minimal Parameters)

```csharp
// Upload with minimal parameters - fileName, fileContent, name
var fileContent = File.ReadAllBytes(@"C:\documents\report.pdf");
var document = await client.Documents.CreateDocumentAsync(
    fileName: "report.pdf",
    fileContent: fileContent,
    name: "Project Report"
);

Console.WriteLine($"Uploaded: {document.Name} (ID: {document.Id})");
```

### Upload with Stream

```csharp
// Upload using file stream
using var fileStream = File.OpenRead(@"C:\documents\report.pdf");
var document = await client.Documents.CreateDocumentAsync(
    fileName: "report.pdf",
    fileStream: fileStream,
    name: "Project Report",
    bucketId: "my-bucket-id"  // Optional
);

Console.WriteLine($"Uploaded: {document.Name}");
```

### Advanced Upload with Full Options

```csharp
var fileContent = File.ReadAllBytes(@"C:\reports\Q4-2024-Financial.pdf");

var uploadRequest = new CreateDocumentRequest
{
    Name = "Quarterly Financial Report",
    CategoryId = "finance-category-id",
    BucketId = "secure-bucket-id",
    ProviderId = "primary-storage-provider",
    MetadataJson = """{"department": "finance", "quarter": "Q4", "year": 2024}""",
    MetadataSchemaId = "financial-schema-id",
    
    // Sharing options
    CreateShare = true,
    ExpiresAfterDays = 30,
    MaxViewCount = 10,
    Password = "SecurePass123",
    WatermarkText = "CONFIDENTIAL",
    AllowDownload = true,
    AllowPrint = false,
    CustomMessage = "Q4 Financial Report - Confidential",
    NotifyOnAccess = true,
    NotificationEmails = "finance-team@company.com,cfo@company.com",
    IsDirectShare = false
};

var document = await client.Documents.CreateDocumentAsync(
    fileName: "Q4-2024-Financial.pdf",
    fileContent: fileContent,
    uploadRequest
);

Console.WriteLine($"Advanced upload completed: {document.Id}");
```

### Batch Upload

```csharp
var files = new[]
{
    @"C:\docs\file1.pdf",
    @"C:\docs\file2.docx", 
    @"C:\docs\file3.xlsx"
};

var uploadTasks = files.Select(async filePath =>
{
    var fileName = Path.GetFileName(filePath);
    var fileContent = await File.ReadAllBytesAsync(filePath);
    var name = Path.GetFileNameWithoutExtension(filePath);
    
    return await client.Documents.CreateDocumentAsync(fileName, fileContent, name);
});

var documents = await Task.WhenAll(uploadTasks);
Console.WriteLine($"Uploaded {documents.Length} documents");
```

## 📋 List and Search Documents

### Basic Listing

```csharp
// Get first page of documents (basic pagination only)
var documents = await client.Documents.GetDocumentsAsync(page: 1, size: 10);

Console.WriteLine($"Total documents: {documents.TotalCount}");
foreach (var doc in documents.Items.Values)  // Note: Items.Values
{
    Console.WriteLine($"- {doc.Name} ({doc.FileName})");
}
```

### Pagination

```csharp
// Iterate through all pages
var page = 1;
var pageSize = 20;
DocumentListResponse response;

do
{
    response = await client.Documents.GetDocumentsAsync(page: page, size: pageSize);
    
    Console.WriteLine($"Page {page}: {response.Items.Values.Count} documents");
    foreach (var doc in response.Items.Values)
    {
        Console.WriteLine($"  - {doc.Name} (Created: {doc.CreatedAt:yyyy-MM-dd})");
    }
    
    page++;
} while (response.Items.Values.Count == pageSize);
```

### Search by Category

```csharp
// Get all documents in a specific category
var categoryDocuments = await client.Documents.GetDocumentsByCategoryAsync("legal-documents");

Console.WriteLine($"Legal documents: {categoryDocuments.Count}");
foreach (var doc in categoryDocuments)
{
    Console.WriteLine($"- {doc.Name}");
}
```

### Search by Category with Pagination

```csharp
var categoryDocuments = await client.Documents.GetByCategoryAsync(
    categoryId: "legal-documents",
    page: 1,
    pageSize: 50
);

Console.WriteLine($"Legal documents (page 1): {categoryDocuments.TotalCount} total");
```

## 📄 Get Document Details

### Basic Document Info

```csharp
var document = await client.Documents.GetByIdAsync("document-id");

if (document != null)
{
    Console.WriteLine($"Name: {document.Name}");
    Console.WriteLine($"File: {document.FileName}");
    Console.WriteLine($"Size: {document.FileSize} bytes");
    Console.WriteLine($"Type: {document.ContentType}");
    Console.WriteLine($"Created: {document.CreatedAt}");
    Console.WriteLine($"Category: {document.CategoryName}");
}
```

### Full Document Details

```csharp
var document = await client.Documents.GetByIdAsync("document-id", includeMetadata: true);

if (document != null)
{
    // Basic info
    Console.WriteLine($"Document: {document.Name}");
    Console.WriteLine($"Description: {document.Description}");
    Console.WriteLine($"File: {document.FileName} ({document.FileSize:N0} bytes)");

    // Metadata
    Console.WriteLine($"Content Type: {document.ContentType}");
    Console.WriteLine($"Hash: {document.Hash}");
    Console.WriteLine($"Storage Path: {document.StoragePath}");

    // Timestamps
    Console.WriteLine($"Created: {document.CreatedAt:yyyy-MM-dd HH:mm}");
    Console.WriteLine($"Updated: {document.UpdatedAt:yyyy-MM-dd HH:mm}");
    Console.WriteLine($"Last Accessed: {document.LastAccessedAt:yyyy-MM-dd HH:mm}");

    // Organization
    Console.WriteLine($"Category: {document.CategoryName} (ID: {document.CategoryId})");
    Console.WriteLine($"Bucket: {document.BucketPath} (ID: {document.BucketId})");
    Console.WriteLine($"Provider: {document.StorageProviderName} (ID: {document.StorageProviderId})");

    // User info
    Console.WriteLine($"Created by: {document.CreatedByName} (ID: {document.CreatedBy})");
    Console.WriteLine($"Modified by: {document.ModifiedBy}");

    // Status
    Console.WriteLine($"Is Deleted: {document.IsDeleted}");
    if (document.DeletedAt.HasValue)
        Console.WriteLine($"Deleted At: {document.DeletedAt:yyyy-MM-dd HH:mm}");

    // Tags
    if (document.Tags?.Any() == true)
    {
        Console.WriteLine($"Tags: {string.Join(", ", document.Tags)}");
    }

    // Share IDs
    if (document.ShareIds?.Any() == true)
    {
        Console.WriteLine($"Shares: {document.ShareIds.Count} active");
    }
}
```

## 📝 Update Documents

### Update Basic Info

```csharp
var updateRequest = new UpdateDocumentRequest
{
    Name = "Updated Document Name",
    CategoryId = "new-category-id",
    BucketId = "new-bucket-id"
};

var updatedDocument = await client.Documents.UpdateDocumentAsync(
    "document-id", 
    updateRequest
);

Console.WriteLine($"Updated: {updatedDocument.Name}");
```

### Simple Update Method

```csharp
// Simple update with just name and category
var updatedDocument = await client.Documents.UpdateDocumentAsync(
    documentId: "document-id",
    name: "New Document Name",
    categoryId: "new-category-id"
);

Console.WriteLine($"Updated: {updatedDocument.Name}");
```

## 📥 Download Documents

### Simple Download

```csharp
var documentId = "your-document-id";
var fileContent = await client.Documents.DownloadDocumentAsync(documentId);

// Save to file
var fileName = "downloaded-document.pdf";
await File.WriteAllBytesAsync(fileName, fileContent);
Console.WriteLine($"Downloaded: {fileName} ({fileContent.Length:N0} bytes)");
```

### Download with Original Filename

```csharp
// Get document info first to get original filename
var document = await client.Documents.GetByIdAsync("document-id");
if (document != null)
{
    // Download content
    var fileContent = await client.Documents.DownloadDocumentAsync(document.Id);

    // Save with original filename
    var downloadPath = Path.Combine(@"C:\Downloads", document.FileName);
    await File.WriteAllBytesAsync(downloadPath, fileContent);

    Console.WriteLine($"Downloaded: {document.Name}");
    Console.WriteLine($"Original: {document.FileName}");
    Console.WriteLine($"Size: {fileContent.Length:N0} bytes");
    Console.WriteLine($"Saved to: {downloadPath}");
}
```

### Download as Stream

```csharp
var documentId = "your-document-id";
using var stream = await client.Documents.DownloadDocumentStreamAsync(documentId);
using var fileStream = File.Create("downloaded-file.pdf");

await stream.CopyToAsync(fileStream);
Console.WriteLine("Download completed using stream");
```

### Batch Download

```csharp
var documentIds = new[] { "doc1", "doc2", "doc3" };

var downloadTasks = documentIds.Select(async docId =>
{
    var doc = await client.Documents.GetByIdAsync(docId);
    if (doc == null) return null;
    
    var content = await client.Documents.DownloadDocumentAsync(docId);
    
    var filePath = Path.Combine(@"C:\Downloads", doc.FileName);
    await File.WriteAllBytesAsync(filePath, content);
    
    return new { Document = doc, FilePath = filePath, Size = content.Length };
});

var downloads = await Task.WhenAll(downloadTasks);

Console.WriteLine($"Downloaded {downloads.Count(d => d != null)} documents:");
foreach (var download in downloads.Where(d => d != null))
{
    Console.WriteLine($"- {download!.Document.Name} → {download.FilePath}");
}
```

## 🔄 Version Management

### Create New Version

```csharp
// Upload a new version of existing document
var fileContent = File.ReadAllBytes(@"C:\updated-files\document-v2.pdf");

var newVersion = await client.Documents.CreateVersionAsync(
    documentId: "existing-document-id",
    fileContent: fileContent,
    fileName: "document-v2.pdf",
    changeDescription: "Updated with latest data and corrections"
);

Console.WriteLine($"New version created: {newVersion.VersionNumber}");
```

### Create Version with Stream

```csharp
using var fileStream = File.OpenRead(@"C:\updated-files\document-v2.pdf");

var newVersion = await client.Documents.CreateVersionAsync(
    documentId: "existing-document-id",
    fileStream: fileStream,
    fileName: "document-v2.pdf",
    changeDescription: "Updated formatting and content"
);

Console.WriteLine($"Version {newVersion.VersionNumber} created");
```

### Get Version History

```csharp
var versions = await client.Documents.GetDocumentVersionsAsync("document-id");

Console.WriteLine($"Document has {versions.Count} versions:");
foreach (var version in versions.OrderByDescending(v => v.CreatedAt))
{
    Console.WriteLine($"- Version {version.VersionNumber}: {version.CreatedAt:yyyy-MM-dd HH:mm}");
    Console.WriteLine($"  File: {version.FileName} ({version.FileSize:N0} bytes)");
    Console.WriteLine($"  Created by: {version.CreatedByName}");
    Console.WriteLine($"  Current: {version.IsCurrent}");
    
    if (!string.IsNullOrEmpty(version.ChangeDescription))
    {
        Console.WriteLine($"  Notes: {version.ChangeDescription}");
    }
    Console.WriteLine();
}
```

## 🔍 Advanced Scenarios

### Document Processing Pipeline

```csharp
public async Task<string> ProcessDocumentPipeline(string filePath, string categoryId)
{
    try
    {
        // 1. Upload document
        Console.WriteLine("Uploading document...");
        var fileName = Path.GetFileName(filePath);
        var fileContent = await File.ReadAllBytesAsync(filePath);
        var name = Path.GetFileNameWithoutExtension(filePath);
        
        var document = await client.Documents.CreateDocumentAsync(
            fileName: fileName,
            fileContent: fileContent,
            name: name,
            bucketId: null
        );

        // 2. Add metadata
        Console.WriteLine("Adding metadata...");
        var metadata = new CreateMetadataRequest
        {
            Fields = new Dictionary<string, object>
            {
                ["processed_date"] = DateTime.UtcNow,
                ["processor"] = "automated-pipeline",
                ["file_size"] = fileContent.Length,
                ["original_path"] = filePath
            },
            Tags = new List<string> { "automated", "processed", "pipeline" }
        };
        
        await client.Metadata.CreateDocumentMetadataAsync(document.Id, metadata);

        // 3. Create backup version
        Console.WriteLine("Creating backup...");
        await client.Documents.CreateVersionAsync(
            document.Id,
            fileContent,
            fileName,
            "Initial backup version"
        );

        Console.WriteLine($"✅ Pipeline completed for: {document.Name}");
        return document.Id;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"❌ Pipeline failed: {ex.Message}");
        throw;
    }
}
```

### Document Synchronization

```csharp
public async Task SynchronizeDocuments(string sourceCategory, string targetCategory)
{
    // Get source documents
    var sourceDocuments = await client.Documents.GetDocumentsByCategoryAsync(sourceCategory);
    
    // Get target documents for comparison
    var targetDocuments = await client.Documents.GetDocumentsByCategoryAsync(targetCategory);
    var targetNames = targetDocuments.Select(d => d.Name).ToHashSet();

    foreach (var sourceDoc in sourceDocuments)
    {
        if (!targetNames.Contains(sourceDoc.Name))
        {
            Console.WriteLine($"Syncing: {sourceDoc.Name}");
            
            // Download from source
            var content = await client.Documents.DownloadDocumentAsync(sourceDoc.Id);
            
            try
            {
                // Upload to target category
                var request = new CreateDocumentRequest
                {
                    Name = sourceDoc.Name,
                    CategoryId = targetCategory
                };
                
                await client.Documents.CreateDocumentAsync(
                    fileName: sourceDoc.FileName,
                    fileContent: content,
                    request
                );
                
                Console.WriteLine($"✅ Synced: {sourceDoc.Name}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"❌ Failed to sync {sourceDoc.Name}: {ex.Message}");
            }
        }
    }
}
```

## 🚨 Error Handling

### Common Error Scenarios

```csharp
try
{
    var fileContent = File.ReadAllBytes(@"C:\nonexistent.pdf");
    var document = await client.Documents.CreateDocumentAsync("test.pdf", fileContent, "Test");
}
catch (FileNotFoundException)
{
    Console.WriteLine("File not found - check the file path");
}
catch (HttpRequestException ex) when (ex.Message.Contains("413"))
{
    Console.WriteLine("File too large - check size limits");
}
catch (HttpRequestException ex) when (ex.Message.Contains("415"))
{
    Console.WriteLine("Unsupported file type");
}
catch (HttpRequestException ex) when (ex.Message.Contains("403"))
{
    Console.WriteLine("Access denied - check permissions");
}
catch (HttpRequestException ex) when (ex.Message.Contains("404"))
{
    Console.WriteLine("Document not found");
}
```

### Robust Upload with Retry

```csharp
public async Task<Document> UploadWithRetry(string fileName, byte[] fileContent, string name, int maxAttempts = 3)
{
    for (int attempt = 1; attempt <= maxAttempts; attempt++)
    {
        try
        {
            return await client.Documents.CreateDocumentAsync(fileName, fileContent, name);
        }
        catch (HttpRequestException ex) when (attempt < maxAttempts && !ex.Message.Contains("4"))
        {
            // Only retry on server errors (5xx), not client errors (4xx)
            Console.WriteLine($"Upload attempt {attempt} failed: {ex.Message}");
            await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, attempt))); // Exponential backoff
        }
    }
    
    throw new InvalidOperationException($"Failed to upload after {maxAttempts} attempts");
}
```

## ✅ Best Practices

### 1. File Management
```csharp
// ✅ Always dispose streams properly
using var fileStream = File.OpenRead(filePath);
var document = await client.Documents.CreateDocumentAsync("file.pdf", fileStream, "My Document");
```

### 2. Pagination
```csharp
// ✅ Process all pages when needed
var allDocuments = new List<Document>();
var page = 1;
var pageSize = 100;
DocumentListResponse response;

do
{
    response = await client.Documents.GetDocumentsAsync(page: page, size: pageSize);
    allDocuments.AddRange(response.Items.Values);
    page++;
} while (response.Items.Values.Count == pageSize);
```

### 3. Error Handling
```csharp
// ✅ Handle specific HTTP status codes
try
{
    var document = await client.Documents.GetByIdAsync("invalid-id");
}
catch (HttpRequestException ex) when (ex.Message.Contains("404"))
{
    Console.WriteLine("Document not found");
    return null;
}
```

### 4. Memory Management
```csharp
// ✅ Use streams for large files
using var fileStream = File.OpenRead(largePdfPath);
var document = await client.Documents.CreateDocumentAsync("large.pdf", fileStream, "Large Document");

// ❌ Don't load large files into memory
// var largeContent = File.ReadAllBytes(largePdfPath); // Bad for large files
```

---

**Next:** [Category Management](Category-Management) | [Metadata Operations](Metadata-Operations) 