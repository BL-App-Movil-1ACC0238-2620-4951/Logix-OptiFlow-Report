<div style="break-before: page; page-break-before: always;"></div>

# Capítulo III: Solution UI/UX Design

## 3.1. Product design

El diseño de OptiFlow responde a las necesidades identificadas en las entrevistas y el modelado del dominio: búsqueda y reserva de citas para el paciente, junto con consulta de recetas, seguimiento de pedidos y gestión interna para el personal. El proceso sigue un enfoque de diseño centrado en las personas, en el que las decisiones de interfaz se basan en las necesidades y tareas de los usuarios (International Organization for Standardization, 2019). Este capítulo presenta la experiencia propuesta y sus criterios visuales. Los wireframes y prototipos abarcan un alcance mayor que el incremento implementado en TB1, cuya evidencia se presenta en el capítulo IV.

<div style="break-before: page; page-break-before: always;"></div>

### 3.1.1. Style Guidelines


Las principales características consideradas para el diseño son:

* **Claridad:** la información debe presentarse de manera organizada y comprensible.
* **Consistencia:** los mismos componentes y acciones deben mantener un comportamiento y apariencia similares en toda la aplicación.
* **Simplicidad:** se debe evitar la sobrecarga visual y mostrar únicamente la información necesaria para cada contexto.
* **Accesibilidad:** los elementos deben contar con tamaños, contrastes y estructuras que faciliten su utilización.
* **Retroalimentación:** las acciones realizadas por el usuario deben mostrar estados o mensajes que indiquen si la operación fue exitosa, está en proceso o requiere alguna corrección.


#### 3.1.1.1. General Style Guidelines

 **Tipografía**


La tipografía de OptiFlow se presenta en la Figura 59.

<a id="figura-59"></a>

**Figura 59**

*Tipografía de OptiFlow*

<p align="center">
  <img src="assets/cap3/styles/Tipografia.png">
</p>


La tipografía de OptiFlow debe facilitar la lectura en pantallas pequeñas y mantener una jerarquía clara entre títulos, etiquetas y contenido. Este criterio es especialmente relevante al consultar horarios, recetas, pedidos y datos del paciente, donde la legibilidad favorece una interpretación precisa de la información.

Se propone utilizar una tipografía **sans-serif**, debido a que permite una lectura clara tanto en dispositivos móviles como en interfaces administrativas (ver Tabla 97).


<a id="tabla-97"></a>

**Tabla 97**

*Uso de la tipografía en la interfaz*


| Elemento                | Uso                                               |
| ----------------------- | ------------------------------------------------- |
| Título principal (32px) | Identificar las principales secciones o pantallas |
| Subtítulo        (20px) | Describir subsecciones o grupos de información    |
| Texto principal  (16px) | Mostrar información y descripciones               |
| Texto secundario (14px) | Presentar información complementaria              |
| Texto de apoyo   (12px) | Mostrar etiquetas, estados o información auxiliar |


**Colores**


La paleta de colores de OptiFlow se observa en la Figura 60.

<a id="figura-60"></a>

**Figura 60**

*Paleta de colores de OptiFlow*

<p align="center">
  <img src="assets/cap3/styles/colores.png">
</p>


La paleta de colores debe transmitir una apariencia relacionada con los conceptos de **salud visual, confianza, claridad y tecnología**.

Se considera una paleta compuesta por colores principales, secundarios y colores destinados a comunicar estados del sistema (ver Tabla 98).


<a id="tabla-98"></a>

**Tabla 98**

*Colores de la interfaz y su uso*


| Elemento | Color actual | Uso |
| :---: | :---: | :---: |
| Primary | #212B93 | Encabezados, botones principales, bloques destacados |
| Secondary | #107194 | Botones secundarios, enlaces, elementos informativos |
| Accent / Mint | #6FF4BB | Botones destacados, selección, estados positivos |
| Background | #DFFBFF | Fondo general de las pantallas |
| Surface | #FFFFFF | Tarjetas, formularios y contenedores |
| Text | #1E1E1E | Texto principal |
| Secondary Text | #6B7280 | Texto secundario |
| Success | #6FF4BB | Confirmaciones y estados positivos |
| Error | #DC2626 | Errores y acciones críticas |

**Botones**


Los estilos de botones se muestran en la Figura 61.

<a id="figura-61"></a>

**Figura 61**

*Estilos de botones*

<p align="center">
  <img src="assets/cap3/styles/botones.png">
</p>


Los botones deben diferenciar claramente las acciones principales de las acciones secundarias.


* **Acción primaria:** utilizada para las acciones principales, como `Reservar cita`, `Confirmar` o `Guardar`.
* **Acción secundaria:** utilizada para acciones complementarias, como `Cancelar`, `Volver` o `Editar`.
* **Acción crítica:** utilizada para operaciones que pueden generar consecuencias importantes, como eliminar información.
* **Acción contextual:** utilizada para operaciones específicas dentro de tarjetas, tablas o registros.


**Tarjetas**


Los estilos de tarjetas se presentan en la Figura 62.

<a id="figura-62"></a>

**Figura 62**

*Estilos de tarjetas*

<p align="center">
  <img src="assets/cap3/styles/tarjetas.png">
</p>


En el caso de los pacientes, podrán utilizarse para presentar:

* Información de una óptica.
* Modelos de monturas.
* Disponibilidad de horarios.
* Próximas citas.
* Estado de pedidos.
* Información de recetas ópticas.

Para el personal de la óptica, las tarjetas podrán presentar:

* Resumen de citas.
* Pacientes pendientes de atención.
* Alertas de inventario.
* Órdenes de trabajo.
* Estados de producción.
* Indicadores de gestión.

**Iconografía**


La iconografía de la aplicación se observa en la Figura 63.

<a id="figura-63"></a>

**Figura 63**

*Iconografía de la aplicación*

<p align="center">
  <img src="assets/cap3/styles/iconos.png">
</p>


Los iconos se utilizarán como elementos complementarios para facilitar el reconocimiento de acciones y funcionalidades (ver Tabla 99).


<a id="tabla-99"></a>

**Tabla 99**

*Íconos y funcionalidad asociada*


| Icono / representación | Funcionalidad              |
| ---------------------- | -------------------------- |
| Calendario             | Citas y disponibilidad     |
| Lupa                   | Búsqueda                   |
| Corazón                | Favoritos                  |
| Campana                | Notificaciones             |
| Usuario                | Perfil y pacientes         |
| Documento              | Receta o historial clínico |
| Caja                   | Pedidos                    |
| Lentes                 | Productos ópticos          |
| Alerta                 | Advertencias o incidencias |
| Ubicación              | Localización de ópticas    |

Los iconos no deberán utilizarse como único medio para comunicar información importante. Cuando sea necesario, deberán acompañarse de un texto descriptivo.

**Formularios**


Los estilos de formularios se muestran en la Figura 64.

<a id="figura-64"></a>

**Figura 64**

*Estilos de formularios*

<p align="center">
  <img src="assets/cap3/styles/formularios.png">
</p>


* Etiqueta del campo.
* Campo de entrada.
* Texto de ayuda cuando sea necesario.
* Mensaje de validación.
* Indicador de campo obligatorio cuando corresponda.

Las validaciones se presentan junto al campo correspondiente y explican cómo corregir el dato. Antes de confirmar una reserva, la interfaz debe permitir revisar la óptica, la fecha y el horario elegidos. Los mensajes deben indicar el resultado de la operación y ofrecer una acción de recuperación cuando la solicitud no pueda completarse.

**Estados de la interfaz**


Los estados visuales de la interfaz se presentan en la Figura 65.

<a id="figura-65"></a>

**Figura 65**

*Estados visuales de la interfaz*

<p align="center">
  <img src="assets/cap3/styles/estados.png">
</p>


Los componentes de OptiFlow deberán contemplar diferentes estados para proporcionar retroalimentación al usuario (ver Tabla 100).


<a id="tabla-100"></a>

**Tabla 100**

*Estados visuales y su descripción*


| Estado   | Descripción                                                  |
| -------- | ------------------------------------------------------------ |
| Default  | Estado normal del componente                                 |
| Hover    | Estado al posicionar el cursor sobre un elemento interactivo |
| Active   | Estado durante la interacción                                |
| Disabled | Elemento temporalmente no disponible                         |
| Loading  | Información o proceso en proceso de carga                    |
| Success  | Operación realizada correctamente                            |
| Warning  | Situación que requiere atención                              |
| Error    | Operación incorrecta o información inválida                  |
| Empty    | No existen datos disponibles                                 |

**Diseño responsivo**


El diseño responsivo de OptiFlow se observa en la Figura 66.

<a id="figura-66"></a>

**Figura 66**

*Diseño responsivo de OptiFlow*

<p align="center">
  <img src="assets/cap3/styles/Diseño_Responsivo.png">
</p>


La interfaz deberá adaptarse a los diferentes tamaños de pantalla en los que se utilice OptiFlow. En la aplicación orientada a pacientes, el diseño priorizará dispositivos móviles, considerando:

* Controles táctiles de tamaño adecuado.
* Navegación sencilla.
* Contenido organizado verticalmente.
* Formularios adaptados a pantallas pequeñas.
* Información importante visible sin necesidad de desplazamientos excesivos.

En las interfaces destinadas al personal de la óptica se podrá aprovechar un espacio de pantalla mayor para mostrar tablas, indicadores, filtros y diferentes bloques de información simultáneamente.

**Accesibilidad**


Los criterios de accesibilidad de la interfaz se muestran en la Figura 67.

<a id="figura-67"></a>

**Figura 67**

*Criterios de accesibilidad de la interfaz*

<p align="center">
  <img src="assets/cap3/styles/accesibilidad.png">
</p>


El diseño contempla legibilidad, contraste, identificación de controles y mensajes comprensibles para facilitar el uso por personas con distintas necesidades. Estos criterios orientan la interfaz y deben comprobarse durante la evaluación de usabilidad.

Se considerarán los siguientes aspectos:

* Contraste suficiente entre texto y fondo.
* Tamaños de texto legibles.
* Elementos interactivos claramente identificables.
* Mensajes de error comprensibles.
* No depender únicamente del color para comunicar estados.
* Uso de etiquetas descriptivas.
* Estructura visual consistente.

<div style="break-before: page; page-break-before: always;"></div>

#### 3.1.1.2. Web Style Guidelines

Las guías web de OptiFlow se aplican a la Landing Page publicada desde el repositorio `Logix-OptiFlow-lading-page`. Los valores de esta sección se tomaron de las hojas de estilo de la rama `main` (`css/styles.css`, `css/improve.css`, `css/polish.css`, `css/ux.css` y `css/heuristics.css`), por lo que describen la página tal como la ve el visitante. Si bien la paleta general de la Tabla 98 orientó las primeras pantallas, la Landing Page trabaja con una gama de azules más oscura y un acento turquesa, para que de este modo el sitio comercial se distinga de la aplicación sin perder la relación con la marca.

**Tokens de color**

Los colores se declaran como variables CSS en `:root` y se redefinen en `:root[data-theme=dark]`, de manera que cada componente usa la variable y no un valor fijo. Debido a ello, el cambio a modo oscuro no requiere estilos por componente. La Figura 68 muestra cada token con su valor en modo claro y, en la esquina, su valor en modo oscuro.

<a id="figura-68"></a>

**Figura 68**

*Paleta de colores de la Landing Page*

<p align="center">
  <img src="assets/cap3/styles/colores_web.png">
</p>

**Tipografía**

La Landing Page combina dos familias cargadas desde Google Fonts. Poppins se usa en títulos, botones, menú, precios y etiquetas, mientras que el cuerpo del texto usa Open Sans con ancho condensado al 75 % (`--font-body`). Debido a que la familia condensada se ve más pequeña, el cuerpo sube a 17 px con un interlineado de 1.65, para que de este modo los párrafos se lean sin esfuerzo en el celular. Los títulos usan `clamp()` y crecen con el ancho de la pantalla, como se observa en la escala de la Figura 69.

<a id="figura-69"></a>

**Figura 69**

*Escala tipográfica de la Landing Page*

<p align="center">
  <img src="assets/cap3/styles/tipografia_web.png">
</p>

**Espaciado**

El espaciado sigue una rejilla de 8 px definida en `css/polish.css` con los pasos `--s1` (8 px), `--s2` (16 px), `--s3` (24 px), `--s4` (32 px), `--s5` (40 px), `--s6` (48 px) y `--s8` (64 px). Las secciones usan un margen vertical de clamp(56px, 8vw, 96px), la separación entre columnas va de 16 a 32 px y el relleno interno de las tarjetas va de 20 a 32 px. El contenido se limita a un contenedor de 1200 px con márgenes laterales de 20 a 32 px, para que de esa forma las líneas de texto no se estiren en monitores anchos.

**Componentes**

El encabezado es una barra fija (`.nav`) de 76 px de alto con fondo blanco translúcido y desenfoque, que conserva visibles el logo, los enlaces de sección y los botones "Iniciar sesión" y "Descargar APK", ambos con una altura mínima de 44 px. Los botones (`.btn`) tienen esquinas totalmente redondeadas (999 px), una altura mínima de 48 px y texto en Poppins de 15 px. La variante `btn-navy` se reserva para la acción principal y `btn-blue` para las acciones de apoyo.

Las tarjetas (`.card`) usan un borde de 1 px con `--line`, un radio de 24 px y una sombra suave que se intensifica al pasar el cursor, mientras que los planes usan un radio de 28 px y el plan recomendado (`.plan-hot`) se eleva sobre los demás. Las preguntas frecuentes (`.faq`) usan elementos `details` y `summary` dentro de una columna de 760 px, de manera que cada respuesta se despliega sin salir de la página. El pie de página (`.site-footer`) tiene un fondo azul oscuro con degradados, esquinas superiores de 44 px y cuatro columnas (marca, "Explorar", "Acceso" y "Legal"). En esta última, la política de privacidad y los términos y condiciones se abren dentro de una ventana emergente de la misma página.

**Breakpoints**

La Landing Page parte del diseño para celular y agrega columnas a medida que crece la pantalla. Debido a que `css/polish.css` se carga después de `css/styles.css`, el menú se pliega en un botón de 44 × 44 px por debajo de 1100 px y no solo en celulares, para que de este modo los enlaces no se amontonen en laptops pequeñas. Además, la página respeta `prefers-reduced-motion` y detiene las animaciones decorativas cuando el sistema operativo lo solicita.

A continuación, se describen los puntos de quiebre (*breakpoints*) de la Landing Page y las adaptaciones de interfaz correspondientes a cada ancho de pantalla:

* **Celular (320 px a 640 px):**
  * **1. ≤ 560 px:** El pie de página reduce su radio de curvatura a 32 px y su relleno superior para optimizar el espacio vertical en pantallas reducidas.
* **Celular grande (640 px a 960 px):**
  * **2. ≥ 640 px:** El contenedor principal deja márgenes laterales de 32 px para evitar que el contenido toque los bordes del dispositivo.
  * **3. ≥ 800 px:** Las secciones de estadísticas, beneficios y equipo pasan de una disposición vertical a tres columnas.
  * **4. ≤ 859 px:** Ajuste de espaciado y altura del hero para que el titular y los botones principales quepan en la primera pantalla sin requerir desplazamiento.
* **Tableta (960 px a 1280 px):**
  * **5. ≥ 980 px:** La sección de inicio se distribuye en dos columnas, los planes en tres columnas y el pie de página en cuatro columnas.
  * **6. ≤ 1099 px:** El menú se pliega y aparece el botón de menú táctil accesible de 44 × 44 px.
  * **7. 1100 a 1279 px:** La opción "Iniciar sesión" se compacta y se muestra solo como icono accesible de 44 px.
* **Escritorio (1280 px a 1440 px):**
  * Visualización completa de todos los módulos expandidos, con navegación horizontal extendida, contenedor centralizado en 1200 px y márgenes laterales amplios.

En la siguiente tabla se sintetizan los puntos de quiebre de la Landing Page:

| N° | Rango de dispositivo | Breakpoint | Comportamiento y adaptaciones en la Landing Page |
| :---: | :--- | :---: | :--- |
| **1** | Celular (320 – 640 px) | **≤ 560 px** | El pie de página reduce su radio a 32 px y su relleno superior. |
| **2** | Celular grande (640 – 960 px) | **≥ 640 px** | El contenedor deja márgenes laterales de 32 px. |
| **3** | Celular grande (640 – 960 px) | **≥ 800 px** | Estadísticas, beneficios y equipo pasan a tres columnas. |
| **4** | Celular grande (640 – 960 px) | **≤ 859 px** | El titular y los botones caben en la primera pantalla. |
| **5** | Tableta (960 – 1280 px) | **≥ 980 px** | Inicio en dos columnas, planes en tres y pie de página en cuatro. |
| **6** | Tableta (960 – 1280 px) | **≤ 1099 px** | El menú se pliega y aparece el botón de menú de 44 × 44 px. |
| **7** | Tableta (960 – 1280 px) | **1100 a 1279 px** | Iniciar sesión se muestra solo como icono de 44 px. |
| **—** | Escritorio (1280 – 1440 px) | **≥ 1280 px** | Contenedor centrado a 1200 px con márgenes libres y navegación completa visible. |

#### 3.1.1.3. Mobile Style Guidelines

Las guías móviles describen la aplicación Flutter (`Logix-OptiFlow-Flutter`, rama `develop`, versión 1.1.0+2), que replica la interfaz del cliente Android en Kotlin. Los colores se encuentran en `lib/core/theme/app_colors.dart`, las fuentes en `lib/core/theme/app_fonts.dart`, el tema de Material en `lib/app.dart` y los componentes compartidos en `lib/presentation/widgets/chrome.dart` y `staff_widgets.dart`.

**Tema de Material y colores**

La aplicación usa Material 3 (`useMaterial3: true`) y genera su esquema de colores con `ColorScheme.fromSeed` a partir del azul eléctrico #0013C1, que también se fija como color primario, y usa #ECF1FD como fondo de pantalla. Material deriva de esa semilla los tonos de los componentes estándar, como el calendario y los diálogos, mientras que las pantallas propias de OptiFlow toman sus colores directamente de `AppColors`. Si bien el archivo define más de cincuenta constantes, el uso se concentra en dos grupos. Las pantallas del paciente trabajan con el azul eléctrico para las acciones y con `deepNavy` para el texto, y las del personal con `staffAccent` para los botones y `staffInk` para el texto, para que de esa forma cada usuario reconozca su entorno de trabajo. La Figura 70 muestra los colores más usados en el código, agrupados de esa manera.

<a id="figura-70"></a>

**Figura 70**

*Paleta de colores de la aplicación móvil*

<p align="center">
  <img src="assets/cap3/styles/colores_movil.png">
</p>

**Tipografía**

El `TextTheme` del tema reemplaza los estilos de Material por Plus Jakarta Sans, que es la tipografía base del cliente Kotlin, y las fuentes se incluyen en `assets/fonts`, de manera que el texto se ve igual sin conexión. En la práctica cada pantalla fija su estilo con `AppFonts`. Plus Jakarta Sans domina en las pantallas del paciente e Inter en las del personal, mientras que Poppins aparece en el nombre de la marca y en algunos títulos, Geist en la barra inferior del paciente y en etiquetas cortas, y Open Sans condensada en el texto de las notificaciones (ver Figura 71).

<a id="figura-71"></a>

**Figura 71**

*Escala tipográfica de la aplicación móvil*

<p align="center">
  <img src="assets/cap3/styles/tipografia_movil.png">
</p>

**Tamaños táctiles y componentes**

Los botones principales miden 50 px de alto. En el paciente se usa `SolidButton`, con fondo #0013C1 y radio de 14 px, y en el personal `StaffButton`, con fondo #1E50E2. Los campos de texto tienen radio de 12 px, borde `skyTint` y borde azul eléctrico al recibir el foco. La barra inferior del paciente mide 64 px y cada pestaña ofrece un área de 50 px, mientras que la del personal mide 71 px con pestañas de 57 px. Si bien estos controles superan los 48 × 48 dp que recomienda Material, la campana de notificaciones es un círculo de 42 px, por lo que conviene ampliar su área táctil sin cambiar su tamaño visible.

Los componentes que se repiten son la barra de navegación inferior del paciente (Inicio, Buscar, Citas, Pedidos y Perfil) y la del personal (Inicio, Citas, Pacientes, Inventario y Más), la barra superior `LightTopBar` de 68 px con su botón de volver cuadrado de radio 16 px, los iconos de acceso rápido sobre fondo `periwinkle` y las tarjetas con borde `lavender`. Los mensajes de error y de confirmación se muestran en un `SnackBar` flotante de fondo gris oscuro y radio de 24 px en la parte inferior de la pantalla, como ocurre con el aviso "Acepta los Términos de Servicio para continuar." en el registro. Las transiciones entre pantallas usan un fundido de entrada en Android e iOS, igual que el `NavHost` del cliente Kotlin.

**App Store Optimization (ASO)**

La ficha de OptiFlow en Google Play se redacta para dos búsquedas principales, la del paciente que escribe "óptica cerca" o "examen de la vista" y la del usuario de habla inglesa que escribe "eye exam appointment". Google Play no tiene un campo de palabras clave, por lo que estas se ubican en el título, la descripción corta y la descripción larga. Los límites son de 30 caracteres para el título, 80 para la descripción corta y 4000 para la descripción larga (Google, s. f.-j). La Tabla 101 presenta los textos en español (es-419) y la Tabla 102 en inglés, con el número de caracteres contado sobre el texto final.

<a id="tabla-101"></a>

**Tabla 101**

*Ficha de Google Play en español (es-419)*

| Campo | Texto | Caracteres |
| --- | --- | --- |
| Título | OptiFlow: citas en tu óptica | 28 / 30 |
| Descripción corta | Reserva tu examen de la vista, revisa tu receta y sigue tus lentes en la app. | 77 / 80 |
| Palabras clave | óptica cerca, examen de la vista, medida de la vista, receta de lentes, lentes, monturas, probador virtual, seguimiento de pedido | Incluidas en el texto |
| Descripción larga | Texto debajo de la tabla | 1318 / 4000 |

> OptiFlow te ayuda a encontrar una óptica cerca, reservar tu examen de la vista y seguir tus lentes hasta el día de la entrega, sin llamadas ni mensajes sueltos.
>
> Como paciente puedes buscar ópticas por ubicación, ver los horarios libres de cada sede y reservar tu cita en pocos pasos. Si no puedes asistir, la cancelas desde la app y el horario queda libre para otra persona. Después de la consulta encuentras tu receta y tu historial en un solo lugar, revisas la cotización de tus lentes, pagas con Mercado Pago y sigues el estado de tu pedido mientras se prepara en el laboratorio. El probador virtual te deja ver cómo te quedan las monturas antes de elegir, y las notificaciones te avisan cuando tu cita se acerca o tus lentes están listos.
>
> Para el personal de la óptica, OptiFlow ordena el trabajo diario. El optómetra consulta la agenda de su sede, registra la atención y la receta del paciente, y el asesor comercial genera cotizaciones, registra ventas y crea las órdenes de trabajo. El técnico actualiza cada orden, y el administrador gestiona horarios, personal, catálogo e inventario.
>
> Tus datos de salud visual se tratan como información sensible. Solo el personal autorizado de tu óptica puede verlos y nunca vendemos tu información.
>
> Descarga OptiFlow y reserva tu próxima cita en tu óptica de confianza.

<a id="tabla-102"></a>

**Tabla 102**

*Ficha de Google Play en inglés (en-US)*

| Campo | Texto | Caracteres |
| --- | --- | --- |
| Título | OptiFlow: Eye Exam Booking | 26 / 30 |
| Descripción corta | Book an eye exam appointment, check your prescription and track your glasses. | 77 / 80 |
| Palabras clave | eye exam appointment, optical store near me, optometrist, eye test, glasses prescription, frames, virtual try-on, order tracking | Incluidas en el texto |
| Descripción larga | Texto debajo de la tabla | 1256 / 4000 |

> OptiFlow helps you find an optical store nearby, book your eye exam appointment and follow your glasses until pickup day, without phone calls or scattered messages.
>
> As a patient you can search optical stores by location, see the open time slots of each store and book your appointment in a few steps. If you cannot make it, cancel from the app and the slot becomes available for someone else. After your visit you will find your prescription and history in one place, review the quote for your lenses, pay with Mercado Pago and track your order while the lab prepares it. The virtual try-on lets you see how frames look on you before choosing, and notifications remind you before your appointment and when your glasses are ready.
>
> For optical store staff, OptiFlow organizes daily work. Optometrists check their store's schedule and record each exam and prescription, sales advisors create quotes, register sales and open work orders, technicians update every order, and administrators manage schedules, staff, catalog and inventory.
>
> Your eye health data is treated as sensitive information. Only authorized staff at your optical store can see it, and we never sell your data.
>
> Download OptiFlow and book your next eye exam at your trusted optical store.

El nombre que aparece debajo del ícono en el celular es "Logix OptiFlow" (`android:label`) y el identificador del paquete es `com.logix.logix_optiflow`. Los textos mencionan solo funciones que la aplicación ya ofrece según los permisos de la Tabla 50, para que de este modo la ficha no prometa algo que el paciente no encontrará al instalarla.


<div style="break-before: page; page-break-before: always;"></div>

### 3.1.2. Information Architecture

La arquitectura de información organiza los contenidos y funciones de OptiFlow según las tareas de cada rol. Su propósito es facilitar la localización de la información, reducir recorridos innecesarios y ofrecer una estructura consistente entre las pantallas.

La arquitectura se define considerando los dos principales tipos de usuarios identificados: **pacientes** y **personal de la óptica**. Cada perfil dispone de funcionalidades específicas, evitando presentar información que no corresponda a sus necesidades.

#### 3.1.2.1. Organization Systems

El sistema de organización de OptiFlow define cómo se agrupan las funcionalidades y contenidos de acuerdo con el tipo de usuario, las tareas que realiza y el contexto en el que se encuentra.

Para ello, se utilizan principalmente los siguientes esquemas de organización:

* **Organización jerárquica:** permite establecer niveles de información desde las funcionalidades principales hacia sus opciones específicas.
* **Organización por categorías:** agrupa funcionalidades relacionadas con una misma actividad o dominio.
* **Organización secuencial:** organiza determinadas funcionalidades de acuerdo con el orden lógico en que deben ejecutarse.

**Organización jerárquica**

La estructura general de OptiFlow parte de las funcionalidades principales y posteriormente se divide en opciones específicas.

Para el **paciente**, la organización principal se plantea de la siguiente manera:


El sistema de organización para el paciente se presenta en la Figura 72.

<a id="figura-72"></a>

**Figura 72**

*Sistema de organización para el paciente*

<p align="center">
  <img src="assets/cap3/organization/organizacion_paciente.png">
</p>


```text
OptiFlow
├── Inicio
├── Buscar óptica
│   ├── Ópticas disponibles
│   ├── Información de la óptica
│   ├── Catálogo de monturas
│   └── Disponibilidad
├── Citas
│   ├── Próximas citas
│   ├── Historial de citas
│   └── Reservar cita
├── Pedidos
│   ├── Pedidos activos
│   ├── Estado del pedido
│   └── Historial de pedidos
├── Receta
│   ├── Receta actual
│   └── Historial de recetas
├── Notificaciones
└── Perfil
    ├── Datos personales
    └── Preferencias
```

Para el **personal de la óptica**, la organización se adapta a las actividades administrativas, clínicas y operativas:


El sistema de organización para el personal de la óptica se observa en la Figura 73.

<a id="figura-73"></a>

**Figura 73**

*Sistema de organización para el personal de la óptica*

<p align="center">
  <img src="assets/cap3/organization/organizacion_personal.png">
</p>


```text
OptiFlow
├── Inicio
│   ├── Resumen
│   ├── Citas del día
│   ├── Alertas
│   └── Indicadores
├── Agenda
│   ├── Citas
│   └── Disponibilidad
├── Pacientes
│   ├── Registro de pacientes
│   ├── Historia clínica
│   └── Recetas ópticas
├── Ventas
│   ├── Cotizaciones
│   ├── Ventas
│   └── Comprobantes
├── Inventario
│   ├── Monturas
│   ├── Stock
│   ├── Proveedores
│   └── Alertas de stock
├── Órdenes de trabajo
│   ├── Órdenes pendientes
│   ├── Producción
│   ├── Control de calidad
│   └── Entregas
├── Notificaciones
└── Perfil
```

Esta separación permite que cada usuario tenga acceso a las funcionalidades correspondientes a sus responsabilidades.

**Organización por categorías**

Las funcionalidades también se agrupan según la actividad que representan (ver Tabla 103).


<a id="tabla-103"></a>

**Tabla 103**

*Categorías de funcionalidades por tipo de usuario*


| Categoría                     | Funcionalidades principales                               | Usuario             |
| ----------------------------- | --------------------------------------------------------- | ------------------- |
| Búsqueda y reserva            | Buscar ópticas, consultar disponibilidad y reservar citas | Paciente            |
| Gestión clínica               | Historia clínica, recetas y seguimiento del paciente      | Paciente / Personal |
| Gestión comercial             | Cotizaciones, ventas, pagos y comprobantes                | Personal            |
| Producción y seguimiento      | Órdenes de trabajo, producción, estados y entregas        | Personal            |
| Notificaciones y fidelización | Recordatorios, alertas, promociones y encuestas           | Paciente / Personal |
| Inventario                    | Monturas, stock, proveedores y alertas                    | Personal            |

Esta clasificación permite relacionar las funcionalidades de la interfaz con los principales procesos identificados durante el análisis del dominio.

**Organización secuencial**

Algunas funcionalidades de OptiFlow requieren que el usuario complete una serie de pasos en un orden determinado. Para la **reserva de una cita**, el flujo de información se organiza de la siguiente manera:


El flujo de organización del paciente se muestra en la Figura 74.

<a id="figura-74"></a>

**Figura 74**

*Flujo de organización del paciente*

<p align="center">
  <img src="assets/cap3/organization/Flujo_paciente.png">
</p>


Para el **seguimiento de una orden de trabajo**, la información se presenta de acuerdo con el avance del proceso:


El flujo de organización del personal de la óptica se presenta en la Figura 75.

<a id="figura-75"></a>

**Figura 75**

*Flujo de organización del personal de la óptica*

<p align="center">
  <img src="assets/cap3/organization/Flujo_personal.png">
</p>


Esta organización permite que el usuario comprenda en qué etapa se encuentra una actividad y cuáles son los siguientes pasos disponibles.

**Diagrama de organización de la información**

La estructura anterior puede representarse mediante un **diagrama de arquitectura de información o sitemap**, mostrando la relación entre las funcionalidades principales y sus subfuncionalidades (ver Figura 76).


<a id="figura-76"></a>

**Figura 76**

*Diagrama de organización de la información*

<p align="center">
  <img src="assets/cap3/organization/Diagrama_organizacion.png">
</p>


#### 3.1.2.2. Labeling Systems

El sistema de etiquetado establece los nombres utilizados para identificar las funcionalidades, secciones, acciones y estados dentro de OptiFlow. Los nombres seleccionados buscan utilizar un lenguaje claro y familiar para los usuarios, evitando términos técnicos que puedan dificultar la comprensión de las funcionalidades.


**Etiquetas principales**


Las etiquetas de navegación por tipo de usuario se resumen en la Tabla 104.

<a id="tabla-104"></a>

**Tabla 104**

*Etiquetas de navegación por tipo de usuario*


| Etiqueta           | Descripción                                                | Usuario             |
| ------------------ | ---------------------------------------------------------- | ------------------- |
| Inicio             | Acceso a la información principal y resumen de actividades | Paciente / Personal |
| Buscar óptica      | Permite encontrar ópticas disponibles                      | Paciente            |
| Reservar cita      | Permite seleccionar y confirmar una cita                   | Paciente            |
| Mis citas          | Permite consultar las citas registradas                    | Paciente            |
| Mis pedidos        | Permite consultar el estado de los pedidos                 | Paciente            |
| Mi receta          | Permite consultar la receta óptica registrada              | Paciente            |
| Notificaciones     | Permite consultar avisos y actualizaciones                 | Paciente / Personal |
| Perfil             | Permite consultar y modificar información personal         | Paciente / Personal |
| Agenda             | Permite administrar las citas de la óptica                 | Personal            |
| Pacientes          | Permite gestionar la información de los pacientes          | Personal            |
| Historia clínica   | Permite consultar información clínica del paciente         | Personal            |
| Recetas ópticas    | Permite registrar y consultar recetas                      | Personal            |
| Ventas             | Permite gestionar las operaciones comerciales              | Personal            |
| Cotizaciones       | Permite gestionar cotizaciones para los pacientes          | Personal            |
| Inventario         | Permite administrar productos y existencias                | Personal            |
| Órdenes de trabajo | Permite gestionar el proceso de producción                 | Personal            |
| Alertas de stock   | Informa sobre productos con existencias bajas              | Personal            |

**Etiquetas para acciones**

Las acciones utilizarán verbos directos que indiquen claramente la operación que realizará el usuario (ver Tabla 105).


<a id="tabla-105"></a>

**Tabla 105**

*Etiquetas de acciones*


| Acción       | Uso                                                 |
| ------------ | --------------------------------------------------- |
| Buscar       | Realizar una búsqueda                               |
| Filtrar      | Reducir los resultados según determinados criterios |
| Ver detalles | Consultar información adicional                     |
| Reservar     | Registrar una cita                                  |
| Confirmar    | Confirmar una operación                             |
| Cancelar     | Cancelar una operación                              |
| Guardar      | Registrar cambios                                   |
| Editar       | Modificar información                               |
| Eliminar     | Remover información                                 |
| Descargar    | Obtener un documento o información                  |
| Continuar    | Avanzar al siguiente paso                           |
| Volver       | Regresar al paso anterior                           |

**Etiquetas para estados**

Los estados de los procesos también deberán mantener una nomenclatura consistente (ver Tabla 106).


<a id="tabla-106"></a>

**Tabla 106**

*Etiquetas de estados de la aplicación*


| Estado             | Aplicación                                 |
| ------------------ | ------------------------------------------ |
| Pendiente          | Actividad que todavía no ha sido atendida  |
| Confirmada         | Cita u operación confirmada                |
| En proceso         | Actividad actualmente en ejecución         |
| En producción      | Orden que se encuentra en fabricación      |
| Lista para entrega | Pedido que puede ser entregado al paciente |
| Entregada          | Pedido completado y entregado              |
| Cancelada          | Operación cancelada                        |
| Retrasada          | Proceso que presenta un retraso            |
| Completada         | Actividad finalizada correctamente         |

El uso de etiquetas consistentes permite que los usuarios puedan reconocer rápidamente las funcionalidades y estados del sistema. Además, evita utilizar diferentes nombres para representar un mismo concepto dentro de las distintas pantallas.

##### 3.1.2.3. SEO Tags and Meta Tags

Las etiquetas SEO y meta etiquetas de OptiFlow se aplicarán principalmente a la **Landing Page**, debido a que esta constituye el principal punto de acceso público a la solución. Su finalidad es facilitar la identificación del producto por los motores de búsqueda y proporcionar información relevante sobre el contenido de la página.

Las etiquetas se plantean para describir a OptiFlow como una solución de búsqueda de ópticas, reserva de citas y seguimiento de pedidos, manteniendo coherencia entre el contenido de la Landing Page y la información que se comparte con buscadores y redes sociales (ver Tabla 107).


<a id="tabla-107"></a>

**Tabla 107**

*SEO tags y meta tags de la Landing Page*


| Elemento | Propuesta |
|---|---|
| **Title** | OptiFlow - Gestión de citas y servicios ópticos |
| **Meta Description** | OptiFlow facilita la búsqueda de ópticas, reserva de citas y seguimiento de pedidos en un solo lugar. |
| **Keywords** | ópticas, citas ópticas, reserva de citas, gestión óptica, pacientes, recetas ópticas, seguimiento de pedidos |
| **Robots** | `index, follow` |
| **Open Graph Title** | OptiFlow - Gestión de citas y servicios ópticos |
| **Open Graph Description** | Encuentra ópticas, reserva citas y realiza el seguimiento de tus pedidos mediante OptiFlow. |
| **Open Graph Type** | `website` |

El **Title** permite identificar el propósito principal de la plataforma en los resultados de búsqueda, mientras que la **Meta Description** proporciona una descripción breve de los servicios ofrecidos. Las palabras clave propuestas se relacionan con las principales funcionalidades y conceptos del sistema, como la búsqueda de ópticas, reserva de citas, gestión de pacientes y seguimiento de pedidos.

Las etiquetas **Open Graph** definen el título y la descripción utilizados al compartir la Landing Page en plataformas compatibles. La directiva `robots` con `index, follow` permite la indexación de la página y el seguimiento de sus enlaces por los rastreadores; no garantiza su posición en los resultados de búsqueda.

##### 3.1.2.4. Searching Systems

El sistema de búsqueda propuesto permite al paciente localizar ópticas y consultar su disponibilidad mediante una interfaz móvil. El diseño organiza los resultados y prioriza los datos necesarios para elegir un establecimiento. Los filtros y el mapa descritos a continuación pertenecen a la experiencia diseñada.

La pantalla de búsqueda cuenta con una barra que permite ingresar diferentes criterios relacionados con la óptica, como el nombre, dirección o estilo. Además, se presentan accesos rápidos para facilitar la búsqueda según las necesidades del usuario.

Entre los principales elementos del sistema se encuentran:

- **Barra de búsqueda:** permite ingresar términos relacionados con la óptica que se desea encontrar.
- **Búsqueda por montura:** permite iniciar una búsqueda a partir del modelo de montura que desea encontrar el paciente.
- **Filtros rápidos:** permiten consultar ópticas cercanas, establecimientos abiertos o aquellos con disponibilidad en la primera hora.
- **Mapa:** presenta en un mapa de OpenStreetMap la ubicación de las ópticas cercanas a la posición del paciente, a partir de la latitud y longitud registradas para cada sucursal.
- **Resultados cercanos:** muestra las ópticas encontradas junto con información relevante como horario disponible, distancia y servicios ofrecidos.
- **Acceso a detalles:** permite seleccionar una óptica para consultar información adicional y continuar con el proceso de reserva.

El flujo general de búsqueda se representa de la siguiente manera:

```text
Ingresar criterio de búsqueda
            ↓
Mostrar ópticas disponibles
            ↓
Aplicar filtro de búsqueda
            ↓
Consultar resultados cercanos
            ↓
Seleccionar óptica
            ↓
Consultar información y disponibilidad
```

La interfaz propuesta para la búsqueda de establecimientos se muestra a continuación (ver Figura 77).


<a id="figura-77"></a>

**Figura 77**

*Interfaz de búsqueda de ópticas*

<p align="center">
  <img src="assets/cap3/organization/buscar_optica.png">
</p> 


##### 3.1.2.5. Navigation Systems

El sistema de navegación de OptiFlow permite que los usuarios accedan de manera rápida a las principales funcionalidades de la aplicación. La navegación se organiza de acuerdo con las necesidades del paciente, priorizando el acceso a las funcionalidades utilizadas con mayor frecuencia.

Para la aplicación móvil del paciente se utiliza una **barra de navegación inferior**, ubicada de manera permanente en la parte inferior de la pantalla. Este patrón permite acceder a las secciones principales sin necesidad de regresar constantemente a la pantalla de inicio.

La navegación principal está compuesta por las siguientes opciones:


Las opciones de la barra de navegación se detallan en la Tabla 108.

<a id="tabla-108"></a>

**Tabla 108**

*Opciones de la barra de navegación*


| Opción | Funcionalidad |
|---|---|
| **Inicio** | Permite acceder a la pantalla principal y consultar información relevante para el paciente. |
| **Buscar** | Permite buscar ópticas, consultar resultados cercanos y utilizar filtros de búsqueda. |
| **Citas** | Permite consultar y gestionar las citas del paciente. |
| **Receta** | Permite consultar la receta óptica registrada y su información asociada. |
| **Perfil** | Permite consultar y administrar la información personal y preferencias del usuario. |

La siguiente vista muestra la distribución propuesta de la navegación principal:


La pantalla de inicio con la barra de navegación se presenta en la Figura 78.

<a id="figura-78"></a>

**Figura 78**

*Pantalla de inicio con la barra de navegación*

<p align="center">
  <img src="assets/cap3/navigation/pantalla_inicio.png">
</p> 


<div style="break-before: page; page-break-before: always;"></div>

### 3.1.3. Landing Page UI Design

La Landing Page presenta la propuesta de valor de OptiFlow a los propietarios de ópticas y a sus pacientes. Su diseño organiza la información del producto, los beneficios y las acciones principales para que cada visitante comprenda el propósito de la solución y encuentre el siguiente paso de interacción. El botón "Descargar la app" de la sección de inicio enlaza al vínculo de invitación de Firebase App Distribution para instalar la aplicación Android.

#### 3.1.3.1. Landing Page Wireframe

Los wireframes definen la jerarquía del contenido, la navegación y las áreas de interacción de la Landing Page. La distribución busca comunicar con claridad los beneficios para el paciente y para el establecimiento antes de aplicar el estilo visual definitivo.

Presentación inicial de OptiFlow con el mensaje principal y los datos destacados de la propuesta (ver Figura 79).


<a id="figura-79"></a>

**Figura 79**

*Wireframe de la sección de inicio de la Landing Page*

![Landing page inicio.png](assets/cap3/wireframes/wireframe_landing_1.png)


Se presentan los objetivos y beneficios de OptiFlow (ver Figura 80).


<a id="figura-80"></a>

**Figura 80**

*Wireframe de la sección de misión de la Landing Page*

![Landing page mision.png](assets/cap3/wireframes/wireframe_landing_2.png)


Se presenta la distribución de la sección de precios y de los integrantes del equipo (ver Figura 81).


<a id="figura-81"></a>

**Figura 81**

*Wireframe de la sección de precios de la Landing Page*

![Landing page precios.png](assets/cap3/wireframes/wireframe_landing_3.png)


Se muestra el espacio previsto para reseñas y la sección final de la página (ver Figura 82).


<a id="figura-82"></a>

**Figura 82**

*Wireframe de la sección de reseñas de la Landing Page*

![Landing page reseñas.png](assets/cap3/wireframes/wireframe_landing_4.png)


#### 3.1.3.2. Landing Page Mock-up

El mock-up aplica la identidad visual de OptiFlow a la estructura definida en los wireframes. Permite revisar colores, tipografía, componentes y jerarquía de información antes de su implementación en la Landing Page (ver Figura 83).


<a id="figura-83"></a>

**Figura 83**

*Mock-up de la Landing Page*

![Landing page mockup.png](assets/cap3/mockups/Landing%20page%20mockup.png)


<div style="break-before: page; page-break-before: always;"></div>

### 3.1.4. Mobile Applications UX/UI Design

El diseño UX/UI móvil organiza las tareas de pacientes y personal de la óptica mediante pantallas, componentes y recorridos consistentes. Las vistas siguientes representan la propuesta de interacción; el alcance funcional implementado en TB1 se especifica en las evidencias del Sprint 1.

#### 3.1.4.1. Mobile Applications Wireframes

Los wireframes móviles definen la distribución de componentes, la jerarquía del contenido y las acciones de cada pantalla antes de aplicar el estilo visual definitivo. Se utilizan para revisar la secuencia de tareas y la relación entre las vistas.

**Sección Autenticación y Selección de Rol**


Los Wireframes del flujo de inicio de sesión y selección de rol se observan en la Figura 84.

<a id="figura-84"></a>

**Figura 84**

*Wireframes del flujo de inicio de sesión y selección de rol*

![Wireframes del flujo de inicio de sesión y selección de rol.](assets/cap3/wireframe-movil/registro.png)


El wireframe reúne las vistas de acceso y selección de perfil, junto con los campos para iniciar sesión o registrarse.

**Sección Inicio y Consulta de Receta Óptica (Paciente)**


Los Wireframes de pantalla de inicio del paciente y ficha de receta óptica se muestran en la Figura 85.

<a id="figura-85"></a>

**Figura 85**

*Wireframes de pantalla de inicio del paciente y ficha de receta óptica*

![Wireframes de pantalla de inicio del paciente y ficha de receta óptica.](assets/cap3/wireframe-movil/receta.png)


La propuesta combina accesos a las funciones del paciente con una vista para consultar los datos de su receta óptica.

**Sección Búsqueda y Exploración de Monturas (Paciente)**


Los Wireframes del módulo de búsqueda y catálogo de armazones se presentan en la Figura 86.

<a id="figura-86"></a>

**Figura 86**

*Wireframes del módulo de búsqueda y catálogo de armazones*

![Wireframes del módulo de búsqueda y catálogo de armazones.](assets/cap3/wireframe-movil/buscar.png)


Las vistas representan la búsqueda de ópticas y la exploración de armazones, con filtros y consulta de información de los productos.

**Sección Gestión y Reserva de Citas (Paciente)**


Los Wireframes del flujo de gestión, reprogramación y reserva de citas se observan en la Figura 87.

<a id="figura-87"></a>

**Figura 87**

*Wireframes del flujo de gestión, reprogramación y reserva de citas*

![Wireframes del flujo de gestión, reprogramación y reserva de citas.](assets/cap3/wireframe-movil/citas_paciente.png)


La secuencia reúne las vistas para consultar, reprogramar y reservar citas.

**Sección Seguimiento de Pedidos y Montaje (Paciente)**


Los Wireframes del módulo de seguimiento de pedidos en taller y entrega se muestran en la Figura 88.

<a id="figura-88"></a>

**Figura 88**

*Wireframes del módulo de seguimiento de pedidos en taller y entrega*

![Wireframes del módulo de seguimiento de pedidos en taller y entrega.](assets/cap3/wireframe-movil/pedido.png)


La propuesta resume el avance del pedido y sus etapas hasta la entrega; el wireframe no implica actualización en tiempo real.

**Sección Perfil de Usuario, Historial y Configuración (Paciente)**


Los Wireframes del perfil de paciente, historial clínico y panel de ajustes se presentan en la Figura 89.

<a id="figura-89"></a>

**Figura 89**

*Wireframes del perfil de paciente, historial clínico y panel de ajustes*

![Wireframes del perfil de paciente, historial clínico y panel de ajustes.](assets/cap3/wireframe-movil/perfil.png)


Las pantallas agrupan información del perfil, antecedentes visuales y opciones de configuración.

**Sección Directorio Clínico y Ficha del Paciente (Personal Óptico)**


Los Wireframes del directorio de pacientes, ficha médica, refracción y orden de trabajo se observan en la Figura 90.

<a id="figura-90"></a>

**Figura 90**

*Wireframes del directorio de pacientes, ficha médica, refracción y orden de trabajo*

![Wireframes del directorio de pacientes, ficha médica, refracción y orden de trabajo.](assets/cap3/wireframe-movil/paciente.png)


El wireframe reúne el directorio de pacientes y vistas para registrar información clínica y consultar órdenes de trabajo.

**Sección Agenda y Control de Atención Clínica (Personal Óptico)**


Los Wireframes de la agenda diaria, control de sala de espera y flujo de atención se muestran en la Figura 91.

<a id="figura-91"></a>

**Figura 91**

*Wireframes de la agenda diaria, control de sala de espera y flujo de atención*

![Wireframes de la agenda diaria, control de sala de espera y flujo de atención.](assets/cap3/wireframe-movil/citas_optica.png)


La propuesta reúne vistas para consultar la agenda y dar seguimiento a la atención de pacientes.

**Sección Control de Stock e Inventario (Personal Óptico)**


Los Wireframes de gestión de inventario, escáner de códigos y ajuste de existencias se presentan en la Figura 92.

<a id="figura-92"></a>

**Figura 92**

*Wireframes de gestión de inventario, escáner de códigos y ajuste de existencias*

![Wireframes de gestión de inventario, escáner de códigos y ajuste de existencias.](assets/cap3/wireframe-movil/inventario.png)


El wireframe agrupa vistas para consultar existencias, buscar productos y registrar movimientos de inventario; representa una propuesta de interfaz.

**Sección Operaciones, Producción y Reportes (Personal Óptico)**


Los Wireframes del centro de herramientas, cotizaciones, taller de producción y reportes se observan en la Figura 93.

<a id="figura-93"></a>

**Figura 93**

*Wireframes del centro de herramientas, cotizaciones, taller de producción y reportes*

![Wireframes del centro de herramientas, cotizaciones, taller de producción y reportes.](assets/cap3/wireframe-movil/herramientas.png)


Las vistas reúnen herramientas propuestas para cotizaciones, seguimiento de órdenes de trabajo y consulta de reportes.

#### 3.1.4.2. Mobile Applications Wireflow Diagrams

Los pasos para la creación de cada diagrama empiezan por la definición de un objetivo que el usuario desea cumplir. Luego, se define el flujo de tareas que deben ser realizadas por el usuario en la aplicación para conseguir dicho objetivo. Y, finalmente, se traducen dichas tareas en pantallas de baja fidelidad.

A continuación, se presentan los wireflow diagrams desarrollados para los flujos clave de la aplicación móvil de OptiFlow:

**User Goal 1: Usuario (Paciente o Personal Clínico) desea registrarse o iniciar sesión en su cuenta**

Primero, se definen las tareas típicas que realizaría el usuario para completar este objetivo:
- Abrir la aplicación móvil y seleccionar la modalidad de acceso (Iniciar sesión o Registrarse).
- Elegir el perfil correspondiente (Paciente o Personal Clínico).
- Introducir las credenciales requeridas (correo electrónico y contraseña) o completar los campos de registro.
- Validar la información ingresada y confirmar el acceso al dashboard principal de la cuenta.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 94).


<a id="figura-94"></a>

**Figura 94**

*Wireflow de ingreso o registro de usuario*

![Wireflow de ingreso o registro de usuario.](assets/cap3/wireflow/INGRESO%20O%20REGISTRO.png)

El diagrama representa las rutas de inicio de sesión y registro para los perfiles contemplados en la aplicación.

**User Goal 2: Personal clínico u óptico desea registrar a un nuevo paciente en el sistema**

Primero, se definen las tareas típicas que realizaría el personal para completar este objetivo:
- Ingresar al módulo del directorio de pacientes desde la navegación principal.
- Seleccionar la acción para agregar un nuevo paciente.
- Completar el formulario clínico con datos personales, número de identificación, contacto y motivo de consulta inicial.
- Guardar la ficha del paciente y verificar su inclusión en la base de datos para futuras atenciones y refracciones.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 95).


<a id="figura-95"></a>

**Figura 95**

*Wireflow de registro de un nuevo paciente*

![Wireflow de registro de nuevo paciente.](assets/cap3/wireflow/wireflow_REGISTRO%20NUEVO%20PACIENTE.png)

El flujo representa el registro de un paciente por parte del personal óptico.

**User Goal 3: Usuario desea agendar una nueva cita de evaluación visual u optometría**

Primero, se definen las tareas típicas que realizaría el usuario para completar este objetivo:
- Acceder a la sección de agendamiento o gestión de citas.
- Seleccionar el tipo de atención (examen visual, control de lentes, consulta oftalmológica) y la sede óptica de preferencia.
- Escoger al especialista disponible, así como la fecha y franja horaria idónea mediante el calendario interactivo.
- Revisar el resumen de la reserva y confirmar el agendamiento con emisión de comprobante y recordatorio.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 96).


<a id="figura-96"></a>

**Figura 96**

*Wireflow de registro de una nueva cita*

![Wireflow de registro de nueva cita.](assets/cap3/wireflow/wireflow_REGISTRO%20DE%20NUEVA%20CITA.png)

El diagrama representa los pasos propuestos para seleccionar y confirmar una cita.

**User Goal 4: Personal óptico desea programar una cita directamente desde la tarjeta de un paciente**

Primero, se definen las tareas típicas que realizaría el personal para completar este objetivo:
- Buscar y abrir el perfil o ficha médica del paciente en el directorio.
- Pulsar la acción rápida de agendar nueva cita vinculada al expediente activo.
- Seleccionar la sede, especialidad médica y horario sin necesidad de reingresar la información del paciente.
- Confirmar la reserva y verificar la actualización automática en el historial de citas del paciente.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 97).


<a id="figura-97"></a>

**Figura 97**

*Wireflow de una nueva cita desde la ficha de un paciente*

![Wireflow de nueva cita desde la tarjeta de un cliente.](assets/cap3/wireflow/wireflow_NUEVA%20CITA%20DESDE%20LA%20TARJETA%20DE%20UN%20CLIENTE.png)

El flujo muestra la propuesta para agendar una cita desde la ficha del paciente.

**User Goal 5: Optómetra o especialista desea registrar la atención clínica y la prescripción óptica**

Primero, se definen las tareas típicas que realizaría el especialista para completar este objetivo:
- Seleccionar al paciente desde la lista de citas del día e iniciar la consulta médica.
- Registrar los datos del examen visual y refracción (esfera, cilindro, eje, adición, distancia pupilar para ambos ojos).
- Añadir observaciones de diagnóstico clínico, recomendaciones de uso y especificaciones técnicas de lentes/monturas.
- Guardar la prescripción y generar la orden de trabajo clínica correspondiente para su derivación a taller o venta.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 98).


<a id="figura-98"></a>

**Figura 98**

*Wireflow del proceso de atención al paciente*

![Wireflow del proceso de atención a paciente.](assets/cap3/wireflow/wireflow_PROCESO%20DE%20ATENCION%20A%20PACIENTE.png)

El diagrama representa el registro de la atención clínica y de la prescripción óptica.

**User Goal 6: Personal de taller o asesor desea verificar y actualizar el estado de producción de los lentes**

Primero, se definen las tareas típicas que realizaría el usuario para completar este objetivo:
- Ingresar al módulo de taller o control de producción desde las herramientas operativas.
- Localizar la orden de trabajo mediante el número de pedido o los datos del paciente.
- Comprobar la etapa técnica actual del trabajo (corte de lunas, biselado, tratamiento antirreflejante, montaje, control de calidad).
- Actualizar el estado de la orden hacia "Listo para entrega" y notificar la disponibilidad del producto.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 99).


<a id="figura-99"></a>

**Figura 99**

*Wireflow de verificación de la producción de los lentes*

![Wireflow de verificación del proceso de producción de los lentes del cliente.](assets/cap3/wireflow/wireflow_VERIFICACION%20DEL%20PROCESO%20DE%20PRODUCCION%20DE%20LOS%20LENTES%20DEL%20CLIENTE.png)

El flujo representa la consulta y actualización propuesta de las etapas de producción de una orden.

**User Goal 7: Paciente desea explorar el catálogo de monturas y reservar armazones en una óptica cercana**

Primero, se definen las tareas típicas que realizaría el paciente para completar este objetivo:
- Ingresar a la sección de catálogo y búsqueda de productos.
- Filtrar por marca, material, forma de armazón, rango de precio o sedes con disponibilidad.
- Visualizar el detalle técnico de la montura seleccionada (dimensiones, colores y stock disponible).
- Probar virtualmente la montura con la cámara frontal del celular mediante el probador virtual.
- Seleccionar la opción de reserva física en tienda o vincular el armazón a su próxima cita presencial.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 100).


<a id="figura-100"></a>

**Figura 100**

*Wireflow de catálogo y reserva de monturas*

![Wireflow de catálogo y reserva de monturas.](assets/cap3/wireflow/Wireflow%20%C2%B7%20Cat%C3%A1logo%20y%20reserva.png)

El diagrama representa la búsqueda de monturas y la propuesta de reserva en una óptica.

**User Goal 8: Paciente desea consultar el estado y avance de sus pedidos de lentes**

Primero, se definen las tareas típicas que realizaría el paciente para completar este objetivo:
- Acceder a la sección "Mis Pedidos" desde el menú principal o su perfil de usuario.
- Seleccionar el pedido activo para revisar el resumen de compra y la fecha estimada de entrega.
- Visualizar la línea de tiempo de seguimiento (en laboratorio, biselado, control de calidad, disponible para retiro).
- Consultar los detalles de la sede de recojo o comunicarse con soporte ante dudas sobre su entrega.

Luego, se muestra el resultado de la traducción de las acciones a pantallas (ver Figura 101).


<a id="figura-101"></a>

**Figura 101**

*Wireflow de consulta de pedidos*

![Wireflow de consulta de pedidos.](assets/cap3/wireflow/Wireflow%20%C2%B7%20Consulta%20de%20pedidos.png)

El flujo representa la consulta del estado del pedido y de la información prevista para su entrega.

#### 3.1.4.3. Mobile Applications Mock-ups

En esta sección se presentan los mockups de alta fidelidad de la aplicación móvil de OptiFlow. Estos diseños consolidan la identidad visual, la tipografía y la paleta cromática, y ofrecen una experiencia moderna, intuitiva y accesible para pacientes y personal clínico.

**Sección Inicio y Dashboard (Paciente / Personal)**


Los mockups de la pantalla de inicio y panel principal se muestran en la Figura 102.

<a id="figura-102"></a>

**Figura 102**

*Mockups de la pantalla de inicio y panel principal*

![Mockups de la pantalla de inicio y panel principal.](assets/cap3/mockups_movil/inicio.png)


El mockup presenta la pantalla principal y sus accesos a las funciones del paciente.

**Sección Búsqueda y Exploración de Monturas (Paciente)**


Los mockups del módulo de búsqueda y catálogo de armazones se presentan en la Figura 103.

<a id="figura-103"></a>

**Figura 103**

*Mockups del módulo de búsqueda y catálogo de armazones*

![Mockups del módulo de búsqueda y catálogo de armazones.](assets/cap3/mockups_movil/buscar.png)


El mockup reúne la búsqueda de ópticas, el mapa de ópticas cercanas, la exploración del catálogo de armazones y el probador virtual de monturas.

**Sección Gestión y Reserva de Citas (Paciente)**


Los mockups del flujo de gestión y reserva de citas se observan en la Figura 104.

<a id="figura-104"></a>

**Figura 104**

*Mockups del flujo de gestión y reserva de citas*

![Mockups del flujo de gestión y reserva de citas.](assets/cap3/mockups_movil/citas.png)


El mockup representa el proceso propuesto para consultar opciones y reservar una cita.

**Sección Consulta de Receta Óptica (Paciente)**


Los mockups del visor de recetas ópticas y prescripción médica se muestran en la Figura 105.

<a id="figura-105"></a>

**Figura 105**

*Mockups del visor de recetas ópticas y prescripción médica*

![Mockups del visor de recetas ópticas y prescripción médica.](assets/cap3/mockups_movil/receta.png)


El mockup presenta la consulta de la receta óptica y sus datos principales.

**Sección Seguimiento de Pedidos y Montaje (Paciente)**


Los mockups del módulo de seguimiento de pedidos en taller y entrega se presentan en la Figura 106.

<a id="figura-106"></a>

**Figura 106**

*Mockups del módulo de seguimiento de pedidos en taller y entrega*

![Mockups del módulo de seguimiento de pedidos en taller y entrega.](assets/cap3/mockups_movil/pedido.png)


El mockup representa la consulta de pedidos y las etapas de seguimiento propuestas hasta la entrega.

**Sección Directorio Clínico y Ficha del Paciente (Personal Óptico)**


Los mockups del directorio de pacientes, ficha médica y registro de consulta se observan en la Figura 107.

<a id="figura-107"></a>

**Figura 107**

*Mockups del directorio de pacientes, ficha médica y registro de consulta*

![Mockups del directorio de pacientes, ficha médica y registro de consulta.](assets/cap3/mockups_movil/paciente.png)


El mockup reúne el directorio de pacientes y las vistas propuestas para consultar y registrar información clínica.

**Sección Agenda Diaria y Control de Atención (Personal Óptico)**


Los mockups de la agenda diaria, control de sala de espera y flujo de turnos se muestran en la Figura 108.

<a id="figura-108"></a>

**Figura 108**

*Mockups de la agenda diaria, control de sala de espera y flujo de turnos*

![Mockups de la agenda diaria, control de sala de espera y flujo de turnos.](assets/cap3/mockups_movil/citas_optica.png)


El mockup presenta la agenda diaria y los estados propuestos para dar seguimiento a la atención.

**Sección Control de Stock e Inventario (Personal Óptico)**


Los mockups de gestión de inventario, escáner de códigos y fichas de producto se presentan en la Figura 109.

<a id="figura-109"></a>

**Figura 109**

*Mockups de gestión de inventario, escáner de códigos y fichas de producto*

![Mockups de gestión de inventario, escáner de códigos y fichas de producto.](assets/cap3/mockups_movil/inventario.png)


El mockup reúne la consulta del catálogo, las existencias y las vistas propuestas para gestionar inventario.

**Sección Operaciones, Producción en Taller y Reportes (Personal Óptico)**


Los mockups del centro de herramientas, cotizaciones, taller y analítica se observan en la Figura 110.

<a id="figura-110"></a>

**Figura 110**

*Mockups del centro de herramientas, cotizaciones, taller y analítica*

![Mockups del centro de herramientas, cotizaciones, taller y analítica.](assets/cap3/mockups_movil/herramienta.png)


El mockup reúne las vistas propuestas para cotizaciones, seguimiento de órdenes y consulta de reportes.

#### 3.1.4.4. Mobile Applications User Flow Diagrams

Un user flow representa los pasos y decisiones propuestos para que el usuario alcance un objetivo en la aplicación. Los diagramas incluyen rutas esperadas y alternas; describen el diseño previsto y no constituyen evidencia de que todas las funciones estén implementadas en TB1.

A continuación, se presentan los user flows desarrollados para los flujos representativos de OptiFlow:

**User Goal 1: Paciente desea reservar una cita de evaluación visual u optometría**

*Happy Path*

El recorrido propuesto cubre la selección de una óptica, un horario y la confirmación de la cita (ver Figura 111).

<a id="figura-111"></a>

**Figura 111**

*User flow de reserva de una cita*

![User flow de reserva de una cita.](assets/cap3/userflow/01_reservar_una_cita.png)

*Unhappy Paths*

Como alternativas, se consideran la pérdida de disponibilidad del horario y un problema de conexión antes de confirmar la reserva.

**User Goal 2: Paciente desea buscar y encontrar una montura en el catálogo**

*Happy Path*

El recorrido propuesto muestra la búsqueda de una montura y la consulta de su información para evaluar su disponibilidad (ver Figura 112).

<a id="figura-112"></a>

**Figura 112**

*User flow de búsqueda y selección de monturas*

![User flow de búsqueda y selección de monturas.](assets/cap3/userflow/02_buscar_y_encontrar_una_montura.png)

*Unhappy Paths*

Como alternativas, se consideran una búsqueda sin resultados y la falta de existencias en la sede seleccionada.

**User Goal 3: Paciente desea consultar el estado y avance de sus pedidos de lentes**

*Happy Path*

El recorrido propuesto representa la consulta del estado de un pedido y de la información prevista para su entrega (ver Figura 113).

<a id="figura-113"></a>

**Figura 113**

*User flow de seguimiento de pedidos*

![User flow de seguimiento de pedidos.](assets/cap3/userflow/03_seguimiento_de_pedidos.png)

*Unhappy Paths*

Como alternativa, se contempla que una observación de calidad requiera ajustar el estado del pedido y su fecha estimada de entrega.

**User Goal 4: Paciente desea consultar su receta óptica y recomendaciones clínicas**

*Happy Path*

El recorrido propuesto permite consultar la receta óptica y sus datos principales (ver Figura 114).

<a id="figura-114"></a>

**Figura 114**

*User flow de consulta de receta óptica*

![User flow de consulta de receta óptica.](assets/cap3/userflow/04_receta_optica.png)

*Unhappy Paths*

Como alternativas, se consideran la ausencia de una receta registrada y la necesidad de actualizar una receta vencida.

**User Goal 5: Personal clínico desea gestionar la agenda diaria y la atención en sala de espera**

*Happy Path*

El recorrido propuesto muestra la consulta de la agenda y la actualización del estado de atención (ver Figura 115).

<a id="figura-115"></a>

**Figura 115**

*User flow de gestión de agenda y atención clínica*

![User flow de gestión de agenda y atención clínica.](assets/cap3/userflow/05_agenda_y_atencion_clinica.png)

*Unhappy Paths*

Como alternativas, se consideran la inasistencia del paciente y la reprogramación de una cita.

**User Goal 6: Personal óptico desea agendar una nueva cita directamente para un paciente**

*Happy Path*

El recorrido propuesto muestra cómo el personal agenda una cita desde el registro del paciente (ver Figura 116).

<a id="figura-116"></a>

**Figura 116**

*User flow de agendamiento de cita por el personal*

![User flow de agendamiento de cita por el personal.](assets/cap3/userflow/06_nueva_cita_desde_el_staff.png)

*Unhappy Paths*

Como alternativa, se contempla que el horario elegido no esté disponible.

**User Goal 7: Optómetra desea registrar a un nuevo paciente y realizar la evaluación visual**

*Happy Path*

El recorrido propuesto representa el registro de un paciente y de la información de su evaluación visual (ver Figura 117).

<a id="figura-117"></a>

**Figura 117**

*User flow de registro de paciente y evaluación visual*

![User flow de registro de paciente y evaluación visual.](assets/cap3/userflow/07_registro_de_paciente_y_evaluacion_visual.png)

*Unhappy Paths*

Como alternativa, se considera el intento de guardar una ficha clínica con datos obligatorios incompletos.

**User Goal 8: Personal comercial desea generar una cotización y registrar una venta**

*Happy Path*

El recorrido propuesto representa la elaboración de una cotización y su conversión en venta (ver Figura 118).

<a id="figura-118"></a>

**Figura 118**

*User flow de cotización y confirmación de venta*

![User flow de cotización y confirmación de venta.](assets/cap3/userflow/08_cotizacion_y_venta.png)

*Unhappy Paths / Alternative Paths*

Como alternativas, se consideran el rechazo de la cotización y la decisión de dejarla pendiente.

**User Goal 9: Personal de tienda desea gestionar el inventario y escanear productos**

*Happy Path*

El recorrido propuesto representa la consulta de un producto mediante escaneo y la gestión de sus movimientos de inventario (ver Figura 119).

<a id="figura-119"></a>

**Figura 119**

*User flow de control de inventario y escaneo de productos*

![User flow de control de inventario y escaneo de productos.](assets/cap3/userflow/09_inventario.png)

*Unhappy Paths*

Como alternativas, se consideran un código ilegible y un producto que no figure en el catálogo.

**User Goal 10: Administrador u operador desea supervisar la producción en taller, alertas y reportes**

*Happy Path*

El recorrido propuesto reúne la supervisión de órdenes de producción y la consulta de reportes (ver Figura 120).

<a id="figura-120"></a>

**Figura 120**

*User flow de supervisión de producción, alertas y reportes*

![User flow de supervisión de producción, alertas y reportes.](assets/cap3/userflow/10_produccion_alertas_y_reportes.png)

*Unhappy Paths*

Como alternativa, se contempla una demora en producción que requiera revisar la orden y tomar medidas.

#### 3.1.4.5 Mobile Applications Prototyping

##### Landing Page Prototyping:

La captura del video del prototipo de la Landing Page se muestra en la Figura 121.

<a id="figura-121"></a>

**Figura 121**

*Captura del video del prototipo de la Landing Page*

![Captura de video - prototipado.png](assets/cap3/prototyping/Captura%20de%20video%20-%20prototipado.png)

Enlace:

https://upcedupe-my.sharepoint.com/:v:/g/personal/u20241d317_upc_edu_pe/IQAKxGCxZTVuSLOdpO75JvDhATmlGtw5gxUwVA8Y_6RYOno?e=scNfBH&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D
