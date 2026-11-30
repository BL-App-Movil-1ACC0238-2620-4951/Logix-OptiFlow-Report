<div style="break-before: page; page-break-before: always;"></div>

# Conclusiones

El cierre de TB2 reúne la búsqueda y reserva del paciente con la atención clínica, la venta, el inventario y el seguimiento del pedido. Los cinco Bounded Contexts mantienen responsabilidades distintas y comparten la persistencia relacional del backend. El valor de esta organización se observa en la continuidad de los datos entre una cita, su receta, la cotización y la orden de trabajo; su efecto en los tiempos del establecimiento necesita seguimiento en operación real.

La versión 2.0.0 de Flutter corrige la descripción que lo presentaba como un cliente con rutas antiguas y sin token. Utiliza `/api/v1`, guarda la sesión con identidad y rol, y restringe la navegación según los permisos. La rama [a0c610d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a0c610d55db4d857463d23c06e2fc0b3a4a18c36) agregó recursos ARB, inglés por defecto, español latinoamericano y persistencia del idioma. En `main`, revisión `060976c`, el análisis terminó sin observaciones y se aprobaron 61 pruebas con Flutter 3.47.7: las 53 anteriores al cambio de idiomas y ocho de idioma. El cliente Kotlin, en `main` `a2bb026`, aprobó 50 pruebas. Esos mismos cortes se compilaron como APK firmados y se publicaron como versión 2.0.0 en Firebase App Distribution; Flutter se compiló además para iOS.

La integración actual permite revisar Kotlin y Flutter frente al mismo contrato de servicios. Los códigos de rol y estado, los identificadores y las rutas conservan su valor cuando cambia el idioma. La prueba de acceso mantiene los datos escritos y la preferencia se restaura al reiniciar o cerrar sesión. La distribución final identifica el commit de cada aplicación (4.2.3.8), y la matriz US01–US21 relaciona cada historia con la pantalla que la resuelve en los dos clientes.

Las entrevistas registradas reúnen dos pacientes y dos integrantes del personal de óptica. Juan Pablo consideró interesante la propuesta de reserva y gestión de citas; Ana Cordoba encontró dificultades de navegación. Camila Gutiérrez sugirió consejos relacionados con la atención y Mauro Barreto recomendó mejorar la selección de días. Estos comentarios orientan correcciones concretas, pero no permiten atribuir una mejora cuantitativa al negocio ni trasladar los resultados de Kotlin a Flutter. La Tabla CO2 contrasta las hipótesis y sus criterios de éxito, y la Tabla CO3 relaciona los supuestos con la evidencia disponible.

La hipótesis clínica y comercial cuenta con una cadena de datos implementada, pero el aumento de conversión del 20 % no se ha medido con una línea base. La trazabilidad del pedido ya tiene estados e historial en el código; todavía no existe una serie de entregas que compruebe la reducción del 25 % o el cumplimiento superior al 95 %. Del mismo modo, la consulta de inventario por código y los avisos requieren mediciones de tiempo, diferencias de stock y consultas manuales para determinar su efecto. La reducción del 80 % de consultas en tres meses continúa como criterio de una evaluación operativa.

Los estudios de Abbas et al. (2025) y Kammrath Betancor et al. (2025) ayudaron a seleccionar indicadores de asistencia y reserva; sus resultados corresponden a otros establecimientos. Los trabajos de Coppola et al. (2025) y Kuroishi et al. (2025) respaldan la atención a la mantenibilidad y a las diferencias entre entornos móviles. En OptiFlow, esa diferencia exige conservar por separado las pruebas automatizadas, las sesiones de usuarios, las comprobaciones de cámara y las evidencias de publicación.

La entrega muestra avances técnicos comprobables y observaciones de uso que permiten priorizar el siguiente cierre. La evaluación de impacto se apoya en las hipótesis originales y mantiene la distinción entre una función implementada y una mejora medida en la óptica.

<div style="break-before: page; page-break-before: always;"></div>

## Recomendaciones

1. Repetir la matriz US01–US21 en Kotlin y Flutter con cada nueva versión, con cuentas separadas de paciente y personal, y registrar los datos y la versión de cada recorrido.
2. Mantener la generación de idiomas, el análisis y la regresión en cada cambio; comprobar que las etiquetas traducidas no alteren los códigos ni la autorización de la API.
3. Mantener la práctica de la versión 2.0.0: distribuir cada APK con su commit e instalar esa misma versión en los dispositivos de validación, asociando la publicación de Render y la Landing con el corte utilizado.
4. Completar entre tres y cinco participantes por segmento y repetir las tareas que presentaron dificultades, especialmente navegación y selección de fechas. Registrar tiempos, ayuda y errores del recorrido.
5. Medir conversión, plazos, consultas manuales, tiempos de inventario y diferencias de stock antes y después de usar OptiFlow durante un periodo operativo comparable.
6. Conservar el vínculo entre historias, cambios de código, pruebas y evidencias audiovisuales. Las conclusiones deben actualizarse cuando se incorpore una nueva sesión o versión del producto.

<div style="break-before: page; page-break-before: always;"></div>

## Video App Validation

El video muestra qué tan fácil le resulta al paciente encontrar una óptica, reservar una cita y consultar su información. Con el personal de la óptica se revisa el acceso por rol y la consulta de los datos de la atención.

En cada sesión se mira cómo el participante entiende la navegación y los mensajes, y cómo resuelve las dificultades. Se anota el tiempo, la ayuda que necesitó y sus comentarios al final, junto con la versión de la aplicación y el dispositivo.

La Tabla CO1 registra los datos del video y el minuto en que empieza cada sesión de ambos segmentos.

<a id="tabla-co1"></a>

**Tabla CO1**

*Registro del Video App Validation de AV2*

| Dato | Registro |
|---|---|
| Versión de la aplicación / commit | Aplicación Android/Kotlin, versión 1.0 (1), commit `22bf023`; backend `71ed60c` en Render. |
| Dispositivo y sistema operativo | Celular Android (según el [registro por participante](Capitulo4.md#432-registro-de-entrevistas)). |
| Enlace de distribución | Firebase App Distribution, grupo `optiflow-testers`: [vínculo de invitación](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8). |
| Videos de validación | Juan Pablo: [Video entrevista 2](https://drive.google.com/file/d/1HvduPGEgaxsbCoU6wP-B1a5vP6F-LBwt/view?usp=sharing); Ana Cordoba: [Video entrevista 3](https://drive.google.com/file/d/1-d9QjnjQtGbrVn9lOCbGhwe_SVqCZGw2/view?usp=sharing); Camila Gutiérrez: [Video entrevista 1](https://drive.google.com/file/d/1q51NqsGhTk0uyQjnSMAkDzWZMivnve6G/view?usp=drive_link); Mauro Barreto: [Video entrevista 2](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202411521_upc_edu_pe/IQDTrE_RB5hrTYuvV2xewfk1AV-2gHNV2CisUrz3hbV8NDQ?e=VSfK5a). |
| Duración total | 54 minutos y 36 segundos, según las duraciones registradas de las cuatro sesiones: 13:00, 14:36, 19:00 y 8:00. |
| Inicio de las sesiones por segmento | Cada video inicia en 00:00. Pacientes: Juan Pablo (V2-P01) y Ana Cordoba (V2-P02). Personal: Camila Gutiérrez (V2-S01) y Mauro Barreto (V2-S02). |
| Captura representativa | [Registro de entrevistas](Capitulo4.md#432-registro-de-entrevistas): capturas de Camila, Ana, Juan Pablo y Mauro. |


Las Tablas CO2 y CO3 utilizan las hipótesis y supuestos de 1.2.2.2 y 1.2.2.3, las sesiones de 4.3.2 y la revisión técnica de los clientes. Los tiempos de los videos son duraciones de entrevistas, no tiempos de completar una reserva.

<a id="tabla-co2"></a>

**Tabla CO2**

*Contraste de las hipótesis de Lean UX al cierre técnico de TB2*

| Hipótesis | Criterio de éxito | Evidencia disponible | Resultado del contraste |
|---|---|---|---|
| Gestión clínica y comercial integrada | Aumentar la conversión de ventas en 20 % y reducir errores de transcripción. | El cliente incorpora historia, receta, cotización y venta; la suite de integración comprueba el flujo clínico y comercial. Las entrevistas del personal aportan comentarios generales de uso. | La integración técnica está implementada. Las sesiones no incluyen conversión antes/después ni un conteo de errores; el 20 % no está demostrado. |
| Trazabilidad mediante Kanban móvil | Reducir tiempos de entrega en al menos 25 % y superar 95 % de cumplimiento. | El código consulta órdenes, transiciones e historial. Los registros de validación no contienen una serie de pedidos con fecha prometida y fecha real de entrega. | Hay soporte de seguimiento. Falta una medición operativa para contrastar los dos porcentajes. |
| Consulta de inventario por cámara | Reducir el tiempo de consulta y las diferencias entre stock registrado y físico. | Flutter integra el escáner y la consulta de stock; las pruebas revisan el acceso y las operaciones de inventario. | La función técnica permite la consulta. No se registraron tiempos comparables ni un inventario físico de control; el impacto permanece abierto. |
| Comunicación proactiva con el paciente | Disminuir consultas manuales sobre pedidos en 80 % durante tres meses. | Existen consulta de pedidos, notificaciones y registro del dispositivo. Las entrevistas muestran interés en reunir la información en la aplicación. | No se dispone de un periodo de tres meses ni del volumen inicial de consultas; la reducción no puede confirmarse con esta entrega. |

<a id="tabla-co3"></a>

**Tabla CO3**

*Supuestos del producto, observaciones y siguiente comprobación*

| Supuesto | Evidencia de las sesiones o del código | Interpretación y comprobación siguiente |
|---|---|---|
| El paciente encuentra y reserva atención desde un solo lugar. | Juan Pablo considera interesante la reserva y gestión de citas. Ana Cordoba encuentra dificultades en la navegación. | La propuesta resulta comprensible, pero la facilidad de uso requiere repetir búsqueda y reserva, anotando tiempo y ayuda. |
| La experiencia es clara y se puede usar con pocos pasos. | Ana reporta dificultades y Mauro recomienda mejorar la selección de días. | Estos hallazgos impiden dar por resuelta la facilidad del recorrido solo porque la reserva existe en el código. Se repiten las tareas en la versión corregida. |
| El paciente consulta su pedido y necesita menos llamadas. | Hay seguimiento y avisos en ambos clientes; no se registra un volumen de llamadas en las entrevistas. | Se verifica la visibilidad del estado con usuarios y después se compara el número de consultas manuales en operación real. |
| La óptica reduce duplicidad y errores entre atención y venta. | Los servicios relacionan receta, cotización y venta; las pruebas comprueban esa relación. | La consistencia técnica es observable. El ahorro de transcripción se mide en atenciones reales con personal de la óptica. |
| El personal delega la agenda sin perder visibilidad ni permisos. | El cliente conserva el rol de la sesión y separa la navegación. Las sesiones no documentan una tarea de delegación entre dos trabajadores. | Se comprueba el recorrido con cuentas separadas y responsabilidades distintas; la autorización técnica no demuestra la coordinación del establecimiento. |
| Los avisos favorecen asistencia y fidelización. | La implementación incluye notificaciones y fidelización. Los comentarios registrados no miden asistencia ni retorno de pacientes. | Se comparan inasistencias, respuesta a recordatorios y retorno durante un periodo de uso. |
| El dispositivo y la conexión permiten consultar la información. | Las sesiones registran celulares Android. Flutter dispone de caché para lecturas descargadas. | Se repite el flujo en Android e iOS y se verifica una consulta sin conexión; no se equipara una lectura guardada con operaciones nuevas sin internet. |

<div style="break-before: page; page-break-before: always;"></div>

## Video About the Product

El video presenta OptiFlow como una solución que reúne en un solo lugar la información y los procesos de la atención en ópticas. Muestra las funciones para el paciente —búsqueda de ópticas en un mapa, reserva de citas, pedidos, avisos y prueba virtual de monturas— y para el personal de la óptica —cotizaciones, ventas, inventario, taller y reportes—, además de la seguridad y los servicios en la nube. La captura muestra la búsqueda de ópticas cercanas y la opción de reservar una cita.

<a id="figura-233"></a>

**Figura 233**

*Búsqueda de ópticas cercanas y opción de reservar una cita en OptiFlow*

![Búsqueda de ópticas y reserva de cita mostradas en el video About the Product](assets/cap4/videos/OptiFlow_About_the_Product_captura.png)

*Fuente: Captura del video del equipo en 00:00:57.*

**Duración:** 00:02:03 minutos.

**Video:**

- [YouTube](https://www.youtube.com/watch?v=kp8q3Ojp2LI)
- [OneDrive](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202417405_upc_edu_pe/IQDkcvZ_f404Q7KTI0hx7GlBAcd_AJtuvGxw_VgAyL_fvk0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=pagewO)


<div style="break-before: page; page-break-before: always;"></div>

## Video About the Team

El video empieza con una portada del equipo Logix y sigue con el testimonio de cada uno de los cinco integrantes.

<a id="figura-234"></a>

**Figura 234**

*Portada del video About the Team del equipo Logix*

![Portada del video About the Team](assets/cap4/videos/OptiFlow_About_the_Team_captura.png)

*Fuente: Captura del video del equipo en 00:00:01.*

**Duración:** 00:06:09 minutos.

**Video:**

- [YouTube](https://www.youtube.com/watch?v=_Kak03FkP5s)
- [OneDrive](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202417405_upc_edu_pe/IQB2eKOGMeJZQbxlasnPLsHIAQ7wSQyj9SjgZlo6ltTBmaA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D&e=BPE4Eo)

| Sección visual | Inicio | Fin |
| :--- | :---: | :---: |
| Portada | 00:00:00 | 00:00:05 |
| Testimonio 1 Eslander Celis | 00:00:05 | 00:01:05 |
| Testimonio 2 Mariana Morocho | 00:01:05 | 00:02:15 |
| Testimonio 3 Cesar Augusto | 00:02:15 | 00:03:15 |
| Testimonio 4 Nicolas Fernando | 00:03:16 | 00:04:42 |
| Testimonio 5 Felix Orlando | 00:04:42 | 00:06:04 |
| Cierre | 00:06:04 | 00:06:09 |
| Fin del archivo | 00:06:09 | 00:06:09 |
