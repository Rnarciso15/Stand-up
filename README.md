# Stand-up

Stand-up brings vehicle inventory, customer records, bookings, test drives and sales into one automotive management system.

| Component | Role |
| --- | --- |
| `StandUp.Domain` and `StandUp.Application` | Business rules and use cases |
| `StandUp.Infrastructure` | Persistence and integrations, including EF Core and SQLite |
| `StandUp.Presentation.Api` | ASP.NET Core API |
| `StandUp.Presentation.Web`, `.WinForms` and `.Mobile` | Blazor, Windows Forms and Flutter clients |
| `StandUp.Tests` | Automated tests |

## Build and run

Use the .NET 10 SDK on Windows to build the full solution, including WinForms. Install the Flutter SDK to run the mobile client.

```sh
dotnet restore "Stand up.sln"
dotnet build "Stand up.sln"
dotnet test "Stand up.sln"
dotnet run --project StandUp.Presentation.Api
```

Run `dotnet run --project StandUp.Presentation.Web` in a separate terminal for the web client. For mobile, run `flutter pub get` from `StandUp.Presentation.Mobile`, then `flutter run --dart-define=API_BASE_URL=<api-url>`. Use the URL printed by the API and an address the emulator or device can reach.

Personal project in development. Review configuration and authentication before using it with real customer data.
