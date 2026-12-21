# VyshKat

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-13-239120?logo=csharp&logoColor=white)
![Tests](https://img.shields.io/badge/tests-xUnit%20%7C%20Moq%20%7C%20FluentAssertions-blue)

A console application for managing a fleet of personal mobility vehicles, gear, and charging infrastructure. It registers devices after automated validation in a service center and generates fleet reports.

---

## Features

- **Fleet onboarding** with inventory number uniqueness checks and parameter validation in the service center (`ServiceCenter`):
  - novice suitability rating validation (`1–10`);
  - non-negative daily energy consumption validation;
  - required fields validation (inventory number and name).
- **Support for heterogeneous inventory items:**
  - vehicles: `Scooter`, `Bicycle`, `ElectricBicycle`;
  - gear and infrastructure: `Helmet`, `DockingStation`, `ChargingCabinet`.
- **Fleet reports:**
  - full list of inventory items with type, name, and inventory number;
  - item count grouped by type;
  - itemized and total daily energy consumption (`kWh/day`);
  - list of vehicles suitable for novices (`NoviceRating >= 6`).

---

## Tech Stack

- **Language & Runtime:** C#, .NET 9.0
- **DI Container:** `Microsoft.Extensions.DependencyInjection`
- **Testing:** xUnit, Moq, FluentAssertions

---

## Architecture

The project follows a layered architecture with dependency inversion: the domain layer has no dependencies on persistence details or the user interface.

```text
VyshKat/
├── Domain/
│   ├── Abstractions/       # IInventoryItem, IEnergyConsumer, INoviceFriendly, IFleetRepository
│   ├── Vehicles/           # Vehicle, Scooter, Bicycle, ElectricBicycle
│   ├── Gear/               # GearItem, Helmet, DockingStation, ChargingCabinet
│   └── Services/           # IServiceCenter, ServiceCenter
├── Application/            # FleetService, FleetReportService
├── Infrastructure/         # FleetRepository (in-memory)
├── Presentation/           # ConsoleAppMenu
└── Program.cs              # Composition Root (DI service registration)

VyshKat.Tests/
├── Domain/                 # ServiceCenterTests
└── Application/            # FleetServiceTests, FleetReportServiceTests
```

### Key Design Decisions

- **Capability-based interface segregation (ISP):** the base `IInventoryItem` contract defines only an inventory number and a name, while additional capabilities are extracted into separate `IEnergyConsumer` and `INoviceFriendly` interfaces. This enables polymorphic reporting via interface filtering and allows adding new device types without modifying onboarding or reporting services.
- **Dependency inversion (DIP):** application services (`FleetService`, `FleetReportService`) depend on `IFleetRepository` and `IServiceCenter` abstractions, while concrete implementations are wired in `Program.cs`. This makes it straightforward to unit-test business logic in isolation with mocks and swap the in-memory repository for a database if needed.

---

## Getting Started

### Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

### Clone & Run

```bash
git clone https://github.com/kirillr07/vyshkat.git
cd vyshkat
dotnet run --project VyshKat
```

### Running Tests

```bash
dotnet test
```

The test suite includes 30 unit tests covering validation rules in `ServiceCenter`, fleet onboarding logic in `FleetService`, and report generation in `FleetReportService` (using `Moq` and `FluentAssertions`).
