# 5.3. Microservices Implementation

En esta sección se explica y evidencia el proceso de implementación, pruebas, documentación y despliegue de los Web Services de AniTec, organizado por Sprints. Cada Sprint registra su Sprint Backlog, la evidencia de desarrollo, de pruebas y de ejecución, la documentación de los endpoints, la evidencia de despliegue y los análisis de colaboración del equipo.

**Estado del capítulo en esta entrega:** los **Sprints 1, 2, 3 y 4** están documentados (secciones 5.3.1 a 5.3.4) y el despliegue en la nube está en la sección 5.4. Como en los Sprints 2 y 3, la subsección de colaboración del equipo (5.3.3.7 y 5.3.4.7) no se redacta.

| Sprint | Enfoque | Estado |
|---|---|---|
| [Sprint 1](./5-3-1-Sprint-1.md) | Puesta en línea de los tres productos (landing page, frontend y backend con su base de datos) y verificación de punta a punta del inicio de sesión. | Documentado |
| [Sprint 2](./5-3-2-Sprint-2.md) | Primera implementación de las iteraciones de diseño del capítulo IV: autorización por recurso y aprobación del veterinario por el ganadero (iteración 2), ingesta de telemetría con clave de dispositivo (iteración 6) y entorno local con balanceador y dos réplicas, en respuesta a la retroalimentación de TB1. | Documentado |
| [Sprint 3](./5-3-3-Sprint-3.md) | Subscriptions como servicio independiente con su propia base de datos, API Gateway con YARP, pago de prueba real con Stripe y webhook firmado, pruebas de contrato y de aislamiento de fallos (QAS-09) y despliegue en Azure Container Apps. | Documentado (fecha de cierre 19/11/2026) |
| [Sprint 4](./5-3-4-Sprint-4.md) | Observabilidad (identificador de correlación y registros JSON), auditoría de solo lectura, alertas de vencimientos con correo por Resend, circuit breaker hacia Stripe y hacia Subscriptions, límite de animales del plan, mover la base del núcleo de Aiven a Azure y primera ejecución del CI en GitHub (iteraciones 5 y 7). La iteración 4 (app móvil y sincronización) queda fuera. | Documentado (fecha de cierre por definir) |
