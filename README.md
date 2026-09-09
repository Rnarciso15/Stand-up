# Stand-up

Sistema de gestão automóvel construído em C# e .NET, com API, aplicação web, cliente Windows e aplicação móvel.

O projeto centraliza a gestão de veículos, clientes, marcações e vendas. A solução separa domínio, aplicação, infraestrutura e apresentação, permitindo reutilizar as regras de negócio em diferentes interfaces.

## Funcionalidades

- Gestão de veículos e respetivas imagens
- Gestão de clientes
- Marcações e test-drives
- Registo e acompanhamento de vendas
- Dashboard operacional
- Autenticação e controlo de sessão
- Acesso através de aplicações web, Windows e móvel

## Estrutura da solução

| Projeto | Responsabilidade |
| --- | --- |
| `StandUp.Domain` | Entidades e regras de domínio |
| `StandUp.Application` | Casos de uso e serviços da aplicação |
| `StandUp.Infrastructure` | Persistência e integrações técnicas |
| `StandUp.Presentation.Api` | API ASP.NET Core |
| `StandUp.Presentation.Web` | Interface web em Blazor |
| `StandUp.Presentation.WinForms` | Cliente Windows em WinForms |
| `StandUp.Presentation.Mobile` | Cliente móvel em Flutter |
| `StandUp.Tests` | Testes automatizados |

## Tecnologias

- C# e .NET 10
- ASP.NET Core e Blazor
- Entity Framework Core e SQLite
- Windows Forms
- Flutter e Dart
- OpenAPI e Sentry

## Executar localmente

### Pré-requisitos

- SDK .NET 10
- Flutter SDK, apenas para a aplicação móvel

### Compilar e testar

```bash
dotnet restore "Stand up.sln"
dotnet build "Stand up.sln"
dotnet test "Stand up.sln"
```

### Iniciar a API

```bash
dotnet run --project StandUp.Presentation.Api
```

### Iniciar a aplicação web

```bash
dotnet run --project StandUp.Presentation.Web
```

### Iniciar a aplicação móvel

```bash
cd StandUp.Presentation.Mobile
flutter pub get
flutter run --dart-define=API_BASE_URL=http://localhost:5000
```

No emulador Android, poderá ser necessário utilizar `http://10.0.2.2:5000` como endereço da API.

## Estado

Projeto pessoal em desenvolvimento. Antes de uma utilização em produção, devem ser revistas as configurações, as credenciais locais, a base de dados e os mecanismos de autenticação.

