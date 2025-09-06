
## 1) Contexto del problema y metas

* *Empresa:* ABC, monitoreo remoto de viviendas y oficinas.
* *Clientes actuales:* 2.500.
* *Meta 12 meses:* 30.000 clientes en el país.
* *Meta 3 años:* presencia en *≥10 países* de América Latina.
* *Servicios:*

  * Básicos: detección/apertura de *puertas y ventanas*.
  * Avanzados: *temperatura, humedad, CO₂, humo/gas*.
  * *Cuidado: monitoreo de **signos vitales* (adultos mayores), botón de pánico físico y en app.
* *Canales de acceso:* *App móvil* y *App web*.
* *Operación central:* 7x24x365, *SLA: procesamiento de señal **< 2 s, despliegue de reglas **< 5 s, **disponibilidad 99,95%*.
* *Rendimiento:* operación normal *10.000 señales/min, picos **50.000 señales/min*.
* *Seguridad y privacidad:* *confidencialidad e integridad absolutas*.
* *UX de consultas:* login *≤ 3 s; consulta de ubicaciones/eventos/reglas **≤ 2 s*.

---

## 4) Diez historias de usuario (con criterios de aceptación)

*HU-01 – Registro y autenticación segura*

* Como usuario nuevo quiero crear mi cuenta y autenticarme con MFA para asegurar que nadie me suplante.
* *Criterios:*

  1. Registro con verificación de email/SMS; 2) MFA activable; 3) Login ≤ 3 s P95; 4) Auditoría de intentos fallidos.

*HU-02 – Gestionar ubicaciones*

* Como usuario quiero crear/editar/eliminar mis ubicaciones para monitorearlas.
* *Criterios:* CRUD completo; validación de dirección; listado ≤ 2 s; historial de cambios.

*HU-03 – Vincular dispositivos*

* Como usuario quiero agregar sensores y asignarlos a una ubicación para activar monitoreo.
* *Criterios:* soporte de tipos (puerta/ventana, T/H, CO₂, humo, gas, wearables); onboarding guiado; estado online/offline.

*HU-04 – Definir reglas*

* Como usuario quiero crear reglas con condiciones (ej. puerta abierta cuando no hay ocupantes) para automatizar alertas.
* *Criterios:* editor con condiciones/umbrales/horarios; publicación en < 5 s; pruebas en sandbox; versionado.

*HU-05 – Recibir notificaciones*

* Como usuario quiero configurar destinatarios y canales (SMS, push, llamada) para enterarme de eventos críticos.
* *Criterios:* plantillas por idioma; reintento; confirmación de entrega; registro de notificaciones.

*HU-06 – Contacto con autoridades*

* Como usuario quiero que, ante eventos críticos validados, se notifique a autoridades para respuesta rápida.
* *Criterios:* integración por país; bitácora de despacho; SLA de enrutamiento < 10 s; capturar número de incidente.

*HU-07 – Botón de pánico*

* Como ocupante quiero activar el botón de pánico desde dispositivo o app para solicitar ayuda inmediata.
* *Criterios:* disponible aun con conectividad degradada (SMS/voz); redundancia; seguimiento y escalamiento.

*HU-08 – Operador central*

* Como operador quiero un panel con colas, correlaciones y KPIs para gestionar alertas 7x24.
* *Criterios:* vistas en vivo; asignación de casos; continuidad sin downtime durante despliegues.

*HU-09 – Internacionalización*

* Como usuario en LATAM quiero usar el sistema en mi idioma y horario para operar sin fricción.
* *Criterios:* i18n; formatos locales; multimoneda en facturación.

---

## 5) Restricciones y Objetivos de negocio (y restricciones tecnológicas)


Objetivos de negocio
Objetivo 1

Descripción del objetivo: Estar a la vanguardia tecnológica integrando y adaptando sensores de manera rápida.

Tiempo de cumplimiento: Cambios en sensores deben completarse en menos de 20 horas/hombre.

Mejora esperada al negocio: Mayor competitividad y capacidad de respuesta ante cambios tecnológicos.

Impacto en la arquitectura: La arquitectura debe ser altamente mantenible y modular, con bajo acoplamiento, permitiendo cambios rápidos en la capa de integración de sensores.

Objetivo 2

Descripción del objetivo: Expandirse a nuevos países con cambios legales, económicos, impositivos y financieros.

Tiempo de cumplimiento: Adaptación por país nuevo en menos de 40 horas/hombre.

Mejora esperada al negocio: Ampliación de mercado y diversificación geográfica.

Impacto en la arquitectura: Se requiere una arquitectura multi-país y multi-moneda, con soporte a localización y parametrización de reglas legales.

Objetivo 3

Descripción del objetivo: Incorporar procesos de analítica y predicción de incidentes con datos históricos.

Tiempo de cumplimiento: Procesamiento de modelos predictivos en menos de 4 segundos.

Mejora esperada al negocio: Reducción de riesgos, prevención de emergencias y generación de valor agregado a clientes.

Impacto en la arquitectura: Se necesitan módulos de analítica avanzada y motores de inferencia, integrados en tiempo real, con capacidad de escalamiento.

Objetivo 4

Descripción del objetivo: Rediseñar y desarrollar el sistema central de monitoreo para competir con el mercado.

Tiempo de cumplimiento:

Diseño y arquitectura en 4 meses.

Sistema completo en 12 meses.

Mejora esperada al negocio: Permanecer competitivo y asegurar liderazgo frente a nuevos rivales.

Impacto en la arquitectura: La arquitectura debe ser ágil, escalable y flexible, soportando un desarrollo rápido con equipo reducido.

Restricciones de negocio
Restricción 1

Descripción: Los cambios asociados a sensores deben realizarse en menos de 20 horas/hombre.

Usuario que expresa esta restricción: Dirección de tecnología de ABC.

Justificación: Mantener la capacidad de adaptación tecnológica y asegurar continuidad del servicio.

Impacto en la arquitectura: Uso de una arquitectura modular con bajo acoplamiento que permita sustitución rápida de componentes de hardware/software.

Restricción 2

Descripción: Adaptar el sistema a nuevos países (moneda, impuestos, leyes) en menos de 40 horas/hombre.

Usuario que expresa esta restricción: Dirección de expansión internacional de ABC.

Justificación: Facilitar la expansión internacional de manera rápida y con bajo costo.

Impacto en la arquitectura: Inclusión de un módulo de localización configurable que permita parametrizar reglas legales y económicas por país.

Restricción 3

Descripción: Los modelos predictivos deben ejecutarse automáticamente, estar disponibles y procesar datos en menos de 4 segundos.

Usuario que expresa esta restricción: Dirección de operaciones de ABC.

Justificación: Asegurar que los modelos sean útiles en tiempo real para prevención de emergencias.

Impacto en la arquitectura: Se requiere alta capacidad de procesamiento en tiempo real, integración con bases de datos de históricos y sistemas de alarmas inteligentes.

Restricción 4

Descripción: La arquitectura debe estar lista en 4 meses y el sistema operativo en 12 meses.

Usuario que expresa esta restricción: Gerencia general de ABC.

Justificación: Un nuevo competidor entrará al mercado y se necesita acelerar el time-to-market.

Impacto en la arquitectura: La arquitectura debe ser ágil y priorizar entregables incrementales, probablemente aplicando metodologías iterativas.

Restricción 5

Descripción: El presupuesto solo permite un equipo de 4 desarrolladores especializados en Python.

Usuario que expresa esta restricción: Dirección financiera de ABC.

Justificación: Limitación presupuestal.

Impacto en la arquitectura: Se debe elegir una arquitectura simple pero robusta, que maximice productividad y reutilización de componentes.

Restricciones de tecnología
Restricción tecnológica 1

Usuario que expresa esta restricción: Dirección de tecnología de ABC.

Descripción: La plataforma de desarrollo y ejecución será Python.

Justificación: El equipo disponible domina esta tecnología.

Impacto en la arquitectura: El diseño debe ajustarse al ecosistema de Python (frameworks, librerías, orquestadores compatibles).

Restricción tecnológica 2

Usuario que expresa esta restricción: Dirección de tecnología de ABC.

Descripción: La base de datos será PostgreSQL.

Justificación: Elección estratégica por estabilidad, escalabilidad y costo.

Impacto en la arquitectura: Se debe diseñar el modelo de datos optimizado para PostgreSQL y aprovechar extensiones de geolocalización, particionamiento y replicación.

Restricción tecnológica 3

Usuario que expresa esta restricción: Dirección de tecnología de ABC.

Descripción: La herramienta de desarrollo será Visual Studio Code.

Justificación: Estándar de la organización y alineación con Python.

Impacto en la arquitectura: Bajo impacto directo, pero refuerza la necesidad de que todo el ecosistema sea compatible con VS Code (plugins, integraciones CI/CD).




---


## 9) Vista de Arquitectura – Contexto (estilo C4 Nível 1)

*Actores externos*

* *Usuarios finales (web/móvil); **Operadores de la central; **Autoridades* (policía/bomberos/EME); *Proveedores de telecom* (SMS/voz/push/email); *Bancos/pasarelas; **Fabricantes de dispositivos*.

*Sistemas externos*

* *Carriers SMS/voz, **APNs/FCM, **Email API; **APIs de autoridades; **Pasarela de pagos; **Catálogo de dispositivos*.

*Sistema ABC* (alto nivel)

* *App Móvil* (iOS/Android) ↔ *API Gateway* ↔ *Microservicios* (usuarios, ubicaciones, dispositivos, reglas, eventos, notificaciones, facturación, soporte) ↔ *Data Platform* (OLTP, colas, streams, data lake, analítica) ↔ *Consola Operaciones*.
* *Dispositivos/Edge* → *IoT Ingestion* (MQTT/HTTPS) → *Event Stream* → *Rule Engine* → *Actions* (notificaciones/autoridades).

---

## 10) Vista Funcional / Flujos principales (C4 Nível 2 – contenedores)

*Ingesta y procesamiento de eventos*

1. *Dispositivo* publica evento (MQTT/HTTPS) → 2) *Broker/IoT Gateway* persiste/ack → 3) *Stream/Queue* (p. ej., Kafka/PubSub/SQS) → 4) *Rule Engine* (sin estado + cache distribuida) → 5) *Action Service* (notificaciones/autoridades) → 6) *Audit/Storage*.

*Publicación de reglas*

1. Usuario crea regla en *Web/Móvil* → 2) *API* valida/autoriza (MFA) → 3) *Rule Config Service* versiona y publica → 4) *Config Store* (KV distribuido) propaga a *Rule Engine* en *< 5 s*.

*Botón de pánico*

1. App o *panic device* envía señal → 2) Si datos fallan, *fallback SMS/voz/USSD* → 3) *Gateway* prioriza cola crítica → 4) *Dispatcher* contacta contactos/autoridades → 5) *Operator Console* confirma y sigue playbook.

*Consulta 24 h*

1. *API* consulta *OLTP* + *caché* (p. ej., Redis) → 2) Agrega y entrega en *≤ 2 s*.

---

## 11) Datos y almacenamiento (resumen)

* *OLTP* (multi-tenant, particionado por país/cliente) para cuentas/ubicaciones/reglas.
* *Time-series/Events* para señales (compresión, retención configurable, TTL por tipo de evento).
* *Object Storage* para adjuntos y exportaciones.
* *KV/Config* para despliegue de reglas en caliente.
* *Cache* para consultas de tablero (24 h) y plantillas.
* *Backups* con RPO/RTO definidos; *KMS* por región.

---

## 12) Seguridad (resumen)

* *Identidad*: OIDC/OAuth2.1, PKCE, MFA, roles (RBAC/ABAC).
* *Datos*: cifrado E2E, tokenización de PII sensible; segregación de tenants.
* *Red*: TLS everywhere, WAF, mTLS entre servicios críticos.
* *Cumplimiento*: privacidad (GDPR/LGPD/Habeas Data), salud (HIPAA-like si aplica), retención por país.
* *Operación*: SIEM + UEBA; pruebas de penetración; rotación de claves.

---

## 13) Roadmap de alto nivel (12 meses)

* *Q1:* MVP (RF-01..RF-08), ingesta, reglas, pánico, notificaciones, consola básica; SLOs y observabilidad.
* *Q2:* Integraciones con autoridades y pagos; i18n; multi-país piloto; hardening seguridad.
* *Q3:* Escalado a 30k clientes; analítica y reportes; optimización de costos.
* *Q4:* Expansión LATAM (≥5 países); residencia de datos; acuerdos operativos.

---

## 14) Matriz de trazabilidad (extracto)

| Objetivo            | RF/RNF relacionados      | ASR       | Métricas                     |
| ------------------- | ------------------------ | --------- | ---------------------------- |
| 30k clientes/12 m   | RF-01..05, RNF-P1..P5    | ASR-02,03 | P95 latencias, throughput    |
| 10 países/3 a       | RF-12, RF-07, RNF-I1..I2 | ASR-07    | Países activos, cumplimiento |
| 99,95%              | RNF-A1..A2               | ASR-01,09 | Uptime mensual, RPO/RTO      |
| Privacidad absoluta | RNF-S1..S5               | ASR-04    | Incidentes=0, auditorías     |

---

## 15) Riesgos y mitigaciones

* *Picos de eventos* → Autoescalado, particionamiento, backpressure, colas durables.
* *Caída de proveedor SMS/voz* → Multi-carrier + failover automático.
* *Residencia de datos por país* → Data domains por región + KMS regional.
* *Suplantación de identidad* → MFA, detección de riesgo, notificación de sesiones nuevas.
* *Falsos positivos/negativos de sensores* → Correlación multi-sensor, calibración, pruebas A/B.
