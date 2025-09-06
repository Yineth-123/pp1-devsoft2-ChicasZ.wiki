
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

## 2) Requerimientos Funcionales (RF)

1. *RF-01 Gestión de cuentas y autenticación*: registro, login, recuperación de acceso y cierre de sesión con MFA opcional/obligatorio según riesgo.
2. *RF-02 Gestión de ubicaciones*: crear/editar/eliminar ubicaciones (hogar, oficina, casa de padres), direcciones y zonas.
3. *RF-03 Gestión de dispositivos*: alta/baja/configuración de sensores (puerta/ventana, temperatura/humedad, CO₂, humo, gas) y wearables/signos vitales.
4. *RF-04 Motor de reglas*: definir, activar, desactivar y versionar reglas por ubicación (condiciones/umbrales/horarios/ocupación).
5. *RF-05 Procesamiento de señales*: ingestión y correlación en tiempo casi real; encolado y deduplicación de eventos.
6. *RF-06 Notificaciones: envío de **SMS, **llamadas automáticas, **push* y *email*; plantillas multilenguaje.
7. *RF-07 Integración con autoridades*: despacho/derivación a policía, bomberos y emergencias (APIs, IVR, o convenios locales).
8. *RF-08 Botón de pánico*: disparo desde dispositivo físico o app, con alta disponibilidad, geolocalización y escalado de respuesta.
9. *RF-09 Tablero del usuario*: vista de ubicaciones, estado en vivo, eventos de las últimas 24 h, reglas activas y auditoría.
10. *RF-10 Operación central*: consola 7x24 para operadores: monitoreo en vivo, colas de eventos, reglas globales, reportes y KPIs.
11. *RF-11 Auditoría y trazabilidad*: bitácoras de acceso, cambios en reglas, acciones de operador y envíos de notificación.
12. *RF-12 Internacionalización*: soportar múltiples idiomas/formatos y zonas horarias para operación en ≥10 países.
13. *RF-13 Gestión de planes y facturación*: planes básicos/avanzados, métodos de pago, prorrateo, facturas, retenciones locales (por país).
14. *RF-14 Soporte y casos*: creación de tickets, SLA internos, base de conocimiento.

> *Nota:* se enumeran >10 para cubrir el alcance total; los 10 mínimos requeridos quedan satisfechos con RF-01…RF-10.


## 3) Requerimientos No Funcionales (RNF)

*Disponibilidad y Continuidad*

* *RNF-A1:* Disponibilidad del sistema central *≥ 99,95%* mensual.
* *RNF-A2:* *RPO ≤ 5 min, **RTO ≤ 30 min* para servicios críticos (ingesta de eventos, motor de reglas, botón de pánico).

*Rendimiento y Escalabilidad*

* *RNF-P1:* Procesamiento de señal en central *< 2 s* P95.
* *RNF-P2:* Activación de nuevas reglas *< 5 s* desde publicación a vigencia.
* *RNF-P3:* Login *≤ 3 s* P95; consultas de tablero *≤ 2 s* P95.
* *RNF-P4:* Soportar *10.000 señales/min* sostenido y *50.000 señales/min* en picos de 10 min, sin pérdida de eventos.
* *RNF-P5:* Escalamiento horizontal automático basado en cola y métricas.

*Seguridad y Privacidad*

* *RNF-S1:* *Cifrado en tránsito (TLS 1.2+)* y *en reposo (AES-256 o equivalente)*.
* *RNF-S2:* *MFA* para administración y para acciones sensibles (p. ej., publicar reglas, ver historial de salud).
* *RNF-S3:* *Segregación de datos por inquilino/cliente* (multi-tenant seguro) y *principio de mínimo privilegio*.
* *RNF-S4:* *Registro y monitoreo de seguridad* (SIEM), detección de anomalías, alertas en tiempo real.
* *RNF-S5:* Cumplimiento *LGPD/BR, **Habeas Data/CO, **GDPR* (si aplica), *HIPAA* parcial para datos de salud (signos vitales) según país.

*Confiabilidad e Integridad*

* *RNF-R1:* Entrega *al menos una vez* de eventos de sensores con *idempotencia* en el procesamiento.
* *RNF-R2:* *No pérdida* de eventos bajo fallas aisladas (ack/redo/cola persistente), durabilidad *≥ 99,999%*.

*Mantenibilidad y Operabilidad*

* *RNF-M1:* Despliegues *blue/green* o *canary* sin downtime perceptible.
* *RNF-M2:* Observabilidad: *logs estructurados, **métricas, **tracing distribuido*.
* *RNF-M3:* Tiempo medio para detectar (MTTD) *< 5 min, tiempo medio de recuperación (MTTR) **< 30 min*.

*Usabilidad y Accesibilidad*

* *RNF-U1:* *WCAG 2.1 AA* en web; *latencia táctil* en móvil *< 100 ms*.
* *RNF-U2:* Soporte *offline* degradado en app móvil para consulta reciente y disparo de pánico vía SMS/voz si no hay datos.

*Compatibilidad e Internacionalización*

* *RNF-I1:* Zonas horarias, formatos locales, multimoneda.
* *RNF-I2:* Localización de notificaciones y plantillas por país.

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

## 6) Atributos de calidad derivados de los RNF

* *Disponibilidad* (99,95%), *Confiabilidad* (no pérdida de eventos), *Rendimiento* (<2 s/ <5 s/ ≤2 s), *Escalabilidad* (10k–50k señales/min), *Seguridad* (confidencialidad/integridad/MFA), *Mantenibilidad* (despliegues sin downtime), *Observabilidad, **Usabilidad/Accesibilidad, **Portabilidad* (multi-región, multi-país), *Interoperabilidad* (autoridades, carriers), *Cumplimiento* (regulatorio/privacidad).

---

## 7) ASR – Requisitos Arquitectónicamente Significativos (principales)

1. *ASR-01 Alta disponibilidad 99,95%* para ingesta, reglas y pánico (multi-zona, failover automático).
2. *ASR-02 Procesamiento de eventos en < 2 s P95* con colas y microservicios/event-driven.
3. *ASR-03 Escalamiento a 50.000 señales/min* sin pérdida ni sobrecarga (backpressure, particionamiento).
4. *ASR-04 Seguridad de extremo a extremo* (TLS, cifrado en reposo, MFA, IAM zero-trust, segregación tenant).
5. *ASR-05 Consistencia e idempotencia* en el motor de reglas y notificaciones.
6. *ASR-06 Entrega garantizada de notificaciones* con reintentos, fallback multi-canal y confirmación.
7. *ASR-07 Soporte multi-país* (residencia de datos, i18n, husos horarios, plantillas locales).
8. *ASR-08 Observabilidad y operabilidad* (SLOs, alertas, tracing, canary/blue-green).
9. *ASR-09 Continuidad del botón de pánico* con rutas degradadas (SMS/voz) y rutas redundantes.
10. *ASR-10 Publicación de reglas < 5 s* con pipeline CI/CD y cacheo distribuido.

---

## 8) Priorización de ASR mediante escenarios de calidad

*Metodología:* definición de escenarios (estímulo–entorno–respuesta–medida) y *MoSCoW* + puntaje (Impacto 1–5 × Riesgo 1–5).

| ASR    | Escenario de calidad (resumen)                                                 | Medida de éxito                                      | MoSCoW     | Impacto | Riesgo | Puntaje |
| ------ | ------------------------------------------------------------------------------ | ---------------------------------------------------- | ---------- | ------: | -----: | ------: |
| ASR-09 | Corte de datos móviles; usuario activa pánico desde app → *fallback SMS/voz* | Entrega en ≤ 10 s, confirmación                      | *Must*   |       5 |      4 |  *20* |
| ASR-01 | Falla zona primaria del cloud un sábado 02:00                                  | Recuperación automática sin pérdida, ≤ 1 min impacto | *Must*   |       5 |      4 |  *20* |
| ASR-02 | Pico de 50k señales/min por 10 min                                             | P95 < 2 s, 0 pérdida                                 | *Must*   |       5 |      3 |  *15* |
| ASR-04 | Intento de acceso a datos de otro cliente (tenant escape)                      | Bloqueado; auditado; 0 filtración                    | *Must*   |       5 |      3 |  *15* |
| ASR-10 | Publicar 1.000 reglas nuevas                                                   | Vigentes < 5 s                                       | *Should* |       4 |      3 |      12 |
| ASR-06 | Caída proveedor SMS primario                                                   | Failover a secundario en < 5 s                       | *Should* |       4 |      2 |       8 |
| ASR-07 | Apertura en nuevo país con ley de residencia                                   | Datos locales, llaves por región                     | *Should* |       4 |      2 |       8 |
| ASR-08 | Fuga de memoria en servicio de reglas                                          | Detección por SLO; rollback < 15 min                 | *Should* |       3 |      2 |       6 |
| ASR-05 | Reintento de eventos duplicados                                                | Procesamiento idempotente                            | *Should* |       3 |      2 |       6 |

*Escenarios detallados (ejemplos):*

* *Disponibilidad/Pánico:* Cuando un usuario pulsa pánico sin datos móviles, entonces la app usa SMS/voz al gateway redundante y la central registra y despacha, medido por confirmación ≤ 10 s y tasa de éxito ≥ 99,9%.
* *Rendimiento/Señales:* Cuando se duplican eventos por rebote de red, entonces el pipeline deduplica por *eventId* y ventana de 5 min, medido por 0 acciones duplicadas.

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

---

### Anexos (para discusión con el profesor)

* Validar *ASR* y sus prioridades.
* Definir *tecnologías concretas* por capa según restricciones reales de ABC.
* Ajustar *SLOs* y *métricas* por dominio.