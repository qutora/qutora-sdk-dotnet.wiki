# Category Management

This guide covers how to manage document categories using the Qutora .NET SDK. Category operations are automatically cached for improved performance.

## Overview

Categories provide hierarchical organization for your documents. The SDK provides operations for category management based on the actual API endpoints.

## Basic Operations

### Get All Categories

```csharp
var categoryService = client.Categories;
var categories = await categoryService.GetCategoriesAsync();

foreach (var category in categories)
{
    Console.WriteLine($"Category: {category.Name} (ID: {category.Id})");
}
```

### Get Category by ID

```csharp
var categoryId = "your-category-id";
var category = await categoryService.GetCategoryByIdAsync(categoryId);

if (category != null)
{
    Console.WriteLine($"Found category: {category.Name}");
    Console.WriteLine($"Description: {category.Description}");
    Console.WriteLine($"Parent ID: {category.ParentId}");
}
```

### Create Category

```csharp
var newCategory = await categoryService.CreateCategoryAsync(
    "Project Documents", 
    "Documents related to project management"
);
Console.WriteLine($"Created category with ID: {newCategory.Id}");
```

### Get Root Categories

```csharp
var rootCategories = await categoryService.GetRootCategoriesAsync();

foreach (var category in rootCategories)
{
    Console.WriteLine($"Root Category: {category.Name}");
}
```

### Get Subcategories

```csharp
var parentCategoryId = "parent-category-id";
var subcategories = await categoryService.GetSubcategoriesAsync(parentCategoryId);

foreach (var subcategory in subcategories)
{
    Console.WriteLine($"Subcategory: {subcategory.Name}");
}
```

## Paginated Operations

### Get Categories with Pagination

```csharp
var pagedCategories = await categoryService.GetCategoriesPagedAsync(
    page: 1, 
    pageSize: 10
);

Console.WriteLine($"Total Categories: {pagedCategories.TotalCount}");
Console.WriteLine($"Total Pages: {pagedCategories.TotalPages}");

foreach (var category in pagedCategories.Items.Values)
{
    Console.WriteLine($"- {category.Name}");
}
```

### Search Categories

```csharp
var searchResults = await categoryService.GetCategoriesPagedAsync(
    page: 1, 
    pageSize: 10, 
    searchTerm: "project"
);

Console.WriteLine($"Found {searchResults.TotalCount} categories matching 'project'");
```

## Hierarchical Operations

### Build Category Tree

```csharp
public async Task<List<CategoryNode>> BuildCategoryTreeAsync()
{
    var allCategories = await categoryService.GetCategoriesAsync();
    var rootCategories = allCategories.Where(c => c.ParentId == null).ToList();
    
    var tree = new List<CategoryNode>();
    foreach (var root in rootCategories)
    {
        var node = await BuildCategoryNodeAsync(root, allCategories);
        tree.Add(node);
    }
    
    return tree;
}

private async Task<CategoryNode> BuildCategoryNodeAsync(Category category, List<Category> allCategories)
{
    var node = new CategoryNode
    {
        Category = category,
        Children = new List<CategoryNode>()
    };
    
    var children = allCategories.Where(c => c.ParentId == category.Id).ToList();
    foreach (var child in children)
    {
        var childNode = await BuildCategoryNodeAsync(child, allCategories);
        node.Children.Add(childNode);
    }
    
    return node;
}

public class CategoryNode
{
    public Category Category { get; set; }
    public List<CategoryNode> Children { get; set; } = new();
}
```

### Print Category Tree

```csharp
public async Task PrintCategoryTreeAsync()
{
    var tree = await BuildCategoryTreeAsync();
    
    foreach (var node in tree)
    {
        PrintNode(node, 0);
    }
}

private void PrintNode(CategoryNode node, int level)
{
    var indent = new string(' ', level * 2);
    Console.WriteLine($"{indent}- {node.Category.Name}");
    
    foreach (var child in node.Children)
    {
        PrintNode(child, level + 1);
    }
}
```

## Advanced Features

### Category Statistics

```csharp
public async Task<Dictionary<string, int>> GetCategoryStatisticsAsync()
{
    var categories = await categoryService.GetCategoriesAsync();
    var documentService = client.Documents;
    var stats = new Dictionary<string, int>();
    
    foreach (var category in categories)
    {
        try
        {
            var documents = await documentService.GetDocumentsByCategoryAsync(category.Id);
            stats[category.Name] = documents.Count;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error getting documents for category {category.Name}: {ex.Message}");
            stats[category.Name] = 0;
        }
    }
    
    return stats;
}

// Usage
var stats = await GetCategoryStatisticsAsync();
foreach (var stat in stats)
{
    Console.WriteLine($"{stat.Key}: {stat.Value} documents");
}
```

### Find Category Path

```csharp
public async Task<List<Category>> GetCategoryPathAsync(string categoryId)
{
    var path = new List<Category>();
    var allCategories = await categoryService.GetCategoriesAsync();
    var categoryDict = allCategories.ToDictionary(c => c.Id, c => c);
    
    var currentId = categoryId;
    while (!string.IsNullOrEmpty(currentId) && categoryDict.ContainsKey(currentId))
    {
        var category = categoryDict[currentId];
        path.Insert(0, category); // Insert at beginning to build path from root
        currentId = category.ParentId;
    }
    
    return path;
}

// Usage
var categoryPath = await GetCategoryPathAsync("some-category-id");
var pathString = string.Join(" > ", categoryPath.Select(c => c.Name));
Console.WriteLine($"Category Path: {pathString}");
```

## Error Handling

### Safe Category Operations

```csharp
public async Task<Category?> SafeGetCategoryAsync(string categoryId)
{
    try
    {
        return await categoryService.GetCategoryByIdAsync(categoryId);
    }
    catch (HttpRequestException ex) when (ex.Message.Contains("404"))
    {
        Console.WriteLine($"Category {categoryId} not found");
        return null;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error getting category {categoryId}: {ex.Message}");
        return null;
    }
}

public async Task<Category?> SafeCreateCategoryAsync(string name, string? description = null)
{
    try
    {
        if (string.IsNullOrWhiteSpace(name))
        {
            Console.WriteLine("Category name cannot be empty");
            return null;
        }
        
        return await categoryService.CreateCategoryAsync(name, description);
    }
    catch (HttpRequestException ex) when (ex.Message.Contains("409"))
    {
        Console.WriteLine($"Category '{name}' already exists");
        return null;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error creating category '{name}': {ex.Message}");
        return null;
    }
}
```

## Best Practices

1. **Error Handling**: Always handle potential HTTP errors (404, 409, etc.)
2. **Null Checks**: Check for null responses from API calls
3. **Caching**: Cache category data locally for better performance
4. **Hierarchy Planning**: Plan your category structure before implementation
5. **Validation**: Validate category names and descriptions
6. **Pagination**: Use paginated methods for large category lists
7. **Search**: Use search functionality for better user experience

## Complete Example

```csharp
public class CategoryManager
{
    private readonly QutoraClient _client;
    private readonly ICategoryService _categoryService;
    
    public CategoryManager(QutoraClient client)
    {
        _client = client;
        _categoryService = client.Categories;
    }
    
    public async Task SetupProjectCategoriesAsync()
    {
        try
        {
            // Create main categories
            var projectsCategory = await SafeCreateCategoryAsync("Projects", "All project-related documents");
            var hrCategory = await SafeCreateCategoryAsync("HR", "Human Resources documents");
            
            Console.WriteLine("Category setup completed successfully");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error setting up categories: {ex.Message}");
        }
    }
    
    public async Task DisplayCategoryHierarchyAsync()
    {
        try
        {
            var rootCategories = await _categoryService.GetRootCategoriesAsync();
            
            foreach (var root in rootCategories)
            {
                await DisplayCategoryWithChildrenAsync(root, 0);
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error displaying hierarchy: {ex.Message}");
        }
    }
    
    private async Task DisplayCategoryWithChildrenAsync(Category category, int level)
    {
        var indent = new string(' ', level * 2);
        Console.WriteLine($"{indent}- {category.Name}");
        
        try
        {
            var children = await _categoryService.GetSubcategoriesAsync(category.Id);
            foreach (var child in children)
            {
                await DisplayCategoryWithChildrenAsync(child, level + 1);
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"{indent}  Error loading subcategories: {ex.Message}");
        }
    }
    
    private async Task<Category?> SafeCreateCategoryAsync(string name, string? description = null)
    {
        try
        {
            return await _categoryService.CreateCategoryAsync(name, description);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Failed to create category '{name}': {ex.Message}");
            return null;
        }
    }
}

// Usage
var categoryManager = new CategoryManager(client);
await categoryManager.SetupProjectCategoriesAsync();
await categoryManager.DisplayCategoryHierarchyAsync();
``` 