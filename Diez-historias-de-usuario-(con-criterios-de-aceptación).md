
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

* HU-10- Como operador de la central, quiero ser notificado si un cliente pierde conexión con el sistema, para tomar acción de inmediato.

* *Criterios de aceptación:* Se debe enviar una alarma a la central en menos de 1 segundo si se pierde la conexión.

*La alarma debe visualizarse en un mapa.

---




