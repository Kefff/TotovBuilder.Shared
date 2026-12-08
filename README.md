# TotovBuilder.Shared

Infrastructure code shared by the .NET projects of [Totov Builder](https://www.totovbuilder.com).

It currently contains an Azure Blob Storage manager used by TotovBuilder.AzureFunctions and TotovBuilder.Deployer.

## Tech stack

- .NET 10 class library
- [Azure.Storage.Blobs](https://www.nuget.org/packages/Azure.Storage.Blobs)
- [FluentResults](https://github.com/altmann/FluentResults)
- Microsoft.Extensions.DependencyInjection
- Tests: xUnit, FluentAssertions, Moq

## Azure Blob Storage manager

`IAzureBlobStorageManager` returns a `Result` for each operation:

| Method | Description |
|---|---|
| `FetchBlob` | Reads the content of a blob as a string. |
| `UpdateBlob` | Creates or replaces a blob (string or binary content, optional HTTP headers). |
| `UpdateContainer` | Synchronizes a container with a set of files: uploads the files and deletes the blobs that are not in the set, except those matching the deletion ignore patterns. |

Register it with:

```csharp
services.AddLogging();
services.AddAzureBlobStorageManager(serviceProvider => new AzureBlobStorageManagerOptions(
    connectionString,
    executionTimeout));
```

`AzureBlobStorageManager` requires an `ILogger<AzureBlobStorageManager>`, so logging must be registered.

Azure SDK clients are accessed through wrappers (`Wrappers/Azure`) to be mockable in tests.

## Project structure

```
src
├── TotovBuilder.Shared.sln
├── TotovBuilder.Shared
│   ├── Abstractions    # Interfaces
│   ├── Azure           # AzureBlobStorageManager and its options
│   ├── Extensions      # Dependency injection registration
│   ├── Properties      # Resources (log messages)
│   └── Wrappers/Azure  # Wrappers over the Azure SDK clients
└── TotovBuilder.Shared.Test
```

## Usage

This library is not published as a NuGet package. It is referenced as a project by TotovBuilder.AzureFunctions and TotovBuilder.Deployer, which expect this repository to be cloned next to them:

```
TotovBuilder
├── TotovBuilder.AzureFunctions
├── TotovBuilder.Deployer
├── TotovBuilder.Model
└── TotovBuilder.Shared       # This repository
```

## Build and tests

```sh
dotnet build src/TotovBuilder.Shared.sln
dotnet test src/TotovBuilder.Shared.sln
```

## License

[CC BY-NC-SA 4.0](LICENSE)
