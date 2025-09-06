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





