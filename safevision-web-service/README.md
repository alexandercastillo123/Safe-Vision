# SafeVision Platform

Sistema de monitoreo de fatiga y gestión de conductores para empresas de transporte.

## Requisitos del Sistema

- .NET 8.0 SDK
- MySQL 8.0 o superior

## Configuración de Base de Datos

### Desarrollo Local

Edita el archivo `SafeVisionPlatform/appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "server=localhost;user=root;password=tu_password;database=safevision"
  },
  "TokenSettings": {
    "Secret": "tu_clave_secreta_para_jwt_tokens_minimo_32_caracteres"
  }
}
```

### Producción

Para producción, configura las variables de entorno o actualiza `appsettings.Production.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "tu_connection_string_de_produccion"
  },
  "TokenSettings": {
    "Secret": "tu_clave_secreta_segura_de_produccion"
  }
}
```

## Ejecutar la Aplicación

```bash
cd SafeVisionPlatform
dotnet restore
dotnet run
```

La aplicación estará disponible en:
- HTTP: http://localhost:5272
- HTTPS: https://localhost:7049
- Swagger UI: https://localhost:7049/swagger

## Ejecutar las Pruebas

### Todas las pruebas:
```bash
cd SafeVisionPlatform.Tests
dotnet test
```

### Solo pruebas unitarias:
```bash
dotnet test --filter "FullyQualifiedName~UnitTests"
```

### Solo pruebas de integración:
```bash
dotnet test --filter "FullyQualifiedName~IntegrationTests"
```

### Pruebas por bounded context:
```bash
dotnet test --filter "FullyQualifiedName~Driver"
dotnet test --filter "FullyQualifiedName~IAM"
dotnet test --filter "FullyQualifiedName~Trip"
dotnet test --filter "FullyQualifiedName~Management"
dotnet test --filter "FullyQualifiedName~FatigueMonitoring"
```

## Estructura del Proyecto

```
SafeVisionPlatform/
├── Driver/           # Gestión de conductores
├── IAM/             # Autenticación y autorización
├── Trip/            # Gestión de viajes
├── Management/      # Administración
├── FatigueMonitoring/  # Monitoreo de fatiga
└── Shared/          # Componentes compartidos

SafeVisionPlatform.Tests/
├── UnitTests/       # Pruebas unitarias
└── IntegrationTests/  # Pruebas de integración
```

## Tecnologías Utilizadas

- **Framework**: ASP.NET Core 8.0
- **Base de Datos**: MySQL con Entity Framework Core
- **Autenticación**: JWT (JSON Web Tokens)
- **Arquitectura**: Domain-Driven Design (DDD)
- **Testing**: xUnit
- **Documentación API**: Swagger/OpenAPI

## Configuración de Seguridad

⚠️ **IMPORTANTE**: Antes de desplegar en producción:

1. Cambia el `TokenSettings.Secret` por una clave segura de al menos 32 caracteres
2. Usa variables de entorno para credenciales sensibles
3. Configura HTTPS en producción
4. Revisa la política de CORS según tus necesidades

