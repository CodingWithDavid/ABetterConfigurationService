# A Better Configuration Service

A Blazor Server application demonstrating the Options pattern for strongly-typed configuration in ASP.NET Core.

## Overview

This application showcases best practices for managing application settings using:

- **Strongly-typed configuration** via the `IOptions<T>` pattern
- **Configuration validation** with data annotations
- **Startup validation** to fail fast on invalid settings

## Projects

| Project | Description |
|---------|-------------|
| `ABetterConfigurationService` | Blazor Server web application |
| `BetterConfigService` | Class library containing the `AppConfig` configuration model |

## Configuration

Application settings are defined in `appsettings.json`:

```json
{
  "InCounter": 5,
  "FeatureFlagStyleTable": true
}
```

### Configuration Options

| Setting | Type | Description |
|---------|------|-------------|
| `InCounter` | `int` | Step amount for the counter increment |
| `FeatureFlagStyleTable` | `bool` | Enables styled table on the Weather page |

## Features

### Counter Page (`/counter`)

Demonstrates reading configuration at runtime. The counter increments by the `InCounter` value from settings.

### Weather Page (`/weather`)

Displays weather forecast data with optional styling controlled by the `FeatureFlagStyleTable` feature flag.

### Settings Page (`/settings`)

Displays all current application settings in a table format.

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)

### Running the Application

```bash
cd ABetterConfigurationService
dotnet run
```

Navigate to `https://localhost:5001` (or the port shown in the console).

## Architecture

The application uses the Options pattern configured in `Program.cs`:

```csharp
builder.Services
    .AddOptions<AppConfig>()
    .Bind(builder.Configuration)
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

This setup:
1. Binds `AppConfig` to the root configuration
2. Validates properties with data annotations
3. Validates on startup to catch configuration errors early

## License

This project is provided as a demonstration/sample application.
