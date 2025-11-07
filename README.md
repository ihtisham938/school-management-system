# School Management System

A desktop-based School Management System built with WPF (.NET 8) following MVVM architecture.

## Features
- Student Management
- Fee Management
- Payment Processing
- Barcode Generation
- Receipt Printing
- Reports & Analytics

## Technology Stack
- .NET 8 WPF
- MySQL Database (Pomelo EF Core)
- Entity Framework Core
- MVVM Pattern (CommunityToolkit.Mvvm)
- Material Design UI
- ZXing.Net (Barcode Generation)
- ClosedXML (Excel Export)

## Project Structure

```
SchoolManagementSystem/
├── App.xaml / App.xaml.cs
├── MainWindow.xaml / MainWindow.xaml.cs
├── Assets/                # logos, icons, images
├── Database/              # DbContext and initialization
├── Models/                # Entity models
├── ViewModels/            # MVVM ViewModels
├── Views/                 # XAML Views
├── Services/              # Business logic services
├── Helpers/               # Utility classes
├── Resources/             # Themes and styles
├── appsettings.json       # Configuration
└── README.md
```

## Database Configuration

Update the connection string in `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=schooldb;User=root;Password=your_password;"
  }
}
```

## Getting Started

1. Install MySQL locally
2. Update connection string in appsettings.json
3. Run EF Core migrations
4. Build and run the application

## NuGet Packages

- Pomelo.EntityFrameworkCore.MySql
- Microsoft.EntityFrameworkCore.Tools
- CommunityToolkit.Mvvm
- ZXing.Net
- ClosedXML
- MaterialDesignThemes
- MaterialDesignColors
