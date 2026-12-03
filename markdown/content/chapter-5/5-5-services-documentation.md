# 5.5. Documentación de Servicios (APIs)

Esta sección está escrita para una persona que llega por primera vez al proyecto y quiere **consumir las APIs de AniTec**: dónde está la documentación, cómo autenticarse, qué hace cada operación y qué respuestas esperar. La base es la documentación OpenAPI que publica cada servicio con Swagger, completada con lo que el Swagger todavía no declara (roles, validaciones y códigos de error), tomado del código. El 02/12/2026 se hizo un recorrido de 77 llamadas contra el entorno local con Docker Compose; los ejemplos de esta sección salen de ese recorrido.

## 5.5.1. Servicios y direcciones

AniTec tiene dos servicios detrás de un API Gateway. **Todas las llamadas se hacen a la dirección del gateway**; él envía cada ruta al servicio que corresponde.

| Servicio | Rutas | Swagger (documentación interactiva) | Documento OpenAPI |
|---|---|---|---|
| Núcleo (`AniTec Platform`), 77 operaciones | `/api/v1/**` y `/uploads/**` | [https://ca-gateway.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io/swagger](https://ca-gateway.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io/swagger/index.html) | [`anitec-core.json`](../../assets/openapi/anitec-core.json) |
| Suscripciones (`AniTec Subscriptions`), 17 operaciones | `/api/v1/subscription-plans/**` y `/api/v1/subscriptions/**` | [https://ca-subscriptions.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io/swagger](https://ca-subscriptions.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io/swagger/index.html) | [`anitec-subscriptions.json`](../../assets/openapi/anitec-subscriptions.json) |

- **Dirección base en Azure:** `https://ca-gateway.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io`
- **Dirección base en local** (Docker Compose, ver el README de `anitec-backend`): `http://localhost:8080`
- El Swagger de suscripciones se publica en la dirección propia de ese servicio, no en la del gateway; las llamadas, en cambio, se hacen siempre al gateway. En local, el Swagger de suscripciones no está expuesto: se usa el archivo OpenAPI.
- El entorno de Azure se paga por uso y el equipo puede detenerlo: si no responde, usar el entorno local.

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-core-azure.png" alt="Swagger del núcleo publicado en Azure" width="800">
  <p><i><b>Fuente</b>: Swagger UI del núcleo publicado en Azure, con el botón <code>Authorize</code> y los grupos de operaciones (02/12/2026).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-subscriptions-azure.png" alt="Swagger del servicio de suscripciones en Azure" width="800">
  <p><i><b>Fuente</b>: Swagger UI del servicio de suscripciones publicado en Azure (02/12/2026).</i></p>
</div>

## 5.5.2. Cómo empezar a consumir las APIs

Son tres pasos: **crear una cuenta, iniciar sesión para obtener el token y enviar el token en cada llamada**. Las capturas se hicieron en el entorno local con datos de prueba; el token y la contraseña aparecen ocultos.

### Opción A: desde Swagger, sin instalar nada

1. Abrir el Swagger del núcleo. Para una cuenta nueva, abrir `POST /api/v1/authentication/sign-up`, pulsar **Try it out**, completar los datos y pulsar **Execute**.

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-sign-up.png" alt="Operación de registro en Swagger" width="800">
  <p><i><b>Fuente</b>: La operación de registro en el Swagger de Azure, con los campos que recibe.</i></p>
</div>

2. Abrir `POST /api/v1/authentication/sign-in`, pulsar **Try it out**, escribir usuario y contraseña y pulsar **Execute**. Copiar el valor de `token` de la respuesta.

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-paso-1-sign-in.png" alt="Inicio de sesión ejecutado en Swagger" width="700">
  <p><i><b>Fuente</b>: Paso 1: el inicio de sesión devuelve el token (oculto en la captura).</i></p>
</div>

3. Pulsar **Authorize**, pegar el token (sin escribir `Bearer`) y confirmar.

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-paso-2-authorize.png" alt="Ventana Authorize de Swagger" width="450">
  <p><i><b>Fuente</b>: Paso 2: ventana <code>Authorize</code>.</i></p>
</div>

4. Ejecutar cualquier operación: Swagger agrega la cabecera `Authorization` por sí solo.

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-paso-3-hatos.png" alt="Consulta de hatos con el token" width="700">
  <p><i><b>Fuente</b>: Paso 3: <code>GET /api/v1/herds</code> con el token responde 200.</i></p>
</div>

Sin token, la misma operación responde 401:

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-sin-token-401.png" alt="Consulta sin token" width="700">
  <p><i><b>Fuente</b>: La misma consulta sin token: 401 <code>Missing or invalid token</code>.</i></p>
</div>

El Swagger de suscripciones se usa igual, con el mismo token: abrirlo en su dirección, pulsar **Authorize** y ejecutar. Su botón **Try it out** llama directamente a ese servicio.

### Opción B: desde la terminal

Con `curl` (Linux, macOS o Git Bash):

```bash
BASE="https://ca-gateway.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io"

# 1. crear la cuenta (una sola vez)
curl -X POST "$BASE/api/v1/authentication/sign-up" -H "Content-Type: application/json" \
  -d '{"username":"<usuario>","password":"<clave>","fullName":"Ana Demo","role":"Rancher","email":"<correo>"}'

# 2. iniciar sesion y copiar el campo "token" de la respuesta
curl -X POST "$BASE/api/v1/authentication/sign-in" -H "Content-Type: application/json" \
  -d '{"username":"<usuario>","password":"<clave>"}'

# 3. usar el token
curl "$BASE/api/v1/herds" -H "Authorization: Bearer <token>"
```

Con PowerShell:

```powershell
$base = "https://ca-gateway.ambitiousbeach-b230ce78.eastus2.azurecontainerapps.io"
$cuenta = @{ username = "<usuario>"; password = "<clave>"; fullName = "Ana Demo"; role = "Rancher" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "$base/api/v1/authentication/sign-up" -ContentType "application/json" -Body $cuenta

$acceso = @{ username = "<usuario>"; password = "<clave>" } | ConvertTo-Json
$sesion = Invoke-RestMethod -Method Post -Uri "$base/api/v1/authentication/sign-in" -ContentType "application/json" -Body $acceso
$cabeceras = @{ Authorization = "Bearer $($sesion.token)" }

Invoke-RestMethod -Uri "$base/api/v1/herds" -Headers $cabeceras
```

Sustituir `<usuario>`, `<clave>` y `<correo>` por los propios. No guardar contraseñas ni tokens en el repositorio.

### Opción C: desde Postman u otra herramienta

Las herramientas que leen OpenAPI pueden importar los dos archivos JSON de la tabla de 5.5.1 y generar la colección de operaciones. Después hay que indicar la dirección base y la autorización de tipo **Bearer Token** con el token del paso 2. Esta opción no se probó en este corte.

## 5.5.3. Reglas comunes

| Tema | Regla |
|---|---|
| Versión | Todas las rutas empiezan en `/api/v1`. Otra versión responde 400 `Unsupported API version`. |
| Autenticación | `Authorization: Bearer <token>`. El token vence a los 7 días. |
| Roles | `Rancher` (ganadero) y `Veterinarian` (veterinario). Se fijan al registrarse. |
| Datos de otros | Un recurso de otro usuario responde 404, como si no existiera (las rutas de analítica y de vínculos responden 403). |
| Formato | JSON. Fechas `aaaa-mm-dd`; fecha y hora en UTC (ISO 8601). |
| Seguimiento de errores | Cada respuesta trae `X-Correlation-Id`. Se puede enviar uno propio; sirve para buscar la petición en los registros. |
| Paginación | No hay; solo la auditoría admite `limit`. |

### Códigos de respuesta

| Código | Significado | Qué hacer |
|---|---|---|
| 200 / 201 / 204 | Correcto / creado / correcto sin contenido | — |
| 400 | Datos no válidos | Leer `message` y `errors`, corregir y reenviar. |
| 401 | Falta el token, es inválido o venció | Iniciar sesión otra vez. |
| 403 | El rol no puede usar la operación | Usar una cuenta del rol correcto. |
| 404 | No existe o no es suyo | Revisar el id. |
| 409 | Choca con el estado actual (usuario repetido, límite del plan, alerta ya atendida) | Leer `message` o `code`. |
| 429 | Demasiadas lecturas del dispositivo | Esperar lo que indica `Retry-After`. |
| 502 / 503 | Un servicio no responde, o Stripe no está disponible | Reintentar más tarde; el resto de servicios sigue funcionando. |

Los errores no tienen un único formato: las validaciones devuelven `{"message": "..."}` (a veces con `errors`) y otros usan el formato *problem details* (`title`, `status`, `detail`). En el servicio de suscripciones, un 401 o 403 puede llegar sin cuerpo.

## 5.5.4. Referencia del núcleo

La columna **Probado** indica si la operación se llamó en el recorrido del 02/12/2026 (46 de 77 en el núcleo y 8 de 17 en suscripciones). En las que dicen «No», la descripción sale del código.

#### Autenticación, usuarios y perfiles

Crear la cuenta e iniciar sesión no exigen token. Cada usuario solo ve sus propios datos.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `POST /api/v1/authentication/sign-up` | Sin token | Crea una cuenta. Si se envía `email`, ahí llegan las alertas. | `username`, `password`, `fullName`, `role` (`Rancher` o `Veterinarian`), `email` (opcional) | 200, 400 correo no válido, 409 usuario repetido | Sí |
| `POST /api/v1/authentication/sign-in` | Sin token | Inicia sesión y devuelve el token. | `username`, `password` | 200, 400 credenciales no válidas | Sí |
| `GET /api/v1/users` | Cualquier usuario con sesión | Devuelve el propio usuario (en forma de lista). | — | 200, 401 | Sí |
| `GET /api/v1/users/{id}` | Cualquier usuario con sesión | El propio usuario por id. | — | 200, 401, 404 | Sí |
| `GET /api/v1/profiles` | Ganadero, Veterinario | El perfil de contacto propio. | — | 200, 401 | Sí |
| `GET /api/v1/profiles/{profileId}` | Ganadero, Veterinario | Un perfil propio por id. | — | 200, 404 | No |
| `POST /api/v1/profiles` | Ganadero, Veterinario | Crea el perfil de contacto. | `firstName`, `lastName`, `email`, `street`, `number`, `city`, `postalCode`, `country` | 201, 400 | No |

#### Hatos y corrales

Un hato es la unidad principal del ganadero; los corrales pertenecen a un hato.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/herds` | Ganadero, Veterinario | Hatos propios (o de los ganaderos vinculados, si es veterinario). | — | 200 | Sí |
| `GET /api/v1/herds/{id}` | Ganadero, Veterinario | Un hato. | — | 200, 404 | Sí |
| `POST /api/v1/herds` | Ganadero | Crea un hato. `ownerId` debe ser el id propio. | `name`, `location`, `owner`, `ownerId`, `veterinarianId` (o null), `mainType` | 201, 400, 403, 404 | Sí |
| `PUT /api/v1/herds/{id}` | Ganadero | Actualiza un hato propio. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/herds/{id}` | Ganadero | Elimina un hato propio. | — | 204, 404 | No |
| `GET /api/v1/corrals` | Ganadero, Veterinario | Corrales visibles. | — | 200 | Sí |
| `GET /api/v1/corrals/{id}` | Ganadero, Veterinario | Un corral. | — | 200, 404 | No |
| `POST /api/v1/corrals` | Ganadero | Crea un corral en un hato propio. | `name`, `herdId` | 201, 400, 404 | Sí |
| `PUT /api/v1/corrals/{id}` | Ganadero | Actualiza un corral. | `name`, `herdId` | 200, 404 | No |
| `DELETE /api/v1/corrals/{id}` | Ganadero | Elimina un corral. | — | 204, 404 | No |

#### Animales

Registrar animales respeta el límite del plan contratado.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/animals` | Ganadero, Veterinario | Animales visibles. | — | 200 | Sí |
| `GET /api/v1/animals/{id}` | Ganadero, Veterinario | Un animal. | — | 200, 404 | No |
| `POST /api/v1/animals` | Ganadero | Registra un animal. | `tag`, `name`, `species`, `breed`, `gender`, `birthDate`, `weight`, `status`, `herdId`, `corralId`, `source`, `ageRange`, `imageUrl` | 201, 400, 404, 409 límite del plan | Sí |
| `PUT /api/v1/animals/{id}` | Ganadero | Actualiza un animal. | Igual que al crear | 200, 400, 404 | No |
| `DELETE /api/v1/animals/{id}` | Ganadero | Elimina un animal (queda en la auditoría). | — | 204, 404 | No |
| `POST /api/v1/animals/bulk` | Ganadero | Registra varios animales iguales en un corral. | `species`, `breed`, `gender`, `birthDate`, `weight`, `status`, `herdId`, `corralId`, `quantity`, `source`, `ageRange`, `imageUrl` | 201, 400, 404, 409 límite del plan | Sí |
| `PATCH /api/v1/animals/bulk-status` | Ganadero | Cambia el estado de varios animales. | `animalIds`, `status` | 200, 400, 404 | Sí |
| `DELETE /api/v1/animals/bulk` | Ganadero | Elimina varios animales. | `animalIds` | 204, 400, 404 | Sí |
| `POST /api/v1/animals/upload-image` | Ganadero | Sube una foto y devuelve su ruta. Formulario `multipart` con el campo `file` (JPEG, PNG, WEBP o GIF, hasta 10 MB). | `file` | 200, 400 | No |

#### Sanidad, actividades y finanzas

Los seguimientos sanitarios y las actividades con fecha vencida generan alertas.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/health-events` | Ganadero, Veterinario | Eventos sanitarios visibles. | — | 200 | Sí |
| `GET /api/v1/health-events/{id}` | Ganadero, Veterinario | Un evento sanitario. | — | 200, 404 | No |
| `POST /api/v1/health-events` | Ganadero, Veterinario | Registra un evento de un animal accesible. `nextDueDate` programa el seguimiento. | `animalId`, `type`, `date`, `description`, `veterinarian`, `diagnosis`, `treatment`, `prescription`, `followUp`, `nextDueDate` | 201, 404 | Sí |
| `PUT /api/v1/health-events/{id}` | Ganadero, Veterinario | Actualiza un evento (queda en la auditoría). | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/health-events/{id}` | Ganadero, Veterinario | Elimina un evento (queda en la auditoría). | — | 204, 404 | Sí |
| `GET /api/v1/farm-events` | Ganadero, Veterinario | Actividades del calendario. | — | 200 | Sí |
| `GET /api/v1/farm-events/{id}` | Ganadero, Veterinario | Una actividad. | — | 200, 404 | No |
| `POST /api/v1/farm-events` | Ganadero, Veterinario | Programa una actividad propia (`ownerId` si es ganadero, `veterinarianId` si es veterinario). | `ownerId`, `veterinarianId`, `title`, `type`, `date`, `priority`, `status` | 201, 404 | Sí |
| `PUT /api/v1/farm-events/{id}` | Ganadero, Veterinario | Actualiza una actividad. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/farm-events/{id}` | Ganadero, Veterinario | Elimina una actividad. | — | 204, 404 | Sí |
| `GET /api/v1/financial-records` | Ganadero | Movimientos propios. | — | 200, 403 | Sí |
| `GET /api/v1/financial-records/{id}` | Ganadero | Un movimiento. | — | 200, 404 | No |
| `POST /api/v1/financial-records` | Ganadero | Registra un ingreso o egreso. | `ownerId`, `type`, `category`, `amount`, `date`, `description` | 201, 404 | Sí |
| `PUT /api/v1/financial-records/{id}` | Ganadero | Actualiza un movimiento. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/financial-records/{id}` | Ganadero | Elimina un movimiento (queda en la auditoría). | — | 204, 404 | Sí |

#### Alertas y auditoría

Las alertas las crea un proceso en segundo plano (cada 15 minutos por defecto); no se crean por la API. La auditoría es de solo lectura.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/alerts` | Ganadero | Alertas propias. Filtro opcional `status`: `Pending`, `Snoozed`, `Confirmed`, `Closed`. | — | 200 | Sí |
| `GET /api/v1/alerts/{id}` | Ganadero | Una alerta. | — | 200, 404 | Sí |
| `PATCH /api/v1/alerts/{id}/confirm` | Ganadero | Confirma que se atendió. | — | 200, 404, 409 | Sí |
| `PATCH /api/v1/alerts/{id}/snooze` | Ganadero | Pospone de 1 a 30 días (3 si no se indica). El motivo es obligatorio. | `reason`, `days` | 200, 400, 404, 409 | Sí |
| `PATCH /api/v1/alerts/{id}/close` | Ganadero | Cierra la alerta. | `reason` | 200, 400, 404, 409 | Sí |
| `GET /api/v1/audit-log` | Ganadero | Operaciones sensibles sobre los datos propios, de la más nueva a la más antigua. Filtros: `action`, `entityType`, `from`, `to`, `limit` (100 por defecto, máximo 500). | — | 200, 403 | Sí |

#### Dispositivos y telemetría (IoT)

El dispositivo envía lecturas con su propia clave, no con el token de un usuario.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/devices` | Ganadero, Veterinario | Dispositivos visibles. | — | 200 | No |
| `GET /api/v1/devices/{id}` | Ganadero, Veterinario | Un dispositivo. | — | 200, 404 | No |
| `POST /api/v1/devices` | Ganadero | Registra un dispositivo; exige `herdId` o `animalId`. | `name`, `type`, `serialNumber`, `status`, `herdId`, `animalId` | 201, 400, 404 | Sí |
| `PUT /api/v1/devices/{id}` | Ganadero | Actualiza un dispositivo. | Igual que al crear | 200, 400, 404 | No |
| `DELETE /api/v1/devices/{id}` | Ganadero | Elimina un dispositivo. | — | 204, 404 | No |
| `POST /api/v1/devices/{id}/api-key` | Ganadero | Genera la clave del dispositivo. Se muestra una sola vez y reemplaza a la anterior. | — | 200, 404 | Sí |
| `POST /api/v1/devices/{deviceId}/telemetry` | Clave del dispositivo (`X-Device-Api-Key`) | Envía una lectura; como máximo una cada 60 segundos por dispositivo. | `type`, `value`, `unit` | 201, 400, 401, 429 | Sí |
| `GET /api/v1/devices/{id}/metrics` | Ganadero, Veterinario | Lecturas de un dispositivo. | — | 200, 404 | No |
| `GET /api/v1/devices/{id}/latest-metric` | Ganadero, Veterinario | Última lectura. | — | 200, 404 | Sí |
| `GET /api/v1/device-metrics` | Ganadero, Veterinario | Lecturas de los dispositivos visibles. | — | 200 | Sí |
| `GET /api/v1/device-metrics/{id}` | Ganadero, Veterinario | Una lectura. | — | 200, 404 | No |
| `POST /api/v1/device-metrics` | Ganadero | Registra una lectura a mano. | `deviceId`, `type`, `value`, `unit`, `recordedAt` | 201, 404 | No |
| `PUT /api/v1/device-metrics/{id}` | Ganadero | Actualiza una lectura. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/device-metrics/{id}` | Ganadero | Elimina una lectura. | — | 204, 404 | No |

#### Veterinarios y ganaderos

El veterinario pide el vínculo y el ganadero lo aprueba o lo rechaza. Cada uno solo opera con su propio id (403 en otro caso).

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/veterinarian/{veterinarianId}/available-ranchers` | Veterinario | Ganaderos a los que puede pedir vínculo. | — | 200, 403 | Sí |
| `GET /api/v1/veterinarian/{veterinarianId}/clients` | Veterinario | Sus clientes y solicitudes. | — | 200, 403 | Sí |
| `POST /api/v1/veterinarian/{veterinarianId}/clients/{rancherId}` | Veterinario | Pide el vínculo. | — | 201, 403, 409 | Sí |
| `DELETE /api/v1/veterinarian/{veterinarianId}/clients/{rancherId}` | Veterinario | Quita el vínculo. | — | 204, 403, 404 | Sí |
| `GET /api/v1/rancher/{rancherId}/veterinarian-requests` | Ganadero | Solicitudes recibidas. | — | 200, 403 | Sí |
| `PATCH /api/v1/rancher/{rancherId}/veterinarian-requests/{veterinarianId}/approve` | Ganadero | Aprueba (queda en la auditoría). | — | 200, 403, 404, 409 | Sí |
| `PATCH /api/v1/rancher/{rancherId}/veterinarian-requests/{veterinarianId}/reject` | Ganadero | Rechaza o revoca (queda en la auditoría). | — | 200, 403, 404, 409 | No |

#### Analítica y métricas de reporte

Los resúmenes se calculan sobre los datos propios. Las métricas de reporte son valores generales de la plataforma: no se filtran por usuario.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/analytics/ranchers/{rancherId}/dashboard` | Ganadero, Veterinario | Resumen del ganadero (solo el propio). | — | 200, 403 | Sí |
| `GET /api/v1/analytics/ranchers/{rancherId}/health-summary` | Ganadero, Veterinario | Eventos sanitarios por tipo. | — | 200, 403 | Sí |
| `GET /api/v1/analytics/ranchers/{rancherId}/financial-summary` | Ganadero, Veterinario | Ingresos, egresos y balance. | — | 200, 403 | Sí |
| `GET /api/v1/analytics/veterinarians/{veterinarianId}/dashboard` | Ganadero, Veterinario | Resumen del veterinario (solo el propio). | — | 200, 403 | Sí |
| `GET /api/v1/report-metrics` | Ganadero, Veterinario | Métricas de reporte. | — | 200 | Sí |
| `GET /api/v1/report-metrics/{id}` | Ganadero, Veterinario | Una métrica. | — | 200, 404 | No |
| `POST /api/v1/report-metrics` | Ganadero, Veterinario | Crea una métrica. | `label`, `value`, `trend` | 201 | No |
| `PUT /api/v1/report-metrics/{id}` | Ganadero, Veterinario | Actualiza una métrica. | `label`, `value`, `trend` | 200, 404 | No |
| `DELETE /api/v1/report-metrics/{id}` | Ganadero, Veterinario | Elimina una métrica. | — | 204, 404 | No |

## 5.5.5. Referencia de suscripciones y pagos

#### Planes

Hay tres planes: 49, 99 y 129 soles al mes, con 80, 250 y 1000 animales como máximo.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/subscription-plans` | Ganadero, Veterinario | Lista de planes. | — | 200, 401, 403 | Sí |
| `GET /api/v1/subscription-plans/{id}` | Ganadero, Veterinario | Un plan. | — | 200, 404 | Sí |
| `POST /api/v1/subscription-plans` | Ganadero, Veterinario | Crea un plan. Solo existe en el entorno `Development`; en Azure responde 404. | `name`, `price`, `stripePriceId`, `maxAnimals`, `isActive` | 201, 404 | No |
| `PUT /api/v1/subscription-plans/{id}` | Ganadero, Veterinario | Actualiza un plan. Solo existe en el entorno `Development`; en Azure responde 404. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/subscription-plans/{id}` | Ganadero, Veterinario | Elimina un plan. Solo existe en el entorno `Development`; en Azure responde 404. | — | 204, 404 | No |

#### Suscripciones y pagos

Cada usuario solo ve lo suyo; lo de otro responde 404.

| Método y ruta | Quién | Qué hace | Cuerpo | Respuestas | Probado |
|---|---|---|---|---|---|
| `GET /api/v1/subscriptions/active-plan` | Ganadero, Veterinario | Plan activo propio con su límite de animales. | — | 200, 404 sin plan | Sí |
| `GET /api/v1/subscriptions` | Ganadero, Veterinario | Suscripciones propias. | — | 200 | Sí |
| `GET /api/v1/subscriptions/{id}` | Ganadero, Veterinario | Una suscripción propia. | — | 200, 404 | No |
| `GET /api/v1/subscriptions/users/{userId}/active` | Ganadero, Veterinario | Suscripción activa (el id debe ser el propio). | — | 200, 404 | No |
| `GET /api/v1/subscriptions/users/{userId}/payments` | Ganadero, Veterinario | Historial de pagos propio. | — | 200, 404 | Sí |
| `POST /api/v1/subscriptions/stripe-checkout` | Ganadero, Veterinario | Abre el pago en Stripe (modo de prueba) y devuelve `sessionId` y `checkoutUrl`. | `planId` | 200, 404, 503 Stripe no disponible | Sí |
| `GET /api/v1/subscriptions/stripe-checkout/{sessionId}/confirm` | Ganadero, Veterinario | Respaldo de la página de éxito: registra el pago si el aviso de Stripe no llegó. | — | 200, 400, 404, 503 | No |
| `POST /api/v1/subscriptions/stripe/webhook` | Firma de Stripe (`Stripe-Signature`) | Lo llama Stripe, no la aplicación cliente. | Evento de Stripe | 200, 400 firma no válida | Sí |
| `POST /api/v1/subscriptions/mock-checkout` | Ganadero, Veterinario | Pago simulado para demostraciones. Solo existe en el entorno `Development`; en Azure responde 404. | `planId` | 200, 404 | Sí |
| `POST /api/v1/subscriptions` | Ganadero, Veterinario | Crea una suscripción a mano. Solo existe en el entorno `Development`; en Azure responde 404. | `userId`, `planId`, `stripeCustomerId`, `stripeSubscriptionId`, `status`, `startedAt`, `endsAt` | 201, 404 | No |
| `PUT /api/v1/subscriptions/{id}` | Ganadero, Veterinario | Actualiza una suscripción. Solo existe en el entorno `Development`; en Azure responde 404. | Igual que al crear | 200, 404 | No |
| `DELETE /api/v1/subscriptions/{id}` | Ganadero, Veterinario | Elimina una suscripción. Solo existe en el entorno `Development`; en Azure responde 404. | — | 204, 404 | No |

Además, cada servicio y el gateway responden `GET /health` sin autenticación.

## 5.5.6. Flujos de ejemplo

| Para… | Llamadas, en orden |
|---|---|
| Empezar un fundo | `sign-up` → `sign-in` → `POST /herds` → `POST /corrals` → `POST /animals` (o `/animals/bulk`) |
| Programar y atender un vencimiento | `POST /farm-events` (o `POST /health-events` con `nextDueDate`) → esperar al escáner → `GET /alerts` → `PATCH /alerts/{id}/confirm`, `snooze` o `close` |
| Contratar un plan | `GET /subscription-plans` → `POST /subscriptions/stripe-checkout` → pagar en `checkoutUrl` → `GET /subscriptions/active-plan` |
| Conectar un dispositivo | `POST /devices` → `POST /devices/{id}/api-key` → el dispositivo envía `POST /devices/{id}/telemetry` → `GET /devices/{id}/latest-metric` |
| Dar acceso a un veterinario | El veterinario: `POST /veterinarian/{id}/clients/{rancherId}` → el ganadero: `GET /rancher/{id}/veterinarian-requests` → `PATCH .../approve` |

## 5.5.7. Ejemplos de petición y respuesta

**Inicio de sesión** (el token se ocultó):

```http
POST /api/v1/authentication/sign-in
{
  "username": "demo.ganadero258815",
  "password": "<tu-clave>"
}

HTTP 200
{
  "id": 9,
  "username": "demo.ganadero258815",
  "fullName": "Ana Demo",
  "role": "Rancher",
  "token": "<oculto>"
}
```

**Crear un hato:**

```http
POST /api/v1/herds
{
  "name": "Fundo Demo",
  "location": "Cajamarca",
  "owner": "Ana Demo",
  "ownerId": 9,
  "veterinarianId": null,
  "mainType": "Bovino"
}

HTTP 201
{
  "id": 9,
  "name": "Fundo Demo",
  "location": "Cajamarca",
  "owner": "Ana Demo",
  "ownerId": 9,
  "veterinarianId": null,
  "mainType": "Bovino"
}
```

**Datos no válidos al registrar un animal:**

```http
POST /api/v1/animals
{
  "tag": "",
  "name": "",
  "species": "",
  "breed": "",
  "gender": "",
  "birthDate": null,
  "weight": -1,
  "status": "",
  "herdId": 9,
  "corralId": null,
  "source": null,
  "ageRange": null,
  "imageUrl": null
}

HTTP 400
{
  "message": "One or more fields are invalid.",
  "errors": [
    "Code is required.",
    "Name is required.",
    "Animal type is required.",
    "Breed is required.",
    "Gender is required.",
    "Corral is required.",
    "Weight cannot be negative."
  ]
}
```

**Posponer una alerta:**

```http
PATCH /api/v1/alerts/12/snooze
{
  "reason": "El veterinario llega el viernes",
  "days": 3
}

HTTP 200
{
  "id": 12,
  "sourceType": "FarmActivity",
  "sourceId": 6,
  "title": "Compra de alimento",
  "animalId": null,
  "dueDate": "2026-12-05",
  "status": "Snoozed",
  "isOverdue": false,
  "resolutionReason": "El veterinario llega el viernes",
  "resolvedAt": "2026-12-03T00:47:05.8196428Z",
  "createdAt": "2026-12-02T07:17:34.116433Z",
  "emailSent": true
}
```

**Consultar la auditoría:**

```http
GET /api/v1/audit-log?limit=5

HTTP 200
[
  {
    "id": 11,
    "correlationId": "1f0388b02dc944dc94313ecc71dc0d84",
    "actorUserId": 9,
    "actorName": "Ana Demo",
    "actorRole": "Rancher",
    "action": "DeleteAnimals",
    "entityType": "Animal",
    "entityId": null,
    "occurredAt": "2026-12-03T00:47:08.947432Z",
    "result": "Success",
    "details": "{\"animalIds\":[19,20]}"
  }
]
```

**Enviar una lectura desde un dispositivo** (con la cabecera `X-Device-Api-Key`):

```http
POST /api/v1/devices/6/telemetry
{
  "type": "temperature",
  "value": 38.6,
  "unit": "C"
}

HTTP 201
{
  "id": 8,
  "deviceId": 6,
  "type": "temperature",
  "value": 38.6,
  "unit": "C",
  "recordedAt": "2026-12-03T00:47:04.4064822Z"
}
```

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-alertas.png" alt="Listado de alertas en Swagger" width="700">
  <p><i><b>Fuente</b>: <code>GET /api/v1/alerts</code> ejecutado en Swagger (entorno local).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-auditoria.png" alt="Auditoría en Swagger" width="700">
  <p><i><b>Fuente</b>: <code>GET /api/v1/audit-log</code> con <code>limit=3</code> (entorno local).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-alerta-posponer.png" alt="Cuerpo para posponer una alerta" width="800">
  <p><i><b>Fuente</b>: El cuerpo que recibe <code>PATCH /api/v1/alerts/{id}/snooze</code>.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Services/swagger-stripe-checkout.png" alt="Operación de pago en Swagger" width="800">
  <p><i><b>Fuente</b>: La operación de pago en el Swagger de suscripciones (Azure).</i></p>
</div>

## 5.5.8. Límites actuales de la documentación

- El Swagger describe pocas operaciones con texto y, en la mayoría, solo declara la respuesta 200: los demás códigos, los roles y las validaciones están en las tablas de esta sección, no en Swagger. Mejorarlo exige anotar los controladores.
- La respuesta del registro devuelve un objeto de mensaje interno (`message.name`) en lugar de un texto simple.
- El enlace «Terms of service» del Swagger del núcleo apunta a una dirección de relleno; los términos y condiciones están en el [Anexo I](../anexos.md).
- Cada servicio publica su propio Swagger; no hay un documento único.
- No hay límite general de peticiones por usuario (solo la telemetría lo tiene).
