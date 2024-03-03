## Add dependencies
```
dotnet add package Polly
dotnet add package Microsoft.Extensions.Http.Polly
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol

dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL.Design

dotnet add package prometheus-net
dotnet add package prometheus-net.AspNetCore
dotnet add package prometheus-net.NetFramework.AspNet
dotnet add package prometheus-net.AspNetCore.Grpc
```

## Database migration with EFCore
```
dotnet tool install -g dotnet-ef
dotnet tool update -g dotnet-ef

dotnet ef migrations add InitialCreate
dotnet ef database update
```


## Run
```
dotnet restore
dotnet run
```

## Access to postgres
```
$psql -h localhost -U user -d demo
```