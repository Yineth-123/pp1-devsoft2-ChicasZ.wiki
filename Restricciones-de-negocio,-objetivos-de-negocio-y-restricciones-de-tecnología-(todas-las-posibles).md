## 5) Restricciones y Objetivos de negocio (y restricciones tecnológicas)


# Objetivos de negocio
*Objetivo 1*

* * Descripción del objetivo: Estar a la vanguardia tecnológica integrando y adaptando sensores de manera rápida.

* *Tiempo de cumplimiento: Cambios en sensores deben completarse en menos de 20 horas/hombre.

* *Mejora esperada al negocio: Mayor competitividad y capacidad de respuesta ante cambios tecnológicos.

* *Impacto en la arquitectura: La arquitectura debe ser altamente mantenible y modular, con bajo acoplamiento, permitiendo cambios rápidos en la capa de integración de sensores.

*Objetivo 2*

* *Descripción del objetivo: Expandirse a nuevos países con cambios legales, económicos, impositivos y financieros.

* *Tiempo de cumplimiento: Adaptación por país nuevo en menos de 40 horas/hombre.

* *Mejora esperada al negocio: Ampliación de mercado y diversificación geográfica.

* *Impacto en la arquitectura: Se requiere una arquitectura multi-país y multi-moneda, con soporte a localización y parametrización de reglas legales.

*Objetivo 3*

* *Descripción del objetivo: Incorporar procesos de analítica y predicción de incidentes con datos históricos.

* *Tiempo de cumplimiento: Procesamiento de modelos predictivos en menos de 4 segundos.

* *Mejora esperada al negocio: Reducción de riesgos, prevención de emergencias y generación de valor agregado a clientes.

* *Impacto en la arquitectura: Se necesitan módulos de analítica avanzada y motores de inferencia, integrados en tiempo real, con capacidad de escalamiento.

*Objetivo 4*

* *Descripción del objetivo: Rediseñar y desarrollar el sistema central de monitoreo para competir con el mercado.

* *Tiempo de cumplimiento:

* *Diseño y arquitectura en 4 meses.

Sistema completo en 12 meses.

* *Mejora esperada al negocio: Permanecer competitivo y asegurar liderazgo frente a nuevos rivales.

* *Impacto en la arquitectura: La arquitectura debe ser ágil, escalable y flexible, soportando un desarrollo rápido con equipo reducido.

* *Restricciones de negocio
*Restricción 1*

* *Descripción: Los cambios asociados a sensores deben realizarse en menos de 20 horas/hombre.

* *Usuario que expresa esta restricción: Dirección de tecnología de ABC.

* *Justificación: Mantener la capacidad de adaptación tecnológica y asegurar continuidad del servicio.

* *Impacto en la arquitectura: Uso de una arquitectura modular con bajo acoplamiento que permita sustitución rápida de componentes de hardware/software.

*Restricción 2*

* *Descripción: Adaptar el sistema a nuevos países (moneda, impuestos, leyes) en menos de 40 horas/hombre.

* *Usuario que expresa esta restricción: Dirección de expansión internacional de ABC.

* *Justificación: Facilitar la expansión internacional de manera rápida y con bajo costo.

* *Impacto en la arquitectura: Inclusión de un módulo de localización configurable que permita parametrizar reglas legales y económicas por país.

*Restricción 3*

* *Descripción: Los modelos predictivos deben ejecutarse automáticamente, estar disponibles y procesar datos en menos de 4 segundos.

* *Usuario que expresa esta restricción: Dirección de operaciones de ABC.

* *Justificación: Asegurar que los modelos sean útiles en tiempo real para prevención de emergencias.

* *Impacto en la arquitectura: Se requiere alta capacidad de procesamiento en tiempo real, integración con bases de datos de históricos y sistemas de alarmas inteligentes.

*Restricción 4*

* *Descripción: La arquitectura debe estar lista en 4 meses y el sistema operativo en 12 meses.

* *Usuario que expresa esta restricción: Gerencia general de ABC.

* *Justificación: Un nuevo competidor entrará al mercado y se necesita acelerar el time-to-market.

* *Impacto en la arquitectura: La arquitectura debe ser ágil y priorizar entregables incrementales, probablemente aplicando metodologías iterativas.

*Restricción 5*

* *Descripción: El presupuesto solo permite un equipo de 4 desarrolladores especializados en Python.

* *Usuario que expresa esta restricción: Dirección financiera de ABC.

* *Justificación: Limitación presupuestal.

* *Impacto en la arquitectura: Se debe elegir una arquitectura simple pero robusta, que maximice productividad y reutilización de componentes.

*Restricciones de tecnología*
*Restricción tecnológica 1*

* *Usuario que expresa esta restricción: Dirección de tecnología de ABC.

* *Descripción: La plataforma de desarrollo y ejecución será Python.

* Justificación: El equipo disponible domina esta tecnología.

*  Impacto en la arquitectura: El diseño debe ajustarse al ecosistema de Python (frameworks, librerías, orquestadores compatibles).

* Restricción tecnológica 2*

* Usuario que expresa esta restricción: Dirección de tecnología de ABC.

* Descripción: La base de datos será PostgreSQL.

* Justificación: Elección estratégica por estabilidad, escalabilidad y costo.

* Impacto en la arquitectura: Se debe diseñar el modelo de datos optimizado para PostgreSQL y aprovechar extensiones de geolocalización, particionamiento y replicación.

*Restricción tecnológica 3*

* Usuario que expresa esta restricción: Dirección de tecnología de ABC.

* Descripción: La herramienta de desarrollo será Visual Studio Code.

* Justificación: Estándar de la organización y alineación con Python.

* Impacto en la arquitectura: Bajo impacto directo, pero refuerza la necesidad de que todo el ecosistema sea compatible con VS Code (plugins, integraciones CI/CD).
