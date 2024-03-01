## Add dependencies
```
dotnet add package Polly
dotnet add package Microsoft.Extensions.Http.Polly
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol

dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL.Design
```

## Database migration
```
dotnet ef migrations add InitialCreate
dotnet ef database update
```


## Run
```
dotnet restore
dotnet run
```