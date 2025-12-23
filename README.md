# Plantilla de Backend .NET
Una plantilla completa de backend .NET 10 que utiliza .NET Aspire para desarrollo local y despliegue en Azure. Esta plantilla proporciona una API moderna y lista para la nube con autenticación, autorización e integración de base de datos.

## Descripción General

Esta plantilla incluye:

- **API Web .NET 10** con Entity Framework Core y PostgreSQL
- **Arquitectura de Corte Vertical (Vertical Slice Architecture)** con organización basada en características
- **Autenticación Keycloak** para seguridad basada en JWT
- **Manejo global de errores** para respuestas de API consistentes
- **Orquestación .NET Aspire** para desarrollo local
- **Lista para despliegue en Azure Container Apps**
- **Pipeline CI/CD** para GitHub Actions

## Requisitos Previos

Antes de comenzar, asegúrate de tener instaladas las siguientes herramientas:

- **[.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)** - El SDK más reciente de .NET
- **[Docker Desktop](https://www.docker.com/products/docker-desktop/)** - Para servicios en contenedores (PostgreSQL, Keycloak)
- **[.NET Aspire CLI](https://learn.microsoft.com/dotnet/aspire/cli/install)** - Para ejecutar la aplicación localmente
- **[Azure Developer CLI (azd)](https://learn.microsoft.com/en-us/azure/developer/azure-developer-cli/install-azd)** - Para despliegue en Azure

## Primeros Pasos

### Ejecutar el Proyecto Localmente

1. **Navega al directorio raíz** del proyecto
2. **Ejecuta la aplicación** usando .NET Aspire:
   ```bash
   dotnet run --project src/TemplateApp.AppHost
   ```
   O alternativamente:
   ```bash
   aspire run
   ```

3. **Accede al Panel de Aspire** usando la URL proporcionada en la salida de la terminal

### Probando la API

Una vez que la aplicación esté en ejecución, puedes probar la API usando:

- **Swagger UI**: Navega a http://localhost:5082/swagger para explorar y probar los endpoints de la API de forma interactiva
- **Panel de Aspire**: Monitorea la salud de la aplicación, logs y métricas a través del panel

### Autenticación con Keycloak

La plantilla utiliza Keycloak para autenticación. Una vez que la aplicación esté en ejecución:

#### Probando la API con Swagger UI

1. **Navega a Swagger UI** en http://localhost:5082/swagger
2. **Haz clic en el botón "Authorize"** en la interfaz de Swagger UI
3. **Completa el flujo OAuth2**:
   - Serás redirigido a la página de inicio de sesión de Keycloak
   - **Inicia sesión con**: `devuser` / `Password123!`
   - Después de la autenticación exitosa, serás redirigido de vuelta a Swagger UI
4. **Prueba los endpoints de la API**: Ahora puedes usar todos los endpoints de la API en Swagger UI con el token de acceso obtenido

#### Administrando Keycloak (Acceso de Administrador)

Si necesitas administrar el realm de Keycloak, clientes, scopes o usuarios:

1. **Accede a la Consola de Administración de Keycloak** desde el Panel de Aspire haciendo clic en el endpoint del servicio Keycloak
2. **Inicia sesión con credenciales de administrador**:
   - **Nombre de usuario**: `admin`
   - **Contraseña**: `admin`


## Despliegue en Azure

### Desplegar con Azure Developer CLI

1. **Inicia sesión en Azure**:
   ```bash
   azd auth login
   ```

2. **Inicializa el proyecto** (si aún no lo has hecho):
   ```bash
   azd init
   ```

3. **Despliega en Azure**:
   ```bash
   azd up
   ```

4. Sigue las indicaciones para:
   - Seleccionar tu suscripción de Azure
   - Elegir una región de despliegue
   - Proporcionar configuración específica del entorno

El despliegue aprovisionará:
- Entorno de Azure Container Apps
- Servidor Flexible de PostgreSQL
- Registro de Contenedores
- Identidad Administrada
- Todas las configuraciones necesarias de red y seguridad

## Pipelines CI/CD

### GitHub Actions

Para configurar CI/CD con GitHub Actions:

1. **Ejecuta el comando de configuración del pipeline**:
   ```bash
   azd pipeline config --provider github
   ```

2. **Sigue las indicaciones interactivas** para configurar:
   - Conexión al repositorio de GitHub
   - Autenticación de Azure (se recomienda Identidad Federada)
   - Configuración de despliegue y entornos

3. **Haz commit y push** de tus cambios para activar el pipeline

## Estructura del Proyecto

```
├── src/
│   ├── TemplateApp.Api/              # Proyecto principal de Web API
│   │   ├── Features/                 # Organización basada en características (Vertical Slice Architecture)
│   │   ├── Data/                     # Contexto y configuraciones de Entity Framework
│   │   ├── Models/                   # Modelos de dominio
│   │   └── Shared/                   # Componentes compartidos (auth, CORS, manejo de errores, etc.)
│   ├── TemplateApp.AppHost/          # Orquestación de .NET Aspire
│   └── TemplateApp.ServiceDefaults/  # Configuraciones de servicio compartidas
├── .github/workflows/                # Workflows de GitHub Actions
├── .devcontainer/                    # Configuración de contenedor de desarrollo
└── azure.yaml                       # Configuración de Azure Developer CLI
```

## Arquitectura

Esta plantilla sigue los principios de **Arquitectura de Corte Vertical (Vertical Slice Architecture)**, organizando el código por características en lugar de capas técnicas. La arquitectura está estructurada de la siguiente manera:

### Organización de Características

Cada característica (como `Items` o `Categories`) en la carpeta `Features/` contiene:

- **Endpoints de Característica** - Una clase principal de endpoints que agrupa y mapea todas las rutas relacionadas
- **Operaciones Individuales** - Cada operación (GetItems, CreateItem, UpdateItem, etc.) tiene su propia carpeta que contiene:
  - **Endpoint** - La definición del endpoint de la API mínima con toda la lógica de negocio en línea
  - **DTOs** - Modelos de solicitud/respuesta específicos para esa operación

### Estructura de Ejemplo

```
Features/
├── Items/
│   ├── ItemsEndpoints.cs           # Agrupa todos los endpoints relacionados con items
│   ├── Constants/                  # Constantes compartidas para la característica
│   ├── CreateItem/
│   │   ├── CreateItemEndpoint.cs   # Endpoint POST con lógica de negocio
│   │   └── CreateItemDtos.cs       # DTOs de solicitud/respuesta
│   ├── GetItems/
│   │   ├── GetItemsEndpoint.cs     # Endpoint GET de colección
│   │   └── GetItemsDtos.cs         # DTOs para paginación y filtrado
│   └── GetItem/
│       ├── GetItemEndpoint.cs      # Endpoint GET de un solo item
│       └── GetItemDtos.cs          # DTOs de respuesta de un solo item
```

### Principios Clave

Este enfoque promueve:
- **Operaciones autocontenidas** - Cada endpoint contiene su flujo de lógica completo
- **Cohesión de características** - Todas las operaciones relacionadas están agrupadas juntas
- **Dependencias mínimas** - Cada operación solo depende de lo que necesita
- **Pruebas fáciles** - Las operaciones individuales se pueden probar de forma aislada
- **Mantenimiento simple** - Los cambios en una operación no afectan a otras

## Instalando la Plantilla

Para usar esta plantilla para crear nuevos proyectos:

1. **Navega al directorio raíz de la plantilla**
2. **Instala la plantilla**:
   ```bash
   dotnet new install .\
   ```

### Usando la Plantilla

Una vez instalada, crea un nuevo proyecto usando la plantilla:

```bash
# Crear un nuevo proyecto en el directorio actual
dotnet new backend-blueprint

# Crear un nuevo proyecto con un nombre específico
dotnet new backend-blueprint -n MiBackendIncreible
```

### Parámetros de la Plantilla

La plantilla admite los siguientes parámetros:

- `-n|--name`: Nombre del proyecto (predeterminado: nombre del directorio actual)


## Configuración

### Desarrollo Local

La plantilla utiliza Keycloak para autenticación local. La configuración se maneja automáticamente a través del descubrimiento de servicios de .NET Aspire.

**Características clave habilitadas para desarrollo local:**
- **Manejo global de errores** - Respuestas de error consistentes en todos los endpoints
- **Configuración de CORS** - Configurada correctamente para desarrollo local
- **Health checks** - Endpoints de monitoreo de salud integrados
- **Logging y telemetría** - Integrado con el panel de .NET Aspire

### Producción

En producción (Azure), lo siguiente se configura automáticamente:
- Identidad Administrada para comunicación segura entre servicios
- Azure Database para PostgreSQL
- Container Apps para alojamiento escalable


## Licencia

Esta plantilla se proporciona tal cual para fines educativos y de desarrollo.