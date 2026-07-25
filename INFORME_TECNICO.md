# EY Risk Screening

## Informe técnico

**Autor:** Carlos Matthew Gonzales Valverde  
**Fecha:** 25 de julio de 2026  
**Proyecto:** EY Risk Screening

---

## Índice

1. [Portada](#1-portada)
2. [Resumen ejecutivo](#2-resumen-ejecutivo)
3. [Objetivos](#3-objetivos)
4. [Alcance y cumplimiento de la prueba](#4-alcance-y-cumplimiento-de-la-prueba)
5. [Arquitectura general](#5-arquitectura-general)
6. [Tecnologías](#6-tecnologías)
7. [Ejercicio 1: API de screening](#7-ejercicio-1-api-de-screening)
8. [Fuentes externas](#8-fuentes-externas)
9. [Normalización y scoring](#9-normalización-y-scoring)
10. [Autenticación y seguridad](#10-autenticación-y-seguridad)
11. [Ejercicio 2: SPA de proveedores](#11-ejercicio-2-spa-de-proveedores)
12. [Gestión de proveedores](#12-gestión-de-proveedores)
13. [Modal y tablas de screening](#13-modal-y-tablas-de-screening)
14. [Persistencia y migraciones](#14-persistencia-y-migraciones)
15. [Pruebas y calidad](#15-pruebas-y-calidad)
16. [Contenedorización](#16-contenedorización)
17. [Despliegue en Azure](#17-despliegue-en-azure)
18. [Colección Postman](#18-colección-postman)
19. [Ejecución local](#19-ejecución-local)
20. [Despliegue](#20-despliegue)
21. [Limitaciones](#21-limitaciones)
22. [Mejoras futuras](#22-mejoras-futuras)
23. [URLs](#23-urls)
24. [Conclusiones](#24-conclusiones)

## 1. Portada

**EY Risk Screening** integra una API de consulta de riesgo con una aplicación web para gestionar proveedores y ejecutar búsquedas sobre fuentes externas. Este documento describe el alcance implementado, las decisiones técnicas, las validaciones realizadas y el despliegue.

## 2. Resumen

La solución permite registrar proveedores y someter su razón social a un screening contra Offshore Leaks, World Bank y OFAC. El resultado presenta coincidencias candidatas, puntajes y atributos propios de cada fuente para que un analista de cumplimiento realice la revisión correspondiente. El sistema no determina fraude, sanción ni incumplimiento de forma automática.

Los dos ejercicios se integraron en un único flujo: una SPA React administra proveedores y consume una API ASP.NET Core protegida con JWT; la API consulta fuentes externas, calcula similitud, conserva resultados parciales y persiste las ejecuciones en Azure SQL. El backend se ejecuta en un contenedor con Chromium por la dependencia de Playwright utilizada para World Bank.

La solución se desplegó en Azure Container Apps y Azure Static Web Apps. La validación del backend terminó con **559 pruebas automatizadas aprobadas de 559 ejecutadas**. También se preparó una colección Postman ordenada para comprobar salud, autenticación, CRUD, screening, persistencia y limpieza.

## 3. Objetivos

### Objetivo general

Implementar una solución para registrar proveedores y realizar screenings de riesgo contra listas externas, identificando coincidencias candidatas para revisión posterior.

### Objetivos específicos

- Exponer una REST API autenticada para screenings y gestión de proveedores.
- Consultar entre una y tres fuentes por ejecución.
- Aplicar normalización y scoring configurables.
- Mantener resultados parciales si una fuente falla o excede su tiempo.
- Persistir proveedores y ejecuciones para trazabilidad técnica.
- Proporcionar una SPA con formularios, tablas, filtros, paginación y acciones de negocio.
- Automatizar validaciones y ofrecer artefactos reproducibles para pruebas.
- Publicar frontend, backend y base de datos en Azure.

## 4. Alcance y cumplimiento de la prueba

El Ejercicio 1 se resolvió mediante la API de screening, integraciones con tres fuentes, scraping con Playwright para World Bank, autenticación, validaciones, errores estandarizados, rate limiting y una colección Postman ejecutable.

El Ejercicio 2 utiliza el mismo backend y añade una SPA React para el CRUD de proveedores. Desde el listado se puede abrir un modal, seleccionar de una a tres fuentes y revisar los resultados en tablas. La aplicación incorpora búsqueda, filtros, ordenamiento, paginación desde servidor y despliegue cloud.

La relación entre ambos ejercicios es directa: el proveedor seleccionado aporta exclusivamente su `legalName` como `entityName` al endpoint de screening. El resto de sus datos se conserva como contexto visual y no altera la consulta.

## 5. Arquitectura general

La solución se compone de:

1. Una SPA React publicada en Azure Static Web Apps.
2. Una REST API ASP.NET Core publicada en Azure Container Apps.
3. Una base de datos Azure SQL.
4. Las fuentes Offshore Leaks, World Bank y OFAC.
5. Azure Container Registry para almacenar la imagen versionada del backend.

El frontend consume directamente la API pública mediante HTTPS. El backend sigue un enfoque de DDD pragmático y Clean Architecture, separando dominio, aplicación, infraestructura y exposición HTTP. El frontend utiliza una organización feature-based para autenticación, proveedores, screening, configuración compartida, componentes, cliente HTTP, rutas y layout.

![Diagrama C4 de contexto](images/01-arquitectura-contexto.png)

*Figura 1. Diagrama C4 de contexto de EY Risk Screening.*

![Diagrama C4 de contenedores](images/02-arquitectura-contenedores.png)

*Figura 2. Diagrama C4 de contenedores de EY Risk Screening.*

![Diagrama C4 de componentes del backend](images/03-arquitectura-componentes-backend.png)

*Figura 3. Componentes principales de la API REST.*


## 6. Tecnologías

| Área | Tecnologías |
|---|---|
| Backend | .NET 10, ASP.NET Core, Kestrel, Entity Framework Core, ASP.NET Core Identity, JWT Bearer, Swagger/OpenAPI, ProblemDetails, rate limiting y health checks |
| Integraciones | Playwright, Chromium, servicios oficiales de ICIJ y datasets XML oficiales de OFAC |
| Frontend | React 19, TypeScript, Vite, Material UI, React Router, TanStack Query, Axios, React Hook Form y Zod |
| Datos | SQL Server y Azure SQL Database |
| Contenedores | Docker y tini |
| Cloud y DevOps | Azure Container Registry, Azure Container Apps, Azure Static Web Apps, GitHub Actions y Git |

## 7. Ejercicio 1: API de screening

El endpoint principal es:

```http
POST /api/v1/screenings
```

Ejemplo de solicitud:

```json
{
  "entityName": "ERNST & YOUNG LLP",
  "sources": [
    "OffshoreLeaks",
    "WorldBank",
    "Ofac"
  ]
}
```

La operación acepta el nombre de una entidad y entre una y tres fuentes. Ejecuta las consultas de forma controlada, calcula coincidencias, limita los resultados devueltos, persiste la ejecución y conserva las respuestas exitosas aunque otra fuente falle, no esté disponible o exceda el tiempo máximo.

La consulta posterior se realiza mediante:

```http
GET /api/v1/screenings/{runId}
```

La respuesta global contiene `runId`, nombres original y normalizado, fechas de solicitud y finalización, duración total, estado, hits, resultados devueltos y desglose por fuente. Los estados globales son `Completed`, `PartiallyCompleted` y `Failed`.

Cada fuente informa `source`, `status`, `matchThreshold`, `hits`, `returnedResults`, `durationMs`, `error` y `matches`. Sus estados posibles son `Succeeded`, `TimedOut`, `Unavailable` y `Failed`; los códigos de error contemplados son `SourceTimedOut`, `GlobalTimeout`, `SourceUnavailable` y `SourceFailed`.

Cada coincidencia incluye:

- `referenceId`;
- `name` y `normalizedName`;
- `overallScore`;
- `tokenSimilarity`;
- `editSimilarity`;
- `isExactMatch`;
- `attributes`.

## 8. Fuentes externas

### Offshore Leaks

La integración utiliza la infraestructura oficial de ICIJ mediante servicios de reconciliación y extensión de datos. Los atributos mínimos son `Entity`, `Jurisdiction`, `Linked To` y `Data From`; también admite datos dinámicos como `SchemaType`, `LinkedToCount`, `LinkedToOmittedCount` y `DataRetrievedAtUtc`.

El caso verificado `APPLEBY SERVICES (BERMUDA) LTD.` produjo coincidencia exacta, coincidencia aproximada, scores diferenciados y atributos dinámicos.

![Screening de Offshore Leaks](images/16-screening-offshore-leaks.png)


### World Bank

World Bank se implementó mediante automatización de navegador y scraping del DOM con Playwright y Chromium. La primera consulta puede requerir abrir Chromium y recuperar el contenido; las siguientes pueden reutilizar un snapshot o caché temporal para reducir el tiempo de respuesta.

Los atributos mínimos son `Firm Name`, `Address`, `Country`, `From Date`, `To Date` y `Grounds`. Se observaron además `OriginalFirmName`, `AdditionalFirmInfo` y `DataRetrievedAtUtc`.

El caso `ERNST & YOUNG LLP` produjo coincidencia exacta, score 100, dirección, país, periodo de inhabilitación, grounds e información adicional.

![Screening de World Bank](images/15-screening-world-bank.png)


### OFAC

La integración OFAC consume datasets XML oficiales. Sus atributos incluyen `Name`, `Address`, `Type`, `Program(s)`, `List` y `Score`.

El caso `ALL WIN SHIPPING MANAGEMENT LIMITED` produjo coincidencia exacta, score 100, lista SDN y programa `IRAN-EO13846`.

![Screening de OFAC](images/17-screening-ofac.png)



## 9. Normalización y scoring

Antes de comparar nombres, el sistema reduce diferencias irrelevantes de formato mediante normalización. El cálculo combina similitud por tokens y distancia de edición en `tokenSimilarity`, `editSimilarity` y `overallScore`.

Las fuentes verificadas utilizan un umbral configurable de 80. Una coincidencia es exacta cuando los nombres normalizados son iguales; es aproximada cuando no son idénticos, pero el score alcanza el umbral. Estos resultados son candidatos que requieren revisión humana.

## 10. Autenticación y seguridad

El inicio de sesión se realiza en:

```http
POST /api/v1/auth/login
```

```json
{
  "userName": "string",
  "password": "string"
}
```

La respuesta incluye `accessToken`, `tokenType`, `expiresIn` y `expiresAtUtc`. La API utiliza JWT Bearer, roles `Admin` y `Analyst`, y una expiración aproximada de 30 minutos. No existe refresh token. Los endpoints protegidos exigen Bearer token y las credenciales inválidas producen un mensaje genérico.

El rate limiting configurado es:

- login: 10 solicitudes por 60 segundos por IP;
- screening: 20 solicitudes por 60 segundos por usuario autenticado.

Los errores siguen `ProblemDetails` o `ValidationProblemDetails` y contemplan 400, 401, 403, 404, 409, 429, 500, 502, 503 y 504. No se exponen contraseñas, stack traces ni detalles sensibles.

El administrador inicial se creó con un bootstrap temporal. Tras su creación se deshabilitó `BootstrapAdmin__Enabled`, se retiraron las variables de usuario y contraseña y se eliminó el secreto temporal.

## 11. Ejercicio 2: SPA de proveedores

La aplicación es una SPA React con las rutas:

- `/login`;
- `/suppliers`;
- `/suppliers/new`;
- `/suppliers/:supplierId`;
- `/suppliers/:supplierId/edit`.

React Router cambia las vistas sin recargar el documento. Azure Static Web Apps aplica un navigation fallback hacia `index.html`, lo que permite abrir y recargar rutas internas. Tras el login se navega directamente al listado; no existe un dashboard separado. Tampoco se ofrece recuperación de contraseña ni historial visible de screenings porque esas funciones no forman parte de la interfaz implementada.

La sesión guarda `accessToken`, `tokenType`, `expiresAtUtc` y `userName` en `localStorage`, bajo la clave `ey-risk-screening.auth.v1`. La aplicación valida su estructura y expiración, sincroniza login y logout entre pestañas con el evento `storage`, limpia la sesión ante 401 y elimina la caché protegida de TanStack Query.

La contraseña no se almacena y el JWT no se imprime. El rol visual no se considera autoridad de seguridad. No se usa `dangerouslySetInnerHTML`.

La experiencia incluye skeletons, estados vacíos, mensajes de error, toasts, prevención de doble envío, validación con React Hook Form y Zod, drawer móvil, tablas adaptables, acceso por teclado, foco visible y errores asociados a los campos.

![Login desplegado](images/12-login-produccion.png)


![Vista responsive móvil](images/19-responsive-mobile.png)



## 12. Gestión de proveedores

La API expone:

```http
GET    /api/v1/suppliers
POST   /api/v1/suppliers
GET    /api/v1/suppliers/{supplierId}
PUT    /api/v1/suppliers/{supplierId}
DELETE /api/v1/suppliers/{supplierId}
```

| Campo | Regla |
|---|---|
| `legalName` | Entre 2 y 200 caracteres |
| `commercialName` | Entre 2 y 200 caracteres |
| `taxId` | Exactamente 11 dígitos ASCII |
| `phoneNumber` | Entre 7 y 30 caracteres |
| `email` | Formato válido y máximo 254 caracteres |
| `website` | URL absoluta HTTP o HTTPS |
| `physicalAddress` | Entre 2 y 500 caracteres |
| `country` | Selector obligatorio |
| `annualBillingUsd` | Número no negativo y máximo dos decimales |
| `lastEditedAtUtc` | Administrado por el servidor |

El Tax ID se mantiene como string para preservar ceros iniciales. La facturación se envía como número y se presenta en USD; el sitio web aparece como enlace.

El listado usa una tabla ordenada inicialmente por última edición descendente. Implementa búsqueda, filtro por país, ordenamiento y paginación desde servidor, y sincroniza filtros y página con la URL. Las acciones independientes son Ver, Editar, Eliminar y Screening. La fila completa también navega al detalle sin interferir con esas acciones.

![Listado de proveedores](images/13-listado-proveedores.png)


![Formulario de proveedor](images/14-formulario-proveedor.png)



## 13. Modal y tablas de screening

El modal conserva como contexto `legalName`, `commercialName`, `taxId` y `country`. La conexión con la API utiliza exclusivamente:

```text
selectedSupplier.legalName → entityName
```

El usuario selecciona entre una y tres fuentes: Offshore Leaks, World Bank y OFAC. Los resultados se organizan en una tabla de resumen por fuente, una tabla de coincidencias candidatas y un detalle expandible.

La tabla consolidada muestra fuente, entidad, tipo de coincidencia, score, estado y acceso al detalle. Este último incluye referencia, nombre normalizado, similitud por tokens, similitud de edición, umbral y atributos dinámicos.

La interfaz distingue completado, completado parcialmente, fallido, sin resultados, timeout, fuente no disponible, coincidencia exacta y coincidencia aproximada.

![Tabla consolidada de screening](images/18-screening-tabla-resultados.png)



## 14. Persistencia y migraciones

La persistencia utiliza Azure SQL Database:

- servidor: `sql-ey-risk-screening-carlos.database.windows.net`;
- base de datos: `sqldb-ey-risk-screening-dev`;
- nivel: Basic, 5 DTU, 2 GB.

Las tablas principales son las de ASP.NET Core Identity, `dbo.Suppliers`, `screening.ScreeningRuns`, `screening.ScreeningSourceResults`, `screening.ScreeningMatches` y `dbo.__EFMigrationsHistory`.

Las migraciones aplicadas fueron:

- `20260722101752_InitialIdentity`;
- `20260723055649_AddScreeningHistory`;
- `20260725040509_AddSuppliers`.

Las migraciones se aplican explícitamente durante la preparación del entorno. La aplicación no ejecuta `Database.Migrate` al iniciar, evitando cambios involuntarios en producción. Los screenings se conservan para trazabilidad técnica, aunque la SPA no presenta una pantalla de historial.

![Modelo de datos](images/04-modelo-datos.png)


![Migraciones aplicadas](images/05-migraciones-efcore.png)


![Azure SQL Database](images/07-azure-sql.png)


## 15. Pruebas y calidad

La ejecución global verificada del backend terminó con **559 pruebas aprobadas de 559 ejecutadas**. Esta cifra corresponde a la suite completa; no se dispone de un reparto confirmado por módulo ni de un porcentaje de cobertura.

La suite permitió validar de forma automatizada lógica y flujos relacionados con:

- autenticación y autorización;
- validaciones y proveedores;
- screening, normalización y scoring;
- manejo de fuentes y resultados parciales;
- persistencia, integración y errores;
- rate limiting y preparación para Azure.

El workflow de CI del backend se denomina `build-and-test` y se ejecuta en pushes y pull requests.

Las comprobaciones del frontend incluyeron `npm run lint`, `npm run build`, `git diff --check`, login real, sesión, rutas protegidas, CRUD, búsqueda, filtros, ordenamiento, paginación y screening con una, dos y tres fuentes. También se revisaron coincidencias exactas y aproximadas, cero resultados, responsive, navegación entre pestañas, despliegue real, CORS y rutas SPA.

Los casos manuales verificados fueron:

| Fuente | Entidad | Resultado observado |
|---|---|---|
| World Bank | `ERNST & YOUNG LLP` | Coincidencia exacta, score 100 |
| Offshore Leaks | `APPLEBY SERVICES (BERMUDA) LTD.` | Coincidencia exacta y aproximada |
| OFAC | `ALL WIN SHIPPING MANAGEMENT LIMITED` | Coincidencia exacta, score 100 |

También se comprobaron manualmente búsquedas sin coincidencias, persistencia por `runId`, health checks, respuestas `Completed`, estados por fuente y los despliegues de frontend y backend. Los escenarios `PartiallyCompleted` y los estados de error por fuente están cubiertos por la suite automatizada y por el manejo implementado en la interfaz.

![Resultado de 559 pruebas](images/06-pruebas-backend-559.png)



![CI del backend](images/08-github-actions-backend.png)



![Build y despliegue del frontend](images/11-github-actions-frontend.png)



![Health checks](images/20-health-checks.png)


## 16. Contenedorización

El backend se desplegó como imagen Docker porque World Bank necesita Playwright y Chromium. La imagen contiene runtime .NET, API, navegador, librerías necesarias, `tini` y un usuario no root. Expone internamente el puerto 8080.

La imagen validada fue `ey-risk-screening-api:1.0.0`; no se utilizó `latest`. Antes de publicarla se comprobó localmente y se verificó que su digest en Azure Container Registry correspondiera a la imagen correcta.

El contenedor aporta un entorno reproducible, dependencias controladas, ejecución headless, independencia de la máquina local, coherencia en Linux, manejo adecuado del proceso mediante `tini` y ejecución sin privilegios de root.

## 17. Despliegue en Azure

Los recursos pertenecen al grupo `rg-ey-risk-screening-dev`.

### Azure Container Registry

El registro `acreydevcarlos2026`, SKU Basic, contiene el repositorio `ey-risk-screening-api` con el tag `1.0.0`. El usuario administrador está deshabilitado; la autorización usa RBAC, `AcrPush` para la publicación y `AcrPull` para la identidad de Container Apps. La red pública está habilitada y el cifrado es administrado por Microsoft.

![Azure Container Registry](images/09-azure-container-registry.png)


### Azure Container Apps

El entorno `cae-ey-risk-screening-dev` aloja `ca-ey-risk-screening-api-dev` en Chile Central. La aplicación usa una imagen privada, 1 CPU, 2 GiB, puerto 8080, HTTPS público, mínimo de 1 réplica, máximo de 1 réplica y revisiones en modo Single.

`ASPNETCORE_ENVIRONMENT` está en `Production`, OpenAPI está habilitado y los secretos están separados de las variables de entorno. Se configuraron probes de liveness y readiness.

Los orígenes CORS permitidos son:

- `http://localhost:5173`;
- `https://ashy-sky-073db3510.7.azurestaticapps.net`.

No se utiliza comodín.

![Azure Container App](images/10-azure-container-app.png)



### Azure Static Web Apps

La SPA se publica como `swa-ey-risk-screening-frontend-dev` en el plan Free, conectada al repositorio `EY-Prueba/ey-risk-screening-frontend` y la rama `main`.

La configuración de build usa `/` como ubicación de la aplicación, API vacía, `dist` como salida y `npm run build`. GitHub Actions proporciona `VITE_API_BASE_URL` durante la compilación y despliega automáticamente al actualizar `main`.

`public/staticwebapp.config.json` contiene navigation fallback a `index.html`, exclusión de assets y encabezados Content Security Policy, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy` y `Permissions-Policy`.

![Azure Static Web App](images/22-azure-static-web-app.png)


## 18. Colección Postman

Los artefactos se entregan en:

- [Colección EY Risk Screening](postman/EY-Risk-Screening.postman_collection.json)
- [Environment de desarrollo](postman/EY-Risk-Screening-Dev.postman_environment.json)

La colección **EY Risk Screening** está organizada en Health, Autenticación, Proveedores, Screening y Limpieza. El environment **EY Risk Screening - Dev** define `baseUrl`, `userName`, `password`, `accessToken`, `supplierId`, `screeningRunId` y `testTaxId`.

La autenticación general es Bearer mediante `{{accessToken}}`; login y health checks usan `noauth`. El login guarda el token. La creación genera un Tax ID de 11 dígitos con prefijo `20` y los últimos nueve dígitos de `Date.now()`, y conserva el `supplierId`. Los screenings guardan `screeningRunId`.

Los tests comprueban estados HTTP, paginación, creación, actualización, conflicto 409, contrato de screening, consulta persistida por `runId`, validación 400, eliminación 204 y comprobación 404. Las validaciones de fuentes se centran en contrato, estructura y estados para no depender de que un registro externo permanezca invariable. El proveedor temporal se elimina al finalizar.

Antes de ejecutar en Collection Runner se debe seleccionar el environment y completar `userName` y `password`. Para la demostración puede utilizarse la cuenta indicada en la sección de URLs y acceso demo. Los valores sensibles y temporales se mantienen vacíos dentro de los archivos exportados.

![Ejecución de la colección Postman](images/23-postman-runner.png)

*Figura 4. Ejecución completa de la colección en Postman Collection Runner.*

![Swagger y OpenAPI](images/24-swagger-openapi.png)

*Figura 5. Documentación y prueba interactiva del contrato OpenAPI en Swagger.*

## 19. Ejecución local

### Backend

Se requiere .NET 10. Deben configurarse una cadena de conexión y una clave de firma JWT mediante mecanismos locales seguros, sin incorporarlas al control de versiones. Después se aplican explícitamente las migraciones, se ejecuta la API y se revisa su contrato en Swagger.

### Frontend

Instalar dependencias:

```powershell
npm install
```

Crear `.env.local`:

```dotenv
VITE_API_BASE_URL=https://ca-ey-risk-screening-api-dev.purplebeach-4fc14fd9.chilecentral.azurecontainerapps.io
```

Ejecutar y validar:

```powershell
npm run dev
npm run lint
npm run build
```

Abrir `http://localhost:5173`. El backend debe permitir ese origen mediante CORS.

## 20. Despliegue

El proceso de despliegue sigue este orden:

1. Crear Azure SQL y configurar su firewall.
2. Aplicar explícitamente las migraciones.
3. Construir y validar la imagen Docker.
4. Crear ACR y publicar la imagen con una versión explícita.
5. Crear Container Apps Environment y asignar `AcrPull`.
6. Crear Container App con secretos y variables separados.
7. Configurar ingress HTTPS hacia el puerto 8080.
8. Validar liveness y readiness.
9. Crear Static Web App y conectarla con GitHub.
10. Configurar el build de Vite y proporcionar `VITE_API_BASE_URL`.
11. Agregar el dominio final del frontend al CORS de la API.
12. Validar autenticación, CRUD y screening de extremo a extremo.

## 21. Limitaciones

- Las fuentes externas pueden cambiar su estructura, disponibilidad o resultados.
- World Bank depende de Playwright, Chromium y scraping del DOM.
- El caché o snapshot puede contener información recuperada previamente.
- Las coincidencias no sustituyen la revisión humana.
- El JWT se almacena en `localStorage` por compatibilidad con la arquitectura actual; ante XSS podría ser leído.
- No existen refresh token, recuperación de contraseña ni historial visible de screenings.
- El plan Free de Static Web Apps es adecuado para la prueba, no necesariamente para operación empresarial.
- La configuración actual mantiene el backend entre 1 y 1 réplica, suficiente para la demostración, pero sin escalado horizontal adicional.

## 22. Mejoras futuras

- Adoptar cookie HttpOnly o un patrón BFF.
- Incorporar refresh token o una sesión administrada.
- Centralizar observabilidad con Application Insights.
- Usar colas para screenings de larga duración y reintentos configurables.
- Medir disponibilidad, duración y errores por fuente.
- Añadir un panel de auditoría.
- Configurar dominio personalizado.
- Administrar infraestructura como código.
- Automatizar el pipeline del backend.
- Formalizar rotación de secretos.
- Añadir pruebas end-to-end automatizadas.

Estas opciones son evoluciones razonables para un entorno productivo y no requisitos incumplidos de la prueba.

## 23. URLs

| Recurso | URL |
|---|---|
| Frontend | <https://ashy-sky-073db3510.7.azurestaticapps.net> |
| Backend | <https://ca-ey-risk-screening-api-dev.purplebeach-4fc14fd9.chilecentral.azurecontainerapps.io> |
| Swagger | <https://ca-ey-risk-screening-api-dev.purplebeach-4fc14fd9.chilecentral.azurecontainerapps.io/swagger/index.html> |
| Health liveness | <https://ca-ey-risk-screening-api-dev.purplebeach-4fc14fd9.chilecentral.azurecontainerapps.io/health/live> |
| Health readiness | <https://ca-ey-risk-screening-api-dev.purplebeach-4fc14fd9.chilecentral.azurecontainerapps.io/health/ready> |
| Repositorio backend | <https://github.com/EY-Prueba/ey-risk-screening-backend> |
| Repositorio frontend | <https://github.com/EY-Prueba/ey-risk-screening-frontend> |

### Credenciales de demostración

Para la evaluación técnica se habilitó una cuenta de demostración:

```text
Usuario: admin
Contraseña: Hola1234567890123$
```

Esta credencial se incluye únicamente para facilitar la revisión del sistema desplegado. Debe rotarse o deshabilitarse al finalizar el proceso de evaluación y no debe reutilizarse en otros entornos.

## 24. Conclusiones

EY Risk Screening integra los dos ejercicios en un flujo único: una SPA operativa administra proveedores y consume una API separada para consultar tres fuentes reales. La solución normaliza nombres, calcula scores, mantiene resultados parciales y persiste tanto la operación de proveedores como la trazabilidad técnica de screenings.

La seguridad contempla JWT, roles, rate limiting, CORS explícito y errores sin detalles sensibles. El backend se empaquetó con Docker, Playwright y Chromium y se publicó junto con el frontend y Azure SQL. La ejecución automatizada verificada fue de 559 pruebas aprobadas de 559 ejecutadas, complementada con validaciones manuales y de despliegue.

La colección Postman permite repetir los flujos principales y limpiar los datos temporales. Con ello se cubre el alcance descrito para ambos ejercicios, manteniendo una distinción esencial: las coincidencias son candidatos de riesgo y siempre quedan sujetas a revisión humana.
