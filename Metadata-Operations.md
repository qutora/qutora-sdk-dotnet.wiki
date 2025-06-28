# Metadata Operations

This guide covers how to work with document metadata using the Qutora .NET SDK. Metadata schema operations are automatically cached for better performance.

## Overview

The Qutora SDK provides comprehensive metadata operations including schema management, metadata assignment, and search capabilities.

## Available Services

The SDK provides the following metadata-related services:
- **Metadata Schemas**: Define metadata structure and validation rules
- **Document Metadata**: Assign and manage metadata for documents
- **Tags**: Organize content with flexible tagging system
- **Search**: Advanced metadata-based search capabilities

## Metadata Schema Operations

### Get Metadata Schemas (Paginated)

```csharp
var metadataService = client.Metadata;
var schemas = await metadataService.GetSchemasAsync(page: 1, pageSize: 10);

foreach (var schema in schemas)
{
    Console.WriteLine($"Schema: {schema.Name} (ID: {schema.Id})");
    Console.WriteLine($"Description: {schema.Description}");
    Console.WriteLine($"Version: {schema.Version}");
    Console.WriteLine($"Active: {schema.IsActive}");
    Console.WriteLine($"Field Count: {schema.FieldCount}");
}
```

### Get Schema by ID

```csharp
var schemaId = "your-schema-id";
var schema = await metadataService.GetSchemaByIdAsync(schemaId);

if (schema != null)
{
    Console.WriteLine($"Schema Name: {schema.Name}");
    Console.WriteLine($"Description: {schema.Description}");
    Console.WriteLine($"Version: {schema.Version}");
    Console.WriteLine($"Fields Count: {schema.Fields?.Count ?? 0}");
    
    if (schema.Fields != null)
    {
        foreach (var field in schema.Fields)
        {
            Console.WriteLine($"  - {field.Name} ({field.Type}): {field.DisplayName}");
        }
    }
}
```

### Create Metadata Schema

```csharp
var createRequest = new CreateMetadataSchemaRequest
{
    Name = "Project Metadata",
    Description = "Metadata schema for project documents",
    Fields = new List<MetadataField>
    {
        new MetadataField
        {
            Name = "ProjectName",
            Type = "string",
            Required = true,
            Description = "Name of the project"
        },
        new MetadataField
        {
            Name = "Priority",
            Type = "select",
            Required = false,
            Options = new[] { "Low", "Medium", "High", "Critical" }
        }
    }
};

var newSchema = await metadataService.CreateMetadataSchemaAsync(createRequest);
Console.WriteLine($"Created schema with ID: {newSchema.Id}");
```

## Document Metadata Operations

### Get Document Metadata

```csharp
var documentId = "your-document-id";
var metadata = await metadataService.GetDocumentMetadataAsync(documentId);

if (metadata != null)
{
    Console.WriteLine($"Metadata for document {documentId}:");
    Console.WriteLine($"Schema: {metadata.SchemaName}");
    
    if (metadata.Fields != null)
    {
        foreach (var field in metadata.Fields)
        {
            Console.WriteLine($"- {field.Key}: {field.Value}");
        }
    }
}
```

### Create Document Metadata

```csharp
var documentId = "your-document-id";
var createRequest = new CreateMetadataRequest
{
    SchemaName = "project-schema",
    Values = new Dictionary<string, object>
    {
        { "ProjectName", "Website Redesign" },
        { "Priority", "High" },
        { "StartDate", DateTime.Now },
        { "Budget", 50000 }
    },
    Tags = new List<string> { "project", "website", "high-priority" }
};

var metadata = await metadataService.CreateDocumentMetadataAsync(documentId, createRequest);
Console.WriteLine($"Created metadata with ID: {metadata.Id}");
```

### Update Document Metadata

```csharp
var updateRequest = new UpdateMetadataRequest
{
    Fields = new Dictionary<string, object>
    {
        { "Priority", "Critical" },
        { "Budget", 75000 },
        { "Status", "In Progress" }
    }
};

var metadataId = "your-metadata-id";
var updatedMetadata = await metadataService.UpdateMetadataAsync(metadataId, updateRequest);
```

### Delete Document Metadata

```csharp
var metadataId = "your-metadata-id";
var success = await metadataService.DeleteMetadataAsync(metadataId);

if (success)
{
    Console.WriteLine("Metadata deleted successfully");
}
```

## Tag Operations

### Get All Tags

```csharp
var tags = await metadataService.GetTagsAsync("tag1,tag2,important");

foreach (var tag in tags)
{
    Console.WriteLine($"Tag: {tag.Name} (Used {tag.Count} times)");
}
```

### Search by Tags

```csharp
var taggedDocuments = await metadataService.SearchByTagsAsync(new[] { "important", "project" });

Console.WriteLine($"Found {taggedDocuments.Count} documents with specified tags");
```

## Search Operations

### Search Metadata

```csharp
var searchRequest = new SearchMetadataRequest
{
    Query = "project",
    SchemaId = "your-schema-id",
    Page = 1,
    PageSize = 10
};

var searchResults = await metadataService.SearchMetadataAsync(searchRequest);

Console.WriteLine($"Found {searchResults.TotalCount} metadata records");
foreach (var result in searchResults.Items.Values)
{
    Console.WriteLine($"- Document: {result.DocumentId}");
}
```

### Advanced Search with Filters

```csharp
var searchRequest = new SearchMetadataRequest
{
    Query = "website",
    SchemaId = "project-schema-id",
    Filters = new Dictionary<string, object>
    {
        { "Priority", "High" },
        { "Status", "In Progress" }
    },
    Page = 1,
    PageSize = 20
};

var results = await metadataService.SearchMetadataAsync(searchRequest);
```

## Validation Operations

### Validate Metadata

```csharp
var validateRequest = new ValidateMetadataRequest
{
    SchemaId = "your-schema-id",
    Fields = new Dictionary<string, object>
    {
        { "ProjectName", "New Project" },
        { "Priority", "High" },
        { "StartDate", DateTime.Now }
    }
};

var validationResult = await metadataService.ValidateMetadataAsync(validateRequest);

if (validationResult.IsValid)
{
    Console.WriteLine("Metadata is valid");
}
else
{
    Console.WriteLine("Validation errors:");
    foreach (var error in validationResult.Errors)
    {
        Console.WriteLine($"- {error}");
    }
}
```

## Error Handling

### Safe Metadata Operations

```csharp
public async Task<Metadata?> SafeCreateMetadataAsync(CreateMetadataRequest request)
{
    try
    {
        // Validate first
        var validateRequest = new ValidateMetadataRequest
        {
            SchemaId = request.SchemaId,
            Fields = request.Fields
        };
        
        var validation = await metadataService.ValidateMetadataAsync(validateRequest);
        if (!validation.IsValid)
        {
            Console.WriteLine("Validation failed:");
            foreach (var error in validation.Errors)
            {
                Console.WriteLine($"- {error}");
            }
            return null;
        }
        
        return await metadataService.CreateMetadataAsync(request);
    }
    catch (HttpRequestException ex) when (ex.Message.Contains("409"))
    {
        Console.WriteLine("Metadata already exists for this document");
        return null;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error creating metadata: {ex.Message}");
        return null;
    }
}
```

## Best Practices

1. **Schema Design**: Plan your metadata schemas carefully before implementation
2. **Validation**: Always validate metadata before creation/update
3. **Error Handling**: Handle common errors like duplicates and validation failures
4. **Search Optimization**: Use appropriate search parameters for better performance
5. **Tag Management**: Use consistent tagging conventions
6. **Field Types**: Choose appropriate field types for your data
7. **Required Fields**: Mark essential fields as required in schema

## Complete Example

```csharp
public class MetadataManager
{
    private readonly QutoraClient _client;
    private readonly IMetadataService _metadataService;
    
    public MetadataManager(QutoraClient client)
    {
        _client = client;
        _metadataService = client.Metadata;
    }
    
    public async Task SetupProjectMetadataAsync()
    {
        try
        {
            // Create a project metadata schema
            var schema = await CreateProjectSchemaAsync();
            if (schema == null) return;
            
            Console.WriteLine($"Created schema: {schema.Name}");
            
            // Example: Add metadata to a document
            await AddProjectMetadataToDocumentAsync("document-id", schema.Id);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error setting up metadata: {ex.Message}");
        }
    }
    
    private async Task<MetadataSchema?> CreateProjectSchemaAsync()
    {
        var createRequest = new CreateMetadataSchemaRequest
        {
            Name = "Project Documents",
            Description = "Metadata for project-related documents",
            Fields = new List<MetadataField>
            {
                new MetadataField
                {
                    Name = "ProjectName",
                    Type = "string",
                    Required = true,
                    Description = "Name of the project"
                },
                new MetadataField
                {
                    Name = "Priority",
                    Type = "select",
                    Required = false,
                    Options = new[] { "Low", "Medium", "High", "Critical" },
                    Description = "Project priority level"
                },
                new MetadataField
                {
                    Name = "StartDate",
                    Type = "date",
                    Required = false,
                    Description = "Project start date"
                },
                new MetadataField
                {
                    Name = "Budget",
                    Type = "number",
                    Required = false,
                    Description = "Project budget"
                }
            }
        };
        
        try
        {
            return await _metadataService.CreateMetadataSchemaAsync(createRequest);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Failed to create schema: {ex.Message}");
            return null;
        }
    }
    
    private async Task AddProjectMetadataToDocumentAsync(string documentId, string schemaId)
    {
        var createRequest = new CreateMetadataRequest
        {
            DocumentId = documentId,
            SchemaId = schemaId,
            Fields = new Dictionary<string, object>
            {
                { "ProjectName", "Website Redesign" },
                { "Priority", "High" },
                { "StartDate", DateTime.Now },
                { "Budget", 50000 }
            }
        };
        
        var metadata = await SafeCreateMetadataAsync(createRequest);
        if (metadata != null)
        {
            Console.WriteLine($"Added metadata to document {documentId}");
        }
    }
    
    public async Task SearchProjectDocumentsAsync(string projectName)
    {
        var searchRequest = new SearchMetadataRequest
        {
            Query = projectName,
            Page = 1,
            PageSize = 10
        };
        
        try
        {
            var results = await _metadataService.SearchMetadataAsync(searchRequest);
            Console.WriteLine($"Found {results.TotalCount} documents for project '{projectName}'");
            
            foreach (var result in results.Items.Values)
            {
                Console.WriteLine($"- Document: {result.DocumentId}");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Search failed: {ex.Message}");
        }
    }
}

// Usage
var metadataManager = new MetadataManager(client);
await metadataManager.SetupProjectMetadataAsync();
await metadataManager.SearchProjectDocumentsAsync("Website Redesign");
``` 