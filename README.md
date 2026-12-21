# VyshKat

![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-13-239120?logo=csharp&logoColor=white)
![Tests](https://img.shields.io/badge/tests-xUnit%20%7C%20Moq%20%7C%20FluentAssertions-blue)

Консольное приложение для учёта парка средств индивидуальной мобильности, экипировки и зарядной инфраструктуры. Позволяет принимать устройства на баланс после автоматической проверки в сервисном центре и формировать отчёты по парку.

---

## Возможности

- **Приём техники и инвентаря в парк** с проверкой инвентарного номера на уникальность и валидацией параметров в сервисном центре (`ServiceCenter`):
  - проверка корректности рейтинга для новичков (`1–10`);
  - проверка неотрицательного суточного энергопотребления;
  - проверка обязательных полей (инвентарный номер и название).
- **Учёт разнородных позиций:**
  - транспорт: `Scooter`, `Bicycle`, `ElectricBicycle`;
  - экипировка и инфраструктура: `Helmet`, `DockingStation`, `ChargingCabinet`.
- **Отчёты по парку:**
  - полный список инвентаря с типом, названием и инвентарным номером;
  - количество позиций в разрезе типов;
  - детализированное и суммарное суточное энергопотребление (`kWh/day`);
  - перечень транспорта, подходящего для новичков (`NoviceRating >= 6`).

---

## Стек

- **Язык и платформа:** C#, .NET 9.0
- **DI-контейнер:** `Microsoft.Extensions.DependencyInjection`
- **Тестирование:** xUnit, Moq, FluentAssertions

---

## Архитектура

Проект построен по слоистой архитектуре с инверсией зависимостей: доменный слой не зависит от деталей хранения и пользовательского интерфейса.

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
└── Program.cs              # Composition Root (регистрация сервисов в DI)

VyshKat.Tests/
├── Domain/                 # ServiceCenterTests
└── Application/            # FleetServiceTests, FleetReportServiceTests
```

### Ключевые проектные решения

- **Разделение интерфейсов по возможностям (ISP):** базовый контракт `IInventoryItem` описывает только инвентарный номер и название, а дополнительные характеристики вынесены в отдельные интерфейсы `IEnergyConsumer` и `INoviceFriendly`. Благодаря этому отчёты работают полиморфно через фильтрацию по интерфейсу, а новые типы устройств добавляются без изменения сервисов приёма и аналитики.
- **Инверсия зависимостей (DIP):** сервисы прикладного слоя (`FleetService`, `FleetReportService`) зависят от абстракций `IFleetRepository` и `IServiceCenter`, а конкретные реализации связываются в `Program.cs`. Это позволяет изолированно тестировать бизнес-логику с подменой зависимостей через моки и при необходимости заменить in-memory хранилище на БД.

---

## Быстрый старт

### Требования

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0)

### Клонирование и запуск

```bash
git clone https://github.com/kirillr07/vyshkat.git
cd vyshkat
dotnet run --project VyshKat
```

### Запуск тестов

```bash
dotnet test
```

Набор включает 30 юнит-тестов, покрывающих правила валидации в `ServiceCenter`, логику приёма устройств в `FleetService` и формирование отчётов в `FleetReportService` (с использованием `Moq` и `FluentAssertions`).
