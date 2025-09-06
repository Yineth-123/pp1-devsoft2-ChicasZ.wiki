1. Disponibilidad (Alta prioridad).

Escenario: El botón de pánico es presionado en una vivienda y la señal debe ser procesada sin interrupción en la central, incluso durante mantenimiento o fallas parciales del sistema.
Justificación: El servicio de seguridad no puede detenerse; la disponibilidad continua (99,95 %) es vital para la confianza y protección de los usuarios.

2. Seguridad (Alta prioridad).

Escenario: Un usuario intenta autenticarse y un atacante busca suplantar la identidad. El sistema debe impedir el acceso no autorizado y proteger la integridad de las reglas y datos de monitoreo.
Justificación: La exposición de información o accesos ilegítimos representan un riesgo crítico para clientes y para la reputación de ABC.

3. Rendimiento (Alta prioridad).

Escenario: La central recibe 10.000 señales en un minuto; cada una debe procesarse en menos de 2 segundos y las reglas aplicadas en menos de 5 segundos.
Justificación: La rapidez en la respuesta define el valor del sistema de monitoreo. Cualquier retraso puede comprometer vidas y bienes.

4. Escalabilidad (Media-Alta prioridad).

Escenario: El sistema debe soportar un crecimiento de 2.500 a 30.000 clientes en 12 meses, y hasta 50.000 señales por minuto en picos. Debe escalar horizontalmente sin pérdida de rendimiento.
Justificación: El crecimiento de clientes y señales es un objetivo estratégico de negocio; la arquitectura debe preverlo desde el inicio.

5. Auditabilidad (Media prioridad).

Escenario: Un operador de la central realiza acciones de gestión y todas deben quedar registradas con fecha, hora y usuario, para auditorías internas o legales.
Justificación: No compromete directamente la operación en tiempo real, pero es indispensable para cumplimiento normativo, trazabilidad y control interno.

6. Mantenibilidad (Media prioridad).

Escenario: Un nuevo sensor ambiental debe integrarse al sistema y la actualización no debe superar 20 horas/hombre.
Justificación: La facilidad de mantenimiento asegura adaptación a nuevos dispositivos y regulaciones, pero no es tan crítica en tiempo real como disponibilidad o seguridad.