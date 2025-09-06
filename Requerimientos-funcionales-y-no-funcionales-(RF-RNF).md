Requerimientos funcionales.

1.RF1 monitoreo de accesos (puertas y ventanas).
El sistema debe permitir detectar y reportar la apertura o cierre de puertas y ventanas en viviendas y oficinas.

2.RF2 monitoreo ambiental (temperatura, humedad, CO2, humo o gas)
El sistema debe permitir medir y monitorear la temperatura, humedad, nivel de CO2 y la presencia de humo o gas en los espacios monitoreados.

3.RF3 monitoreo de signos vitales de ocupantes.
El sistema debe permitir el control y monitoreo de signos vitales de adultos mayores u ocupantes en las ubicaciones registradas.

4.RF4 acceso multiplataforma (web y móvil).
El sistema debe ofrecer acceso a los clientes a través de una aplicación web y una aplicación móvil.

5.RF5 gestión de ubicaciones monitoreadas.
El sistema debe permitir a los usuarios crear, editar y administrar múltiples ubicaciones para su monitoreo, como casas, oficinas u otros espacios.

6.RF6 definición de reglas de monitoreo.
El sistema debe permitir que los usuarios definan reglas personalizadas de monitoreo para cada ubicación registrada.

7.RF7  gestión de eventos y notificaciones.
El sistema debe enviar notificaciones y alarmas a usuarios, familiares o autoridades según las reglas definidas.

8.RF8  botón de pánico (físico y digital).
El sistema debe incluir un botón de pánico, disponible en dispositivos físicos y en la aplicación móvil, para alertar de emergencias.

9.RF9  generación de reportes.
El sistema debe permitir a los usuarios generar reportes de monitoreo en rangos de fechas específicos.

10.RF10  panel de control para operadores de la central.
El sistema debe permitir a los operadores de la central visualizar en un mapa el estado de las ubicaciones, monitorear eventos en tiempo real y atender alertas.


No funcionales.

1.RNF01 Tiempo de respuesta al procesar señales
El sistema debe procesar cualquier señal en la central en menos de 2 segundos.

2.RNF02 Tiempo de activación de reglas
Cuando un usuario configure una nueva regla, ésta debe estar activa y operativa en máximo 5 segundos.

3.RNF03 Disponibilidad del sistema
La central debe operar con una disponibilidad de 99,95% en modalidad 7x24x365.

4.RNF04 Escalabilidad de señales
El sistema debe procesar normalmente 10.000 señales por minuto, pero debe soportar picos de hasta 50.000 señales por minuto en casos excepcionales.

5.RNF05 Seguridad y confidencialidad
El sistema debe garantizar la absoluta confidencialidad e integridad de los datos de los usuarios, evitando accesos no autorizados o suplantaciones.

6.RNF06 Tiempo de autenticación
El ingreso de un usuario al sistema no debe superar los 3 segundos.

7.RNF07 Tiempo de consultas de información
Las consultas sobre ubicaciones, eventos de las últimas 24 horas y reglas ejecutadas deben responder en máximo 2 segundos.

8.RNF08  Reportes de monitoreo
La generación de reportes entre rangos de fechas no debe tardar más de 3 segundos.

9.RNF09 Tiempo de reacción a pérdida de comunicación
Si una localización pierde contacto con la central, el sistema debe enviar una alarma al operador y mostrarla en el mapa en menos de 1 segundo.


