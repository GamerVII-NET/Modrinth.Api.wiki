## Getting Started

### 1. Installation

To use the Modrinth API in your C# project, follow these steps:

```csharp
using Modrinth.Api;

// Create an instance of ModrinthApi
var api = new ModrinthApi();
```

### 2. Explore Projects

#### Retrieve a List of Projects

You can fetch a list of projects based on various filters, such as name, category, version, and more.

```csharp
var projectFilter = new ProjectModFilter()
{
    Query = "your_search_query",
    Limit = 50,
    Index = FaceIndexEnum.Follows,
    Offset = 0
};

var projects = await api.Projects.FindAsync<SearchProjectResultDto>(projectFilter, CancellationToken.None);
```

### 3. Discover Mods and Plugins

#### Retrieve a List of Mods

Explore mods and plugins using filters like name, category, and version.

```csharp
var modFilter = new ProjectModFilter()
{
    Query = "your_search_query",
    Limit = 50,
    Index = FaceIndexEnum.Follows,
    Offset = 0
};

var mods = await api.Mods.FindAsync<SearchProjectResultDto>(modFilter, CancellationToken.None);
```

### 4. Download Versions

Download specific versions of mods and plugins, along with their dependencies.

```csharp
var modToDownload = mods!.Hits.First();
var modProject = await api.Mods.FindAsync<ModProject?>(modToDownload.ProjectId, CancellationToken.None);
var versions = await modProject?.GetVersionsAsync(CancellationToken.None)!;

var latestVersion = versions.MaxBy(c => c.DatePublished);

if (latestVersion != null)
{
    var folder = Path.Combine(Environment.CurrentDirectory, "mods");
    await api.Mods.DownloadAsync(folder, latestVersion, true, CancellationToken.None);
}
```