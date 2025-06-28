# Qutora .NET SDK Wiki

Welcome to the official documentation for the **Qutora .NET SDK** - the integration SDK for Qutora Document Management System.

## 🚀 Quick Navigation

### Getting Started
- [Installation Guide](Installation-Guide) - How to install and setup the SDK
- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Configuration](Configuration) - Configure the SDK for your environment

### API Reference  
- [Document Operations](Document-Operations) - Upload, download, and manage documents
- [Category Management](Category-Management) - Organize documents with categories
- [Metadata Operations](Metadata-Operations) - Work with document metadata
- [Storage Operations](Storage-Operations) - Access storage buckets and providers

## 📦 About This SDK

This SDK provides access to **22 core API endpoints** designed for external application integration:

- **8 Document endpoints** - Full document lifecycle management
- **4 Category endpoints** - Hierarchical document organization  
- **8 Metadata endpoints** - Rich metadata and search capabilities
- **2 Storage endpoints** - Storage provider access

## ⚡ Key Features

### 🚀 High Performance
- **Built-in caching system** with 2-5x performance improvement
- **Automatic cache invalidation** for data consistency
- **Multiple cache providers** (Memory, Distributed, Redis)
- **Zero configuration** caching - works out of the box

### 🛡️ Enterprise Ready
- **Comprehensive error handling** with retry logic
- **Full .NET 8.0 support** with modern C# features
- **Dependency injection** ready
- **Production-grade logging** support

### 🔧 Developer Experience
- **Fluent API design** for easy usage
- **Comprehensive documentation** with examples
- **100% test coverage** (43/43 tests passing)
- **IntelliSense support** with XML documentation

## 🎯 Purpose

The Qutora .NET SDK is specifically designed for **external application integration** scenarios:

- ✅ Third-party application integration
- ✅ Workflow automation systems
- ✅ Content management integrations
- ✅ Document processing applications
- ✅ Microservices architectures
- ✅ High-performance applications with caching

## 🚀 Quick Example

```csharp
// Simple setup with automatic caching
services.AddQutoraSDK(baseUrl, apiKey, apiSecret);

// Custom cache configuration
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, 
    enableCache: true, 
    cacheMinutes: 30);

// Distributed cache (Redis)
services.AddStackExchangeRedisCache(options => 
    options.Configuration = "localhost:6379");
services.AddQutoraSDK(baseUrl, apiKey, apiSecret, 
    useDistributedCache: true);
```

## ⚠️ Important Notes

- This SDK covers **integration endpoints only** - not administrative functions
- For complete administrative capabilities, use [Qutora Admin SDK](https://github.com/qutora/qutora-admin-sdk-dotnet)
- Requires a running Qutora API instance
- MIT licensed and open source

## 🆘 Need Help?

- **Issues**: [GitHub Issues](https://github.com/qutora/qutora-sdk-dotnet/issues)
- **Discussions**: [GitHub Discussions](https://github.com/qutora/qutora-sdk-dotnet/discussions)
- **Latest Version**: v1.0.1-preview with enhanced caching

---

**Ready to get started?** → [Installation Guide](Installation-Guide) 