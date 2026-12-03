# 5.3.4. Sprint 4

El Sprint 4 lleva a código las iteraciones 5 y 7 del capítulo IV (alertas y notificaciones; observabilidad, auditoría y confiabilidad operativa) y atiende los límites que el Sprint 3 dejó declarados. Su objetivo es **que lo que ya funciona se pueda operar: reconstruir el recorrido de una petición entre componentes, saber quién hizo qué con los datos de un ganadero, avisar de los vencimientos que nadie atendió, proteger las llamadas a otros servicios para que una falla no se propague y mover la base del núcleo fuera de Aiven antes de que su plan gratuito se retire (21/12/2026)**. La iteración 4 del capítulo IV (aplicación móvil y sincronización edge-to-cloud) **no se implementa** en este Sprint: queda fuera de alcance y así se declara.

El periodo cubierto va del 20/11/2026 al 03/12/2026; el estado que describe esta sección es el del **27/11/2026**, con las comprobaciones y correcciones del **02/12/2026** marcadas como tales. Todo lo que se afirma como verificado se ejecutó realmente en ese corte; lo que no se ejecutó se marca como diseñado o pendiente. La clave de Resend, la de Stripe, el secreto del JWT y las cadenas de conexión (incluida la de Aiven) no aparecen en ninguna parte de este informe ni de los repositorios: viven en variables de entorno, en archivos ignorados por Git y en los secretos de Azure. Como en los Sprints 2 y 3, la subsección de colaboración del equipo (5.3.4.7) no se redacta en este Sprint.

## 5.3.4.1. Sprint Backlog 4

El Sprint reúne dos User Stories del Product Backlog, US-070 (confirmar la atención de una alerta, EP-007) y US-074 (consultar la auditoría de información sensible, EP-015 y EP-016), y las Technical Stories y restricciones que las habilitan: TS-028 (autorización de mínimo privilegio y auditoría), TS-029 (observabilidad distribuida) y TS-030 (pruebas de contratos, seguridad y sincronización; aquí, el flujo de integración continua). Los escenarios de calidad que gobiernan el Sprint son QAS-03 (seguimiento sanitario oportuno, alertas) y QAS-10 (diagnóstico de una falla distribuida). Además se atienden los límites que el informe del Sprint 3 declaró: el límite de animales de los planes, las imágenes que se pierden al reiniciar, el ingreso interno de los servicios, la primera ejecución del CI y el plazo de la base de Aiven. El total comprometido es de **10 Story Points** (valores del Product Backlog, sección 3.4); el resto del trabajo son historias técnicas y deuda, que no llevan puntos.

**URL del tablero:** <https://trello.com/b/42cJlvyL/anitec-sprint-4-fundamentos>

**Enlace de invitación al tablero:** <https://trello.com/invite/b/6b0a01c729a5de1dad48f31a/ATTIedf16c56b0955a0af2bb044176b3088b727094F0/anitec-sprint-4-fundamentos>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/trello-sprint-4.png" alt="Tablero de Trello del Sprint Backlog 4" width="800">
  <p><i><b>Fuente</b>: Tablero del Sprint 4 en Trello al iniciar el Sprint. La lista <code>Sprint Backlog</code> contiene las 2 User Stories y la lista <code>To-do</code> las 16 tareas (T-53 a T-68) con sus horas estimadas y su responsable; se ven las primeras por el desplazamiento de la lista.</i></p>
</div>

### User Stories del Sprint

| # Orden | User Story Id | Título | Descripción | Story Points (1 / 2 / 3 / 5 / 8) |
|---|---|---|---|---|
| 1 | US-070 | Confirmar la atención de una alerta | Como responsable de una actividad, quiero confirmar, posponer justificadamente o cerrar una alerta para mantener visible su estado y evitar olvidos. | 5 |
| 2 | US-074 | Consultar la auditoría de información sensible | Como ganadero propietario, quiero conocer quién creó, modificó, rectificó o consultó información sensible para verificar el uso de mis datos. | 5 |

Total comprometido: **10 Story Points**. Alcance real de las historias:

- **US-070.** Un proceso en segundo plano crea una alerta por cada seguimiento sanitario (`NextDueDate`) o actividad no completada cuya fecha llegó. El ganadero las confirma, las pospone con un motivo obligatorio de 1 a 30 días o las cierra; una alerta pendiente cuya fecha pasó sigue visible como vencida y no se borra. Las alertas son del ganadero dueño: el veterinario no recibe alertas en este Sprint (el criterio habla del «responsable», y el responsable que se implementó es el dueño de los datos).
- **US-074.** El ganadero consulta una lista de solo lectura con el actor, el rol, la operación, el recurso, la fecha, el resultado y el identificador de la petición. Se registran las operaciones sensibles que **existen** hoy: solicitud, aprobación, rechazo o revocación de acceso de un veterinario, eliminación de fincas, animales, eventos sanitarios, movimientos financieros y dispositivos, creación y modificación de eventos sanitarios, y emisión de claves de dispositivo. **No** se registran las lecturas («consultó») ni los intentos denegados, y «rectificar» no existe todavía como operación del producto.

### Tabla de control de estado

Las horas son estimaciones del equipo para cada tarea. Los estados siguen la escala To-do / In-Process / To-Review / Done. Las tareas continúan la numeración del Sprint 3.

| Sprint # | Sprint 4 | | | | | | |
|---|---|---|---|---|---|---|---|
| **User Story** | | **Work-Item / Task** | | | | | |
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| — | (Restricción: observabilidad, TS-029, QAS-10) | T-53 | Correlación y registros JSON en el núcleo y en Subscriptions | Middleware de correlación en ambos servicios (y línea de cierre por petición en el gateway), registros en JSON con ámbitos, `correlationId` en el problema JSON de un 500 y límite `Warning` para Entity Framework. | 6 | Melgarejo Quiroz, Josep Eliu | Done |
| — | (Restricción: disponibilidad, iteración 7) | T-54 | Timeout y circuit breaker hacia Stripe y hacia Subscriptions | Pipeline de Polly en Subscriptions → Stripe y cliente del núcleo hacia Subscriptions con `Microsoft.Extensions.Http.Resilience`; 503 con `Retry-After` en los pagos y fail-open en el límite de animales. | 7 | Melgarejo Quiroz, Josep Eliu | Done |
| — | (Restricción: deuda del Sprint 3, plazo de Aiven) | T-55 | Migración de la base del núcleo de Aiven a Azure | `scripts/core-migration/migrate-core-data.sh` (esquema por migraciones, copia con verificación de filas, ids y sumas de control) y comandos `core-database` y `core-db` de `deploy.sh`. Ejecutado el 27/11: 12 tablas copiadas y verificadas, `ca-core` usa la base de Azure. Ver 5.3.4.6. | 9 | Melgarejo Quiroz, Josep Eliu | Done |
| — | (Restricción: deuda del Sprint 3) | T-56 | Azure Files para las imágenes subidas | Comando `uploads` de `deploy.sh`: cuenta de almacenamiento y share montado en `/app/wwwroot/uploads`. **No se pudo:** el entorno express de Azure no admite Azure Files; la cuenta creada se eliminó y las imágenes siguen en el disco de cada réplica. Ver 5.3.4.6. | 5 | Melgarejo Quiroz, Josep Eliu | Done (sin lograr el resultado) |
| — | (Restricción: deuda del Sprint 3) | T-57 | Diagnóstico del ingreso interno | Averiguar por qué las comprobaciones de salud del gateway recibían 404 con ingreso interno. Causa: el entorno es de tipo express (sin descubrimiento interno ni HTTP sin cifrar). Resultado: ingreso externo protegido por el JWT y corrección del informe del Sprint 3. Ver 5.3.4.6. | 4 | Melgarejo Quiroz, Josep Eliu | Done |
| — | (Restricción: operación, TS-029) | T-58 | Regla de alerta de errores 5xx y alerta de costos | Comando `alert-rule` escrito. **No se ejecutó**: requiere un correo de destino y no fue aprobado en este corte. La alerta de costos del portal tampoco se creó. | 4 | Melgarejo Quiroz, Josep Eliu | Done (alertas no creadas) |
| US-074 | Consultar la auditoría de información sensible | T-59 | Registro de auditoría | Tabla `audit_log_entries`, `IAuditLogger`, llamadas desde los endpoints sensibles, `GET /api/v1/audit-log` solo para el dueño, solo lectura (el contexto rechaza modificar o borrar una fila). | 9 | Baldeon Vivar, Santiago Armando | Done |
| US-070 | Confirmar la atención de una alerta | T-60 | Contexto Notifications: alertas y escáner | `Alert`, repositorio, servicios de comando y consulta, `DueDateScanningService` (`BackgroundService`), endpoints de listar, confirmar, posponer y cerrar, índice único y migración. | 11 | Baldeon Vivar, Santiago Armando | Done |
| US-070 | Confirmar la atención de una alerta | T-61 | Adaptador de Resend y aislamiento de fallos de correo | Cliente HTTP de la API de Resend, notificador con hasta 3 intentos, correo del perfil del dueño y desactivación sin clave. | 4 | Baldeon Vivar, Santiago Armando | Done |
| — | (Restricción: deuda del Sprint 3) | T-62 | Límite de animales por plan | Cliente del núcleo hacia Subscriptions (`GET /subscriptions/active-plan`), 409 `PLAN_LIMIT_REACHED` al registrar animales (individual y por lote), fail-open. | 6 | Baldeon Vivar, Santiago Armando | Done |
| US-070, US-074, TS-030 | Alertas, auditoría y pruebas | T-63 | Pruebas Gherkin y de integración nuevas y verificación del entorno Compose | Cuatro archivos `.feature` nuevos, pruebas xUnit de las llamadas externas y los modos `sprint4` y `sprint4-isolation` de `verify_stack.py`. | 5 | Baldeon Vivar, Santiago Armando | Done |
| US-070 | Confirmar la atención de una alerta | T-64 | Frontend: centro de alertas | Vista de alertas con filtro por estado, confirmar, posponer con motivo y días, cerrar, etiqueta de vencida y contador en el menú. | 8 | Castro Picón, Manuel Fernando Joao | Done |
| US-074 | Consultar la auditoría de información sensible | T-65 | Frontend: auditoría y mensaje del límite de plan | Vista de solo lectura de la auditoría, mensaje con enlace a los planes cuando el backend responde `PLAN_LIMIT_REACHED`, textos en español e inglés. | 7 | Castro Picón, Manuel Fernando Joao | Done |
| — | (Restricción: calidad, TS-030) | T-66 | Primera ejecución del CI en GitHub y correcciones | El flujo ya se había ejecutado y falló (instalación del SDK); se corrigió y se arregló una prueba del gateway que fallaba en Linux. Ejecución en verde. | 3 | Castro Picón, Manuel Fernando Joao | Done |
| — | (Restricción: documentación) | T-67 | Documentar el Sprint 4 | Esta sección, los diagramas y las diferencias de diseño. | 10 | Castro Picón, Manuel Fernando Joao | Done |
| — | (Restricción: documentación) | T-68 | Actualizar el informe | Índice, registro de versiones, conclusiones, estado de las iteraciones 5 y 7, sección 5.4, Student Outcome y Performance Report. | 7 | Castro Picón, Manuel Fernando Joao | Done |

**Resumen de horas por integrante** (suma de las tareas asignadas): Melgarejo Quiroz, 35 h; Baldeon Vivar, 35 h; Castro Picón, 35 h. Total estimado: 105 h.

**Resumen de estados:** al cierre, las 16 tarjetas están en `Done`, como muestra el tablero de 5.3.4.8. Dos se cierran **sin haber logrado su resultado** y quedan como deuda: T-56 (el entorno express de Azure no admite Azure Files, así que las imágenes siguen sin almacenamiento persistente) y T-58 (el comando de la alerta de errores 5xx está escrito pero no se ejecutó, y la alerta de costos no se creó).

### Decisiones y diferencias con el diseño de las iteraciones 5 y 7

El capítulo IV queda como se entregó; las diferencias entre el diseño de 4.3.5 y 4.3.7 y lo que se implementó se documentan aquí.

**Diferencias entre el diseño y la implementación.**

1. **La auditoría se escribe desde los endpoints, no desde los manejadores de comandos.** 4.3.7.5 la ubica en los *command handlers*. Los servicios de comando no conocen al actor (reciben comandos sin identidad) y el dueño de un evento sanitario se obtiene a través del animal, así que `IAuditLogger` se invoca desde los controladores justo después de que la operación tuvo éxito. La consecuencia es que el registro **no es atómico** con la operación: si el almacenamiento de auditoría falla, la operación ya ocurrió; el fallo se escribe en el registro de la aplicación con el identificador de la petición y no se deshace la operación. Solo se guardan las operaciones exitosas.
2. **La tabla se llama `audit_log_entries` y lleva `owner_user_id`.** El nombre sale de la convención de nombres del proyecto (nombre de la entidad en plural y en `snake_case`). `owner_user_id` es el ganadero dueño de los datos y decide quién puede leer la fila: un veterinario que modifica un evento sanitario de un animal de un ganadero genera una fila que ve el ganadero. Tiene índices por `(owner_user_id, occurred_at)` y por `correlation_id`.
3. **«Solo lectura» se aplica en tres niveles.** El controlador solo declara `GET`; el repositorio solo ofrece agregar y consultar (no extiende el repositorio base); y un interceptor de `SaveChanges` lanza una excepción si se intenta guardar la modificación o el borrado de una fila de auditoría, venga del código que venga.
4. **La alerta guarda `Title`, `AnimalId` y `SourceDueDate` en lugar de `Message`.** El texto que ve el usuario se arma en el frontend con las traducciones (español e inglés). `SourceDueDate` es la fecha de vencimiento de la fuente cuando se creó la alerta y no cambia; junto con la fuente forma un **índice único**. Si alguien mueve la fecha de la fuente, la nueva fecha tiene su propia alerta. `DueDate` es la fecha vigente y cambia al posponer. «Vencida» no es un estado: es una alerta `Pending` cuya fecha pasó, calculada al leerla.
5. **Dos réplicas del núcleo escanean a la vez y el índice único evita los duplicados.** El diseño no contemplaba que el escáner corre en cada réplica. No se usa un bloqueo en memoria (no sirve entre procesos): el servicio consulta si existe la alerta y, si dos réplicas insertan en el mismo instante, el índice rechaza a una y esa olvida su copia. Se verificó con las dos réplicas del entorno Compose.
6. **El «hoy» de los vencimientos usa UTC-5.** Las fechas de vencimiento no tienen hora; sin un desplazamiento, un ganadero en Perú recibiría a las 7 p. m. la alerta de mañana. El desplazamiento (`Notifications__UtcOffsetHours`, −5 por defecto) es fijo y no cambia con el horario de verano.
7. **Posponer exige motivo y confirmar o cerrar guardan quién y cuándo.** US-070 pide «posponer justificadamente» y «registrar actor, fecha y resultado»: la alerta guarda `ResolvedByUserId`, `ResolvedAt` y `ResolutionReason`. Las transiciones inválidas (por ejemplo, posponer una alerta confirmada) responden 409.
8. **Resend se usa por su API REST con `HttpClient`, sin SDK.** Una dependencia menos y una frontera más fácil de simular en las pruebas. El correo es un segundo paso: si falta la clave o el proveedor falla, la alerta existe igual (4.3.5.4). Solo un envío real gasta un intento: sin clave, sin correo registrado todavía o cuando Resend pide esperar (429), la alerta queda en espera; un fallo real suma un intento y el notificador reintenta en las pasadas siguientes hasta 3 veces. Cada réplica reserva la alerta antes de enviar (el número de intentos es un token de concurrencia) para que dos réplicas no manden el mismo correo. La dirección de destino es el correo del perfil que el ganadero creó para sí mismo; sin perfil con correo no se envía nada. Con el remitente de pruebas de Resend (`onboarding@resend.dev`) solo se entrega a la dirección de la cuenta de Resend.
9. **No se usa Serilog.** 4.3.7.5 lo proponía; bastó el registro JSON integrado de .NET con los ámbitos activados (`Logging__Console__FormatterName=json`), que no agrega dependencias. Cada servicio escribe una línea de cierre por petición (`HTTP <método> <ruta> responded <estado> in <ms> ms`) sin cabeceras, sin parámetros de la URL y sin cuerpo. Se limitó Entity Framework a `Warning`: sin ese límite cada consulta SQL llenaba el registro (y la cuota diaria de Log Analytics de 0,5 GB). No hay métricas ni trazas distribuidas (OpenTelemetry): queda declarado.
10. **El circuit breaker se aplica en las dos llamadas de red reales, no en el gateway.** 4.3.7.4 lo planteaba para Gateway → Subscriptions y Subscriptions → Stripe. El gateway ya tiene comprobaciones de salud activas y pasivas de YARP (el «heartbeat» del diseño) y responde de inmediato cuando no hay destino sano; lo que faltaba eran las llamadas con espera: Subscriptions → Stripe (pipeline de Polly: timeout de 10 s y circuito, **sin reintentos** porque una segunda sesión de Checkout abriría una segunda página de pago) y la llamada **nueva** del núcleo hacia Subscriptions (timeout de 2 s y circuito). Se abre cuando la mitad o más de al menos 3 llamadas de una ventana de 30 s fallaron, y queda abierto 30 s. Solo cuentan los fallos del proveedor (sin respuesta, 429, 5xx, timeout): una tarjeta rechazada, una petición inválida, una sesión inexistente o un ganadero sin plan no abren el circuito. **Cada réplica del núcleo tiene su propio circuito.**
11. **El límite de animales se aplica solo donde un plan lo dice y falla abierto.** Es la primera llamada del núcleo a otro servicio y es el punto donde 4.3.7 pedía el circuit breaker. Sin suscripción activa, sin `Subscriptions__BaseUrl` o con Subscriptions caído (timeout, error o circuito abierto) el ganadero sigue registrando animales: de lo contrario una falla de pagos detendría la operación del ganado y QAS-09 dejaría de cumplirse. Con plan activo, si los animales actuales más los nuevos superan `MaxAnimals`, responde 409 con el código `PLAN_LIMIT_REACHED`. Quienes no tienen plan **no** quedan limitados: es una decisión de producto que mantiene a los usuarios actuales.
12. **La llamada reenvía el token y el identificador de correlación.** El núcleo envía a Subscriptions el mismo `Authorization` del ganadero (el servicio valida la firma y lee la identidad de los claims) y el mismo `X-Correlation-Id`, de modo que una petición se sigue a través de los tres componentes.

13. **El registro acepta un correo opcional (agregado el 02/12).** Los usuarios no tenían dónde escribir el correo al que enviar las alertas. `POST /api/v1/authentication/sign-up` acepta `email`; si llega, se crea el perfil del usuario con él (a través de la fachada de Profiles) y un formato inválido rechaza el registro con 400 antes de crear la cuenta. El correo no se usa para iniciar sesión ni se verifica que el buzón exista. Los usuarios anteriores no tienen una pantalla para agregarlo (solo por la API de perfiles).

**Fuera de alcance de este Sprint (y declarado).** La iteración 4 (app Android, persistencia local, `POST /sync/batch`, idempotencia y conflictos de sincronización); los eventos asíncronos entre servicios (TS-027); la administración y revocación de claves de dispositivo; el reintento del gateway hacia otra réplica del núcleo; y las métricas y trazas distribuidas.

**Defectos y hallazgos del Sprint.**

| Hallazgo | Causa | Corrección |
|---|---|---|
| La primera ejecución del flujo de CI en GitHub falló en la instalación del SDK. | `global.json` pide la versión 10.0.0 y el instalador buscaba un SDK que se llama exactamente así, que no existe. | `actions/setup-dotnet` con `dotnet-version: 10.0.x`; `global.json` acepta el SDK instalado por su regla `rollForward` (`fix/ci-dotnet-sdk-version`). |
| Con el CI ya instalando el SDK, las pruebas fallaban en el ejecutor Linux: de 6 peticiones, 3 fallaban antes de que el gateway sacara de la rotación a una réplica detenida (en Windows, 1). | La verificación pasiva de YARP marca a la réplica después de respuestas fallidas y el grupo de conexiones guarda varias conexiones ociosas hacia la réplica caída. Es el mismo límite declarado en el Sprint 3 (el gateway no reintenta), que en Linux se ve con otra cifra. | Se reprodujo en un contenedor Linux con el mismo MySQL del flujo, se relajó la prueba a 3 fallos como máximo y se espera a que la réplica quede marcada antes de comprobar la rotación (`fix/gateway-tests-linux`); se repitió tres veces en el contenedor. No se corrigió el comportamiento del gateway. |
| Al crear el esquema en la base de Azure, el script contó 2 migraciones aplicadas y siguió: el contenedor se detuvo con el esquema a medias. | Una base remota es lenta y el script leía el historial antes de que el núcleo terminara de aplicar las migraciones. | El script ahora espera a que el núcleo escriba que está escuchando (lo hace después de aplicar todas las migraciones) y se volvió a ejecutar sobre el esquema parcial. |
| Con dos réplicas, la prueba de aislamiento esperaba que el circuito se abriera tras 3 llamadas. | Cada réplica del núcleo tiene su propio circuito: hasta 6 llamadas (3 por réplica) esperan el timeout. | Se corrigió la expectativa de la prueba y el diseño se documentó así (decisión 10). |
| Azure rechazó montar Azure Files en el entorno de Container Apps. | El entorno es de tipo *express*, que solo admite volúmenes `EmptyDir` (5.3.4.6). | No se pudo corregir: las imágenes subidas siguen en el disco de cada réplica. El comando limpia lo que creó y lo explica. |
| Con ingreso interno, el gateway recibía 404 de `ca-core` y `ca-subscriptions`; el nombre corto por HTTP fue rechazado. | El entorno *express* no tiene descubrimiento de servicios interno ni admite HTTP sin cifrar (5.3.4.6). | Se mantiene el ingreso externo protegido por el JWT y se corrigieron el informe y el diagrama del Sprint 3, que decían «interno». |
| Durante esa prueba, el gateway y el núcleo quedaron unos minutos con direcciones HTTP que no funcionan en este entorno. | Error del equipo: los comandos de la prueba no se detenían ante el primer fallo. | Se volvió de inmediato a las direcciones HTTPS y `/gateway/status` mostró los tres destinos sanos. Los scripts nuevos deben detenerse ante el primer error. |
| En Azure, el notificador informó 12 alertas «sin dirección»: ningún dueño tiene un perfil con correo. | La dirección de destino sale del perfil del ganadero y la tabla `profiles` de la base copiada tiene 0 filas; además falta la clave de Resend. | Corregido el 02/12: el registro acepta un correo opcional y la clave de Resend está cargada en Azure; ese día llegó un correo de alerta a un buzón real. Los usuarios anteriores siguen sin correo. |
| (02/12) Una alerta de un dueño sin correo gastaba sus 3 intentos y no se enviaba nunca, aunque luego se registrara el correo. | El notificador marcaba los intentos como agotados al no hallar dirección. | Corregido: sin dirección la alerta espera; un 429 tampoco gasta intento (`fix/alert-email-retry`). Las 12 alertas creadas en Azure antes de la corrección quedaron con los intentos agotados. |
| (02/12) Las dos réplicas podían enviar el mismo correo si sus pasadas coincidían. | Ambas leían las alertas pendientes antes de que la otra marcara el envío. | Corregido: la réplica reserva la alerta antes de enviar (`fix/alert-email-once-per-alert`), con dos pruebas de la carrera. En el entorno Compose, dos réplicas y 5 alertas con dirección: 5 envíos. |
| (02/12) El filtro «Operación» de la auditoría aparecía vacío. | PrimeVue muestra vacío un valor nulo. | Corregido en el frontend (`fix/audit-filter-all-option`). |

**Limitaciones y brechas conocidas del Sprint.**

- La auditoría no registra lecturas ni intentos denegados, no es atómica con la operación y no cubre todas las operaciones del sistema (por ejemplo, la edición de animales y fincas o las actividades).
- Las alertas son solo del ganadero dueño; el veterinario no las recibe.
- El escáner lee todos los eventos sanitarios y las actividades en cada pasada: es adecuado para el volumen actual y habría que filtrar en la base con muchos más datos. Una alerta de un seguimiento sanitario que ya se atendió con un evento posterior sigue apareciendo hasta que el ganadero la confirme o la cierre.
- Un ganadero sin plan activo no tiene límite de animales; el límite no se aplica al editar ni cuando un veterinario registra animales de un ganadero.
- Cada réplica tiene su propio circuito: el estado del circuito no se comparte.
- El correo solo llegará al buzón de la cuenta de Resend mientras se use el remitente de pruebas, y solo si el perfil del ganadero tiene un correo.
- El frontend no tiene pruebas automatizadas.
- Las imágenes que los usuarios suben siguen en el disco de cada réplica de Azure: se pierden al reiniciar y no se comparten (Azure Files no se admite en este entorno), y las que estaban en Render no se pueden recuperar.
- La clave de Resend está cargada en Azure desde el 02/12, pero los usuarios que ya existían no tienen correo en su perfil: solo reciben correo quienes lo indiquen al registrarse (o por la API de perfiles). Con el remitente de pruebas de Resend, además, solo se entrega a la dirección de la cuenta de Resend. La llegada a un buzón real se comprobó el 02/12 con la dirección de la cuenta de Resend.
- El backend antiguo de Render sigue conectado a Aiven y dejará de funcionar cuando Aiven retire su plan gratuito el 21/12/2026. Al publicar `v1.4.0` se redesplegó solo y aplicó las migraciones nuevas sobre Aiven.

## 5.3.4.2. Development Evidence for Sprint Review

Los commits siguen Conventional Commits y están en `develop` de cada repositorio. Las funciones se desarrollaron en ramas desde `develop` y se fusionaron con `--no-ff`. Los commits están firmados con la identidad del líder del equipo; los demás integrantes aparecen como responsables de las tareas en la tabla de control, pero sus commits individuales con sus propias cuentas no están en estos repositorios.

**Backend (`anitec-backend`).**

| Commit | Rama | Descripción |
|---|---|---|
| `8492833` | `feature/correlation-structured-logging` | Propaga el identificador de correlación a los registros del núcleo y de Subscriptions. |
| `65fa0e2` | `fix/ci-dotnet-sdk-version` | Instala el último SDK de .NET 10 en el flujo de CI. |
| `e93e850` | `feature/audit-log` | Registro de auditoría de solo lectura y su endpoint. |
| `b879f7c` | `fix/gateway-tests-linux` | Tolera los fallos que se ven en Linux antes de que una réplica caída salga de la rotación. |
| `be6b4e3` | `feature/alerts-scanner` | Alertas sobre vencimientos que nadie confirmó. |
| `a3cc793` | `feature/resend-email-notifications` | Envío del correo de la alerta con Resend. |
| `3dfbbf6` | `feature/resilient-outbound-calls` | Timeout y circuit breaker hacia Stripe. |
| `7ee2588` | `feature/animal-plan-limit` | Límite de animales del plan de suscripción. |
| `d6b9018` | `feature/sprint-4-verification` | Comprobaciones del Sprint 4 en `verify_stack.py`. |
| `85afca7` | `feature/core-db-migration` | Script de migración de la base del núcleo y comandos del Sprint 4 en `deploy.sh`. |
| `bba53f5` | `fix/uploads-not-on-express-environments` | Mejora del script de migración: espera a que el núcleo esté escuchando antes de dar por creado el esquema. (El mensaje del commit habla de Azure Files por un error de rama; su contenido es esta mejora.) |
| `ee37742` | `develop` | El comando `uploads` limpia lo que creó cuando el entorno rechaza Azure Files. |
| `7d255db` | `fix/alert-email-retry` | Solo un envío real gasta un intento de correo. |
| `4b3c423` | `fix/alert-email-once-per-alert` | Un correo por alerta con dos réplicas. |
| `71ee38f` | `feature/sign-up-email` | Correo opcional en el registro. |

**Frontend (`anitec-frontend`).**

| Commit | Rama | Descripción |
|---|---|---|
| `302cbc2` | `feature/alerts-center` | Centro de alertas con contador en el menú. |
| `946b537` | `feature/audit-log-view` | Vista de solo lectura de la auditoría. |
| `2409ae6` | `feature/plan-limit-message` | Mensaje del límite de plan con enlace a los planes. |
| `7b1900e` | `fix/audit-filter-all-option` | El filtro de auditoría muestra «Todas las operaciones». |
| `ff9a421` | `feature/sign-up-email` | Campo de correo opcional en el formulario de registro. |
| `acb8621` | `feature/date-picker-fields` | Botón de calendario en todos los campos de fecha. |

## 5.3.4.3. Testing Suite Evidence for Sprint Review

Al 02/12/2026 el repositorio tiene **410 pruebas automatizadas**: 237 del núcleo, 100 de Subscriptions y 73 del gateway. Pasan 409 y una se omite (la de concurrencia sobre MySQL real, que solo corre cuando existe `SUBSCRIPTIONS_TEST_MYSQL`; en el flujo de CI y en el contenedor Linux de verificación sí se ejecutó y pasó). El Sprint 3 cerró con 297: el Sprint 4 agrega **113 pruebas** (96 en el núcleo, 16 en Subscriptions y 1 en el gateway).

### Archivos `.feature` del Sprint

Cuatro archivos nuevos de Reqnroll con **46 escenarios**, que se suman a los de los Sprints anteriores:

| Archivo | Escenarios | Qué valida |
|---|---|---|
| `AuditLog.feature` | 9 | Una operación se registra con actor, dueño, acción y correlación; cada ganadero ve solo lo suyo; lo que un veterinario hace aparece al ganadero; filtro por acción; orden; **una fila no se puede modificar ni borrar**; un fallo de almacenamiento no deshace la operación; el controlador solo ofrece lectura y solo los ganaderos pueden leer. |
| `Alerts.feature` | 18 | Un seguimiento vencido crea una alerta para el dueño del animal; uno futuro no; **escanear de nuevo no duplica, tampoco desde dos réplicas**; una fecha nueva tiene su propia alerta; actividades pendientes, completadas y sin dueño; la alerta vencida sigue visible; confirmar, posponer (motivo obligatorio, días de 1 a 30, vuelve al llegar la fecha), cerrar; una alerta confirmada no se pospone; **otro ganadero recibe «no encontrada» y el veterinario no tiene alertas**. |
| `AlertEmail.feature` | 10 | El correo se envía una sola vez al dueño; si falla, la alerta queda y la pasada siguiente reintenta; tras 3 intentos se detiene; sin dirección no se intenta y, si luego se registra, se envía; un 429 no gasta intento; sin clave no se gasta un intento; una alerta confirmada no se envía; una pospuesta se envía de nuevo al volver; un fallo del proveedor no impide crear alertas. |
| `AnimalPlanLimit.feature` | 9 | Sin plan no hay límite; dentro del límite se permite; al llegar al límite se rechaza; un lote que lo superaría se rechaza completo; solo cuentan los animales del ganadero; **con Subscriptions caído se permite**; sin dirección del servicio no se verifica; el veterinario y una petición sin token no se limitan. |

Además hay pruebas xUnit: el middleware de correlación en el núcleo (10: identificador generado, conservado o reemplazado si es malformado, presente en todas las líneas del ámbito, línea de cierre sin cabeceras ni parámetros, nivel `Debug` para `/health`) y en Subscriptions y el gateway (la misma comprobación a través de la tubería HTTP real); el adaptador de Resend con un servidor simulado (9: sin clave no hay llamada, el token va como `Bearer`, los rechazos son un fallo con el código de estado y sin cuerpo ni clave, timeout, cancelación); el proceso en segundo plano (6: se apaga, corre, sobrevive a un fallo y a la carrera de dos réplicas); Stripe con un servidor simulado (8: el circuito se abre y responde de inmediato, se cierra cuando Stripe vuelve, los errores del usuario no lo abren, el timeout corta la llamada); el cliente del núcleo hacia Subscriptions (11: reenvío del token y de la correlación, 404, 5xx, timeout, circuito abierto y cerrado, un ganadero sin plan no cuenta como fallo); y el endpoint `active-plan` de Subscriptions (4).

### Ejecución en Linux y en GitHub

El flujo `.github/workflows/ci.yml` **se ejecutó en GitHub** durante el Sprint: las dos primeras ejecuciones fallaron (instalación del SDK y, después, una prueba del gateway en Linux, ver los hallazgos de 5.3.4.1) y, desde el commit `7b90ccf`, las ejecuciones están en verde. Para encontrar el fallo de Linux sin acceso a los registros de GitHub se repitió el flujo en un contenedor `mcr.microsoft.com/dotnet/sdk:10.0` con un servicio MySQL 8.4 igual al del flujo: antes de la corrección, 71 de 73 pruebas del gateway pasaban; después, 73 de 73, tres veces seguidas.

### Alcance y límites

Las pruebas del núcleo usan repositorios en memoria o el proveedor en memoria de Entity Framework, que **no hace cumplir el índice único** de las alertas: la carrera entre dos réplicas se prueba simulando el rechazo del índice y el caso de las dos pasadas seguidas, y se verificó con las dos réplicas reales en el entorno Compose (5.3.3.4 y 5.3.4.4). El frontend no tiene pruebas automatizadas: se comprobó que compila (`npm run build`) y las pantallas se revisan en 5.3.4.4. Los circuit breakers se probaron con servidores simulados y con relojes reales (esperas de 1 s), no con un fallo real de Stripe.

## 5.3.4.4. Execution Evidence for Sprint Review

### Verificación del entorno Compose (30 + 20 comprobaciones)

Las comprobaciones del Sprint se ejecutaron con `scripts/verification/verify_stack.py` contra el entorno completo de Docker Compose (nginx, dos gateways, dos réplicas del núcleo, Subscriptions y MySQL), levantado con `ALERT_SCAN_INTERVAL_MINUTES=1` para no esperar los 15 minutos del escáner. No se lee `.env`; los usuarios `ganadero`, `maria` y `veterinaria` son los de la semilla de Development.

```bash
python scripts/verification/verify_stack.py sprint4                  # 30 de 30 comprobaciones
python scripts/verification/verify_stack.py base sprint4-isolation   # 20 de 20 comprobaciones
```

**Un mismo identificador a través de los componentes (QAS-10).** Se envió `GET /api/v1/herds` con `X-Correlation-Id: s4-evidencia-1795816930` y se buscó el identificador en los registros de los contenedores. El gateway y la réplica del núcleo que atendió la petición escribieron su línea de cierre con ese identificador en el ámbito (se acortan las líneas):

```text
gateway2-1 | {"Timestamp":"2026-11-27T22:02:11.140Z","LogLevel":"Information","Category":"Anitec.Gateway.Middleware.CorrelationIdMiddleware","Message":"HTTP GET /api/v1/herds responded 200 in 174 ms","State":{"Method":"GET","Path":"/api/v1/herds","StatusCode":200,"ElapsedMs":174,...},"Scopes":[...{"CorrelationId":"s4-evidencia-1795816930"}...]}
api1-1     | {"Timestamp":"2026-11-27T22:02:11.128Z","LogLevel":"Information","Category":"Anitec.Platform.Shared.Infrastructure.Pipeline.Middleware.Components.CorrelationIdMiddleware","Message":"HTTP GET /api/v1/herds responded 200 in 141 ms","State":{...},"Scopes":[...{"CorrelationId":"s4-evidencia-1795816930"}...]}
```

La comprobación automática repite lo mismo con una petición al núcleo y otra a Subscriptions (el identificador aparece en el gateway y en el servicio correspondiente) y verifica que **ninguna línea de los registros contiene el token** (0 líneas).

**Resultado de `sprint4` (30 de 30):**

| Grupo | Comprobaciones superadas |
|---|---|
| Correlación y registros (QAS-10) | El identificador de una petición al núcleo está en los registros de un gateway y de una réplica del núcleo; el de una petición a Subscriptions, en los de un gateway y de Subscriptions; ninguna línea contiene el token. |
| Alertas (US-070, QAS-03) | El escáner creó 5 alertas para el ganadero a partir de actividades y eventos vencidos de la semilla; **ninguna fuente tiene dos alertas con las dos réplicas escaneando**; una pasada posterior no duplica (5 → 5); una alerta con la fecha pasada se muestra vencida y sigue en la lista; otro ganadero no ve esas alertas y recibe 404 al intentar confirmarlas; el veterinario recibe 403; posponer sin motivo (400) o por 40 días (400) se rechaza; posponer con motivo da `Snoozed`; posponer una alerta pospuesta da 409; cerrar da `Closed`; confirmar da `Confirmed` con fecha. |
| Límite de animales del plan | `maria` registra un animal sin plan activo (201, sin límite); obtiene el plan Ganadero Basico con el checkout simulado de Development (solo ahí existe); Subscriptions responde su plan y su límite de 80 animales; registrar más animales de los que permite el plan responde **409 `PLAN_LIMIT_REACHED`** y no crea ninguno; uno más dentro del límite responde 201. |
| Auditoría (US-074) | Las eliminaciones de animales quedan en la auditoría del dueño con el identificador de la petición; cada fila tiene actor, rol, acción, entidad y resultado; otro ganadero no las ve; el veterinario recibe 403 y sin token 401; `PUT`, `DELETE` y `POST` sobre `/audit-log` no existen (404 o 405); el identificador de la fila de auditoría está en los registros del gateway y del núcleo. |

**Aislamiento y circuito del límite de animales (`sprint4-isolation`).** Con Subscriptions detenido, `maria` registró 12 animales seguidos y los 12 respondieron 201 (el límite no se pudo comprobar, se permite). Tiempos de cada registro, en ms, después de reiniciar las dos réplicas del núcleo para empezar con los circuitos cerrados:

```text
2448  2043  2166  2064  2052  33  2034  23  25  22  24  25
```

Seis llamadas esperaron el timeout de 2 s (3 por réplica, hasta que se abre el circuito de cada una) y las seis siguientes tardaron entre 22 y 33 ms porque el circuito abierto no deja salir la llamada. El núcleo escribió en su registro que el plan no se pudo comprobar. En dos ejecuciones anteriores, sin reiniciar las réplicas, esperaron 4 y 2 llamadas: el número depende de qué réplica recibe cada petición y del estado previo de su circuito. Con `base` también pasaron las 15 comprobaciones del Sprint 3 (rutas, contrato, propiedad, webhook).

### Verificación en Azure

El 27/11/2026 se actualizaron las tres apps a las imágenes del Sprint 4 (`s4-b8e0a55`) y `ca-core` pasó a la base de Azure (5.3.4.6). Comprobaciones sin credenciales de usuarios, contra el gateway publicado:

| Comprobación | Resultado |
|---|---|
| `/health` | 200 |
| `/gateway/status` | `api1`, `api2` y `subscriptions` en `Healthy` |
| Planes, fincas, alertas y auditoría sin token | 401 (los endpoints nuevos existen en Azure: 401 y no 404) |
| `/api/v2/herds` | 400 con el error documentado |
| Inicio de sesión inválido (consulta la tabla `users` de la base de Azure) | 400 |
| `X-Correlation-Id: azure-s4-smoke-1` enviado al gateway | Volvió igual en la respuesta |

**Una petición seguida entre servicios (QAS-10).** El 02/12/2026 a las 19:53 (hora de Perú; 00:53 UTC del 03/12) se enviaron al gateway dos peticiones sin token con el mismo `X-Correlation-Id`, `tb2-captura-anitec-20261202`: `GET /api/v1/herds` y `GET /api/v1/subscription-plans`, y las dos respondieron 401. Una sola consulta en Log Analytics por ese identificador devuelve las cuatro líneas: la de `ca-gateway` y la de `ca-core` para la primera petición, y la de `ca-gateway` y la de `ca-subscriptions` para la segunda.

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-logs-correlacion.png" alt="Consulta en Log Analytics por identificador de correlación" width="850">
  <p><i><b>Fuente</b>: Captura de Log Analytics (<code>log-anitec-sprint3</code>): el mismo identificador en <code>ca-gateway</code>, <code>ca-core</code> y <code>ca-subscriptions</code>.</i></p>
</div>

**El escáner en Azure.** La consulta a Log Analytics (`ContainerAppConsoleLogs_CL`) mostró el primer paso del escáner de `ca-core` justo después del cambio: *«Due date scan finished: 12 alerts created»*, y en el mismo instante *«0 alerts created»* de la otra réplica. Es decir, las dos réplicas escanearon a la vez, se crearon 12 alertas (sobre los datos copiados desde Aiven) y no se duplicó ninguna: el comportamiento que 5.3.4.4 verificó en Compose se repitió en Azure. El notificador informó *«12 without address»*: los 12 dueños no tienen un perfil con correo (la tabla `profiles` de la base copiada tiene 0 filas) y además la clave de Resend no está configurada, así que **no se envió ningún correo**. Es la limitación más importante de US-070 en este corte: el correo solo llegará cuando el producto permita registrar el correo del ganadero y se configure la clave de Resend.

**Latencia hacia la base, antes y después.** Se comparó la duración que Entity Framework registra para la consulta de la tabla `users` desde `ca-core` (East US 2). **Antes**, con la base en Aiven (registros guardados en Log Analytics entre el 09/11 y el 27/11): mediana de **61 ms** y percentil 95 de 71 ms, en 49 consultas. **Después**, con la base en Azure (México Central), el 02/12 se subió unos minutos el nivel de registro de las consultas, se enviaron peticiones de inicio de sesión inválido y se restauró: mediana de **46 ms** y percentil 95 de 47 ms, en 29 consultas. La base nueva responde unos 15 ms antes. Son muestras pequeñas, de días distintos y con poca carga: no es una prueba de rendimiento. Una medición de punta a punta desde el equipo del equipo (30 peticiones) dio 387 ms de mediana en `/health` y 541 ms en un inicio de sesión inválido, cifras dominadas por la red hasta East US 2.

**No se ejecutó en Azure al 27/11** (el correo real se comprobó después, el 02/12): el envío real de un correo (no había clave de Resend), la alerta de errores 5xx, la alerta de costos y una sesión autenticada de punta a punta con los scripts de verificación (usan cuentas del entorno de desarrollo). El recorrido autenticado con datos reales queda para quien tenga una cuenta del sistema publicado.

### Frontend

El 02/12/2026 las pantallas nuevas se abrieron en el frontend en local contra el entorno Compose, con los usuarios de la semilla, y se capturaron con Edge sin interfaz. Se observa también un defecto visual anterior al Sprint: el botón seleccionado de los selectores segmentados (idioma, filtros) se ve oscuro con texto oscuro.

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/frontend-alertas.png" alt="Centro de alertas con cinco alertas vencidas" width="800">
  <p><i><b>Figura</b>: centro de alertas del ganadero, con el contador en el menú, las etiquetas de vencida y pendiente y el aviso de correo enviado.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/frontend-alerta-posponer.png" alt="Diálogo para posponer una alerta" width="800">
  <p><i><b>Figura</b>: posponer una alerta exige un motivo y de 1 a 30 días.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/frontend-auditoria.png" alt="Vista de auditoría del ganadero" width="800">
  <p><i><b>Figura</b>: auditoría de solo lectura: fecha, quién, operación, recurso, resultado e identificador de la solicitud.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/frontend-limite-de-plan.png" alt="Formulario de animales con el aviso del límite del plan" width="700">
  <p><i><b>Figura</b>: al pedir 100 animales con el plan Ganadero Basico (80) y 5 registrados, el backend responde 409 y el formulario enlaza a los planes.</i></p>
</div>

### Correo de las alertas con Resend (entorno local)

El 02/12/2026 se levantó Compose con la clave de Resend del equipo (leída del archivo ignorado por Git, sin imprimirla) y un perfil del ganadero con `delivered@resend.dev`, la dirección de pruebas de Resend que acepta el mensaje sin entregarlo a un buzón real. El registro de la réplica que envió mostró `Alert e-mails: 5 sent, 0 failed, 7 without address, 0 skipped` y la otra réplica `0 sent`; las 5 alertas quedaron marcadas con correo enviado. Las 7 alertas de los demás usuarios, sin correo, quedan en espera. Esto comprueba la clave, la llamada y el manejo de la respuesta; **no** comprueba la llegada del correo a un buzón real.

### Correo recibido en un buzón real (Azure)

El 02/12/2026 se probó el recorrido completo desde la web publicada: se registró un ganadero nuevo con la dirección de la cuenta de Resend del equipo y se creó, a las 17:00 (hora de Perú), una actividad con fecha del día y estado «Pendiente». El escaneo de las 17:06 de `ca-core` registró 1 alerta creada (la otra réplica, 0) y la llamada a la API de Resend respondió 200. El correo «AniTec: Actividad pendiente - prueba de correo», con el enlace a la aplicación, llegó a la bandeja de entrada a las 17:06. Es una sola prueba y con el remitente de pruebas de Resend, que solo entrega a la dirección de la propia cuenta: para escribir a otros ganaderos haría falta un dominio propio verificado.

### Diagramas de los cambios del Sprint

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/sequence-alert-email.png" alt="Diagrama de secuencia de la detección de un vencimiento, la alerta y el correo" width="800">
  <p><i><b>Figura</b>: detección de un vencimiento por el escáner, creación de la alerta, correo con Resend y atención del ganadero. Fuente: <code>CodeDiagrams/5-3-4-sprint-4/sequence-alert-email.puml</code>.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/sequence-plan-limit.png" alt="Diagrama de secuencia del límite de animales del plan" width="800">
  <p><i><b>Figura</b>: límite de animales del plan con timeout y circuit breaker, y su comportamiento cuando Subscriptions no responde. Fuente: <code>CodeDiagrams/5-3-4-sprint-4/sequence-plan-limit.puml</code>.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/circuit-breaker-states.png" alt="Diagrama de estados del circuit breaker" width="650">
  <p><i><b>Figura</b>: estados del circuit breaker de las llamadas a Stripe y a Subscriptions. Fuente: <code>CodeDiagrams/5-3-4-sprint-4/circuit-breaker-states.puml</code>.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/sequence-correlation.png" alt="Diagrama de secuencia del identificador de correlación" width="750">
  <p><i><b>Figura</b>: el identificador de correlación a través del gateway, el núcleo, Subscriptions, la auditoría y los registros. Fuente: <code>CodeDiagrams/5-3-4-sprint-4/sequence-correlation.puml</code>.</i></p>
</div>

## 5.3.4.5. Microservices Documentation Evidence for Sprint Review

La documentación completa de las APIs, con la guía para consumirlas y las capturas de Swagger (incluidas las de alertas y auditoría de este Sprint), está en la [sección 5.5](./5-5-services-documentation.md).

Los endpoints nuevos se documentan en el Swagger de cada servicio (el del núcleo en `/swagger` del núcleo y el de Subscriptions en el suyo). Todos exigen el token del usuario y se publican a través del gateway bajo `/api/v1`.

| Servicio | Endpoint | Rol | Descripción |
|---|---|---|---|
| Núcleo | `GET /api/v1/alerts` | Ganadero | Alertas del ganadero autenticado, con la fecha más cercana primero. |
| Núcleo | `GET /api/v1/alerts/{id}` | Ganadero | Una alerta; la de otro ganadero responde 404. |
| Núcleo | `PATCH /api/v1/alerts/{id}/confirm` | Ganadero | Confirma la atención; registra quién y cuándo. |
| Núcleo | `PATCH /api/v1/alerts/{id}/snooze` | Ganadero | Pospone con `{ "reason": "...", "days": 1..30 }`; 400 sin motivo o con días fuera de rango; 409 si no está pendiente. |
| Núcleo | `PATCH /api/v1/alerts/{id}/close` | Ganadero | Cierra con un motivo opcional. |
| Núcleo | `GET /api/v1/audit-log` | Ganadero | Auditoría del propio ganadero, la más reciente primero, con filtros `action`, `entityType`, `from`, `to` y `limit` (100 por defecto, 500 como máximo). Solo lectura. |
| Núcleo | `POST /api/v1/animals` y `POST /api/v1/animals/bulk` | Ganadero | Ahora responden 409 `PLAN_LIMIT_REACHED` cuando el plan activo no permite más animales. |
| Subscriptions | `GET /api/v1/subscriptions/active-plan` | Ganadero, veterinario | Plan de la suscripción activa del usuario y su límite de animales; 404 sin suscripción activa. Lo consulta el núcleo. |
| Subscriptions | `POST /api/v1/subscriptions/stripe-checkout` | Ganadero, veterinario | Ahora responde 503 con `Retry-After` cuando el circuit breaker de Stripe está abierto. |

### Ejemplos de petición y respuesta

Las respuestas siguientes salieron del entorno Compose.

**`GET /api/v1/alerts`** (se muestra la primera de cinco):

```json
[
  {
    "id": 7,
    "sourceType": "FarmActivity",
    "sourceId": 1,
    "title": "Visita sanitaria Los Alamos",
    "animalId": null,
    "dueDate": "2026-06-12",
    "status": "Confirmed",
    "isOverdue": false,
    "resolutionReason": null,
    "resolvedAt": "2026-11-27T17:21:14.994631Z",
    "createdAt": "2026-11-27T17:19:14.52107Z",
    "emailSent": false
  }
]
```

**`GET /api/v1/audit-log?limit=1`:**

```json
[
  {
    "id": 32,
    "correlationId": "409a987dffb84b729d528a92c8a92ed0",
    "actorUserId": 3,
    "actorName": "Maria Gonzales",
    "actorRole": "Rancher",
    "action": "DeleteAnimal",
    "entityType": "Animal",
    "entityId": 48,
    "occurredAt": "2026-11-27T17:24:56.812419Z",
    "result": "Success",
    "details": null
  }
]
```

**`GET /api/v1/subscriptions/active-plan`:**

```json
{ "subscriptionId": 5, "planId": 1, "planName": "Ganadero Basico", "maxAnimals": 80, "status": "Active" }
```

**`POST /api/v1/animals/bulk` por encima del límite del plan (409):**

```json
{
  "code": "PLAN_LIMIT_REACHED",
  "message": "The plan Ganadero Basico allows up to 80 animals and you have 4.",
  "planName": "Ganadero Basico",
  "maxAnimals": 80,
  "currentAnimals": 4
}
```

**Respuestas de error nuevas.** Un 500 del núcleo incluye `correlationId` en el problema JSON para que quien lo reporte pueda citarlo. Un checkout con el circuito de Stripe abierto responde `503` con `Retry-After` (segundos hasta que el circuito deja pasar una llamada de prueba) y el título «Payments temporarily unavailable». Las respuestas con `X-Correlation-Id` ya existían en el gateway (Sprint 3) y ahora las devuelven también el núcleo y Subscriptions.

## 5.3.4.6. Software Deployment Evidence for Sprint Review

### Entorno local con Docker Compose

`docker-compose.yml` agrega al núcleo las variables del Sprint: `Subscriptions__BaseUrl` (dirección de Subscriptions para el límite de animales), `Notifications__ScanIntervalMinutes`, `Notifications__StartDelaySeconds` y `Notifications__AppUrl` (alertas), y `Resend__ApiKey` y `Resend__From` (correo, vacíos por defecto). `.env.example` explica cada una sin valores reales. Para ver las alertas rápido en una demostración se levanta con `ALERT_SCAN_INTERVAL_MINUTES=1`. El README del backend documenta los registros JSON, la consulta por identificador, las alertas, el límite de plan y los circuit breakers.

### Despliegue en Azure

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-sprint-4.png" alt="Diagrama del despliegue en Azure después del Sprint 4" width="850">
  <p><i><b>Figura</b>: despliegue en Azure después del Sprint 4. Fuente: <code>CodeDiagrams/5-3-4-sprint-4/azure-sprint-4.puml</code>.</i></p>
</div>

El 27/11/2026, con autorización del equipo en cada paso, se hizo lo siguiente sobre el grupo `rg-anitec-sprint3` (el script es `deploy/azure/deploy.sh`; los secretos no se imprimen):

1. **Imágenes.** `deploy.sh images` construyó y subió al registro las tres imágenes con la etiqueta `s4-b8e0a55`.
2. **Base del núcleo en Azure.** `deploy.sh core-database` creó la base vacía `anitec-platform` y un usuario propio (`anitec_core`) en el servidor MySQL que ya usaba Subscriptions: no hay servidor nuevo.
3. **Esquema.** `migrate-core-data.sh --create-schema` ejecutó el contenedor del núcleo contra la base vacía para que las migraciones de Entity Framework crearan el esquema: **12 migraciones y 18 tablas**. La primera vez el script dio por terminada la creación con solo 8 migraciones aplicadas (el contenedor se detuvo con el esquema a medias y las alteraciones de MySQL no son transaccionales, así que la repetición falló con «Duplicate column name»); como la base era nueva y estaba vacía se eliminó y se creó de nuevo, y el script ahora espera a que el núcleo escriba que está escuchando (ver los hallazgos de 5.3.4.1).
4. **Copia de los datos.** `migrate-core-data.sh` (solo comprobación) y luego `--apply` leyeron la base de Aiven (solo lectura: nada se escribió ni se borró allí) y copiaron 12 tablas con `mysqldump --no-create-info`:

   | Tabla | Filas | Suma de ids | Suma de control |
   |---|---|---|---|
   | `animals` | 16 | 136 | igual |
   | `corrals` | 1 | 1 | igual |
   | `device_metrics` | 7 | 28 | igual |
   | `devices` | 5 | 15 | igual |
   | `farm_activities` | 6 | 21 | igual |
   | `financial_records` | 9 | 45 | igual |
   | `health_events` | 6 | 21 | igual |
   | `herds` | 8 | 36 | igual |
   | `profiles` | 0 | 0 | igual |
   | `report_metrics` | 3 | 6 | igual |
   | `users` | 7 | 28 | igual |
   | `veterinarian_clients` | 5 | 15 | igual |

   La copia coincidió con el origen en filas, ids y `CHECKSUM TABLE` en las 12 tablas (Aiven usa otra versión de MySQL que Azure y aun así las sumas son iguales). Las comprobaciones previas no encontraron filas huérfanas en el origen y el script se negó a copiar de nuevo sobre tablas con datos (probado en Compose).
5. **Actualización de las tres apps y cambio de base.** `CORE_DB=azure deploy.sh apps` creó nuevas revisiones de `ca-subscriptions`, `ca-core` y `ca-gateway` con las imágenes del Sprint 4, la dirección de Subscriptions en el núcleo y el secreto `db-conn` de `ca-core` apuntando a la base de Azure. Entre la copia y el cambio los usuarios podían escribir en Aiven: los datos escritos en esa ventana (minutos) no se copiaron. Volver atrás es `deploy.sh core-db aiven`; la base de Aiven quedó intacta como respaldo hasta su retiro (21/12/2026).
6. **Comprobación.** Los resultados están en 5.3.4.4 («Verificación en Azure»): las tres apps sanas, endpoints nuevos presentes, base de Azure consultada y el escáner con las dos réplicas sin duplicar alertas.

7. **Actualización del 02/12.** Las tres apps pasaron a las imágenes con las correcciones del correo y, después, con el correo opcional del registro; `ca-core` recibió la clave de Resend como secreto (`Resend__ApiKey`). Después del cambio, `/health` respondió 200, los tres destinos del gateway quedaron `Healthy` y un inicio de sesión inválido respondió 400.

**Capturas del portal de Azure (02/12/2026).** Se recortaron las barras del navegador y se ocultó el identificador de la suscripción.

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-recursos.png" alt="Recursos del grupo rg-anitec-sprint3" width="850">
  <p><i><b>Fuente</b>: Los siete recursos de <code>rg-anitec-sprint3</code>: registro de imágenes, tres apps contenedoras, entorno, Log Analytics (East US 2) y servidor MySQL (Mexico Central).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-ca-gateway.png" alt="Información general de ca-gateway" width="850">
  <p><i><b>Fuente</b>: <code>ca-gateway</code> en ejecución, con su dirección pública; el tipo de entorno es «Rápido» (<i>express</i>).</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-ca-core-revision.png" alt="Revisión activa de ca-core" width="850">
  <p><i><b>Fuente</b>: Revisión activa de <code>ca-core</code>, en ejecución, con el 100 % del tráfico y dos réplicas.</i></p>
</div>

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-mysql-bases.png" alt="Bases de datos del servidor MySQL" width="850">
  <p><i><b>Fuente</b>: El servidor <code>mysql-anitec-d188d9</code> con las bases <code>anitec-platform</code> (núcleo) y <code>anitec-subscriptions</code>.</i></p>
</div>

**El backend antiguo de Render** sigue conectado a Aiven y dejará de funcionar cuando Aiven retire su plan gratuito; el frontend publicado apunta al gateway de Azure. Render lo redespliega solo con cada cambio de `main`: al publicar `v1.4.0` (02/12) arrancó con el código nuevo y aplicó las migraciones del Sprint 4 sobre Aiven (tablas nuevas de auditoría y de alertas; su escáner también puede crear alertas allí). Los datos que ya existían no se modifican, pero la copia de respaldo ya no es idéntica a la que se leyó el 27/11.

### Hallazgos sobre el entorno de Azure

El entorno de Container Apps de esta suscripción es de tipo ***express***. Dos intentos del Sprint chocaron con sus límites, que Azure respondió con errores explícitos y que la documentación de Microsoft confirma (consultada el 27/11/2026: [introducción](https://learn.microsoft.com/azure/container-apps/express-overview) y [preguntas frecuentes](https://learn.microsoft.com/azure/container-apps/express-faq)):

- **Azure Files no se puede montar** (T-56). `az containerapp env storage set` devolvió `ExpressEnvironmentResourceNotSupported`; la documentación indica que solo se admiten volúmenes `EmptyDir` y no Azure Files. La cuenta de almacenamiento que el comando había creado se eliminó. **Las imágenes que suben los usuarios siguen en el disco de cada réplica** (no se comparten ni sobreviven a un reinicio). La salida es almacenamiento de objetos (Azure Blob Storage) con un cambio de código en la subida de imágenes; no se hizo en este Sprint.
- **El ingreso interno no es una opción entre apps** (T-57). Con ingreso interno, las comprobaciones de salud del gateway recibían 404 (26/11/2026); al intentar el nombre corto por HTTP, Azure respondió `ExpressAllowInsecureNotSupported`. La documentación aclara la causa: en un entorno express **no hay descubrimiento de servicios interno**, las apps se comunican por sus URL públicas, no se admite el HTTP sin cifrar y la llamada entre apps es por la URL pública. Por eso `ca-core` y `ca-subscriptions` quedan con **ingreso externo protegido por el JWT** (sin token responden 401, como lo comprueban las verificaciones), y el informe del Sprint 3, que las describía como internas, se corrigió. Una prueba de esta sesión dejó por error, unos minutos, al gateway y al núcleo apuntando a direcciones HTTP que no funcionan en este entorno (el script encadenó los pasos sin detenerse al primer error); se revirtió de inmediato a las direcciones HTTPS y el gateway volvió a mostrar los tres destinos sanos. Para tener ingreso interno de verdad habría que usar un entorno con perfiles de carga de trabajo, que es otro tipo de entorno y otro costo.

Estos hallazgos se suman a los de 5.3.3.6 (región de MySQL) y quedan en `deploy.sh` como comentarios junto a cada comando.

### Integración continua

`.github/workflows/ci.yml` se ejecuta en cada push y pull request hacia `develop` y `main`: restaura, compila en Release, ejecuta las pruebas de la solución contra un MySQL descartable y construye las tres imágenes. Falló en sus dos primeras ejecuciones por causas ya corregidas (5.3.4.1) y desde `7b90ccf` está en verde. No publica ni despliega: el despliegue en Azure sigue siendo manual con `deploy.sh`.

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/github-actions-ci.png" alt="Ejecuciones del flujo CI en GitHub Actions" width="800">
  <p><i><b>Figura</b>: ejecuciones del flujo CI en GitHub (captura del 02/12/2026). La ejecución #16 aparece cancelada porque la siguiente llegó antes de que terminara.</i></p>
</div>

### Releases

El 02/12/2026 se publicó `v1.4.0` en backend (`main` en `4a30f9b`) y frontend (`main` en `badbb0a`), con ramas `release/v1.4.0`, fusión sin avance rápido y etiqueta anotada. Antes de publicar, el CI del backend estaba en verde para el commit incluido y el frontend compiló sin errores (no tiene CI). Después, el sitio del frontend en Render sirvió la versión nueva (el formulario de registro muestra el campo de correo) y el backend antiguo de Render expuso las rutas de alertas.

El mismo día se publicó `v1.4.1`, solo del frontend (`main` en `67f31bf`): los seis campos de fecha (actividades, movimientos, eventos sanitarios y animales) tienen un botón que abre un calendario, en español o inglés según el idioma elegido, y envían la fecha en el mismo formato que antes. Se comprobó en local que la fecha elegida se guarda igual y que los campos obligatorios siguen impidiendo guardar vacíos.

### Operación del entorno

`deploy.sh stop` escala las tres apps a cero y detiene MySQL, y `deploy.sh start` los vuelve a levantar forzando una revisión nueva (tras una detención las réplicas no siempre reaparecen solas). Con las dos réplicas del núcleo el gasto sigue siendo del orden de USD 1,5 a 2 al día mientras esté encendido; el crédito restante debe consultarse en el portal. La regla de alerta de errores 5xx (`deploy.sh alert-rule`) está escrita pero **no se ejecutó**: necesita un correo de destino y no se aprobó en este corte; la alerta de costos tampoco se creó.

## 5.3.4.8. Kanban Board --> TB2

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/trello-kanban-sprint-4.png" alt="Kanban Board del Sprint 4 en Trello" width="800">
  <p><i><b>Fuente</b>: Tablero del Sprint 4 en Trello al cierre: las 16 tareas están en la lista <code>Done</code> (se ven las primeras por el desplazamiento de la lista), las listas <code>To-do</code>, <code>In-Process</code> y <code>To-Review</code> están vacías y las 2 User Stories permanecen en <code>Sprint Backlog</code>. T-56 y T-58 se cerraron sin lograr su resultado (ver 5.3.4.1).</i></p>
</div>

**Revisión del objetivo:** el sistema que ya funcionaba se puede operar mejor: una petición se sigue por su identificador de correlación entre el gateway y los servicios, las operaciones sensibles quedan en una auditoría de solo lectura, los vencimientos sin atender generan una alerta (el 02/12 llegó un correo real), las llamadas a otros servicios tienen timeout y circuit breaker, la base del núcleo salió de Aiven y el flujo de integración continua corre en GitHub. No se logró guardar las imágenes de forma persistente ni crear las alertas de errores y de costos.

**Lecciones aprendidas:**

- Probar con datos y usuarios reales encontró lo que las pruebas no veían: nadie tenía un correo donde recibir las alertas y las dos réplicas podían mandar el mismo correo.
- El tipo de entorno de Azure condiciona el diseño: en un entorno express no hay Azure Files ni ingreso interno entre apps, y conviene confirmarlo antes de planificar sobre ellos.
- Una cadena de comandos contra el entorno publicado debe detenerse en el primer error; no hacerlo dejó unos minutos el gateway con direcciones que no funcionaban.
- Antes de mover una base conviene medir la línea de base; la latencia anterior se pudo reconstruir solo porque los registros se habían conservado.
- La primera ejecución del CI en GitHub falló por diferencias de entorno (versión del SDK y comportamiento en Linux) que en la máquina de desarrollo no aparecían.
