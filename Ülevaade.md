# Projektist

- **Arhitektuur**: Controller → Services → Transformers → Repositories → DB; kasutatud mustrid: DDD;.
- **Tehnilised versioonid**: .NET/ASP.NET Core 10.0; Blazor target net10.0; EF Core (nt 10.x, kinnita); andmebaas: SQLite.
- **Käivitus**:
  - Eeldused: .NET SDK 10.0;
  - Visual studiost valida start nupu kõrval olev konfiguratsioon "Full Deploy" ning vajutada Start.
  - Docker-compose implementeerimisel veel.
- **Projektistruktuur**:
  - `Server/` – ASP.NET Core API (Controllers, Services, Repositories, Transformers, Domain).
  - `Shared/` – jagatud domeeni- ja DTO-mudelid.
  - `Tests/` – xUnit ühiku- ja/või integraatsioonitestid.
  - `Web/` – Blazor UI.
- **Sõltuvused**: EF Core (andmepääs), Swashbuckle/Swagger (API docs); Moq (Testide repode mockimiseks).