## Desafío DevOps – Arquitectura Serverless y Event-Driven (30–60 minutos)

### Objetivo

Diseñar, a alto nivel y desde cero, la arquitectura de una plataforma de notificaciones orientada a eventos (serverless, desacoplada y de costo mínimo), junto con un bosquejo de cómo se desplegaría y operaría. No se requiere código ejecutable; se valora claridad y simplicidad.

### Contexto (autónomo)

El sistema recibe solicitudes de notificación, construye el mensaje, decide a qué canal enviarlo (por ejemplo, correo o WhatsApp), realiza el envío, registra auditoría y mantiene un resumen operativo. Todo el procesamiento debe ser asíncrono y basado en eventos.

- **Eventos del dominio**: `NotificationRequested`, `NotificationBuilt`, `NotificationSent`, `NotificationStateChanged`.
- **Componentes lógicos**: constructor de mensajes (builder), ruteador (routing), trabajadores por canal (email/whatsapp), auditoría, resumen.

## Requerimientos

### Requerimientos funcionales

- **Ingesta**: un productor emite `NotificationRequested` para procesamiento asíncrono.
- **Construcción**: transformar `NotificationRequested` en `NotificationBuilt` aplicando plantillas/variables.
- **Ruteo**: decidir canal y direccionar al mecanismo de desacoplamiento del canal correspondiente.
- **Envío**: componentes por canal procesan unidades de trabajo, intentan entrega y emiten `NotificationSent`.
- **Estados**: ante fallos definitivos, emitir `NotificationStateChanged` y registrar motivo.
- **Auditoría y resumen**: almacenar eventos/metadata y mantener agregados por periodo, canal y estado.

### Requerimientos no funcionales

- **Arquitectura**: 100% serverless, orientada a eventos, componentes desacoplados.
- **Costos**: pago por uso y mínima capacidad provisionada.
- **Confiabilidad**: reintentos, mecanismo de fallos persistentes, idempotencia por `notificationId`/`requestId`.
- **Seguridad**: mínimo privilegio, cifrado en tránsito/en reposo, secretos gestionados externamente.
- **Observabilidad**: logs JSON, métricas por etapa/canal, dashboards y alarmas básicas.
- **Despliegue**: (solo conceptual) explicar cómo se versionaría y promovería la solución entre entornos.

## Arquitectura objetivo (alto nivel)

- Capa de encaminamiento/filtrado de eventos.
- Almacenamiento serverless para estado de notificaciones (consulta por id/estado/fecha).
- Mecanismo de desacoplamiento por canal (email/whatsapp) con reintentos y manejo de fallos persistentes.
- Funciones serverless: construcción, ruteo, envío por canal, auditoría, resumen.
- Integración con proveedores de entrega por canal (con opción de stub en dev).
- Almacenamiento económico para auditoría con ciclo de vida a archivado.
- Observabilidad: logs estructurados, métricas clave y alarmas.
- Seguridad: secretos gestionados y permisos mínimos por componente.

### Flujo de eventos

1. Productor → emite `NotificationRequested` para procesamiento asíncrono.
2. Construcción → genera `NotificationBuilt` (cuerpo renderizado).
3. Ruteo → envía al mecanismo de desacoplamiento del canal adecuado.
4. Envío → entrega al proveedor, emite `NotificationSent` o falla definitiva.
5. Estado → `NotificationStateChanged` ante fallo definitivo; auditoría y resumen actualizan evidencias y agregados.

## Buenas prácticas obligatorias

- Permisos mínimos por componente; separar ejecución de despliegue.
- Secretos fuera del repositorio; variables por entorno.
- Cifrado en tránsito/en reposo.
- Idempotencia y deduplicación por `notificationId`/`requestId`.
- Reintentos con backoff y mecanismo de fallos por canal.
- Logs JSON con `correlationId`; métricas y alarmas esenciales.
- Etiquetas por recurso: `Project`, `Env`, `Owner`, `CostCenter`.

## Material para la sesión (30–60 minutos)

- Diagrama de arquitectura (en software de diagramas) que muestre:
  - componentes, flujo de eventos y almacenamiento;
  - manejo de reintentos, mecanismo de fallos, idempotencia, seguridad y observabilidad;
  - 3 decisiones explícitas de reducción de costos.
- Justificación breve (bullets) de servicios elegidos y trade‑offs clave.
- Caso de ejemplo: un `NotificationRequested` y el resultado esperado en cada etapa.

## Criterios de evaluación

- Arquitectura serverless y event‑driven clara y coherente.
- Manejo de confiabilidad: reintentos, mecanismo de fallos, idempotencia y fallos parciales.
- Seguridad y secretos: mínimo privilegio y separación por entornos.
- Observabilidad mínima viable: logs, métricas y alarmas relevantes.
- Costo: decisiones explícitas para minimizarlo.
- Claridad del diagrama y de la explicación oral en tiempo.

## Formato de evaluación (30–60 min)

- 0–5 min: Objetivo, supuestos y alcance del diseño.
- 5–20 min: Diagrama de arquitectura mínimo (componentes, flujo de eventos, almacenamiento) y decisiones de servicios.
- 20–27 min: Operación: observabilidad, manejo de fallos/recuperación, costos y seguridad.
- 27–30 min: Preguntas, trade‑offs y mejoras futuras.

## Pruebas y validación (mínimas)

- Evento de entrada de ejemplo:
```
{
  "notificationId": "abc-123",
  "channel": "email",
  "to": "test@example.com",
  "template": "welcome",
  "data": { "firstName": "Ada" }
}
```
- Explicar el recorrido esperado: publicación → construcción → ruteo → envío → auditoría/resumen → métricas/alarma si falla.

### Ejemplos de pruebas manuales

- Publicar un `NotificationRequested` con datos mínimos (id, canal, destinatario, plantilla) y verificar:
  - que se genera `NotificationBuilt` con el cuerpo renderizado,
  - que el mensaje llega al proceso del canal correcto,
  - que se emite `NotificationSent` o se registra el fallo y estado correspondiente,
  - que auditoría y resumen reflejan el procesamiento.

## Restricciones

- No usar compute no serverless ni bases de datos con instancias persistentes.
- Sin pasos manuales críticos en consola para desplegar.
- Operar en una sola región.

## Guía para el diagrama (opcional)

- Nombrar claramente componentes y límites (ingesta, construcción, ruteo, canal, auditoría, resumen).
- Etiquetar eventos principales y puntos de decisión (ruteo, reintentos, fallos definitivos).
- Indicar dónde se almacenan estado y auditoría, y cómo se consultan.
- Señalar métricas/alarma clave (errores, elementos pendientes, latencia) y responsables.
- Resaltar decisiones de costo (pago por uso, archivado, batching) y sus efectos.

## Extras (opcional, suma puntos)

- Multi-cuenta (sandbox/prod) y despliegue cross-account.
- Canary/blue‑green para componentes críticos.
- Orquestación de flujos con compensaciones y timeouts.
- Catálogo de eventos publicado con esquemas y documentación.
- Pruebas de carga y reporte de costos/latencias.

## Duración y modalidad

- Se resuelve durante la sesión (30–60 minutos) usando un software de diagramas.
- No hay despliegue real ni entrega posterior obligatoria.
- La evaluación se basa en el diagrama y en las decisiones justificadas en tiempo real.


