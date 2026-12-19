# MyMvcApp

A starter ASP.NET Core 9 MVC web application built with C# and Razor views.
پروژه شروع وب‌اپلیکیشن ASP.NET Core 9 MVC ساخته‌شده با سی‌شارپ و Razor Views.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-MVC-512BD4?logo=dotnet&logoColor=white)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>

<div dir="rtl">

## فارسی

### معرفی پروژه

`MyMvcApp` نخستین پروژه وب‌اپلیکیشن من با `.NET 9` (`net9.0`) و معماری **ASP.NET Core MVC** (مدل–نما–کنترلر) است. این مخزن یک ساختار شروع تمیز شامل مسیریابی، نگاشت فایل‌های استاتیک (`MapStaticAssets`)، لاگینگ و نماهای استاندارد Razor را در بر دارد.

### ویژگی‌ها

- **پایپ‌لاین MVC:** پیکربندی‌شده با `AddControllersWithViews()` و الگوی مسیر پیش‌فرض `{controller=Home}/{action=Index}/{id?}`.
- **پشتیبانی از Static Assets در دات‌نت ۹:** استفاده از `app.MapStaticAssets()` و `.WithStaticAssets()` در فایل `Program.cs`.
- **کنترلر و نماهای Home:** پیاده‌سازی اکشن‌های `Index`، `Privacy` و `Error` همراه با `ILogger<HomeController>` و `ErrorViewModel`.
- **قالب مشترک و مدیریت خطا:** شامل `_Layout.cshtml`، `_ValidationScriptsPartial.cshtml`، مدیریت خطا و HSTS در خارج از محیط توسعه.

### ساختار پروژه

<div dir="ltr">

```text
MyMvcApp/
├── Controllers/
│   └── HomeController.cs       # اکشن‌های Index، Privacy و Error
├── Models/
│   └── ErrorViewModel.cs       # مدل نمایش خطا (RequestId)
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
├── wwwroot/                    # فایل‌های استاتیک CSS، JS و favicon
├── Program.cs                  # نقطه ورود و تنظیمات Middleware
├── MyMvcApp.csproj             # هدف‌گذاری net9.0
├── MyMvcApp.sln
└── appsettings*.json
```

</div>

### پشته فناوری

- **زمان اجرا و فریمورک:** `.NET 9.0` (`net9.0`) و ASP.NET Core MVC (با فعال بودن Nullable و ImplicitUsings)
- **زبان:** C#
- **نماها و استاتیک‌ها:** Razor (`.cshtml`)، HTML، CSS و JavaScript

### پیش‌نیازها و شروع به کار

#### پیش‌نیازها

- [SDK نسخه .NET 9.0](https://dotnet.microsoft.com/download/dotnet/9.0)

#### اجرای محلی

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/MyMvcApp.git
cd MyMvcApp

# بازیابی پکیج‌ها و اجرا
dotnet restore MyMvcApp.sln
dotnet run --project MyMvcApp.csproj
```

</div>

سپس آدرس محلی نمایش‌داده‌شده در ترمینال (مطابق با `Properties/launchSettings.json`) را در مرورگر باز کنید.

### مجوز

در حال حاضر فایل مجوزی (License) برای این مخزن تعیین نشده است.

</div>

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>
