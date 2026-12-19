# MyMvcApp

A starter ASP.NET Core 9 MVC web application built with C# and Razor views.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white)

---

## English

### Overview

`MyMvcApp` is my first web application project using **.NET 9** (`net9.0`) and the **ASP.NET Core MVC** (Model–View–Controller) pattern. It provides a clean starter structure with routing, static asset mapping (`MapStaticAssets`), logging, and standard Razor views.

### Features

- **MVC Request Pipeline:** Configured via `AddControllersWithViews()` and default route `{controller=Home}/{action=Index}/{id?}`.
- **.NET 9 Static Assets:** Uses `app.MapStaticAssets()` and `.WithStaticAssets()` in `Program.cs`.
- **Home Controller & Views:** Implements `Index`, `Privacy`, and `Error` actions backed by `ILogger<HomeController>` and `ErrorViewModel`.
- **Shared Layout & Error Handling:** Includes `_Layout.cshtml`, `_ValidationScriptsPartial.cshtml`, exception handler, and HSTS outside development.

### Project Structure

```text
MyMvcApp/
├── Controllers/
│   └── HomeController.cs       # Index, Privacy, and Error actions
├── Models/
│   └── ErrorViewModel.cs       # RequestId error view model
├── Properties/
│   └── launchSettings.json
├── Views/
│   ├── Home/
│   │   ├── Index.cshtml
│   │   └── Privacy.cshtml
│   ├── Shared/
│   │   ├── Error.cshtml
│   │   ├── _Layout.cshtml
│   │   ├── _Layout.cshtml.css
│   │   └── _ValidationScriptsPartial.cshtml
│   ├── _ViewImports.cshtml
│   └── _ViewStart.cshtml
├── wwwroot/                    # Static CSS, JS, and favicon
├── Program.cs                  # Entry point & middleware configuration
├── MyMvcApp.csproj             # Targets net9.0
├── MyMvcApp.sln
└── appsettings*.json
```

### Tech Stack

- **Runtime & Framework:** .NET 9.0 (`net9.0`), ASP.NET Core MVC (nullable & implicit usings enabled)
- **Language:** C#
- **Views & Assets:** Razor (`.cshtml`), HTML, CSS, JavaScript

### Prerequisites & Getting Started

#### Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

#### Run Locally

```bash
git clone https://github.com/sadranosaurusrex/MyMvcApp.git
cd MyMvcApp

# Restore packages and run
dotnet restore MyMvcApp.sln
dotnet run --project MyMvcApp.csproj
```

Open the local URL displayed in the terminal (configured in `Properties/launchSettings.json`).

### License

No license file is currently specified in this repository.

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
