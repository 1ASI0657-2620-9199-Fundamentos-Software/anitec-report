# 5.4. MicroServices Deployment

Esta sección documenta cómo se despliegan los servicios de AniTec en la nube. En el Sprint 3 se hizo el primer despliegue en **Microsoft Azure**: el API Gateway, el núcleo y el servicio de suscripciones corren en Azure Container Apps y la base de datos del servicio de suscripciones está en Azure Database for MySQL. El estado descrito es el del 12/11/2026, con las actualizaciones del Sprint 4 (27/11/2026) marcadas como tales: el núcleo pasó a una base de Azure Database for MySQL y las tres apps se actualizaron (sección 5.3.4.6). Lo que no se ejecutó se marca como diseñado.

## 5.4.1. Cloud Architecture Diagrams

El primer diagrama muestra el despliegue del Sprint 3: los recursos de Azure y su relación con Stripe y con la base real del núcleo, que entonces estaba en Aiven. Su código fuente está en `CodeDiagrams/5-3-3-sprint-3/azure-container-apps.puml`. El segundo diagrama (al final de esta subsección) muestra el despliegue después del Sprint 4: la base del núcleo ya está en el mismo servidor MySQL de Azure que la de Subscriptions, y el entorno es de tipo *express* (código en `CodeDiagrams/5-3-4-sprint-4/azure-sprint-4.puml`).

<div align="center">
  <img src="../../assets/chapter-5/Sprint3/azure-container-apps.png" alt="Arquitectura de despliegue en Azure Container Apps" width="900">
  <p><i><b>Fuente</b>: <code>CodeDiagrams/5-3-3-sprint-3/azure-container-apps.puml</code>.</i></p>
</div>

**Correspondencia entre el entorno local y Azure.**

| Entorno local (Docker Compose) | Azure | Observación |
|---|---|---|
| `lb` (nginx) delante de dos gateways | Ingreso externo HTTPS de `ca-gateway` | Azure termina el HTTPS y reparte entre las réplicas del gateway; no hay nginx. |
| `gateway1` y `gateway2` (YARP) | `ca-gateway`, de 1 a 2 réplicas | Mismo programa y misma configuración de rutas. |
| `api1` y `api2` (núcleo) | `ca-core`, 2 réplicas fijas | El gateway mantiene dos destinos con la misma dirección interna; el reparto lo hace el balanceador de Azure. |
| `subscriptions` | `ca-subscriptions`, 1 réplica | Ingreso externo con su propia URL, protegido por el JWT (sin token responde 401). El entorno es de tipo *express* y las apps se llaman por su URL pública; ver 5.3.4.6. |
| MySQL 8.4 con dos bases | Azure Database for MySQL con las dos bases (Subscriptions desde el Sprint 3 y el núcleo desde el Sprint 4) | Hasta el Sprint 3 el núcleo estaba en Aiven; la base de Aiven queda como respaldo hasta su retiro (21/12/2026). |
| `.env` con las claves | Secretos de Azure | Ninguna clave aparece como variable visible ni en el repositorio. |
| `docker compose logs` | Log Analytics (`log-anitec-sprint3`) | Con tope diario de 0,5 GB. |

<div align="center">
  <img src="../../assets/chapter-5/Sprint4/azure-sprint-4.png" alt="Arquitectura de despliegue en Azure después del Sprint 4" width="900">
  <p><i><b>Fuente</b>: <code>CodeDiagrams/5-3-4-sprint-4/azure-sprint-4.puml</code>, estado del 27/11/2026.</i></p>
</div>

## 5.4.2. Cloud Architecture Deployment

**Proveedor y recursos.** Azure for Students, región East US 2 para las apps y Mexico Central para MySQL (East US 2 no ofrece servidores flexibles de MySQL para esta suscripción; sección 5.3.3.6). Recursos del grupo `rg-anitec-sprint3`: entorno de Container Apps `cae-anitec-sprint3` (plan Consumo), tres Container Apps (`ca-gateway` con ingreso externo; `ca-core` y `ca-subscriptions` con ingreso externo protegido por el JWT), registro de imágenes `acranitecd188d9` (Basic), espacio de Log Analytics y el servidor MySQL `mysql-anitec-d188d9` (Burstable B1ms, 8.4).

**Automatización.** Un solo script versionado, `anitec-backend/deploy/azure/deploy.sh`, crea y configura todo con subcomandos independientes (`smoke`, `infra`, `images`, `database`, `apps`, `webhook`, `status` y `destroy`). Es idempotente donde importa (la creación de la base y del usuario de Subscriptions) y su borrado exige escribir el nombre del grupo. Los secretos salen de un archivo local ignorado por Git y se cargan como secretos de Azure; el script no imprime ningún valor. No es infraestructura como código declarativa (no hay Bicep ni Terraform): es un guion imperativo de la CLI de Azure.

**Qué se verificó y qué no.**

| Verificado el 08/11 y el 12/11/2026 | No verificado |
|---|---|
| El gateway responde `/health` con 200 y `/gateway/status` muestra el núcleo y Subscriptions sanos por HTTPS. | La latencia de Subscriptions hacia su base, ahora en otra región. |
| Sin token, `/api/v1/herds` responde 401; `/api/v2/...` responde 400; el webhook sin firma o con firma falsa responde 400. | El comportamiento con varias réplicas del gateway bajo carga (solo se usó una). |
| El núcleo llega a la base de Aiven por TLS (un inicio de sesión inválido responde 400 `InvalidCredentials`). | Un recorrido autenticado completo sobre el núcleo en Azure con los scripts de verificación (usan cuentas del entorno de desarrollo). |
| Un pago real de prueba (plan Ganadero Pro, PEN 99,00) desde el frontend en local hacia el gateway de Azure dejó la suscripción activa y un pago `Paid`; los registros muestran un solo `INSERT` por tabla. | La copia de los datos legados de suscripciones a Azure (el script solo se ejecutó en local). |
| El destino de webhook `anitec-azure` en Stripe recibió un evento real y Azure respondió 200 con `duplicate: true` tras la reentrega. | El cobro con otros medios de pago de Stripe; solo se probó la tarjeta de prueba. |

**Costo y duración.** Entre el 08/11 y el 12/11/2026 el grupo consumió USD 6,10 de los USD 100 del crédito (ritmo de entre USD 1,5 y 2 al día, estimado). Los recursos permanecen encendidos para la evaluación y se eliminarán con `deploy.sh destroy yes-delete-rg-anitec-sprint3` al terminar.

**Seguimientos.**

- **Migrar la base del núcleo.** *Hecho en el Sprint 4 (27/11/2026):* el núcleo usa la base `anitec-platform` del mismo servidor MySQL que Subscriptions, copiada desde Aiven con verificación de filas, ids y sumas de control (sección 5.3.4.6). Los datos copiados siguen en Aiven como respaldo hasta el 21/12/2026; el 02/12 el backend antiguo de Render, al redesplegarse con `v1.4.0`, agregó allí las tablas nuevas de auditoría y alertas, sin modificar los datos existentes.
- **Imágenes subidas por los usuarios.** Se guardan en el disco de cada contenedor y no se comparten entre réplicas ni sobreviven a un reinicio (hallazgo R6). En el Sprint 4 se intentó Azure Files y el entorno de Container Apps de tipo *express* no lo admite; la salida es Azure Blob Storage con un cambio de código, pendiente.
- **Alertas y observabilidad.** *Sprint 4:* registro JSON con identificador de correlación en los tres servicios y consulta en Log Analytics por ese identificador. Siguen pendientes la regla de alerta de errores 5xx (escrita en `deploy.sh alert-rule`, no ejecutada), la alerta de costos y las métricas y trazas distribuidas.
- **Despliegue continuo.** El flujo de GitHub Actions compila, prueba y construye las imágenes, pero no publica ni despliega; el despliegue en Azure es manual.
