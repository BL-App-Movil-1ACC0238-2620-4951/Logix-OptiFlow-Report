<div style="break-before: page; page-break-before: always;"></div>

# Capítulo IV: Product Implementation & Validation

## 4. Product Implementation & Validation

Este capítulo presenta la configuración de trabajo, los incrementos de implementación y la validación de OptiFlow. El Sprint 1 conserva las evidencias de la aplicación Android y de la primera integración de búsqueda y reserva. El Sprint 2 documenta los avances de AV2: API REST versionada `/api/v1`, seguridad, ubicación de ópticas, ajustes de la Landing Page y publicación del cliente Flutter.

Cada evidencia identifica la versión del producto y el entorno de ejecución.

**Recorrido del capítulo:** [configuración](#41-software-configuration-management), [Sprint 1](#421-sprint-1), [Sprint 2](#422-sprint-2) y [validación](#43-validation-interviews).

<div style="break-before: page; page-break-before: always;"></div>

### 4.1. Software Configuration Management

#### 4.1.1. Software Development Environment Configuration

Esta sección describe las herramientas del entorno de trabajo y su función en el diseño, desarrollo, documentación y validación de OptiFlow.

##### Figma


El logo de Figma se presenta en la Figura 122.

<a id="figura-122"></a>

**Figura 122**

*Logo de Figma*

![Logo de Figma](assets/cap4/ExternalAppsForDesign/figma%20lockup.png)


Se utiliza para definir el diseño de la Landing Page y de la aplicación móvil: wireframes, mock-ups y prototipo interactivo con la simulación de navegación entre pantallas (Figma, s. f.).

Ruta de referencia: https://www.figma.com

##### Android Studio


El logo de Android Studio se observa en la Figura 123.

<a id="figura-123"></a>

**Figura 123**

*Logo de Android Studio*

![android-studio-logo.png](assets/cap4/ExternalAppsForDesign/android-studio-logo.png)


En el Sprint 1 se utilizó como entorno de desarrollo integrado (IDE) del cliente Android/Kotlin. Además, se emplean el Android SDK, Gradle para la gestión de dependencias y la compilación, el Android Emulator para pruebas durante el desarrollo y un dispositivo físico con depuración USB para validar el funcionamiento real de la aplicación. Ese cliente se desarrolla en Kotlin, cuya adopción en proyectos Android resulta costo-efectiva frente a Java sin afectar la calidad percibida por los usuarios (Coppola et al., 2025), y su interfaz se construye con Jetpack Compose (Google, s. f.-g). El proyecto fija una versión mínima del SDK (API 26), porque la evolución de la API de Android genera problemas de compatibilidad que deben controlarse durante el desarrollo (Mahmud et al., 2024).

Ruta de descarga: https://developer.android.com/studio

##### Docker


El logo de Docker se muestra en la Figura 124.

<a id="figura-124"></a>

**Figura 124**

*Logo de Docker*

![docker logo.png](assets/cap4/ExternalAppsForDesign/docker%20logo.png)


Se utiliza para empaquetar el backend (Web Services) en una imagen construida a partir de un `Dockerfile` de dos etapas, de modo que el despliegue sea reproducible y no dependa de la configuración de cada equipo (Docker, s. f.).

Ruta de descarga: https://www.docker.com/products/docker-desktop

##### Structurizr


El logo de Structurizr se presenta en la Figura 125.

<a id="figura-125"></a>

**Figura 125**

*Logo de Structurizr*

![structurizr logo.png](assets/cap4/ExternalAppsForDesign/structurizr%20logo.png)


Se utiliza para elaborar los diagramas de arquitectura de software del Modelo C4 (Context, Container, Component y Deployment).

Ruta de referencia: https://structurizr.com

##### Miro


El logo de Miro se observa en la Figura 126.

<a id="figura-126"></a>

**Figura 126**

*Logo de Miro*

![miro logo.png](assets/cap4/ExternalAppsForDesign/miro%20logo.png)


Se utiliza como pizarra colaborativa para las sesiones de EventStorming: Big Picture, Candidate Context Discovery y modelado de Domain Message Flows.

Ruta de referencia: https://miro.com

##### Flutter y Dart

El cliente multiplataforma está en [Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter). Para TB2 se toma `develop` en la revisión [231e941](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/231e941c4936a82e6d0024809948073fd75d549e) (29/11/2026), que define la versión `1.1.0+2` y exige Dart `>=3.5.0 <4.0.0`. Usa `go_router` para las rutas, `get_it` para la inyección de dependencias, `http` para las solicitudes, `flutter_secure_storage` y `shared_preferences` para la sesión y las preferencias, `sqflite` para la caché sin conexión, `flutter_map` y `geolocator` para el mapa de ópticas, `mobile_scanner` para el escáner, `firebase_messaging` para las notificaciones, y `camera` con `google_mlkit_face_detection` para el probador virtual. La revisión `0344413` de AV2 se conserva en las evidencias del Sprint 2. Las dependencias se declaran en `pubspec.yaml`. La internacionalización se incorporó mediante el [PR #18](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/pull/18), con catálogos ARB, generación de localizaciones y selector persistente de inglés y español latinoamericano.

La configuración y los comandos de Flutter se documentan por separado de Gradle y Android Studio, utilizados por el cliente Kotlin del Sprint 1. Las herramientas se obtienen de la [instalación de Flutter](https://docs.flutter.dev/install) (Flutter, s. f.-a) y se comprueban con `flutter --version` y `flutter doctor`; la [referencia de la CLI](https://docs.flutter.dev/reference/flutter-cli) (Flutter, s. f.-b) describe los comandos de análisis, pruebas y construcción. **Versión de Flutter empleada para el APK de AV2:** Flutter 3.47.9, canal `stable` (revisión `c197ca5199`), con Dart 3.13.7. Es la misma revisión registrada en el archivo `.metadata` del repositorio Flutter.

##### Desarrollo y pruebas de servicios

El backend utiliza Java 21 y Maven. El JDK compila y ejecuta los servicios; Maven resuelve dependencias, compila, ejecuta pruebas y empaqueta el JAR. Las versiones del proyecto se encuentran en `pom.xml` y `Dockerfile`. Referencias: [Java](https://dev.java/learn/) y [Maven](https://maven.apache.org/) (Apache Software Foundation, s. f.).

PostgreSQL es la base compartida del entorno desplegado. Flyway aplica las migraciones y JPA valida su correspondencia con las entidades. H2 se utiliza en el perfil local de esta revisión; una ejecución con H2 no sustituye la verificación de migraciones en PostgreSQL. Referencias: [PostgreSQL](https://www.postgresql.org/docs/) (PostgreSQL Global Development Group, s. f.) y [Flyway](https://documentation.red-gate.com/fd) (Redgate, s. f.).

Las pruebas del backend emplean JUnit, Spring Boot Test y MockMvc para reglas y solicitudes HTTP; Cucumber relaciona escenarios Gherkin (Cucumber, s. f.) con Steps en Java. Swagger UI permite consultar e interactuar con la especificación generada por springdoc. Referencias: [JUnit](https://junit.org/junit5/docs/current/user-guide/) (JUnit Team, s. f.), [Spring Boot Testing](https://docs.spring.io/spring-boot/reference/testing/index.html) (Spring, s. f.), [Cucumber](https://cucumber.io/docs/) y [springdoc](https://springdoc.org/) (springdoc, s. f.).

##### Colaboración y publicación

Git y GitHub registran código, documentación, ramas y Pull Requests. El Board organiza las historias y tareas de cada Sprint. GitHub Actions publica la Landing en GitHub Pages. Render aloja los servicios y Firebase App Distribution conserva la distribución Android del primer incremento. Estas herramientas cumplen funciones distintas de seguimiento, automatización, ejecución y entrega. Referencias: [Git](https://git-scm.com/), [GitHub](https://github.com/), [GitHub Pages](https://docs.github.com/en/pages), [Render](https://render.com/docs) y [Firebase App Distribution](https://firebase.google.com/docs/app-distribution).

#### 4.1.2. Source Code Management

El equipo utiliza **Git** para el control de versiones y **GitHub** para alojar los repositorios y colaborar sobre el código y la documentación (GitHub, s. f.). Los productos se agrupan en la organización [BL-App-Movil-1ACC0238-2620-4951](https://github.com/BL-App-Movil-1ACC0238-2620-4951). Los historiales de commits permiten relacionar los cambios registrados con sus autores y fechas.

##### Repositorios del proyecto


Los repositorios del proyecto se detallan en la Tabla 109.

<a id="tabla-109"></a>

**Tabla 109**

*Repositorios del proyecto*


| Producto | Repositorio |
|---|---|
| Informe del proyecto | [Logix-OptiFlow-Report](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Report) |
| Landing Page | [Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) |
| Web Services | [Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) |
| Aplicación Android (Kotlin) | [Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) |
| Aplicación Flutter (multiplataforma) | [Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) |

El informe utiliza ramas por alcance y Pull Requests hacia `develop`. La revisión del Sprint 2 identifica también los repositorios que publican directamente en `main`, como Flutter y la Landing Page, sin atribuirles un flujo de integración que no consta en el historial.

##### Flujo de trabajo con GitFlow

Se establece **GitFlow** (Driessen, 2010) como convención para organizar el desarrollo en ramas con responsabilidades definidas. La Tabla 110 describe la política de integración; los historiales de cada producto muestran qué ramas se utilizaron en cada Sprint.


Las ramas del flujo de trabajo GitFlow se presentan en la Tabla 110.

<a id="tabla-110"></a>

**Tabla 110**

*Ramas del flujo de trabajo GitFlow*


| Rama | Propósito | Convención de nombre |
|---|---|---|
| `main` | Contiene las versiones estables y publicadas del producto. | `main` |
| `develop` | Rama de integración donde se reúnen las funcionalidades terminadas. | `develop` |
| `feature/*` | Desarrollo de cada funcionalidad o User Story en su propia rama. | `feature/<descripcion-en-ingles>`, por ejemplo `feature/login-screen` |
| `release/*` | Preparación de una nueva versión antes de publicarla. | `release/<version>`, por ejemplo `release/1.0.0` |
| `hotfix/*` | Corrección urgente de errores detectados en `main`. | `hotfix/<descripcion-en-ingles>`, por ejemplo `hotfix/fix-token-validation` |

La política de trabajo establece Pull Requests hacia `develop` para integrar funcionalidades, con revisión de otro integrante antes de incorporarlas. Flutter y la Landing Page mantienen sus historiales publicados en `main`.

Los mensajes siguen [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) (Conventional Commits, s. f.): `type(scope): description`, con alcance opcional. Se usan `feat` para funcionalidades, `fix` para correcciones, `test` para pruebas, `docs` para documentación, `refactor` para reorganización y `ci` para automatización. Por ejemplo, `test(auth): verify patient access restrictions`. El cuerpo puede explicar en español lo que cambia. Un cambio incompatible se señala con `!` o con un pie `BREAKING CHANGE:`. Los mensajes históricos se conservan tal como fueron publicados.

Las entregas adoptan [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html) (Preston-Werner, s. f.), con formato `MAJOR.MINOR.PATCH`: una corrección compatible incrementa PATCH; una funcionalidad compatible, MINOR; y un cambio incompatible en una API estable, MAJOR. Las ramas de preparación siguen `release/<version>` y la publicación puede identificarse con una etiqueta `v<version>`, asociada con su commit. El cambio de rutas a `/api/v1` debe comunicarse a los clientes aunque el backend todavía declare `0.1.0` en Maven. La versión del artefacto se registra junto con su commit y enlace de distribución.

#### 4.1.3. Source Code Style Guide & Conventions

Las guías de estilo buscan mantener el código legible y consistente entre los integrantes, lo que favorece la mantenibilidad, una de las características de calidad del producto de software (International Organization for Standardization, 2023). Los identificadores de clases, funciones, variables, archivos y ramas se definen en **inglés**. La documentación y la explicación del cuerpo de los commits pueden redactarse en español para describir con claridad el propósito del cambio.

##### Guías de estilo por lenguaje


Las guías de estilo por lenguaje se resumen en la Tabla 111.

<a id="tabla-111"></a>

**Tabla 111**

*Guías de estilo por lenguaje*


| Lenguaje | Producto | Guía adoptada |
|---|---|---|
| Dart | Cliente Flutter | [Effective Dart: Style](https://dart.dev/effective-dart/style) (Dart, s. f.) |
| Kotlin | Aplicación Android | [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html) (JetBrains, s. f.) |
| Java | Web Services | [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) |
| HTML, CSS y JavaScript | Landing Page | [Google HTML/CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html) |
| Gherkin | Archivos `.feature` de pruebas de aceptación | [Gherkin Conventions for Readable Specifications](https://specflow.org/gherkin/gherkin-conventions-for-readablespecifications/) |

##### Convenciones de nomenclatura


Las convenciones de nomenclatura se detallan en la Tabla 112.

<a id="tabla-112"></a>

**Tabla 112**

*Convenciones de nomenclatura*


| Elemento | Convención | Ejemplo |
|---|---|---|
| Clases, interfaces y enumeraciones | `PascalCase` | `AppointmentRepository` |
| Funciones, métodos y variables | `camelCase` | `getUpcomingAppointments` |
| Constantes | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Paquetes | minúsculas, sin guiones bajos | `com.optiflow.booking` |
| Archivos CSS y de la Landing Page | `kebab-case` | `main-header.css` |
| Archivos `.feature` | `snake_case` o `kebab-case` en inglés | `book-appointment.feature` |
| Rutas de la API REST | sustantivos en plural, `kebab-case`, con el prefijo `/api/v1` | `/api/v1/work-orders/{id}/status` |

Las rutas de la API REST identifican recursos y no contienen verbos. Las operaciones usan `GET` para consultar, `POST` para crear, `PUT` para reemplazar y `PATCH` para actualizar parcialmente; los cambios de estado se registran con `PATCH .../status` y los filtros se envían como parámetros de consulta (por ejemplo, `minRating` en `GET /api/v1/optical-stores`), y no forman parte de la ruta. Las respuestas usan los códigos `200`, `201` con el encabezado `Location`, `204`, `400`, `401`, `403`, `404` y `409`, y los errores se devuelven con la estructura `ApiError`. Los reportes se descargan en CSV desde la misma ruta enviando `Accept: text/csv`, y el inicio de sesión se realiza con `POST /api/v1/auth/tokens`, porque crea un token de acceso.

En Flutter se emplean archivos en `snake_case`, clases en `UpperCamelCase` y miembros en `lowerCamelCase`. Cada contexto separa dominio, casos de uso, APIs, repositorios y presentación. Las vistas usan los ViewModels y los componentes compartidos; las solicitudes protegidas se realizan a través del cliente HTTP con Bearer. Los textos se gestionan mediante ARB en la rama de idiomas. El análisis se ejecuta con `flutter analyze` y la regresión con `flutter test`.

##### Organización del código

El backend se organiza en Domain, Application, Interface e Infrastructure por contexto, como se describe en el capítulo II. Los clientes móviles conservan su propia estructura: Kotlin para el primer incremento y `lib/models`, `lib/data`, `lib/state`, `lib/screens` y `lib/widgets` en Flutter.

#### 4.1.4. Software Deployment Configuration

La Landing Page se publica en **GitHub Pages**, los Web Services se despliegan en **Render** mediante Docker (Render, s. f.) y la aplicación móvil se distribuye a través de **Firebase App Distribution** (Google, s. f.-e). Además, el backend se integra con la Pasarela de Pagos y con **Firebase Cloud Messaging** (Google, s. f.-f), y la aplicación móvil con **OpenStreetMap** mediante osmdroid (OpenStreetMap Foundation, s. f.; osmdroid, s. f.), la base de datos local Room (Google, s. f.-i), la cámara mediante CameraX (Google, s. f.-b) y ML Kit (Google, s. f.-h), que lee los códigos de barras y detecta el rostro en el propio dispositivo. A continuación se describe la configuración de cada producto; la evidencia de cada despliegue se presenta en las secciones 4.2.1.8 (Sprint 1) y 4.2.2.8 (Sprint 2). La aplicación Flutter de AV2 se encuentra en desarrollo y su configuración se describe por separado.

##### Landing Page

La revisión `ef1c032` contiene ajustes de accesibilidad, estilos y el workflow de publicación. La configuración de GitHub Pages se revisa en el repositorio [Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page). La URL registrada es [Landing Page de OptiFlow](https://bl-app-movil-1acc0238-2620-4951.github.io/Logix-OptiFlow-landing-page/). La ejecución de Pages del commit `ef1c032` y la página pública se comprobaron el 08/11/2026; las capturas están en 4.2.2.8. La correspondencia del APK enlazado con la versión Flutter sigue por verificar.

Para reproducir la publicación de la Landing:

1. Revisar el commit de `main` y los archivos estáticos de la raíz.
2. Seleccionar GitHub Actions como origen de Pages y conservar el workflow `.github/workflows/static.yml`, que prepara Pages, carga el artefacto y ejecuta el despliegue.
3. Revisar la ejecución y su entorno `github-pages`; abrir la URL publicada en escritorio y móvil.
4. Comprobar los enlaces y la descarga del APK de la entrega. El resultado observado se registra en 4.2.2.8.

##### Web Services

El backend se construye con Maven y Java 21 y se empaqueta mediante el `Dockerfile`. El perfil `postgres` obtiene la conexión de `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD`; Flyway aplica las migraciones y JPA valida el esquema. Los valores de credenciales se configuran en el entorno y no se incluyen en las evidencias.

1. Se parte de la rama `develop` del repositorio de los Web Services; Render vuelve a desplegar el servicio cada vez que esta rama se actualiza.
2. Render construye la imagen con el `Dockerfile` del repositorio: compila el proyecto con Maven y ejecuta el JAR generado sobre Java 21.
3. El servicio se conecta a una base de datos PostgreSQL 16 administrada por Render. Las credenciales se registran como variables de entorno (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD`) y no se incluyen en el repositorio.
4. La clave de firma de los tokens de sesión se registra como `JWT_SECRET`; los tokens expiran a las 24 horas (`PT24H` en `application.yml`).
5. Las credenciales de los servicios externos también se registran como variables de entorno: el token de acceso de prueba de Mercado Pago Checkout Pro (`MERCADOPAGO_ACCESS_TOKEN`; Mercado Pago, s. f.), la clave secreta con la que se valida la firma de sus notificaciones (`MERCADOPAGO_WEBHOOK_SECRET`) y la cuenta de servicio de Firebase (`FIREBASE_CREDENTIALS`) que el backend usa para enviar notificaciones con Firebase Cloud Messaging.
6. En el panel de desarrolladores de Mercado Pago se registra como URL de notificaciones la ruta pública `https://logix-optiflow-back-end.onrender.com/api/v1/payment-notifications`. Las URL de retorno de cada preferencia de pago usan el deep link `optiflow://payment-result`, que devuelve al paciente a la aplicación.
7. Se verifica el despliegue en la documentación OpenAPI publicada con Swagger UI (SmartBear Software, s. f.): [https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html).

La revisión `71ed60c`, activa en Render desde el 11/11/2026, publica las rutas de negocio bajo `/api/v1`. El registro de pacientes y la creación de tokens son públicos; las operaciones protegidas requieren un token y verifican los roles autorizados para cada recurso. La documentación se genera en `/v3/api-docs` y se visualiza en `/swagger-ui/index.html`. El perfil local utiliza H2 para el desarrollo; las capturas de servicios de 4.2.2 se tomaron sobre Render.

El código revisado contiene las migraciones V1 a V9 y 27 tablas en una base PostgreSQL compartida. V6 incorpora inventario, V7 registra dispositivos para notificaciones y V9 amplía el pago de ventas. Los adaptadores de pagos y mensajería push tienen pruebas automatizadas; su ejecución con proveedores reales requiere la configuración del entorno. Render aplica las migraciones con Flyway al iniciar el servicio sobre PostgreSQL.

##### Aplicación móvil (Kotlin)

1. Se parte de la rama `develop` del repositorio de la aplicación móvil.
2. Se configuran los servicios que usa la aplicación: el archivo `app/google-services.json` del proyecto de Firebase para recibir notificaciones de Firebase Cloud Messaging. El mapa (OpenStreetMap con osmdroid), el escáner y el probador virtual (ML Kit en el dispositivo) no requieren claves. La URL del backend de cada variante puede cambiarse en `local.properties` (`api.base.url.local` y `api.base.url.prod`), que no se incluye en el repositorio. El `AndroidManifest.xml` declara un `intent-filter` para el deep link `optiflow://payment-result`, que abre la pantalla del resultado del pago al volver de Mercado Pago Checkout Pro.
3. La firma del release usa un keystore propio del equipo que no se incluye en el repositorio: `local.properties` indica en `release.signing.properties` la ruta del archivo con el keystore, el alias y las contraseñas. Si ese archivo no existe, el release se genera sin firmar.
4. Se genera el APK de la variante `prodRelease`, que consume los Web Services desplegados en Render, con `./gradlew assembleProdRelease` o desde **Build Variants** en Android Studio. El APK queda en `app/build/outputs/apk/prod/release/app-prod-release.apk`.
5. El APK se carga en **Firebase App Distribution** dentro del proyecto `optiflow-d5022` y la versión se distribuye al grupo `optiflow-testers`, formado por los integrantes del equipo.
6. Los evaluadores reciben la invitación por correo o se unen al grupo mediante el vínculo de invitación [https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8), e instalan la aplicación en sus dispositivos Android. Cada versión nueva aumenta `versionCode` en `app/build.gradle.kts` para instalarse sobre la anterior.

##### Aplicación Flutter

El cliente Flutter usa por defecto `https://logix-optiflow-back-end.onrender.com/api/v1/`. Para otro servidor se compila con `--dart-define=API_BASE_URL=...`; `ApiClient` agrega `/api/v1/` cuando la dirección no lo incluye, de modo que todas las rutas quedan versionadas. Las solicitudes protegidas llevan el encabezado `Authorization: Bearer <token>`, y el inicio de sesión descarta el token de una cuenta anterior. La versión release se firma con el archivo `android/key.properties`, que no se sube al repositorio, y se construye con:

```powershell
flutter build apk --release --dart-define=API_BASE_URL=https://logix-optiflow-back-end.onrender.com/api/v1/
```

Antes de generar el APK se ejecutan `flutter gen-l10n`, `flutter analyze` y `flutter test`. El recorrido de acceso, búsqueda y reserva se comprueba en un dispositivo antes de distribuir la versión. La alineación del cliente con los Web Services se detalla en el [Anexo L](Anexos.md#anexo-l-alineación-del-cliente-flutter-con-los-web-services).

##### Deployment Diagram

El Deployment Diagram muestra los nodos de publicación y ejecución de OptiFlow: GitHub Pages para la Landing Page, Render para el backend y su base de datos PostgreSQL, Firebase App Distribution para distribuir la aplicación a los dispositivos Android, y los servicios externos con los que se integran el backend (Pasarela de Pagos y Firebase Cloud Messaging) y la aplicación móvil (OpenStreetMap). Es el mismo diagrama de la sección 2.5.3.3. La evidencia de los entornos utilizados se presenta en la sección 4.2.1.8 (ver Figura 127).


<a id="figura-127"></a>

**Figura 127**

*Deployment Diagram de OptiFlow*

![Deployment Diagram](assets/cap2/C4/deployment.svg)


<a id="42-landing-page--mobile-application-implementation"></a>

<div style="break-before: page; page-break-before: always;"></div>

## 4.2. Landing Page, Services & Applications Implementation
### 4.2.1. Sprint 1
Durante el Sprint 1, el equipo inició la implementación de OptiFlow con dos prioridades: publicar la Landing Page y desarrollar el flujo del paciente para buscar ópticas y reservar una cita de atención optométrica. Este incremento establece una primera integración entre la aplicación móvil y los Web Services, cuyo comportamiento se documenta mediante evidencias de desarrollo, pruebas y ejecución.

Siguiendo el marco de trabajo Scrum (Schwaber & Sutherland, 2020), el trabajo del Sprint se organiza mediante reuniones virtuales realizadas a través de Discord, seguimiento de actividades mediante el Sprint Backlog y control de versiones a través de los repositorios de GitHub de la organización del equipo.

El alcance funcional comprometido en el Sprint 1 se concentra en las User Stories US05 y US06.
#### 4.2.1.1. Sprint Planning 1
El Sprint Planning 1 tuvo como finalidad establecer el objetivo de la primera iteración, seleccionar las User Stories que contribuyen directamente a dicho objetivo, determinar la capacidad inicial del equipo y distribuir las principales responsabilidades de implementación.

La reunión se realizó de manera virtual mediante Discord y fue preparada por Celis Berrospi, Eslander. Debido a que Sprint 1 representa la primera iteración de implementación de la solución, no existe un Sprint anterior sobre el cual realizar un Sprint Review o Sprint Retrospective formal (ver Tabla 113).


<a id="tabla-113"></a>

**Tabla 113**

*Sprint Planning 1*


<table>
<tbody>
<tr><th>Sprint #</th><td>Sprint 1</td></tr>
<tr><th colspan="2">Sprint Planning Background</th></tr>
<tr><th>Date</th><td>2026-09-28</td></tr>
<tr><th>Time</th><td>07:00 PM</td></tr>
<tr><th>Location</th><td>Discord</td></tr>
<tr><th>Prepared By</th><td>Celis Berrospi, Eslander</td></tr>
<tr><th>Attendees (to planning meeting)</th><td>Atoche Gonzales, Nicolas Fernando / Becerra Ttito, Felix Orlando / Celis Berrospi, Eslander / Morocho Pinedo, Mariana / Quispe Llacsahuanga, César Augusto</td></tr>
<tr><th>Sprint 0 Review Summary</th><td>No aplica, debido a que Sprint 1 corresponde a la primera iteración de implementación de OptiFlow. Antes del inicio de este Sprint, el equipo desarrolló las actividades de investigación, análisis de los segmentos objetivo, especificación de requisitos, Domain-Driven Design, arquitectura de software y diseño UX/UI que sirven como base para la implementación del producto.</td></tr>
<tr><th>Sprint 0 Retrospective Summary</th><td>No se realizó una retrospectiva formal debido a que no existió un Sprint de implementación anterior. Sin embargo, a partir del trabajo realizado durante las etapas previas, el equipo identificó la necesidad de distribuir claramente las responsabilidades, dividir el trabajo en tareas de corta duración, mantener una comunicación constante mediante Discord y conservar la trazabilidad del desarrollo mediante GitHub.</td></tr>
<tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
<tr><th>Sprint 1 Goal</th><td>Nuestro enfoque consiste en ofrecer a los pacientes una primera experiencia integrada para encontrar ópticas y programar una atención optométrica, junto con una Landing Page que comunique la propuesta de valor de OptiFlow. Consideramos que este incremento facilitará la consulta de establecimientos y la organización de citas. El cumplimiento se verificará cuando un paciente pueda consultar ópticas, seleccionar un horario disponible y obtener la confirmación de su reserva desde la aplicación móvil; cuando el servicio rechace una segunda reserva del mismo horario; y cuando las secciones y la navegación de la Landing Page puedan demostrarse en escritorio y móvil.</td></tr>
<tr><th>Sprint 1 Velocity</th><td>13 Story Points de capacidad planificada, según el registro inicial del equipo.</td></tr>
<tr><th>Sum of Story Points</th><td>13 Story Points: US05 (5) y US06 (8), según el Product Backlog del Capítulo II.</td></tr>
</tbody>
</table>

El alcance estimado en Story Points corresponde a US05 y US06. Las actividades de la Landing Page se incluyen como tareas adicionales. El registro e inicio de sesión del paciente permiten ejecutar la reserva; se documentan como soporte a este flujo y se distinguen de US01, cuyo actor en el Product Backlog es el personal de la óptica.

#### 4.2.1.2. Aspect Leaders and Collaborators
Para organizar las responsabilidades del Sprint se establece una Leadership-and-Collaboration Matrix (LACX). La matriz identifica al integrante responsable de liderar cada aspecto y a los integrantes que participan como colaboradores.

Los principales aspectos considerados durante Sprint 1 son la implementación del Landing Page, la experiencia móvil de búsqueda de ópticas, el flujo móvil de reserva de citas, los servicios asociados a Search & Booking y la integración y coordinación general del Sprint (ver Tabla 114).


<a id="tabla-114"></a>

**Tabla 114**

*Aspect leaders y colaboradores del Sprint 1*


| Team Member (Last Name, First Name) | GitHub Username | Landing Page<br>Leader (L) / Collaborator (C) | Optical Store Search<br>Leader (L) / Collaborator (C) | Appointment Booking<br>Leader (L) / Collaborator (C) | Search & Booking Services<br>Leader (L) / Collaborator (C) | Integration & Sprint Coordination<br>Leader (L) / Collaborator (C) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Atoche Gonzales, Nicolas Fernando | `THECOMAX` | C | **L** | C | C | C |
| Becerra Ttito, Felix Orlando | `Felixb14` | C | C | C | **L** | C |
| Celis Berrospi, Eslander | `Eslander-Celis` | C | C | C | C | **L** |
| Morocho Pinedo, Mariana | `Patto04` | C | C | **L** | C | C |
| Quispe Llacsahuanga, César Augusto | `user20-bit` | **L** | C | C | C | C |

**L:** Leader  
**C:** Collaborator

Cada aspecto cuenta con un líder y colaboradores. La matriz expresa la distribución de responsabilidades del Sprint; las contribuciones de implementación se presentan mediante los commits de la sección 4.2.1.4.

#### 4.2.1.3. Sprint Backlog 1

El Sprint Backlog reúne las tareas de búsqueda de ópticas y reserva de citas correspondientes a US05 y US06, junto con las actividades adicionales de la Landing Page. La tabla conserva las estimaciones y responsabilidades del registro de planificación. Las 13 tareas se encuentran en estado Done, ya que la Landing Page está publicada y la búsqueda de ópticas y la reserva de citas funcionan en la aplicación móvil y en los Web Services, como se evidencia en las secciones 4.2.1.6 a 4.2.1.8.

**Board del Sprint:** [Tablero del Sprint 1 en GitHub](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Report/blob/develop/assets/cap4/sprint1/sprint-board.md) · [Vista del tablero local](assets/cap4/sprint1/sprint-board.html). El tablero adjunto se elaboró para esta revisión a partir de las tareas del informe y sus evidencias (ver Figura 128).


<a id="figura-128"></a>

**Figura 128**

*Tablero de revisión del Sprint 1*

![Tablero de revisión del Sprint 1](assets/cap4/sprint1/sprint-board.png)


El Sprint Backlog 1 se presenta en la Tabla 115.

<a id="tabla-115"></a>

**Tabla 115**

*Sprint Backlog 1*


<table>
<thead>
<tr><th>Sprint #</th><th colspan="7">Sprint 1</th></tr>
<tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
<tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation<br>(Hours)</th><th>Assigned To</th><th>Status<br>(To-do / In-Process / To-Review / Done)</th></tr>
</thead>
<tbody>
<tr><td rowspan="5">—</td><td rowspan="5">Actividad adicional: Landing Page</td><td>T01</td><td>Create initial project structure</td><td>Crear la estructura inicial del proyecto del Landing Page y organizar los archivos necesarios para iniciar su implementación.</td><td>4</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>T02</td><td>Implement base styles</td><td>Implementar los estilos base y la identidad visual inicial del Landing Page de acuerdo con los lineamientos definidos para OptiFlow.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>T03</td><td>Configure Three.js environment</td><td>Configurar Three.js y los recursos necesarios para los elementos visuales e interactivos del Landing Page.</td><td>4</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>T04</td><td>Implement Landing Page sections</td><td>Implementar las principales secciones informativas del Landing Page, incluyendo la presentación de OptiFlow, propuesta de valor y principales características.</td><td>8</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>T05</td><td>Implement responsive navigation</td><td>Implementar la navegación del Landing Page y adaptar su visualización para dispositivos móviles y equipos de escritorio.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td rowspan="4">US05</td><td rowspan="4">Búsqueda de ópticas y disponibilidad de atención</td><td>T06</td><td>Implement optical store search screen</td><td>Implementar la interfaz móvil que permita al paciente iniciar la búsqueda de ópticas disponibles.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>Done</td></tr>
<tr><td>T07</td><td>Implement optical store results</td><td>Implementar la visualización de los establecimientos disponibles, incluyendo sucursales, direcciones y horarios de atención.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>Done</td></tr>
<tr><td>T08</td><td>Implement optical store search service</td><td>Implementar las operaciones del servicio RESTful necesarias para consultar ópticas y su disponibilidad.</td><td>8</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>T09</td><td>Integrate optical store search</td><td>Integrar la aplicación móvil con el servicio de búsqueda de ópticas y gestionar los estados de carga, resultados y ausencia de establecimientos.</td><td>6</td><td>Celis Berrospi, Eslander</td><td>Done</td></tr>
<tr><td rowspan="4">US06</td><td rowspan="4">Reserva de cita para atención optométrica</td><td>T10</td><td>Implement appointment selection screen</td><td>Implementar la interfaz para seleccionar sucursal, fecha y horario disponible para una cita optométrica.</td><td>6</td><td>Morocho Pinedo, Mariana</td><td>Done</td></tr>
<tr><td>T11</td><td>Implement appointment booking service</td><td>Implementar el servicio RESTful encargado de registrar las reservas de citas realizadas por los pacientes.</td><td>8</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>T12</td><td>Implement availability validation</td><td>Implementar la validación de disponibilidad del horario antes de confirmar una reserva.</td><td>4</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>T13</td><td>Integrate appointment confirmation</td><td>Integrar el flujo móvil de reserva con el servicio correspondiente y mostrar al paciente el resultado de la operación.</td><td>6</td><td>Celis Berrospi, Eslander</td><td>Done</td></tr>
</tbody>
</table>

#### 4.2.1.4. Development Evidence for Sprint Review

Durante el Sprint 1 se registraron avances en los tres productos principales de OptiFlow. La Landing Page incorpora secciones informativas, ajustes visuales, navegación y validaciones del formulario. El backend incluye operaciones de búsqueda de ópticas, disponibilidad y reserva de citas, además de validaciones de entrada y manejo de errores. La aplicación móvil incorpora el cliente de comunicación con el backend, el registro e inicio de sesión del paciente, la consulta de establecimientos y la selección de horarios para realizar reservas.

La siguiente tabla presenta commits representativos del alcance documentado, obtenidos de los historiales de las clonaciones locales revisadas el 2026-10-07 (ver Tabla 116).


<a id="tabla-116"></a>

**Tabla 116**

*Commits de desarrollo del Sprint 1*


| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [52a57c6](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/52a57c6) | `feat: add initial project structure, base styles, and Three.js setup` | Descripción en español: Crea la estructura inicial, los estilos base y la configuración de Three.js. | 03/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [8091504](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/8091504) | `Refresh landing page visuals and intro animation` | Descripción en español: Actualiza la apariencia de la Landing Page y la animación introductoria. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [8bf76ec](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/8bf76ec) | `fix: set footer` | Descripción en español: Ajusta el pie de página. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [e5f8254](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/e5f8254) | `style: fix plans and avatars` | Descripción en español: Ajusta la presentación de planes y avatares. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [5a9ff47](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/5a9ff47) | `fix: update navbar` | Descripción en español: Actualiza la barra de navegación. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [774f144](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/774f144) | `style: fix benefits section` | Descripción en español: Ajusta los estilos de beneficios. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [52716d7](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/52716d7) | `feat: highlight active navigation section and fix mobile menu state` | Descripción en español: Resalta la sección activa y corrige el estado del menú móvil. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [1cd0a27](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/1cd0a27) | `feat: add demo form guidance and inline validation` | Descripción en español: Añade instrucciones y validaciones al formulario de demostración. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [4c779f9](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/4c779f9) | `feat: improve active navigation style and smooth scroll tracking` | Descripción en español: Mejora el estilo de navegación activa y el seguimiento del desplazamiento. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [543aaf2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/543aaf2) | `Add OptiFlow booking backend` | Descripción en español: Incorpora el backend de búsqueda y reserva de OptiFlow y sus pruebas iniciales. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [2f3f43f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/2f3f43f) | `Add local/postgres Spring profiles` | Descripción en español: Añade perfiles de configuración local y PostgreSQL y modifica la configuración de pruebas. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [ac63183](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/ac63183) | `fix: reject invalid characters in patient phone numbers` | Descripción en español: Rechaza caracteres inválidos en teléfonos e incorpora pruebas de validación. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [25c3003](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/25c3003) | `feat: standardize malformed request error responses` | Descripción en español: Unifica respuestas a solicitudes mal formadas e incorpora pruebas de errores. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [067fd5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/067fd5d) | `chore(mobile): configure api base url for local and production` | Descripción en español: Configura las URL del backend para los entornos local y de producción. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [27fef3d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/27fef3d) | `feat: add retrofit client with timeouts and logging` | Descripción en español: Añade el cliente Retrofit con tiempos de espera y registro de comunicaciones. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [484564d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/484564d) | `feat: Add remote booking and search API layer` | Descripción en español: Añade la capa de API remota para búsqueda y reserva. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [8f950a3](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/8f950a3) | `feat: load optical stores from backend` | Descripción en español: Carga los establecimientos ópticos desde el backend. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [3e6f97c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/3e6f97c) | `feat: register patient and login against api` | Descripción en español: Integra el registro y el inicio de sesión del paciente con la API. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [024cd92](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/024cd92) | `feat: fetch availability and book appointment` | Descripción en español: Consulta horarios disponibles y solicita reservas de citas. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [557a47c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/557a47c) | `feat: wire sprint 1 screens to search booking repository` | Descripción en español: Conecta las pantallas del Sprint 1 con los repositorios de búsqueda y reserva. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [a5f5062](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/a5f5062) | `feat: add store search filter by minimum rating` | Descripción en español: Añade un filtro de búsqueda por valoración mínima. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [e097ffd](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/e097ffd) | `feat: Redesign auth flow and fix store rating types` | Descripción en español: Rediseña el flujo de acceso y corrige los tipos de las valoraciones. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [f09d228](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/f09d228) | `feat: Add home dashboard and patient appointment flow` | Descripción en español: Añade la pantalla de inicio y el flujo de citas del paciente. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [861628c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/861628c) | `feat: Add notifications and backend setup docs` | Descripción en español: Añade notificaciones y documentación para configurar el backend. | 07/10/2026 |

**Nota:** los commits seleccionados no contienen un cuerpo adicional en Git. La columna Commit Message Body presenta una descripción explicativa en español, no una transcripción de un cuerpo original. Branch identifica la rama revisada que contiene el commit, no necesariamente su rama de creación.

**Repositorios:** [Landing Page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page), [Web Services](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) y [aplicación móvil](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile).

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

La verificación de Web Services comprende pruebas unitarias, de integración y de aceptación automatizadas bajo BDD, relacionadas con US05, US06 y el soporte al registro del paciente. La Tabla 117 presenta los commits de testing con la estructura del enunciado: repositorio, rama, identificador, mensaje, cuerpo explicativo y fecha.

<a id="tabla-117"></a>

**Tabla 117**

*Commits de la suite de pruebas*


| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [543aaf2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/543aaf2) | `Add OptiFlow booking backend` | Descripción en español: Incorpora el backend de búsqueda y reserva de OptiFlow y sus pruebas iniciales. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [2f3f43f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/2f3f43f) | `Add local/postgres Spring profiles` | Descripción en español: Añade perfiles de configuración local y PostgreSQL y modifica la configuración de pruebas. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [ac63183](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/ac63183) | `fix: reject invalid characters in patient phone numbers` | Descripción en español: Rechaza caracteres inválidos en teléfonos e incorpora pruebas de validación. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [25c3003](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/25c3003) | `feat: standardize malformed request error responses` | Descripción en español: Unifica respuestas a solicitudes mal formadas e incorpora pruebas de errores. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [706ada9](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/706ada927d4fd49807035e79d4313fbe463e9e54) | `test: add Gherkin acceptance suite for search and booking` | Descripción en español: Implementa cuatro escenarios Gherkin de US05 y US06, Steps con MockMvc y configuración de Cucumber y Surefire. | 07/10/2026 |

La columna Commit Message Body explica en español el alcance del cambio. Branch identifica la rama revisada que contiene el commit.

##### Relación complementaria de pruebas diseñadas

JUnit valida las reglas del dominio; Spring Boot Test y MockMvc comprueban las operaciones de la API; Cucumber ejecuta los escenarios Gherkin mediante Steps en Java. La Tabla 118 detalla las suites, sus clases y los comportamientos relacionados.


<a id="tabla-118"></a>

**Tabla 118**

*Escenarios de prueba del Sprint 1*


| Test Suite | Tipo | Clases y comportamientos relacionados | Relación con el Sprint |
|---|---|---|---|
| `AppointmentBookingRulesTest` | Unit Tests | `AppointmentAvailabilityService`, `AppointmentFactory`, `TimeSlot` y `Appointment`: confirmación de una cita disponible y rechazo de un horario reservado. | US06 |
| `SearchAndBookingApiTest` | Integration Tests | Consulta de ópticas y disponibilidad, reserva confirmada, rechazo de doble reserva, búsqueda sin resultados, credenciales inválidas y validación de teléfonos. | US05, US06 y soporte al paciente |
| `PhoneNumberTest` | Unit Tests | `PhoneNumber`: normalización de formatos admitidos y rechazo de caracteres, formatos y longitudes inválidos. | Soporte al registro |
| `ApiRequestErrorsTest` | Integration Tests | Respuestas HTTP 400 ante UUID inválidos, cuerpos vacíos, JSON mal formado, tipos incorrectos y campos obligatorios ausentes. | Soporte a los servicios |
| `SearchBookingAcceptanceTest` | Acceptance Tests / BDD | Cuatro escenarios de consulta de establecimientos y disponibilidad, búsqueda sin coincidencias, reserva exitosa y rechazo de un horario reservado por otro paciente. | US05 y US06 |

##### Resultados complementarios de ejecución

El 2026-10-07 a las 23:09:57 (America/Lima) se ejecutó `mvn test` sobre el backend con la suite BDD incorporada localmente. Maven finalizó con **BUILD SUCCESS: 53 tests, 0 failures, 0 errors y 0 skipped**. Las suites relacionadas con Search & Booking y soporte suman 38 ejecuciones, incluidos cuatro escenarios de aceptación. Las 15 ejecuciones restantes corresponden a Clinical & Commercial y Production & Tracking (ver Tabla 119).


<a id="tabla-119"></a>

**Tabla 119**

*Resultados de ejecución de la suite de pruebas*


| Test Suite | Tests | Failures | Errors | Skipped |
|---|---:|---:|---:|---:|
| `AppointmentBookingRulesTest` | 2 | 0 | 0 | 0 |
| `SearchAndBookingApiTest` | 4 | 0 | 0 | 0 |
| `PhoneNumberTest` | 20 | 0 | 0 | 0 |
| `ApiRequestErrorsTest` | 8 | 0 | 0 | 0 |
| `SearchBookingAcceptanceTest` | 4 | 0 | 0 | 0 |
| **Subtotal del alcance y soporte** | **38** | **0** | **0** | **0** |
| Clinical & Commercial y Production & Tracking | 15 | 0 | 0 | 0 |
| **Total ejecutado** | **53** | **0** | **0** | **0** |

Los casos parametrizados se contabilizan como ejecuciones individuales. La ejecución utilizó Java 25.0.3 con release 21 configurado en Maven. Las pruebas BDD emplean una base H2 independiente (`optiflow_bdd`), pacientes con correos únicos y horarios nuevos para los escenarios de reserva, sin acceder a datos de producción.

**Evidencias:** [resumen de Maven Surefire](assets/cap4/sprint1/test-results.txt), [reporte HTML de Cucumber](assets/cap4/sprint1/testing/cucumber.html) y [resultados JSON](assets/cap4/sprint1/testing/cucumber.json) (ver Figura 129).


<a id="figura-129"></a>

**Figura 129**

*Resultado de los escenarios de aceptación en Cucumber*

![Resultado de los escenarios de aceptación en Cucumber](assets/cap4/sprint1/cucumber-results.png)


##### Verificación posterior a la integración

Antes de publicar se integraron los tres commits nuevos de Notification & Loyalty existentes en develop remoto (`6c388bc`). Sobre esa base, los cuatro escenarios BDD se ejecutaron sin fallos. La suite general registró 61 ejecuciones con 2 fallos y 4 errores; la base remota sin BDD registró 57 ejecuciones con los mismos 2 fallos y 4 errores. Se reprodujeron los mismos problemas en una copia independiente del código remoto, sin las modificaciones de aceptación.

Los errores de contexto se deben al índice parcial con WHERE de la migración V4, que H2 no admite. Los otros dos fallos corresponden a expectativas de NotificationPersistenceIntegrationTest y SearchAndBookingApiTest. Esta verificación distingue el resultado exitoso de la ejecución inicial de 53 pruebas de los problemas incorporados por la revisión remota posterior. El detalle se conserva en [validación de publicación](assets/cap4/sprint1/publish-validation.txt).

##### Repositorio y archivos de pruebas


Los commits indicados incluyen cambios en `src/test`. Las suites y recursos pueden consultarse en [src/test del backend](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/tree/develop/src/test).

La suite BDD se encuentra registrada en el commit [706ada9](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/706ada927d4fd49807035e79d4313fbe463e9e54) del backend. Los archivos Gherkin, Steps y configuración de ejecución forman parte de ese commit.

##### Archivos de pruebas de aceptación


Los archivos de pruebas de aceptación se detallan en la Tabla 120.

<a id="tabla-120"></a>

**Tabla 120**

*Archivos de pruebas de aceptación*


| Archivo en el backend | Responsabilidad | Copia de evidencia |
|---|---|---|
| `src/test/resources/features/optical-store-search.feature` | Escenarios de US05. | [Gherkin de búsqueda](assets/cap4/sprint1/testing/optical-store-search.feature) |
| `src/test/resources/features/appointment-booking.feature` | Escenarios de US06. | [Gherkin de reserva](assets/cap4/sprint1/testing/appointment-booking.feature) |
| `src/test/java/com/optiflow/platform/searchbooking/acceptance/SearchBookingSteps.java` | Steps que realizan solicitudes MockMvc y verifican códigos, datos, disponibilidad y persistencia de las citas. | [Steps en Java](assets/cap4/sprint1/testing/SearchBookingSteps.java) |
| `src/test/java/com/optiflow/platform/searchbooking/acceptance/CucumberSpringConfiguration.java` | Contexto Spring, MockMvc y base H2 de aceptación. | [Configuración Spring](assets/cap4/sprint1/testing/CucumberSpringConfiguration.java) |
| `src/test/java/com/optiflow/platform/searchbooking/acceptance/SearchBookingAcceptanceTest.java` | Suite JUnit Platform que descubre features, Steps y genera los reportes HTML y JSON. | [Suite de aceptación](assets/cap4/sprint1/testing/SearchBookingAcceptanceTest.java) |

##### Escenarios Gherkin ejecutados

```gherkin
# language: es
@US05
Característica: Búsqueda de ópticas y disponibilidad de atención
  Como paciente
  Quiero consultar las ópticas y sus horarios disponibles
  Para elegir dónde recibir atención optométrica

  Escenario: Consulta de establecimientos y disponibilidad
    Dado que existen ópticas y sucursales registradas
    Cuando el paciente consulta los establecimientos disponibles
    Entonces obtiene la información y las direcciones de los establecimientos
    Y puede consultar los horarios disponibles de una óptica

  Escenario: Búsqueda sin establecimientos coincidentes
    Dado que ninguna óptica coincide con los criterios de búsqueda
    Cuando el paciente realiza la búsqueda
    Entonces obtiene una lista vacía de establecimientos
```

```gherkin
# language: es
@US06
Característica: Reserva de cita para atención optométrica
  Como paciente
  Quiero seleccionar un horario disponible y reservar una cita
  Para programar mi atención de manera organizada

  Escenario: Reserva exitosa de un horario disponible
    Dado que existe un paciente registrado
    Y existe un horario disponible en una óptica
    Cuando el paciente confirma la reserva de ese horario
    Entonces el servicio responde con código 201
    Y la cita queda en estado "CONFIRMED"
    Y la cita registrada puede consultarse
    Y el horario deja de estar disponible

  Escenario: Rechazo de un horario reservado por otro paciente
    Dado que existe un paciente registrado
    Y existe un horario reservado por otro paciente
    Cuando el paciente confirma la reserva de ese horario
    Entonces el servicio responde con código 409
    Y informa que el horario ya no está disponible
```

##### Reproducción

Desde la raíz del backend, ejecutar `mvn test`, o seleccionar Maven → Lifecycle → test en IntelliJ IDEA. Para ejecutar únicamente BDD, utilizar:

```powershell
mvn test "-Dtest=SearchBookingAcceptanceTest"
```

Los reportes se generan en `target/surefire-reports` y `target/cucumber`. La configuración incorpora Cucumber 7.23.0, el motor JUnit Platform, integración con Spring y Maven Surefire 3.5.4. El backend de producción no necesita estar iniciado para estas pruebas.

#### 4.2.1.6. Execution Evidence for Sprint Review

La ejecución del incremento permitió visualizar la Landing Page en escritorio y móvil, interactuar con los Web Services mediante Swagger y completar el flujo del paciente desde el inicio de sesión hasta la confirmación de una reserva. La demostración utilizó datos ficticios en el backend local con el perfil local y una base H2. La reserva creada desde la aplicación se consultó posteriormente en Swagger para verificar su persistencia y estado CONFIRMED.

##### Landing Page

La Landing Page presenta la propuesta de valor de OptiFlow y permite navegar entre sus secciones informativas. Las capturas se obtuvieron desde la clonación local en Chrome, con viewports de 1440 × 1000 píxeles para escritorio y 390 × 844 píxeles para móvil. Se utilizó el control Saltar para finalizar la introducción y acceder a la vista principal.

**Landing Page en escritorio.** Se visualizan la identidad de OptiFlow, la propuesta de valor y los accesos de navegación (ver Figura 130).


<a id="figura-130"></a>

**Figura 130**

*Landing Page en escritorio*

![Landing Page en escritorio](assets/cap4/sprint1/landing-desktop.png)


**Landing Page en móvil.** La presentación se adapta a una distribución vertical y la navegación utiliza un menú compacto (ver Figura 131).


<a id="figura-131"></a>

**Figura 131**

*Landing Page en móvil*

<img src="assets/cap4/sprint1/landing-mobile.png" alt="Landing Page en móvil" width="390">


**Menú y navegación móvil.** Se abrió el menú y se seleccionó Beneficios para comprobar el acceso a la sección correspondiente (ver Figura 132).


<a id="figura-132"></a>

**Figura 132**

*Menú móvil de la Landing Page*

<img src="assets/cap4/sprint1/landing-mobile-menu.png" alt="Menú móvil de la Landing Page" width="390">


El navegación móvil a Beneficios se presenta en la Figura 133.

<a id="figura-133"></a>

**Figura 133**

*Navegación móvil a Beneficios*

<img src="assets/cap4/sprint1/landing-mobile-benefits.png" alt="Navegación móvil a Beneficios" width="390">


##### Web Services: Swagger UI

Los Web Services se ejecutaron en `http://127.0.0.1:8080` con el perfil local. La documentación OpenAPI se visualizó en [Swagger UI local](http://localhost:8080/swagger-ui/index.html), que permitió ejecutar consultas y solicitudes con datos de demostración. El README de la aplicación también referencia [Swagger del backend desplegado](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html); las evidencias de esta revisión corresponden al entorno local.

**Vista general de Swagger.** La documentación organiza las operaciones de pacientes, ópticas, disponibilidad y citas dentro de Search & Booking (ver Figura 134).


<a id="figura-134"></a>

**Figura 134**

*Swagger UI de OptiFlow*

![Swagger UI de OptiFlow](assets/cap4/sprint1/swagger-overview.png)


**Consulta de ópticas.** La ejecución de GET /api/v1/optical-stores devuelve HTTP 200 y la información de las sucursales de Miraflores y San Isidro, incluyendo dirección, teléfono, valoración y estado (ver Figura 135).


<a id="figura-135"></a>

**Figura 135**

*Consulta de ópticas en Swagger*

![Consulta de ópticas en Swagger](assets/cap4/sprint1/swagger-optical-stores.png)


**Reserva confirmada.** POST /api/v1/appointments registra una cita con datos de prueba y devuelve HTTP 201 con estado CONFIRMED (ver Figura 136).


<a id="figura-136"></a>

**Figura 136**

*Reserva confirmada en Swagger*

![Reserva confirmada en Swagger](assets/cap4/sprint1/swagger-booking-confirmed.png)


**Prevención de doble reserva.** Al repetir la solicitud sobre el mismo horario, el servicio devuelve HTTP 409 e informa que el horario seleccionado ya no está disponible (ver Figura 137).


<a id="figura-137"></a>

**Figura 137**

*Rechazo de doble reserva en Swagger*

![Rechazo de doble reserva en Swagger](assets/cap4/sprint1/swagger-booking-conflict.png)


##### Aplicación móvil

La aplicación se compiló desde la rama develop mediante assembleLocalDebug y Gradle finalizó con BUILD SUCCESSFUL. El APK generado se instaló en el emulador Pixel 10 Pro XL. Para conectar la demostración con el backend de la PC se utilizó `adb reverse tcp:8080 tcp:8080` y una URL temporal de compilación `http://127.0.0.1:8080/`, sin modificar el código de producción de la app.

El recorrido utilizó el paciente ficticio Paciente Demo Informe. Tras el inicio de sesión se consultaron las ópticas disponibles, se abrió la sucursal de Miraflores, se solicitaron sus horarios y se confirmó una reserva. Las fechas y horas visibles corresponden a la zona horaria del emulador, configurado en UTC durante esta demostración.

**Acceso del paciente.** Inicio de sesión con una cuenta ficticia del backend local (ver Figura 138).


<a id="figura-138"></a>

**Figura 138**

*Acceso del paciente de demostración*

<img src="assets/cap4/sprint1/mobile-access.png" alt="Acceso del paciente de demostración" width="390">


**Búsqueda de ópticas (US05).** La app muestra establecimientos obtenidos del backend, con sus direcciones, teléfonos, valoraciones y controles de búsqueda (ver Figura 139).


<a id="figura-139"></a>

**Figura 139**

*Búsqueda de ópticas en la aplicación*

<img src="assets/cap4/sprint1/mobile-search.png" alt="Búsqueda de ópticas en la aplicación" width="390">


**Disponibilidad de atención.** Se consultan los horarios disponibles de la sucursal de Miraflores antes de solicitar la reserva (ver Figura 140).


<a id="figura-140"></a>

**Figura 140**

*Disponibilidad de horarios en la aplicación*

<img src="assets/cap4/sprint1/mobile-availability.png" alt="Disponibilidad de horarios en la aplicación" width="390">


**Reserva confirmada (US06).** La app muestra el identificador de la cita creada y su estado CONFIRMED (ver Figura 141).


<a id="figura-141"></a>

**Figura 141**

*Confirmación de la reserva desde la aplicación*

<img src="assets/cap4/sprint1/mobile-booking-confirmed.png" alt="Confirmación de la reserva desde la aplicación" width="390">


**Verificación de la cita móvil en el backend.** GET /api/v1/appointments/{id} devuelve HTTP 200 para el mismo identificador mostrado en la app, confirmando que la operación se registró en el backend (ver Figura 142).


<a id="figura-142"></a>

**Figura 142**

*Consulta en Swagger de la cita creada desde la app*

![Consulta en Swagger de la cita creada desde la app](assets/cap4/sprint1/swagger-mobile-booking.png)


La respuesta de esta consulta se conserva como [evidencia JSON de la reserva móvil](assets/cap4/sprint1/mobile-booking-response.json). El identificador verificado es `537787f8-d78f-4181-9d0e-e51c2266f02f`, con estado CONFIRMED. Al tratarse de una base de demostración en memoria, las capturas y la respuesta adjunta conservan la evidencia de esta ejecución.

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

Esta sección conserva el contrato y las capturas del Sprint 1, revisados el 08/10/2026. Las rutas sin prefijo y `/login` corresponden a ese corte; el contrato `/api/v1` y la autenticación actual se documentan en 4.2.2.7. Los Web Services de **OptiFlow** se documentan mediante **OpenAPI 3.1**. El backend utiliza **Java 21 y Spring Boot**, y **springdoc-openapi** genera la especificación y la interfaz **Swagger UI** a partir de los controladores. La configuración ubicada en `shared/documentation/openapi/configuration` define los datos generales de la API y las etiquetas que agrupan las operaciones por contexto. Esta documentación permite consultar contratos y ejecutar solicitudes para revisar el comportamiento del servicio.

La documentación cubre los tres bounded contexts del **Core Domain** definidos en el Capítulo II: **Search & Booking** (registro e inicio de sesión del paciente, búsqueda de ópticas, disponibilidad y reserva de citas), **Clinical & Commercial** (expediente clínico, receta, cotización y venta) y **Production & Tracking** (órdenes de trabajo y seguimiento del pedido). En el corte del Sprint 1 se registraron **37 operaciones**. El contexto de Notification & Loyalty ya cuenta con su dominio, sus manejadores de eventos y su persistencia, pero todavía no expone endpoints REST, por lo que no aparece en Swagger UI. Store Management & Inventory se documentará cuando se implemente.

**Datos generales de la documentación**


Los datos generales de la documentación de los Web Services se resumen en la Tabla 121.

<a id="tabla-121"></a>

**Tabla 121**

*Datos generales de la documentación de los Web Services*


| Elemento | Valor |
| :--- | :--- |
| Repositorio de Web Services | [Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) |
| Documentación desplegada (Swagger UI) | [https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) |
| Especificación OpenAPI desplegada (JSON) | [https://logix-optiflow-back-end.onrender.com/v3/api-docs](https://logix-optiflow-back-end.onrender.com/v3/api-docs) |
| Documentación local (Swagger UI) | `http://localhost:8080/swagger-ui/index.html` |
| URL base de la API | `https://logix-optiflow-back-end.onrender.com` (contrato histórico del Sprint 1, sin prefijo de versión) |
| Formato de intercambio | JSON (`application/json`) |
| Identificadores | UUID en todos los recursos |
| Datos de prueba | Al iniciar, el backend registra en su base de datos las ópticas con su ubicación, sus horarios, el catálogo de monturas con su stock, los proveedores y un usuario por rol: `admin@optiflow.test`, `optometrist@optiflow.test`, `advisor@optiflow.test`, `technician@optiflow.test` y `patient@optiflow.test`, con la contraseña `secret12`. No duplica ni sobrescribe los datos existentes. |
| Autenticación | `POST /api/v1/auth/tokens` crea el token JWT del paciente o del miembro del personal y devuelve su rol. Las demás rutas, salvo las públicas, exigen el encabezado `Authorization: Bearer <token>` y se autorizan según el rol (US16). |

Las respuestas siguen los códigos de estado HTTP estándar: `200 OK` (consulta o actualización exitosa), `201 Created` (recurso creado), `400 Bad Request` (datos inválidos o regla de dominio incumplida), `401 Unauthorized` (credenciales inválidas en `/api/v1/auth/tokens`, o token ausente o inválido), `403 Forbidden` (el rol no tiene permiso o el recurso pertenece a otro paciente), `404 Not Found` (recurso inexistente) y `409 Conflict` (conflicto de negocio, por ejemplo un horario que ya fue reservado). Los errores se devuelven con una estructura uniforme que incluye `status`, `error` y `message`.

##### Search & Booking Context


Los Endpoints del Search & Booking Context se detallan en la Tabla 122.

<a id="tabla-122"></a>

**Tabla 122**

*Endpoints del Search & Booking Context*


| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Response (ejemplo y explicación) | User Story | Documentación |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| `/patients` | Registrar un paciente | POST | `POST /patients` | Body: `name`, `email`, `phone`, `password` (mínimo 8 caracteres) | `201` `{ "id": "dc0315b5-...", "name": "Demo Paciente OptiFlow", "email": "demo.paciente@optiflow.pe", "phone": "999888777" }`: devuelve el paciente creado sin la contraseña. | Soporte a US05 y US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/login` | Iniciar sesión del paciente | POST | `POST /login` | Body: `email`, `password` | `200` `{ "token": "...", "patient": { "id": "...", "name": "..." } }`. Si las credenciales no son válidas, responde `401` con el mensaje "The credentials are invalid." | Soporte a US05 y US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/optical-stores` | Listar ópticas | GET | `GET /optical-stores?name=Miraflores` | Query (opcionales): `name`, `address` | `200` `{ "opticalStores": [{ "id": "11111111-...", "name": "OptiFlow Miraflores", "address": "Av. Larco 123, Miraflores, Lima", "rating": 4.60, "status": "ACTIVE" }] }` | US05 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/optical-stores/search` | Búsqueda avanzada de ópticas | GET | `GET /optical-stores/search?minRating=4.5` | Query (opcionales): `name`, `address`, `minRating` | `200` lista filtrada y `message` cuando no hay resultados. | US05 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/optical-stores/{id}` | Obtener el detalle de una óptica | GET | `GET /optical-stores/11111111-1111-1111-1111-111111111111` | Path: `id` | `200` datos de la sucursal. | US05 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/optical-stores/{id}/availability` | Consultar horarios disponibles | GET | `GET /optical-stores/{id}/availability` | Path: `id` | `200` `{ "timeSlots": [{ "id": "4bd5f6be-...", "startDateTime": "2026-10-08T14:00:00Z", "endDateTime": "2026-10-08T14:30:00Z", "status": "AVAILABLE" }] }` | US05, US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/optical-stores/{id}/ratings` | Calificar una óptica | POST | `POST /optical-stores/{id}/ratings` | Path: `id`. Body: `patientId`, `score` (1 a 5), `comment` | `201` calificación registrada. | US05 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/patients/{id}/favorites` | Guardar una óptica favorita | POST | `POST /patients/{id}/favorites` | Path: `id`. Body: `opticalStoreId` | `201` favorito registrado. | US05 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/appointments` | Reservar una cita | POST | `POST /appointments` | Body: `patientId`, `opticalStoreId`, `timeSlotId` | `201` cita con estado `CONFIRMED`. Si el horario ya fue tomado, responde `409 Conflict`. | US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/appointments/{id}` | Consultar una cita | GET | `GET /appointments/{id}` | Path: `id` | `200` detalle de la cita. | US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/patients/{id}/appointments` | Listar las citas de un paciente | GET | `GET /patients/{id}/appointments` | Path: `id` | `200` lista de citas del paciente. | US06 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |

Ejemplo de interacción, reserva de una cita:

```http
POST /api/v1/appointments
Content-Type: application/json

{
  "patientId": "016ece44-feba-4640-b503-1e66860b3eb2",
  "opticalStoreId": "11111111-1111-1111-1111-111111111111",
  "timeSlotId": "bc6b367c-4efa-4510-8652-f9e490f80639"
}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "537787f8-d78f-4181-9d0e-e51c2266f02f",
  "patientId": "016ece44-feba-4640-b503-1e66860b3eb2",
  "opticalStoreId": "11111111-1111-1111-1111-111111111111",
  "timeSlotId": "bc6b367c-4efa-4510-8652-f9e490f80639",
  "status": "CONFIRMED",
  "startDateTime": "2026-10-08T15:00:00Z",
  "endDateTime": "2026-10-08T15:30:00Z"
}
```

La respuesta confirma la creación de la reserva y devuelve su identificador. El ejemplo corresponde a la cita registrada desde la aplicación móvil y contrastada con el backend en la sección 4.2.1.6, lo que permite relacionar la acción del usuario con el recurso persistido.

##### Clinical & Commercial Context


Los Endpoints del Clinical & Commercial Context se presentan en la Tabla 123.

<a id="tabla-123"></a>

**Tabla 123**

*Endpoints del Clinical & Commercial Context*


| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Response (ejemplo y explicación) | User Story | Documentación |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| `/clinical-records` | Registrar la atención clínica | POST | `POST /clinical-records` | Body: `patientId`, `appointmentId`, `examinationDate`, `observations` | `201` expediente clínico creado. | US03 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/clinical-records/{id}` | Consultar un expediente | GET | `GET /clinical-records/{id}` | Path: `id` | `200` expediente con historia clínica y receta. | US04 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/patients/{patientId}/clinical-records` | Consultar el historial clínico del paciente | GET | `GET /patients/{patientId}/clinical-records` | Path: `patientId` | `200` lista de atenciones; lista vacía si no hay registros. | US04 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/clinical-records/{id}/medical-history` | Registrar la historia clínica | PUT | `PUT /clinical-records/{id}/medical-history` | Path: `id`. Body: `allergies[]`, `previousConditions[]`, `familyOcularHistory` | `200` expediente actualizado. | US03 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/clinical-records/{id}/prescription` | Generar la receta óptica | POST | `POST /clinical-records/{id}/prescription` | Path: `id`. Body: `sphereOD`, `cylinderOD`, `axisOD`, `sphereOS`, `cylinderOS`, `axisOS`, `addition`, `treatment`, `recommendedFrameType` | `201` receta generada. | US03 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/clinical-records/{id}/prescription` | Consultar la receta óptica | GET | `GET /clinical-records/{id}/prescription` | Path: `id` | `200` parámetros de la receta. | US04 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/quotations` | Generar una cotización | POST | `POST /quotations` | Body: `clinicalRecordId`, `items[]` (`itemType`, `productSku`, `description`, `unitPrice`, `quantity`) | `201` cotización con subtotales y total calculado. | US08 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/quotations/{id}` | Consultar una cotización | GET | `GET /quotations/{id}` | Path: `id` | `200` detalle de la cotización. | US08 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/quotations/{id}/discount` | Aplicar un descuento o promoción | PATCH | `PATCH /quotations/{id}/discount` | Path: `id`. Body: `type`, `value`, `reason` | `200` cotización con el total recalculado. | US08 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/quotations/{id}/approve` | Aprobar la cotización | PATCH | `PATCH /quotations/{id}/approve` | Path: `id` | `200` cotización aprobada. | US08 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/quotations/{id}/reject` | Rechazar la cotización | PATCH | `PATCH /quotations/{id}/reject` | Path: `id`. Body: `reason` | `200` cotización rechazada. | US08 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/sales` | Registrar una venta | POST | `POST /sales` | Body: `quotationId` | `201` venta asociada a la cotización aprobada. | US17 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/sales/{id}` | Consultar una venta | GET | `GET /sales/{id}` | Path: `id` | `200` detalle de la venta y sus pagos. | US17 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/sales/{id}/payments` | Registrar un pago | POST | `POST /sales/{id}/payments` | Path: `id`. Body: `method`, `amount`, `transactionReference` | `201` venta con el pago registrado. | US17 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/sales/{id}/close` | Cerrar la venta | PATCH | `PATCH /sales/{id}/close` | Path: `id` | `200` venta cerrada y comprobante generado. | US17 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |

Ejemplo de interacción, generación de una cotización:

```http
POST /api/v1/quotations
Content-Type: application/json

{
  "clinicalRecordId": "<id del expediente clínico>",
  "items": [
    { "itemType": "FRAME", "productSku": "RB-5154-51-21", "description": "Montura Ray-Ban Clubmaster", "unitPrice": 320.00, "quantity": 1 },
    { "itemType": "LENS", "description": "Lunas monofocales con antirreflejo", "unitPrice": 169.00, "quantity": 1 }
  ]
}
```

La respuesta devuelve la cotización con el subtotal de cada ítem y el total calculado por el dominio. El asesor puede aplicar un descuento antes de que el paciente la apruebe y, una vez aprobada, registrar la venta.

##### Production & Tracking Context


Los Endpoints del Production & Tracking Context se resumen en la Tabla 124.

<a id="tabla-124"></a>

**Tabla 124**

*Endpoints del Production & Tracking Context*


| Endpoint | Acción | Verbo HTTP | Sintaxis de llamada | Parámetros | Response (ejemplo y explicación) | User Story | Documentación |
| :--- | :--- | :---: | :--- | :--- | :--- | :---: | :--- |
| `/work-orders` | Listar órdenes de trabajo para el tablero Kanban | GET | `GET /work-orders?status=IN_WORKSHOP` | Query (opcionales): `status`, `technicianId`, `opticalStoreId` | `200` lista de órdenes con estado y fecha estimada. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders` | Generar una orden de trabajo | POST | `POST /work-orders` | Body: `saleId` | `201` orden creada en estado `PENDING`. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}` | Obtener una orden de trabajo | GET | `GET /work-orders/{id}` | Path: `id` | `200` detalle técnico e historial de estados. | US10, US11 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/patients/{patientId}/work-orders` | Consultar los pedidos de un paciente | GET | `GET /patients/{patientId}/work-orders` | Path: `patientId` | `200` pedidos del paciente con su estado actual. | US11 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/technician` | Asignar un técnico | PATCH | `PATCH /work-orders/{id}/technician` | Path: `id`. Body: `technicianId` | `200` orden con técnico asignado. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/laboratory` | Enviar a laboratorio | PATCH | `PATCH /work-orders/{id}/laboratory` | Path: `id`. Body: `laboratoryId` | `200` orden enviada al laboratorio. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/status` | Actualizar el estado | PATCH | `PATCH /work-orders/{id}/status` | Path: `id`. Body: `status` (`PENDING`, `IN_WORKSHOP`, `QUALITY_CONTROL`, `READY_FOR_DELIVERY`, `DELIVERED`) | `200` orden con el nuevo estado y su registro en el historial. | US10, US11 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/lenses/complete` | Marcar lentes terminados | PATCH | `PATCH /work-orders/{id}/lenses/complete` | Path: `id`. Body: `lensIds[]` | `200` orden con los lentes completados. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/delays` | Notificar un retraso | POST | `POST /work-orders/{id}/delays` | Path: `id`. Body: `reason`, `newEstimatedDeliveryDate` | `201` retraso registrado con la nueva fecha estimada. | US11, US12 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/work-orders/{id}/deliver` | Marcar el pedido como entregado | PATCH | `PATCH /work-orders/{id}/deliver` | Path: `id` | `200` orden en estado `DELIVERED`. | US11 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/technicians` | Listar técnicos | GET | `GET /technicians` | — | `200` `[{ "id": "33333333-...", "name": "Jorge Salas" }, { "id": "44444444-...", "name": "María Quispe" }]` | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |
| `/laboratories` | Listar laboratorios | GET | `GET /laboratories` | — | `200` laboratorios disponibles para enviar órdenes. | US10 | [Swagger UI](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) · contrato del 08/10/2026 |

##### Evidencia de interacción con la documentación desplegada

Las capturas del 2026-10-08 registran la documentación publicada en Render. Se presentan primero las operaciones agrupadas por contexto y, después, las respuestas de consultas ejecutadas sobre datos de demostración. Estas evidencias muestran la disponibilidad de la documentación y el resultado de las operaciones consultadas; la cobertura automatizada se detalla en la sección 4.2.1.5.

**Endpoints de Search & Booking: pacientes y ópticas.** Swagger UI desplegado en Render con las operaciones de registro, inicio de sesión, citas del paciente y búsqueda de ópticas (ver Figura 143).


<a id="figura-143"></a>

**Figura 143**

*Endpoints de pacientes y ópticas en Swagger*

![Endpoints de pacientes y ópticas en Swagger](assets/cap4/sprint1/swagger-render-search-booking-1.png)


**Endpoints de Search & Booking**: Disponibilidad, citas, favoritos y calificaciones (ver Figura 144).


<a id="figura-144"></a>

**Figura 144**

*Endpoints de disponibilidad y citas en Swagger*

![Endpoints de disponibilidad y citas en Swagger](assets/cap4/sprint1/swagger-render-search-booking-2.png)


**Endpoints de Clinical & Commercial.** Operaciones de expediente clínico, receta, cotizaciones y ventas (ver Figura 145).


<a id="figura-145"></a>

**Figura 145**

*Endpoints de Clinical & Commercial en Swagger*

![Endpoints de Clinical & Commercial en Swagger](assets/cap4/sprint1/swagger-render-clinical-commercial.png)


**Endpoints de Production & Tracking.** Operaciones de órdenes de trabajo, técnicos y laboratorios (ver Figura 146).


<a id="figura-146"></a>

**Figura 146**

*Endpoints de Production & Tracking en Swagger*

![Endpoints de Production & Tracking en Swagger](assets/cap4/sprint1/swagger-render-production-tracking.png)


**Consulta de ópticas en el entorno desplegado.** GET /api/v1/optical-stores devuelve HTTP 200 con las sucursales de Miraflores y San Isidro (ver Figura 147).


<a id="figura-147"></a>

**Figura 147**

*Consulta de ópticas en Render*

![Consulta de ópticas en Render](assets/cap4/sprint1/swagger-render-optical-stores.png)


**Consulta de disponibilidad.** GET /api/v1/optical-stores/{id}/time-slots devuelve HTTP 200 con los horarios disponibles de la sucursal de Miraflores (ver Figura 148).


<a id="figura-148"></a>

**Figura 148**

*Disponibilidad de horarios en Render*

![Disponibilidad de horarios en Render](assets/cap4/sprint1/swagger-render-availability.png)


**Consulta de técnicos de Production & Tracking.** GET /api/v1/technicians devuelve HTTP 200 con los técnicos registrados para asignar órdenes de trabajo (ver Figura 149).


<a id="figura-149"></a>

**Figura 149**

*Técnicos en Swagger desplegado*

![Técnicos en Swagger desplegado](assets/cap4/sprint1/swagger-render-technicians.png)


##### Commits relacionados con la documentación

Los commits del repositorio de Web Services que incorporan o modifican la documentación OpenAPI durante el Sprint 1 se detallan en la Tabla 125.

<a id="tabla-125"></a>

**Tabla 125**

*Commits relacionados con la documentación de los Web Services*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [543aaf2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/543aaf2cb3c2f0638b88ea7e9203afe313d9883d) | `Add OptiFlow booking backend` | Agrega la dependencia springdoc-openapi y configura las rutas de Swagger UI y de la especificación OpenAPI. | 06/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [d2dc08b](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/d2dc08b5fbe325ebf7523b7bc469f3e042289e2b) | `refactor: reorganize packages` | Crea la clase `OpenApiConfiguration` en el paquete `shared/documentation/openapi`. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [8a62f6e](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/8a62f6ec5cd2ab5651f5f8de46afef8d76542f8c) | `docs: group swagger endpoints` | Agrupa los endpoints por bounded context con `OpenApiTags` y la anotación `@Tag` en los controladores. | 07/10/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [c00cb77](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/c00cb774d340ffb2f1eeab2f625a573cde5a600f) | `feat: add production endpoints` | Agrega a Swagger UI los grupos de órdenes de trabajo y de técnicos y laboratorios de Production & Tracking. | 07/10/2026 |

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

La evidencia de despliegue del Sprint 1 comprende la **Landing Page en GitHub Pages**, los **Web Services en Render mediante Docker** y la distribución de la **aplicación móvil mediante Firebase App Distribution**. Cada producto tiene un mecanismo de publicación distinto. La sección identifica los entornos utilizados y debe interpretarse junto con las evidencias de ejecución y pruebas, sin equiparar la publicación con la validación de todas las funciones del producto (ver Tabla 126).


<a id="tabla-126"></a>

**Tabla 126**

*Productos desplegados en el Sprint 1*


| Producto | Plataforma | URL |
| :--- | :--- | :--- |
| Landing Page | GitHub Pages | [https://bl-app-movil-1acc0238-2620-4951.github.io/Logix-OptiFlow-landing-page/](https://bl-app-movil-1acc0238-2620-4951.github.io/Logix-OptiFlow-landing-page/) |
| Web Services | Render (Docker) | [https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) |
| Aplicación móvil | Firebase App Distribution | [https://appdistribution.firebase.dev/i/69aa930a1cd1ad63](https://appdistribution.firebase.dev/i/69aa930a1cd1ad63) |

##### Landing Page

El código de la Landing Page se encuentra en el repositorio [Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page). GitHub Pages se eligió porque aloja sitios estáticos sin costo y publica automáticamente los cambios integrados en la rama configurada.

**Paso 1: Acceso a la configuración del repositorio.**

Desde el repositorio de la Landing Page en la organización de GitHub se ingresó a la pestaña **Settings** y luego a la sección **Pages**.

**Paso 2: Configuración de la fuente de publicación.**

Se seleccionó *Deploy from a branch* como fuente, la rama `main` y la carpeta raíz (`/root`). Con esta configuración GitHub Pages publica el sitio en la URL de la organización y fuerza el uso de HTTPS (ver Figura 150).


<a id="figura-150"></a>

**Figura 150**

*Configuración de GitHub Pages del repositorio de la Landing Page*

![Configuración de GitHub Pages](assets/cap4/sprint1/deploy-landing-settings.png)

**Paso 3: Verificación del workflow de despliegue.**

Cada integración en `main` ejecuta el workflow `pages build and deployment`. La ejecución #10, lanzada por `Patto04` con el commit `54caeae`, terminó con estado *Success* en 45 segundos tras completar los jobs `build`, `report-build-status` y `deploy` (ver Figura 151).


<a id="figura-151"></a>

**Figura 151**

*Ejecución del workflow pages build and deployment*

![Workflow de GitHub Pages](assets/cap4/sprint1/deploy-landing-actions.png)

**Paso 4: Verificación del sitio publicado.**

Se ingresó a la URL pública generada por GitHub Pages y se comprobó que la Landing Page carga correctamente (ver Figura 152).


<a id="figura-152"></a>

**Figura 152**

*Landing Page publicada en GitHub Pages*

![Landing Page publicada](assets/cap4/sprint1/deploy-landing-pages.png)

##### Web Services

El código del backend se encuentra en el repositorio [Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End). El servicio se desplegó en **Render** a partir del `Dockerfile` del repositorio, junto con una base de datos **PostgreSQL 16** administrada por la misma plataforma.

**Paso 1: Creación del proyecto y sus recursos.**

En Render se creó el proyecto **OptiFlow-Back-end** con un entorno *Production* que agrupa dos recursos en la región Frankfurt: el Web Service `Logix-OptiFlow-Back-End`, con runtime Docker, y la base de datos `Postgres Backend`, con PostgreSQL 16 (ver Figura 153).


<a id="figura-153"></a>

**Figura 153**

*Recursos del proyecto OptiFlow-Back-end en Render*

![Proyecto en Render](assets/cap4/sprint1/deploy-render-project.png)

**Paso 2: Configuración del build con Docker.**

El Web Service se vinculó al repositorio del backend y a la rama `develop`. El `Dockerfile` usa una construcción en dos etapas: compila el proyecto con Maven y luego ejecuta el JAR generado sobre una imagen con Java 21, exponiendo el puerto 8080.

```dockerfile
FROM maven:3.9.11-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/optiflow-platform-0.1.0.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Paso 3: Conexión con la base de datos.**

El backend define dos perfiles de Spring: `local`, con base de datos H2 en memoria, y `postgres`, que lee la conexión desde `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME` y `SPRING_DATASOURCE_PASSWORD` y aplica las migraciones de Flyway. Estos valores se registran como variables de entorno del servicio en Render y no se incluyen en el repositorio.

**Paso 4: Verificación del despliegue.**

Render vuelve a desplegar el servicio cada vez que se actualiza `develop`. El último despliegue corresponde al commit `6c388bc` y se encuentra en estado *Live* en [https://logix-optiflow-back-end.onrender.com](https://logix-optiflow-back-end.onrender.com). Como el servicio utiliza el plan gratuito, se suspende tras un periodo sin tráfico y la primera solicitud posterior puede demorar alrededor de un minuto. Swagger UI responde en la URL pública con los endpoints de los tres bounded contexts (ver sección 4.2.1.7) (ver Figura 154).


<a id="figura-154"></a>

**Figura 154**

*Web Service en estado Live y su historial de despliegues*

![Servicio en Render](assets/cap4/sprint1/deploy-render-service.png)

##### Aplicación móvil

La aplicación móvil se desarrolla en **Kotlin con Jetpack Compose** en el repositorio [Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) y se distribuyó mediante **Firebase App Distribution** para que los evaluadores puedan instalarla en sus dispositivos Android. La variante `prodDebug` consume los Web Services desplegados en Render.

**Paso 1: Creación del proyecto en Firebase.**

Se creó el proyecto **Optiflow** en la consola de Firebase, con el plan Spark sin costo (ver Figura 155).


<a id="figura-155"></a>

**Figura 155**

*Proyecto Optiflow en la consola de Firebase*

![Proyecto en Firebase](assets/cap4/sprint1/deploy-firebase-project.png)

**Paso 2: Registro de la aplicación Android.**

Se registró la aplicación Android dentro del proyecto con los siguientes datos:

```
Alias de la aplicación: OptiFlow
Nombre del paquete: com.logix.optiflow
```


El aplicación Android registrada en Firebase se muestra en la Figura 156.

<a id="figura-156"></a>

**Figura 156**

*Aplicación Android registrada en Firebase*

![App Android registrada](assets/cap4/sprint1/deploy-firebase-android-app.png)

**Paso 3: Generación del APK desde Android Studio.**

En Android Studio se seleccionó la variante `prodDebug` en **Build Variants** y se generó el APK desde el menú **Build → Generate App Bundles or APKs → Generate APKs** (ver Figura 157).


<a id="figura-157"></a>

**Figura 157**

*Variante prodDebug seleccionada en Build Variants*

<img src="assets/cap4/sprint1/deploy-mobile-build-variants.png" alt="Build Variants" width="420">


La generación del APK en Android Studio se presenta en la Figura 158.

<a id="figura-158"></a>

**Figura 158**

*Generación del APK en Android Studio*

<img src="assets/cap4/sprint1/deploy-mobile-generate-apk.png" alt="Generate APKs" width="420">

**Paso 4: Ubicación del APK generado.**

El archivo generado se ubicó en la siguiente ruta del proyecto:

```
app/build/outputs/apk/prod/debug/app-prod-debug.apk
```


El APK generado en la carpeta de salida del proyecto se observa en la Figura 159.

<a id="figura-159"></a>

**Figura 159**

*APK generado en la carpeta de salida del proyecto*

<img src="assets/cap4/sprint1/deploy-mobile-apk-output.png" alt="APK generado" width="300">

**Paso 5: Carga del APK en Firebase App Distribution.**

Se ingresó al módulo **App Distribution** y se cargó el APK, que se registró como la versión **1.0 (1)** (ver Figura 160).


<a id="figura-160"></a>

**Figura 160**

*Versión 1.0 (1) cargada en Firebase App Distribution*

![Versión cargada en App Distribution](assets/cap4/sprint1/deploy-firebase-release.png)

**Paso 6: Registro de evaluadores.**

Se creó el grupo `optiflow-testers` con seis evaluadores y se le distribuyó la versión 1.0 (1) con la nota "Sprint 1 – versión inicial de OptiFlow" (ver Figura 161).


<a id="figura-161"></a>

**Figura 161**

*Grupo de evaluadores optiflow-testers*

![Evaluadores en App Distribution](assets/cap4/sprint1/deploy-firebase-testers.png)

**Paso 7: Creación del vínculo de invitación.**

Se generó un vínculo de invitación asociado al grupo `optiflow-testers`. Cualquier persona que lo abra desde un dispositivo Android puede iniciar sesión con su cuenta de Google, unirse al grupo y descargar la aplicación: [https://appdistribution.firebase.dev/i/69aa930a1cd1ad63](https://appdistribution.firebase.dev/i/69aa930a1cd1ad63) (ver Figura 162).


<a id="figura-162"></a>

**Figura 162**

*Vínculo de invitación de Firebase App Distribution*

![Vínculo de invitación](assets/cap4/sprint1/deploy-firebase-invite-link.png)

**Paso 8: Instalación en un dispositivo.**

Desde un dispositivo Android se abrió el vínculo de invitación y se instaló la versión 1.0 (1) mediante Firebase App Tester (ver Figura 163).


<a id="figura-163"></a>

**Figura 163**

*Versión 1.0 (1) instalada desde Firebase App Tester*

<img src="assets/cap4/sprint1/deploy-firebase-app-tester.png" alt="App Tester" width="300">

**Paso 9: Verificación de la aplicación contra el backend desplegado.**

Se comprobó que la aplicación instalada se comunica con el backend desplegado en Render: el registro e inicio de sesión del paciente, la búsqueda de ópticas y la consulta de disponibilidad devolvieron los mismos datos que Swagger UI (ver Figura 164).


<a id="figura-164"></a>

**Figura 164**

*Pantalla de inicio del paciente en el dispositivo*

<img src="assets/cap4/sprint1/deploy-mobile-home-device.png" alt="Inicio del paciente" width="300">


El inicio de sesión del paciente contra el backend desplegado se muestra en la Figura 165.

<a id="figura-165"></a>

**Figura 165**

*Inicio de sesión del paciente contra el backend desplegado*

<img src="assets/cap4/sprint1/deploy-mobile-login.png" alt="Inicio de sesión" width="300">


La búsqueda de ópticas obtenida de Render se presenta en la Figura 166.

<a id="figura-166"></a>

**Figura 166**

*Búsqueda de ópticas obtenida de Render*

<img src="assets/cap4/sprint1/deploy-mobile-search.png" alt="Búsqueda de ópticas" width="300">


La disponibilidad de horarios obtenida de Render se observa en la Figura 167.

<a id="figura-167"></a>

**Figura 167**

*Disponibilidad de horarios obtenida de Render*

<img src="assets/cap4/sprint1/deploy-mobile-availability.png" alt="Disponibilidad de horarios" width="300">

Los horarios de 14:00 y 16:00 coinciden con la respuesta de `GET /api/v1/optical-stores/{id}/time-slots` de la [Figura 148](#figura-148).

#### 4.2.1.9. Team Collaboration Insights during Sprint

Durante el Sprint 1, las tareas de implementación de la Landing Page, los Web Services y la aplicación móvil se distribuyeron entre los integrantes según la matriz de líderes y colaboradores de la sección 4.2.1.2. El trabajo siguió **GitFlow** y **Conventional Commits**: cada integrante trabajó en ramas `feature/*` creadas desde `develop` y los cambios se integraron mediante *pull requests*. En la Landing Page, la publicación se realiza desde `main`, que dispara el workflow de GitHub Pages (ver Tabla 127).


<a id="tabla-127"></a>

**Tabla 127**

*Integrantes del equipo y sus usuarios de GitHub*


| Integrante | Usuario de GitHub | Autor en el historial de commits |
| :--- | :--- | :--- |
| Atoche Gonzales, Nicolas Fernando | `THECOMAX` | Fernando N. / Nicolas-Ato |
| Becerra Ttito, Felix Orlando | `Felixb14` | Felixb14 |
| Celis Berrospi, Eslander | `Eslander-Celis` | Eslander-Celis |
| Morocho Pinedo, Mariana | `Patto04` | Patto04 |
| Quispe Llacsahuanga, César Augusto | `user20-bit` | Cesar Augusto |

Las siguientes figuras muestran la actividad de cada repositorio según **GitHub Insights**, consultada el 2026-10-08. La sección *Contributors* cuenta los commits de cada integrante en la rama principal de trabajo, sin incluir los commits de *merge*, y la sección *Commits* muestra la cantidad de commits por semana. La mayor parte de la actividad se concentra en las semanas del 28 de septiembre y del 5 de octubre de 2026, que corresponden al Sprint 1.

##### Landing Page

En la rama `main` del repositorio de la Landing Page se registran contribuciones de los cinco integrantes: `Patto04` (8 commits), `user20-bit` (3), `Felixb14` (3), `Eslander-Celis` (3) y `THECOMAX` (2) (ver Figura 168).


<a id="figura-168"></a>

**Figura 168**

*Contribuidores del repositorio de la Landing Page*

![Contributors de la Landing Page](assets/cap4/sprint1/insights-contributors-landing.png)


Los commits por semana del repositorio de la Landing Page se muestran en la Figura 169.

<a id="figura-169"></a>

**Figura 169**

*Commits por semana del repositorio de la Landing Page*

![Commits de la Landing Page](assets/cap4/sprint1/insights-activity-landing.png)

##### Web Services

En la rama `develop` del backend se registran 14 commits de `Felixb14`, 5 de `user20-bit` y 3 de `Eslander-Celis`, correspondientes a la implementación de los bounded contexts, los perfiles de base de datos y la configuración del despliegue (ver Figura 170).


<a id="figura-170"></a>

**Figura 170**

*Contribuidores del repositorio de los Web Services*

![Contributors del backend](assets/cap4/sprint1/insights-contributors-backend.png)


Los commits por semana del repositorio de los Web Services se presentan en la Figura 171.

<a id="figura-171"></a>

**Figura 171**

*Commits por semana del repositorio de los Web Services*

![Commits del backend](assets/cap4/sprint1/insights-activity-backend.png)

##### Aplicación móvil

En la rama `develop` de la aplicación móvil se registran 15 commits de `user20-bit` y 5 de `Felixb14`, correspondientes a la estructura base del proyecto, la integración con los Web Services y las pantallas de los roles de paciente y personal clínico (ver Figura 172).


<a id="figura-172"></a>

**Figura 172**

*Contribuidores del repositorio de la aplicación móvil*

![Contributors de la app móvil](assets/cap4/sprint1/insights-contributors-mobile.png)


Los commits por semana del repositorio de la aplicación móvil se observan en la Figura 173.

<a id="figura-173"></a>

**Figura 173**

*Commits por semana del repositorio de la aplicación móvil*

![Commits de la app móvil](assets/cap4/sprint1/insights-activity-mobile.png)

<div style="break-before: page; page-break-before: always;"></div>

### 4.2.2. Sprint 2

El Sprint 2 amplía el trabajo del primer incremento con la versión `/api/v1` de los servicios, autenticación con tokens, permisos por rol, ubicación de las ópticas, la aplicación Android en Kotlin conectada a esos servicios y una nueva aplicación Flutter. La Landing Page incorpora ajustes de navegación, accesibilidad y publicación. Cada sección indica el commit o la versión de cada repositorio, revisados el 11/11/2026.

#### 4.2.2.1. Sprint Planning 2

En el Sprint 2 se planificó la integración del cliente Flutter, la seguridad de los servicios y la consulta de información del paciente. El Sprint incluye las historias US01, US04, US11 y US16. La búsqueda y la reserva de US05 y US06 siguen como regresión del primer incremento.

La Tabla 128 muestra el objetivo del Sprint 2, la capacidad de trabajo y las historias seleccionadas. El equipo se coordina por Discord y sigue el avance con las tareas del Sprint Backlog.

<a id="tabla-128"></a>

**Tabla 128**

*Sprint Planning 2*

<table>
<tbody>
<tr><th>Sprint #</th><td>Sprint 2</td></tr>
<tr><th colspan="2">Sprint Planning Background</th></tr>
<tr><th>Date</th><td>2026-11-01</td></tr>
<tr><th>Time</th><td>07:00 PM</td></tr>
<tr><th>Location</th><td>Discord, canal de voz del equipo.</td></tr>
<tr><th>Prepared By</th><td>Celis Berrospi, Eslander</td></tr>
<tr><th>Attendees (to planning meeting)</th><td>Atoche Gonzales, Nicolas Fernando / Becerra Ttito, Felix Orlando / Celis Berrospi, Eslander / Morocho Pinedo, Mariana / Quispe Llacsahuanga, César Augusto</td></tr>
<tr><th>Sprint 1 Review Summary</th><td>El primer incremento documentó la Landing Page y la búsqueda y reserva del paciente. Se mantienen sus capturas y resultados históricos. Para AV2 se amplían los servicios con seguridad y cercanía, y se incorpora Flutter. La revisión técnica detectó incompatibilidades en rutas y autenticación y un error de compilación de la suite; estos hallazgos se incluyen en el backlog de cierre.</td></tr>
<tr><th>Sprint 1 Retrospective Summary</th><td>La revisión del primer incremento identifica la coordinación entre los endpoints del backend y las pantallas como un punto de mejora. Para esta iteración se organiza el trabajo en tareas cortas por historia, con un responsable por aspecto. La revisión de permisos utiliza cuentas de prueba y el cierre técnico incluye la ejecución de la suite y el registro del commit y entorno empleados.</td></tr>
<tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
<tr><th>Sprint 2 Goal</th><td>Nuestro enfoque consiste en que el paciente encuentre atención cercana, reserve con su cuenta y consulte su información, mientras el personal accede solo a las funciones de su rol. Consideramos que esto facilitará organizar la atención y seguir sus pedidos. El cumplimiento se confirmará cuando el paciente complete búsqueda y reserva sin ayuda en un máximo de cinco minutos, consulte historial y estado de pedido con datos de su cuenta, y todos los casos de acceso sin token y con rol no autorizado sean rechazados.</td></tr>
<tr><th>Sprint 2 Velocity</th><td>18 Story Points de capacidad planificada para US01, US04, US11 y US16.</td></tr>
<tr><th>Sum of Story Points</th><td>18 Story Points: US01 (3), US04 (5), US11 (5) y US16 (5), según el Product Backlog. La regresión y adecuación de US05 y US06 del Sprint 1 se controlan como tareas de continuidad y no vuelven a sumar sus puntos originales.</td></tr>
</tbody>
</table>

Los Story Points son de las historias seleccionadas y las horas, de sus tareas. Las tareas de continuidad de US05 y US06 están en el backlog, pero no vuelven a sumar sus puntos.

#### 4.2.2.2. Aspect Leaders and Collaborators

Los aspectos del Sprint son servicios y seguridad, cliente Flutter, Landing Page y validación, pruebas, e integración y coordinación. La Tabla 129 muestra el líder y los colaboradores de cada aspecto.

Nicolas coordina la integración de Flutter; Felix, las pruebas; Mariana, la Landing Page y la validación; Eslander, la coordinación y las evidencias; y César, los servicios y la seguridad. Cada líder revisa sus tareas con los colaboradores y avisa al equipo si algo bloquea la búsqueda o la reserva.

<a id="tabla-129"></a>

**Tabla 129**

*Aspect leaders y colaboradores del Sprint 2*

| Team Member (Last Name, First Name) | GitHub Username | Servicios y seguridad<br>Leader (L) / Collaborator (C) | Cliente Flutter<br>Leader (L) / Collaborator (C) | Landing Page y validación<br>Leader (L) / Collaborator (C) | Pruebas<br>Leader (L) / Collaborator (C) | Integración y coordinación<br>Leader (L) / Collaborator (C) |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Atoche Gonzales, Nicolas Fernando | `THECOMAX` | C | **L** | C | C | C |
| Becerra Ttito, Felix Orlando | `Felixb14` | C | C | C | **L** | C |
| Celis Berrospi, Eslander | `Eslander-Celis` | C | C | C | C | **L** |
| Morocho Pinedo, Mariana | `Patto04` | C | C | **L** | C | C |
| Quispe Llacsahuanga, César Augusto | `user20-bit` | **L** | C | C | C | C |

**L:** Leader. **C:** Collaborator.

#### 4.2.2.3. Sprint Backlog 2

La Tabla 130 divide las historias y las actividades adicionales en tareas, cada una con su responsable, sus horas estimadas y su estado. Antes de distribuir el APK había que tener listos los servicios, adaptar el cliente móvil y correr las pruebas.

La Figura 174 presenta el tablero del Sprint 2, con las 21 tareas de la Tabla 130 agrupadas por estado. Cada tarjeta indica la historia, la estimación y el responsable.

<a id="figura-174"></a>

**Figura 174**

*Tablero del Sprint 2 con el estado de las tareas de la Tabla 130*

![Tablero del Sprint 2 con el estado de las tareas de la Tabla 130](assets/cap4/sprint2/revision-20261111/sprint2-board.png)

**Done** son las tareas terminadas y con evidencia; **To-Review**, las que están en revisión; y **To-do**, las que faltan.

<a id="tabla-130"></a>

**Tabla 130**

*Sprint Backlog 2*

<table>
<thead>
<tr><th>Sprint #</th><th colspan="7">Sprint 2</th></tr>
<tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
<tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation<br>(Hours)</th><th>Assigned To</th><th>Status<br>(To-do / In-Process / To-Review / Done)</th></tr>
</thead>
<tbody>
<tr><td rowspan="2">—</td><td rowspan="2">Actividades adicionales del Sprint</td><td>S2-T01</td><td>Versionar los servicios REST</td><td>Conservar el prefijo /api/v1, unificar las consultas y devolver Location al crear recursos.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>S2-T02</td><td>Publicar la base del cliente Flutter</td><td>Mantener la estructura de navegación, modelos, estado y cliente HTTP publicada en 0344413.</td><td>8</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td rowspan="2">US01</td><td rowspan="2">Inicio de sesión en la aplicación móvil</td><td>S2-T03</td><td>Emitir tokens de autenticación</td><td>Exponer /api/v1/auth/tokens con token, expiresAt, userId y role.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>S2-T04</td><td>Integrar el inicio de sesión en Flutter</td><td>Sustituir /login, leer la respuesta actual del inicio de sesión y enviar Authorization en las solicitudes protegidas.</td><td>8</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td rowspan="2">US16</td><td rowspan="2">Gestión de permisos por roles</td><td>S2-T05</td><td>Aplicar autorización por rol</td><td>Restringir las operaciones administrativas y separar los permisos de pacientes y personal.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>S2-T06</td><td>Revisar permisos de extremo a extremo</td><td>Comprobar 401 sin token, 403 para el paciente y el acceso del rol autorizado desde la aplicación publicada.</td><td>4</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td rowspan="2">US05</td><td rowspan="2">Búsqueda de ópticas y disponibilidad de atención</td><td>S2-T07</td><td>Consultar ópticas por cercanía</td><td>Revisar latitud, longitud y radio, incluidos parámetros incompletos y coordenadas inválidas.</td><td>6</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>S2-T08</td><td>Conectar la búsqueda y los horarios</td><td>Usar /optical-stores con filtros y /time-slots; mostrar carga, error y ausencia de resultados.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td rowspan="2">US06</td><td rowspan="2">Reserva de cita para atención optométrica</td><td>S2-T09</td><td>Integrar la reserva autenticada</td><td>Enviar el token, patientId, opticalStoreId y timeSlotId, y mostrar la confirmación de la API.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td>S2-T10</td><td>Revisar la reserva y su duplicidad</td><td>Repetir el caso 201/Location y el rechazo 409; contrastar el resultado con la interfaz.</td><td>4</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td rowspan="1">US04</td><td rowspan="1">Consulta del historial clínico y receta</td><td>S2-T11</td><td>Conectar la consulta de historial y receta</td><td>Sustituir datos de demostración por las respuestas del paciente y gestionar el historial vacío.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td rowspan="1">US11</td><td rowspan="1">Seguimiento del estado de los pedidos</td><td>S2-T12</td><td>Conectar el seguimiento de pedidos</td><td>Consumir /patients/{patientId}/work-orders y diferenciar el estado real de los ejemplos locales.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td rowspan="9">—</td><td rowspan="9">Actividades adicionales del Sprint</td><td>S2-T13</td><td>Mejorar la Landing Page</td><td>Conservar los cambios de accesibilidad, navegación, diseño y configuración de publicación del repositorio.</td><td>6</td><td>Morocho Pinedo, Mariana</td><td>Done</td></tr>
<tr><td>S2-T14</td><td>Verificar la publicación y la descarga</td><td>Confirmar el workflow de Pages y que Descargar APK apunte a la versión que se entregará.</td><td>4</td><td>Morocho Pinedo, Mariana</td><td>Done</td></tr>
<tr><td>S2-T15</td><td>Corregir la compilación de las pruebas</td><td>Corregir las solicitudes de AuthenticationAuthorizationApiTest. La corrección c287603 está integrada y la suite compila en 71ed60c.</td><td>2</td><td>Quispe Llacsahuanga, César Augusto</td><td>Done</td></tr>
<tr><td>S2-T16</td><td>Ejecutar la suite y adjuntar reportes</td><td>Maven: 133 pruebas aprobadas el 11/11/2026 sobre 71ed60c, incluidos cuatro escenarios de aceptación. La ejecución de Flutter se revisa junto con el APK.</td><td>4</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>S2-T17</td><td>Preparar evidencias y video de ejecución</td><td>Registrar Swagger, capturas de Flutter y momentos del video con la versión probada.</td><td>6</td><td>Celis Berrospi, Eslander</td><td>To-Review</td></tr>
<tr><td>S2-T18</td><td>Integrar y publicar la aplicación Kotlin</td><td>Conectar la aplicación a /api/v1 con el token de sesión, firmar la versión 1.0 y distribuirla por Firebase App Distribution.</td><td>10</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>S2-T19</td><td>Generar y distribuir el APK</td><td>Construir e instalar el APK con la URL compatible y registrar versión, dispositivo y enlace de distribución.</td><td>4</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-Review</td></tr>
<tr><td>S2-T20</td><td>Coordinar las entrevistas de validación</td><td>Realizar tres entrevistas por segmento y registrar datos, tiempos, capturas y observaciones.</td><td>8</td><td>Morocho Pinedo, Mariana</td><td>To-Review</td></tr>
<tr><td>S2-T21</td><td>Cerrar el Sprint</td><td>Revisar resultados, tablero e Insights; actualizar el informe con los acuerdos confirmados.</td><td>4</td><td>Celis Berrospi, Eslander</td><td>To-Review</td></tr>
</tbody>
</table>

**Estimación del Sprint:** 120 horas distribuidas entre 21 tareas. César tiene 34 horas asignadas a servicios, seguridad y corrección de pruebas; Nicolas, 36 horas a Flutter e integración; Felix, 22 horas a pruebas, verificación y la aplicación Kotlin; Mariana, 18 horas a Landing Page y validación; y Eslander, 10 horas a evidencias y cierre del Sprint. Las tareas de publicación, pruebas y validación no suman Story Points.

#### 4.2.2.4. Development Evidence for Sprint Review

Los datos salen del historial de cada repositorio, con fechas en hora de Lima. Los mensajes de commit se copian tal como están y la columna Commit Message Body explica el cambio en español. La Tabla 131 muestra los avances del backend, la aplicación Kotlin, Flutter y la Landing Page.

<a id="tabla-131"></a>

**Tabla 131**

*Commits de desarrollo del Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1c5d3f7](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1c5d3f7fb1b877df3b1d562fccb7d82a0a2f3b20) | `refactor: add api v1 prefix to controllers` | Introduce el prefijo `/api/v1` en los controladores. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [c35048f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/c35048fa938a448e17c52da0a5fa1b743a509f94) | `refactor: return location header on created resources` | Devuelve el encabezado Location al crear recursos. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [a1db022](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/a1db022c903f52b2e3b3915c8c22eeb2eb50f356) | `refactor: merge optical store search routes` | Unifica la consulta y los filtros de ópticas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [5b0bbf2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/5b0bbf237ddefaa0e10592fa57e95e57a70d6cf1) | `feat: add authentication tokens endpoint` | Añade el endpoint para emitir tokens de sesión. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [f9d0964](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/f9d09646886d555c17fd64b66cad582fe08b150a) | `feat: add staff members and roles` | Incorpora usuarios de personal y sus roles. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [a5e729a](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/a5e729a45e083224028189b79f16a3022a2964d1) | `feat: add role based authorization` | Aplica autorización por rol a las operaciones protegidas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1eb0524](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1eb0524798938457b2750c6e87a73024ea823105) | `feat: add optical store location and nearby search` | Añade coordenadas y consulta de ópticas cercanas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `main` | [bf2eeb6](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/bf2eeb65883f13c8660d888e306b839e87d3fe33) | `feat; Add Flutter OptiFlow client foundation` | Publica la estructura del nuevo cliente Flutter. | 08/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `main` | [0344413](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/03444133bb4889773dda3b250c708e315bb545b6) | `feat: Add cross-platform OptiFlow Flutter app` | Añade pantallas, navegación y estado para las experiencias de paciente y personal. | 08/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [d59a496](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/d59a4963a23847a47aa5832a4d64c44b303188b6) | `feat: incorporar mejoras de heurísticas, accesibilidad y animaciones sin diseño de fondos` | Incorpora ajustes de accesibilidad y de la experiencia visual. | 05/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [753aa2b](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/753aa2b177e4c0d8c091c552b771e85e160c3775) | `ci: configure GitHub Pages workflow, add .nojekyll and .gitignore` | Configura el workflow y archivos de publicación de GitHub Pages. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [441701b](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/441701b0d71a71171c5cec979c6019640d7576ba) | `fix: page.` | Registra la revisión de la página previa a su integración. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [f339e00](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/f339e009a8720413a6c328240f3a84288c956912) | `feat: add satisfaction survey flow` | Incorpora el flujo de respuesta de encuestas de satisfacción. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [6106054](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/61060542a5229d643b238e7aef9549b390a810a1) | `feat: add production report` | Añade la consulta de métricas de producción. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [37c6808](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/37c6808f24023e0729e060335de7ffe34573371e) | `fix: let staff read patient appointments` | Permite al personal autorizado consultar las citas de un paciente. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [0d76c5b](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/0d76c5bd5ab099d019b178cf012cf897e6405118) | `feat: list quotations of a clinical record` | Lista las cotizaciones de una ficha clínica para retomarlas desde la atención. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [5cdebd5](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/5cdebd56133ac1e5a80ed7d3428ece96143f19a5) | `feat: let admins deactivate staff members` | Permite al administrador activar o desactivar a un miembro del personal. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [4a32d7d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/4a32d7df10b18b1097f9169fbbb81fe45bd0428b) | `fix: reject overlapping time slots` | Rechaza horarios que se superponen con otros de la misma óptica. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [ed683c5](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/ed683c519387efdd1d7afbbab48627a20c11d398) | `feat: assign virtual try-on models to frames` | Asocia a cada montura el modelo que usa el probador virtual. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [ddf6760](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/ddf676097a9800e37579e41795a0f5220595683a) | `fix: reject tokens of deactivated staff members` | Invalida los tokens emitidos a personal que fue desactivado. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [cf3a24e](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/cf3a24e1c18b1003bee3f1e5fde67516431188f7) | `feat: connect app to api v1` | Conecta la aplicación a los servicios /api/v1 con el token de sesión. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [ac92ecc](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/ac92ecc18982f1cda400bf4659ce94d410827481) | `refactor: reorganize packages by layer and context` | Organiza el código por capa y bounded context. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [274b3f0](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/274b3f04be8ce7dcc3afa059e6f07340b00a935a) | `refactor: use hilt for dependency injection` | Incorpora Hilt para la inyección de dependencias. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [9d7fe75](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/9d7fe751521df93779f4aacf5814cd9e17b55fca) | `feat: show staff menus by role` | Muestra al personal solo las opciones de su rol. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [98ead94](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/98ead94042ebdb26883bfcc521c79ea9711dada4) | `feat: add push notifications` | Recibe notificaciones push con Firebase Cloud Messaging. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [15706ce](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/15706ce216e6d308f390292fa9d4af363425adf3) | `feat: show optical stores on a map` | Muestra las ópticas en un mapa de OpenStreetMap. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [5dc2d17](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/5dc2d17f026e4d0249e4d24d12206304d33998de) | `feat: scan frame barcodes with the camera` | Lee el código de barras de una montura con la cámara. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [36fbccd](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/36fbccdc8ff23b733eba2aa5220a75c99d3f641a) | `feat: try frames on the face with the front camera` | Prueba monturas sobre el rostro con la cámara frontal. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [d6a6439](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/d6a64391605a27f97bf0eaf26f2228b17274ae80) | `feat: keep the last downloaded data available offline` | Guarda en Room los últimos datos descargados para consultarlos sin conexión. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [ce31259](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/ce31259a4239e98d41087e95658eacf46fe2c69b) | `fix: let staff close sales from earlier patient records` | Permite cerrar ventas pendientes de fichas anteriores del paciente. | 11/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [22bf023](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/22bf023a56300f3f66ce2ba0fdb7eb660f2f387e) | `build: sign release builds with a local keystore` | Firma la versión release con un keystore que no se guarda en el repositorio. | 11/11/2026 |

La aplicación Android en Kotlin utiliza la API `/api/v1` y se distribuyó como versión 1.0 en AV2. La primera revisión de Flutter, `0344413`, todavía necesitaba adaptar sus rutas y sesión. La Tabla 132 compara ese antecedente con `231e941`, revisado el 29/11/2026 para TB2. En el cliente actual las rutas versionadas y Bearer ya están incorporados; las pruebas de autenticación, sesión y acceso por rol forman parte de la regresión aprobada.

<a id="tabla-132"></a>

**Tabla 132**

*Evolución del contrato del cliente Flutter entre AV2 y el corte de TB2*

| Operación | Flutter `0344413`, 08/11/2026 | Flutter `231e941`, corte del 29/11/2026 | Comprobación |
|---|---|---|---|
| URL de servicios | Base sin prefijo y rutas antiguas. | Base normalizada con `/api/v1/`. | El cliente conserva una sola base y las pruebas comprueban las rutas enviadas. |
| Inicio de sesión | `POST /login`, con datos dentro de `patient`. | `POST /api/v1/auth/tokens`, con `token`, `expiresAt`, `userId` y `role`. | Las pruebas de sesión y autenticación revisan identidad, token, rol y vencimiento. |
| Búsqueda | `GET /optical-stores/search`. | `GET /api/v1/optical-stores` con filtros. | La API de Search & Booking centraliza las consultas y el caso de uso de cercanía. |
| Disponibilidad | Subruta `/availability`. | Subruta `/time-slots`. | La reserva usa el horario seleccionado y trata los conflictos 409. |
| Recursos protegidos | Llamadas sin token. | `Authorization: Bearer <token>` cuando la operación lo requiere. | Las pruebas revisan autorización y el cierre de sesión ante 401. |
| Personal y catálogo | Vistas con `DemoData` y cambios en memoria. | APIs, repositorios y casos de uso por contexto; ViewModels para clínica, venta, stock, producción y reportes. | La revisión de código y las pruebas distinguen cada operación; la matriz final se comprueba en ambos clientes. |

Fuentes del cliente actual: [HTTP compartido](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/blob/231e941c4936a82e6d0024809948073fd75d549e/lib/core/network/api_client.dart), [API de autenticación](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/blob/231e941c4936a82e6d0024809948073fd75d549e/lib/features/auth/infrastructure/auth_api.dart), [sesión](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/blob/231e941c4936a82e6d0024809948073fd75d549e/lib/features/auth/presentation/session_view_model.dart) y [Search & Booking](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/blob/231e941c4936a82e6d0024809948073fd75d549e/lib/features/searchbooking/infrastructure/search_booking_api.dart).

**Seguimiento para TB2.** Las diferencias de la Tabla 132 se corrigieron en el cliente Flutter a partir del commit [f6b4acb](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/f6b4acb5ea6ea394138ec57f2027e6904d7519d7) del 11/11/2026. La correspondencia entre cada fila y el código actual se registra en la [Tabla L1](Anexos.md#tabla-l1).

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

Las pruebas se corrieron el 11/11/2026 sobre el backend `71ed60c`, sin cambios en el código. La Tabla 133 muestra los commits de pruebas del Sprint 2.

<a id="tabla-133"></a>

**Tabla 133**

*Commits relacionados con pruebas*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [7575d66](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/7575d662e98b019e4716b90c61d7df04caa0acf0) | `test: add authentication and authorization tests` | Añade la suite de autenticación y autorización; sus correcciones posteriores ya están incluidas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1eb0524](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1eb0524798938457b2750c6e87a73024ea823105) | `feat: add optical store location and nearby search` | Incluye pruebas de coordenadas y de búsqueda por cercanía. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `main` | [0344413](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/03444133bb4889773dda3b250c708e315bb545b6) | `feat: Add cross-platform OptiFlow Flutter app` | Incluye una prueba de traducción de estados de cita, aún no se ejecuta. | 08/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [c287603](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/c287603381d0028f82cbf78d474b467525f0f2b3) | `test: fix misplaced parenthesis in auth api test` | Corrige el paréntesis de las solicitudes de autenticación para permitir la compilación. | 07/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [b4deec7](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/b4deec7649d9b75e1848e48b9fe6564ad021599a) | `test: run flyway migrations on h2 in api tests` | Prepara la ejecución de las migraciones en el entorno H2 de pruebas. | 07/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [e0b8071](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/e0b8071d12c00c540b16c19ad54f60550ac1583d) | `test: adapt multi column migrations for h2 instead of editing v5` | Adapta las migraciones de varias columnas al dialecto H2 utilizado por las pruebas. | 07/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [b428493](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/b4284936056b235b7c2cd75b5efee8e612e2baf4) | `test: fix booking rules and time slot assertions` | Ajusta las expectativas de reglas de reserva y disponibilidad. | 07/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1a3055f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1a3055f1b3776f0d8e0939f56618db0c3f3c79f1) | `test: make store agenda assertion order independent` | Evita que la prueba de agenda dependa del orden de los resultados. | 07/11/2026 |

La columna Commit Message Body explica en español cada cambio en las pruebas.

##### Suites de pruebas del Sprint 2

La Tabla 134 indica qué prueba cada suite y a qué historias pertenece.

<a id="tabla-134"></a>

**Tabla 134**

*Suites identificadas para el Sprint 2*

| Test Suite | Tipo | Clases y comportamientos relacionados | Relación con el Sprint |
|---|---|---|---|
| `JwtTokenServiceTest` | Unitaria | `JwtTokenService`: emisión, lectura y expiración de tokens. | US01, US16. |
| `AuthenticationAuthorizationApiTest` | Integración | Recurso sin token, reserva autenticada, permisos de paciente, acceso administrativo y consulta de citas ajenas. | US01, US06, US16. |
| `GeoLocationTest` | Unitaria | `GeoLocation`: distancia entre ubicaciones y distancia al mismo punto. | Ampliación de US05. |
| `GetPatientsByBirthdayQueryServiceTest` | Aplicación | `GetPatientsByBirthdayQueryService`: consulta por día y mes de cumpleaños. | Soporte a fidelización. |
| `SearchAndBookingApiTest` | Integración | Búsqueda, cercanía, validación, agenda y reserva. | US05, US06. |
| `SearchBookingAcceptanceTest` | Aceptación, Cucumber | Cuatro escenarios Gherkin de búsqueda y reserva. | US05, US06; regresión del Sprint 1. |
| `ClinicalCommercialRulesTest` y `ClinicalCommercialApiTest` | Unitaria e integración | Receta, cotización, pago y cierre de venta. | US03, US08 y US17, como regresión. |
| `ProductionTrackingRulesTest` y `ProductionTrackingApiTest` | Unitaria e integración | Transiciones de taller, entrega y trazabilidad. | US10 y US11, como regresión. |
| `StoreInventoryApiTest` | Integración | Catálogo de monturas y operaciones de inventario. | Store Management & Inventory. |
| `CheckoutApiTest` y `PaymentGatewayAdapterTest` | Integración y adaptador | Checkout y respuestas simuladas del proveedor de pagos. | Clinical & Commercial. |
| `NotificationApiTest`, `NotificationApplicationServiceTest` y suites de envío | Unitaria e integración | Persistencia, consulta, encuestas, programación y adaptador de mensajería. | Notification & Loyalty. |
| `OpenApiDocumentationTest` | Integración | Códigos de respuesta, esquemas y seguridad documental de las operaciones. | Documentación de los servicios. |
| `test/status_test.dart` del cliente Flutter | Unitaria diseñada | Traduce estados de cita del backend al modelo de la interfaz. | Consulta de citas. No se ejecutó. |

##### Resultados de ejecución

El 11/11/2026 se ejecutó `mvn -B test` sobre el backend `develop` en el commit `71ed60c`, el mismo que Render tiene activo (4.2.2.8). Maven terminó con **BUILD SUCCESS: 133 pruebas, 0 fallos, 0 errores y 0 omitidas**, distribuidas en 27 suites, en 50,5 segundos con Java 21. El total incluye los cuatro escenarios Cucumber de búsqueda y reserva. La Figura 175 muestra el cierre de la ejecución en la terminal.

<a id="figura-175"></a>

**Figura 175**

*Ejecución de mvn -B test sobre el backend 71ed60c, 11/11/2026*

![Ejecución de mvn -B test sobre el backend 71ed60c, 11/11/2026](assets/cap4/sprint2/revision-20261111/maven-tests.png)

La [ejecución 43116369654](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/actions/runs/43116369654) de GitHub Actions también terminó con `success` para el push de `71ed60c` a `develop`, mediante el workflow `ci.yml` y su job `test`. La Figura 176 muestra el resultado de integración continua.

<a id="figura-176"></a>

**Figura 176**

*Workflow de pruebas del backend 71ed60c completado correctamente*

![Workflow de pruebas del backend 71ed60c completado correctamente](assets/cap4/sprint2/revision-20261111/backend-ci.png)

**Pruebas de aceptación.** La Figura 177 muestra el reporte Cucumber de la misma ejecución: cuatro escenarios aprobados. Los archivos [búsqueda](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/blob/71ed60c117879d6ecb67c82ea8a0fca27cd5da52/src/test/resources/features/optical-store-search.feature) y [reserva](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/blob/71ed60c117879d6ecb67c82ea8a0fca27cd5da52/src/test/resources/features/appointment-booking.feature) se ejecutan mediante [SearchBookingSteps](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/blob/71ed60c117879d6ecb67c82ea8a0fca27cd5da52/src/test/java/com/optiflow/platform/searchbooking/acceptance/SearchBookingSteps.java), que utiliza la API versionada y adjunta el token en las operaciones protegidas. El [reporte HTML](assets/cap4/sprint2/revision-20261111/cucumber.html) tiene el detalle de cada paso.

<a id="figura-177"></a>

**Figura 177**

*Reporte Cucumber: cuatro escenarios de búsqueda y reserva aprobados*

![Reporte Cucumber: cuatro escenarios de búsqueda y reserva aprobados](assets/cap4/sprint2/revision-20261111/cucumber.png)

```gherkin
# language: es
@US05
Característica: Búsqueda de ópticas y disponibilidad de atención
  Como paciente
  Quiero consultar las ópticas y sus horarios disponibles
  Para elegir dónde recibir atención optométrica

  Escenario: Consulta de establecimientos y disponibilidad
    Dado que existen ópticas y sucursales registradas
    Cuando el paciente consulta los establecimientos disponibles
    Entonces obtiene la información y las direcciones de los establecimientos
    Y puede consultar los horarios disponibles de una óptica

  Escenario: Búsqueda sin establecimientos coincidentes
    Dado que ninguna óptica coincide con los criterios de búsqueda
    Cuando el paciente realiza la búsqueda
    Entonces obtiene una lista vacía de establecimientos
```

```gherkin
# language: es
@US06
Característica: Reserva de cita para atención optométrica
  Como paciente
  Quiero seleccionar un horario disponible y reservar una cita
  Para programar mi atención de manera organizada

  Escenario: Reserva exitosa de un horario disponible
    Dado que existe un paciente registrado
    Y existe un horario disponible en una óptica
    Cuando el paciente confirma la reserva de ese horario
    Entonces el servicio responde con código 201
    Y la cita queda en estado "CONFIRMED"
    Y la cita registrada puede consultarse
    Y el horario deja de estar disponible

  Escenario: Rechazo de un horario reservado por otro paciente
    Dado que existe un paciente registrado
    Y existe un horario reservado por otro paciente
    Cuando el paciente confirma la reserva de ese horario
    Entonces el servicio responde con código 409
    Y informa que el horario ya no está disponible
```

Los escenarios son de US05 y US06 y se mantienen como regresión del primer incremento. La autenticación, los roles y la cercanía se prueban con `AuthenticationAuthorizationApiTest`, `JwtTokenServiceTest`, `GeoLocationTest` y `SearchAndBookingApiTest`, que no son escenarios Gherkin.

**Comprobaciones en el servicio publicado.** Sobre Render, con `71ed60c` activo, la búsqueda de ópticas por cercanía respondió 200 y la consulta del personal sin token respondió 401 (Figuras 179 y 180, en 4.2.2.6). El mismo día se comprobó que un token emitido a un técnico deja de aceptarse, con 401, cuando el administrador lo desactiva, y que vuelve a funcionar al reactivarlo; esto lo resolvió la corrección `ddf6760`. Los casos 201, 403 y 409 de la reserva y de los permisos se prueban con `AuthenticationAuthorizationApiTest` y con los escenarios de aceptación.

##### Reproducción de la ejecución actual

Desde el backend en `develop`, commit `71ed60c`:

```powershell
mvn -B test
mvn -B -DskipTests package
```

Desde el cliente Flutter en `develop`, commit `68a352e` (versión `1.1.0+2`):

```powershell
flutter pub get
flutter analyze
flutter test
```

**Resultados de `flutter pub get`, `flutter analyze` y `flutter test`:** se ejecutaron el 27/11/2026 con Flutter 3.47.9 y Dart 3.13.7. `flutter pub get` resolvió todas las dependencias sin errores (*Got dependencies!*); `flutter analyze` terminó sin observaciones (*No issues found!*), y `flutter test` aprobó las 53 pruebas de los diez archivos de la carpeta `test` (*All tests passed!*), entre ellas las de autenticación, reserva, atención clínica, ventas, inventario, acceso por rol, sesión y estados de cita.

#### 4.2.2.6. Execution Evidence for Sprint Review

**Web Services.** El servicio publicado en Render ejecuta el commit `71ed60c`. La Figura 178 muestra su Swagger UI con OpenAPI 3.1. La Figura 179 registra la búsqueda de ópticas en un radio de 10 km con respuesta 200, y la Figura 180, el rechazo 401 de la consulta del personal sin token. Las capturas se tomaron el 11/11/2026.

<a id="figura-178"></a>

**Figura 178**

*Swagger UI del backend publicado en Render, 11/11/2026*

![Swagger UI del backend publicado en Render, 11/11/2026](assets/cap4/sprint2/revision-20261111/swagger-render.png)

<a id="figura-179"></a>

**Figura 179**

*Búsqueda de ópticas por cercanía en Render: respuesta 200*

![Búsqueda de ópticas por cercanía en Render: respuesta 200](assets/cap4/sprint2/revision-20261111/nearby-render.png)

<a id="figura-180"></a>

**Figura 180**

*Consulta del personal sin token en Render: respuesta 401*

![Consulta del personal sin token en Render: respuesta 401](assets/cap4/sprint2/revision-20261111/unauthorized-render.png)

**Aplicación Android (Kotlin).** La versión 1.0 (1), firmada para release desde `develop` (`22bf023`), se instaló en un Samsung Galaxy A06 y se conectó al backend de Render. Las Figuras 181 a 190 se tomaron el 11/11/2026 con la cuenta de paciente de prueba, cuyos datos son ficticios. Muestran el inicio, el mapa, la reserva en pasos, las citas, el seguimiento de pedidos, el catálogo, el perfil con puntos, las compras y las notificaciones.

<a id="figura-181"></a>

**Figura 181**

*Inicio del paciente con su próxima cita, aplicación Kotlin 1.0*

![Inicio del paciente con su próxima cita, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-home.png)

<a id="figura-182"></a>

**Figura 182**

*Mapa de ópticas sobre OpenStreetMap con la óptica seleccionada, aplicación Kotlin 1.0*

![Mapa de ópticas sobre OpenStreetMap con la óptica seleccionada, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-mapa-pin.png)

<a id="figura-183"></a>

**Figura 183**

*Reserva de cita: elección de la óptica, aplicación Kotlin 1.0*

![Reserva de cita: elección de la óptica, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-reserva1.png)

<a id="figura-184"></a>

**Figura 184**

*Reserva de cita: fecha y horarios disponibles, aplicación Kotlin 1.0*

![Reserva de cita: fecha y horarios disponibles, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-reserva2.png)

<a id="figura-185"></a>

**Figura 185**

*Mis citas con las reservas confirmadas, aplicación Kotlin 1.0*

![Mis citas con las reservas confirmadas, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-citas.png)

<a id="figura-186"></a>

**Figura 186**

*Seguimiento de pedidos en curso, aplicación Kotlin 1.0*

![Seguimiento de pedidos en curso, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-pedidos.png)

<a id="figura-187"></a>

**Figura 187**

*Detalle de una montura con su stock y el botón del probador virtual, aplicación Kotlin 1.0*

![Detalle de una montura con su stock y el botón del probador virtual, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-probador.png)

<a id="figura-188"></a>

**Figura 188**

*Perfil con puntos OptiFlow, salud visual y compras, aplicación Kotlin 1.0*

![Perfil con puntos OptiFlow, salud visual y compras, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-perfil.png)

<a id="figura-189"></a>

**Figura 189**

*Mis compras con sus comprobantes, aplicación Kotlin 1.0*

![Mis compras con sus comprobantes, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-compras.png)

<a id="figura-190"></a>

**Figura 190**

*Notificaciones de citas, pedidos y encuesta de satisfacción, aplicación Kotlin 1.0*

![Notificaciones de citas, pedidos y encuesta de satisfacción, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-avisos.png)

Las Figuras 191 a 201 se tomaron el mismo día con la cuenta de administrador, que tiene acceso a todas las funciones del personal: agenda, fichas, cotización y venta, escáner, inventario, producción, reportes y gestión del personal. Los otros roles ven solo las opciones de su rol.

<a id="figura-191"></a>

**Figura 191**

*Inicio del personal con la jornada, la próxima atención y las alertas, aplicación Kotlin 1.0*

![Inicio del personal con la jornada, la próxima atención y las alertas, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-home.png)

<a id="figura-192"></a>

**Figura 192**

*Agenda de citas de la óptica, aplicación Kotlin 1.0*

![Agenda de citas de la óptica, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-agenda.png)

<a id="figura-193"></a>

**Figura 193**

*Ficha del paciente con la última receta y la próxima cita, aplicación Kotlin 1.0*

![Ficha del paciente con la última receta y la próxima cita, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-ficha.png)

<a id="figura-194"></a>

**Figura 194**

*Cotización aprobada con montura y lentes, aplicación Kotlin 1.0*

![Cotización aprobada con montura y lentes, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-cotizacion.png)

<a id="figura-195"></a>

**Figura 195**

*Venta confirmada con boleta y orden de trabajo, aplicación Kotlin 1.0*

![Venta confirmada con boleta y orden de trabajo, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-venta.png)

<a id="figura-196"></a>

**Figura 196**

*Escáner de códigos de barras de monturas, aplicación Kotlin 1.0*

![Escáner de códigos de barras de monturas, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-escaner.png)

<a id="figura-197"></a>

**Figura 197**

*Producto encontrado por su SKU, con stock y precio, aplicación Kotlin 1.0*

![Producto encontrado por su SKU, con stock y precio, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-producto.png)

<a id="figura-198"></a>

**Figura 198**

*Inventario y catálogo de la óptica, aplicación Kotlin 1.0*

![Inventario y catálogo de la óptica, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-inventario.png)

<a id="figura-199"></a>

**Figura 199**

*Órdenes de trabajo por iniciar en el tablero de producción, aplicación Kotlin 1.0*

![Órdenes de trabajo por iniciar en el tablero de producción, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-ordenes.png)

<a id="figura-200"></a>

**Figura 200**

*Reportes del mes: ventas, cotizaciones y órdenes, aplicación Kotlin 1.0*

![Reportes del mes: ventas, cotizaciones y órdenes, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-reportes.png)

<a id="figura-201"></a>

**Figura 201**

*Gestión del personal: roles y desactivación, aplicación Kotlin 1.0*

![Gestión del personal: roles y desactivación, aplicación Kotlin 1.0](assets/cap4/sprint2/revision-20261111/app-s-personal.png)

**Landing Page.** Las Figuras 202 y 203 muestran la Landing Page del commit `ef1c032`, abierta localmente en escritorio y en ancho de celular.

<a id="figura-202"></a>

**Figura 202**

*Landing Page del Sprint 2 abierta localmente en escritorio*

![Landing Page del Sprint 2 abierta localmente en escritorio](assets/cap4/sprint2/landing-desktop.png)

<a id="figura-203"></a>

**Figura 203**

*Landing Page del Sprint 2 abierta localmente en ancho de celular*

![Landing Page del Sprint 2 abierta localmente en ancho de celular](assets/cap4/sprint2/landing-mobile.png)

**Aplicación Flutter.** La revisión `231e941` de `develop`, del 29/11/2026, corresponde al cliente `1.1.0+2`. Utiliza las rutas `/api/v1`, obtiene la identidad y el rol desde la sesión y añade Bearer en las solicitudes protegidas. La aplicación se organiza por contexto con APIs, repositorios, casos de uso y ViewModels; incluye atención clínica, ventas, inventario, pedidos, avisos, reportes y consulta de datos descargados. Esta revisión aprobó sus 53 pruebas automatizadas. La Tabla 132 conserva la comparación con el primer cliente `0344413`.

Para TB2, la rama de idiomas [a0c610d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a0c610d55db4d857463d23c06e2fc0b3a4a18c36) incorpora inglés de Estados Unidos y español latinoamericano. `flutter gen-l10n` terminó correctamente, el análisis no reportó observaciones y las 61 pruebas se aprobaron, incluidos ocho casos de internacionalización. Los [resultados del corte](assets/cap4/tb2/i18n/flutter-checks-20261129.json) distinguen esta revisión de la versión usada en las entrevistas de AV2.

**Capturas de Flutter:** [acceso en inglés](assets/cap4/tb2/i18n/flutter-access-en.png) y [acceso en español latinoamericano](assets/cap4/tb2/i18n/flutter-access-es-419.png), obtenidos en las pruebas de interfaz del 29/11/2026. La prueba cambia el idioma sin borrar el correo ingresado; estas imágenes corresponden a Flutter Test.

**Video de ejecución del Sprint 2:**

**Duración y momentos de búsqueda, inicio de sesión y reserva:**


#### 4.2.2.7. Services Documentation Evidence for Sprint Review

La documentación OpenAPI 3.1 publicada en Render para `71ed60c` contiene **70 operaciones sobre 61 rutas** bajo `/api/v1`. Se contaron en la especificación del 11/11/2026 e incluyen inventario, checkout, notificaciones, encuestas y reportes.

La especificación está guardada como [OpenAPI publicado en Render](assets/cap4/sprint2/revision-20261111/openapi-render.json). y se puede abrir en [Swagger UI en Render](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html). En 4.2.2.8 se muestra que ese despliegue corre el mismo commit.

La Tabla 135 muestra los endpoints principales del Sprint con su método, parámetros, autorización, ejemplo de respuesta y enlace a Swagger. La sintaxis es `<VERBO> https://logix-optiflow-back-end.onrender.com<ruta>`; localmente se usa `http://127.0.0.1:18082<ruta>`. Las rutas incluyen `/api/v1`. Los ejemplos de respuesta están resumidos.

<a id="tabla-135"></a>

**Tabla 135**

*Endpoints principales del Sprint 2*

| Endpoint / acción | Verbo HTTP | Parámetros y autorización | Response (ejemplo y explicación) | Documentación | User Story |
|---|:---:|---|---|---|---|
| `/api/v1/patients`<br>Registrar paciente | POST | Body: `name`, `email`, `phone`, `password`; `birthDate` opcional. Pública. | 201, `Location` y paciente: `{ "id": "<uuid>", "name": "Paciente", "birthDate": null }`. Devuelve datos sin contraseña; 400 para entrada inválida. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Patients/register_3) | Soporte de US05 y US06 |
| `/api/v1/auth/tokens`<br>Crear token | POST | Body: `email`, `password`. Pública. | 201, `Location` y `{ "token": "<omitido>", "expiresAt": "<instante>", "userId": "<uuid>", "role": "PATIENT" }`. 401 con credenciales inválidas. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Authentication/create) | US01, US16; soporte al paciente |
| `/api/v1/optical-stores`<br>Consultar ópticas | GET | Query opcional: `name`, `address`, `minRating`. Pública. | 200, array: `[{ "id": "<uuid>", "name": "OptiFlow Miraflores", "latitude": -12.121037, "longitude": -77.02824 }]`. `[]` si no hay coincidencias. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Optical%20Stores/list_2) | US05 |
| `/api/v1/optical-stores`<br>Consultar cercanía | GET | Query: `lat`, `lng`, `radiusKm`; ejemplo `?lat=-12.12&lng=-77.03&radiusKm=10`. Pública. | 200 con el array de ópticas del radio. 400 si faltan coordenadas o están fuera del intervalo admitido. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Optical%20Stores/list_2) | US05 |
| `/api/v1/optical-stores/{id}/time-slots`<br>Consultar horarios | GET | Path: `id` UUID de la óptica. Pública. | 200, array: `[{ "id": "<uuid>", "status": "AVAILABLE", "startDateTime": "<instante>", "endDateTime": "<instante>" }]`. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Availability/list_1) | US05, US06 |
| `/api/v1/appointments`<br>Reservar | POST | Body: `patientId`, `opticalStoreId`, `timeSlotId`. Bearer. | 201 y `Location`; `{ "id": "<uuid>", "status": "CONFIRMED", "timeSlotId": "<uuid>" }`. 409 si el horario ya fue reservado. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Appointments/book) | US06 |
| `/api/v1/patients/{patientId}/appointments`<br>Consultar citas | GET | Path: `patientId` del paciente. Bearer y reglas de acceso. | 200 con un array de citas; `[]` si no tiene reservas. 401 sin autenticación. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Patients/appointments) | US06 |
| `/api/v1/staff-members`<br>Consultar personal | GET | Sin parámetros. Bearer con rol ADMIN. | 200, array: `[{ "id": "<uuid>", "role": "SALES_ADVISOR", "active": true }]` según el esquema. Se comprobó 403 para un paciente y 200 para el administrador local. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Staff%20Members/list) | US16 |
| `/api/v1/staff-members/{id}/role`<br>Cambiar rol | PATCH | Path: `id`; body: `role`. Bearer con rol ADMIN. | 200 con el miembro actualizado: `{ "id": "<uuid>", "role": "OPTOMETRIST" }`. La aplicación Kotlin la usa en la gestión del personal del administrador. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Staff%20Members/updateRole) | US16 |
| `/api/v1/appointments/{id}/status`<br>Actualizar cita | PATCH | Path: `id`; body: `status`. Bearer. | 200 con la cita y su nuevo estado: `{ "id": "<uuid>", "status": "CANCELLED" }`. La aplicación Kotlin la usa para cancelar y completar citas. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Appointments/updateStatus_3) | US06 |
| `/api/v1/patients/{patientId}/clinical-records`<br>Consultar historial | GET | Path: `patientId`. Bearer. | 200, array: `[{ "id": "<uuid>", "patientId": "<uuid>", "medicalHistory": {}, "prescription": {} }]`; `[]` si no hay atenciones. La consulta propia devolvió 200 en el entorno local. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Clinical%20%26%20Commercial%20-%20Clinical%20Records/findByPatient_2) | US04 |
| `/api/v1/patients/{patientId}/work-orders`<br>Consultar pedidos | GET | Path: `patientId`. Bearer. | 200, array: `[{ "id": "<uuid>", "status": "PENDING", "delayed": false }]`; `[]` si no tiene órdenes. La consulta propia devolvió 200 en el entorno local. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Production%20%26%20Tracking%20-%20Work%20Orders/findByPatient) | US11 |
| `/api/v1/inventory/frames`<br>Catálogo de monturas | GET | Sin parámetros. Bearer de personal. | 200 con el catálogo; consulta ejecutada con administrador local. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Store%20Management%20%26%20Inventory%20-%20Frame%20Models/catalog) | Store Management & Inventory |
| `/api/v1/inventory/stock`<br>Stock por óptica | GET | Query: opticalStoreId. Bearer de personal. | 200 con existencias; consulta ejecutada localmente. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Store%20Management%20%26%20Inventory%20-%20Inventory/stock) | Store Management & Inventory |
| `/api/v1/suppliers`<br>Proveedores | GET | Bearer de personal. | 200 con proveedores; consulta ejecutada localmente. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Store%20Management%20%26%20Inventory%20-%20Suppliers/suppliers) | Store Management & Inventory |
| `/api/v1/reports/inventory`<br>Reporte de inventario | GET | Query: opticalStoreId, from, to. Bearer de personal. | 200 con métricas; 400 si se omite el periodo obligatorio. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Store%20Management%20%26%20Inventory%20-%20Reports/metrics_2) | Reportes de inventario |
| `/api/v1/patients/{patientId}/notifications`<br>Notificaciones del paciente | GET | Path: patientId. Bearer con reglas de acceso. | 200 con la lista; consulta propia ejecutada localmente. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Notification%20%26%20Loyalty%20-%20Notifications/findByPatient_1) | Notification & Loyalty |

**OpenAPI y código.** La especificación actual declara `201` al crear pacientes, tokens y citas, y marca qué operaciones son públicas según la configuración de seguridad. `OpenApiDocumentationTest` aprobó sus dos pruebas. Las diferencias encontradas el 08/11/2026 ya están corregidas; el [OpenAPI anterior](assets/cap4/sprint2/openapi-local.json) queda como referencia.

Ejemplo de inicio de sesión (los valores son de ejemplo):

```http
POST /api/v1/auth/tokens
Content-Type: application/json

{"email":"paciente@ejemplo.test","password":"<contraseña>"}
```

```json
{
  "token": "<token omitido>",
  "expiresAt": "<fecha y hora de expiración>",
  "userId": "<UUID del usuario>",
  "role": "PATIENT"
}
```

El cliente debe leer `userId` y `role` de esta respuesta y adjuntar el token a las llamadas protegidas. La versión anterior devolvía un objeto `patient` dentro del login; esta ya no.

##### Cambios relacionados con la documentación del Sprint 2

La Tabla 136 muestra los commits que cambiaron rutas y parámetros, y los que agregaron la documentación de inventario y reportes.

<a id="tabla-136"></a>

**Tabla 136**

*Commits que cambian la API del Sprint 2*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1c5d3f7](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1c5d3f7fb1b877df3b1d562fccb7d82a0a2f3b20) | `refactor: add api v1 prefix to controllers` | Introduce /api/v1 en los controladores y cambia la ruta base de las operaciones documentadas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [a1db022](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/a1db022c903f52b2e3b3915c8c22eeb2eb50f356) | `refactor: merge optical store search routes` | Consolida la búsqueda de ópticas en una sola operación con parámetros. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [1eb0524](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/1eb0524798938457b2750c6e87a73024ea823105) | `feat: add optical store location and nearby search` | Añade coordenadas y filtros de cercanía a los endpoints de ópticas. | 06/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [2a94c5c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/2a94c5ce84c374b34be4990bc7fc133a310eb21d) | `docs: document inventory endpoints in swagger` | Documenta los endpoints de inventario en Swagger. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [567f363](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/567f3630d55aa79c0918d663bb32ddef479da315) | `docs: document remaining endpoints in swagger` | Completa la documentación de las operaciones restantes de la API. | 09/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [0d76c5b](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/0d76c5bd5ab099d019b178cf012cf897e6405118) | `feat: list quotations of a clinical record` | Agrega la consulta de cotizaciones de una ficha clínica. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [5cdebd5](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/5cdebd56133ac1e5a80ed7d3428ece96143f19a5) | `feat: let admins deactivate staff members` | Agrega PATCH /staff-members/{id}/status. | 10/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [ed683c5](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/ed683c519387efdd1d7afbbab48627a20c11d398) | `feat: assign virtual try-on models to frames` | Agrega PATCH /inventory/frames/{sku}/try-on-model. | 11/11/2026 |

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

Las evidencias de GitHub Pages, Render y Firebase App Distribution del Sprint 1 están en 4.2.1.8. Para el Sprint 2 se indica el commit o la versión que tiene publicada cada producto.

La Tabla 137 muestra la versión de cada producto y dónde está publicada.

<a id="tabla-137"></a>

**Tabla 137**

*Versión publicada de cada producto en el Sprint 2*

| Producto | Revisión de código | Resultado | Despliegue AV2 |
|---|---|---|---|
| Landing Page | `main`, `ef1c032`; enlace de descarga en `6258035`. | [Workflow completado correctamente](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/actions/runs/42338220243) y página pública en línea el 08/11/2026. La [ejecución 43140453746](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/actions/runs/43140453746) publicó `6258035` el 11/11/2026. | Publicada; capturas en las Figuras 204 y 205. El botón de descarga enlaza el [vínculo de invitación](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8) de la versión 1.0 desde el commit `6258035`, del 11/11/2026. |
| Backend | `develop`, `71ed60c`. | 133 pruebas aprobadas, [CI exitosa](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/actions/runs/43116369654) y 70 operaciones documentadas. | `71ed60c` activo en Render desde el 11/11/2026; Swagger publicado en la Figura 178. |
| Android/Kotlin | `develop`, `22bf023`, versión 1.0 (1). | APK release firmado, instalado y probado contra Render. | Distribuida el 11/11/2026 por Firebase App Distribution al grupo `optiflow-testers`; [vínculo de invitación](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8). |
| Flutter | AV2: `0344413`; corte de TB2: `develop`, `231e941`, versión `1.1.0+2`. | Cliente versionado y regresión de 53 pruebas; rama de idiomas `a0c610d` con 61 pruebas aprobadas. | En AV2 no se distribuyó un APK de Flutter: las sesiones de validación usaron la versión Android/Kotlin 1.0 (1) de la fila anterior. El APK release de Flutter se genera con `flutter build apk --release` desde `develop`, como indica el README del repositorio. |

##### Publicación de la Landing Page

La [ejecución 42338220243](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/actions/runs/42338220243) del workflow `Deploy static content to Pages` se inició el 06/11/2026 a las 11:23 PM (America/Lima), para `main` y el commit `ef1c032`, y terminó con `success`. La Figura 204 muestra la ejecución. Los avisos que aparecen en la captura son de mantenimiento de las acciones y del parámetro `include-hidden-files`; no son errores del despliegue.

<a id="figura-204"></a>

**Figura 204**

*Workflow de GitHub Pages del commit ef1c032 completado correctamente*

![Workflow de GitHub Pages completado correctamente](assets/cap4/sprint2/workflow-pages.png)

La [Landing pública](https://bl-app-movil-1acc0238-2620-4951.github.io/Logix-OptiFlow-landing-page/) estaba en línea el 08/11/2026. La Figura 205 es una captura de esa URL; las de 4.2.2.6 se tomaron en local.

<a id="figura-205"></a>

**Figura 205**

*Landing Page pública de OptiFlow, 08/11/2026*

![Landing Page pública de OptiFlow](assets/cap4/sprint2/landing-publica.png)

##### Despliegue del backend en Render

Render ejecuta el commit `71ed60c` de `develop`. El despliegue del 11/11/2026 se hizo limpiando la caché de compilación, para que la imagen incluyera la corrección `ddf6760`. La Figura 178, de 4.2.2.6, es de ese servicio, y la [especificación publicada](assets/cap4/sprint2/revision-20261111/openapi-render.json) contiene las 70 operaciones de 4.2.2.7.

##### Distribución de la aplicación Kotlin

La versión 1.0 (1) se generó con `./gradlew assembleProdRelease`, firmada con el keystore del equipo, y se cargó el 11/11/2026 en el proyecto de Firebase `optiflow-d5022`. Se distribuyó al grupo `optiflow-testers`, con los cuatro verificadores del equipo. La Figura 206 muestra la versión, la Figura 207 muestra el [vínculo de invitación](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8) y la Figura 208 muestra el grupo. El vínculo del Sprint 1 es de otro proyecto de Firebase y solo aparece en 4.2.1.8.

<a id="figura-206"></a>

**Figura 206**

*Versión 1.0 (1) de OptiFlow Android en Firebase App Distribution*

![Versión 1.0 (1) de OptiFlow Android en Firebase App Distribution](assets/cap4/sprint2/revision-20261111/firebase-release.png)

<a id="figura-207"></a>

**Figura 207**

*Vínculo de invitación del grupo optiflow-testers*

![Vínculo de invitación del grupo optiflow-testers](assets/cap4/sprint2/revision-20261111/firebase-invite-link.png)

<a id="figura-208"></a>

**Figura 208**

*Grupo optiflow-testers con cuatro verificadores*

![Grupo optiflow-testers con cuatro verificadores](assets/cap4/sprint2/revision-20261111/firebase-testers.png)

Para distribuir Flutter se debe generar el APK de la revisión elegida con la URL compatible, instalarlo en un dispositivo y comprobar el flujo con el backend antes de cargarlo en Firebase App Distribution. La versión Flutter debe publicarse como una versión nueva y registrarse aparte de la versión Kotlin 1.0.

```powershell
flutter pub get
flutter analyze
flutter test
flutter build apk --release --dart-define="API_BASE_URL=<URL-compatible-del-backend>"
```

La Tabla 132 identifica el contrato que ya utiliza el cliente actual. La comprobación de distribución relaciona ese código con la versión instalada.

#### 4.2.2.9. Team Collaboration Insights during Sprint

La Tabla 138 muestra los commits sin merge desde el 09/10/2026 en cada rama; cada fila indica hasta qué fecha se contó. Los autores aparecen con su nombre de GitHub.

<a id="tabla-138"></a>

**Tabla 138**

*Contribuciones registradas hasta el 11/11/2026*

| Repositorio / rama | Intervalo revisado | Autor registrado | Commits sin merge | Interpretación |
|---|---|---|:---:|---|
| `Logix-OptiFlow-Back-End` / `develop` | 09/10/2026–11/11/2026 | Felixb14 | 48 | Incluidos en `71ed60c`. |
| `Logix-OptiFlow-Back-End` / `develop` | 09/10/2026–11/11/2026 | user20-bit | 18 | Incluidos en `71ed60c`. |
| `Logix-OptiFlow-Back-End` / `develop` | 09/10/2026–11/11/2026 | Patto04 | 7 | Incluidos en `71ed60c`. |
| `Logix-OptiFlow-Back-End` / `develop` | 09/10/2026–11/11/2026 | THECOMAX | 7 | Incluidos en `71ed60c`. |
| `Logix-OptiFlow-Back-End` / `develop` | 09/10/2026–11/11/2026 | Eslander-Celis | 8 | Incluidos en `71ed60c`. |
| `Logix-OptiFlow-Flutter` / `main` | 09/10/2026–10/11/2026 | user20-bit | 3 | Base del cliente y pantallas de AV2; commit `0344413`. |
| `Logix-OptiFlow-landing-page` / `main` | 09/10/2026–11/11/2026 | Patto04 | 7 | Accesibilidad, contenido y publicación; commit `ef1c032`. |
| `Logix-OptiFlow-landing-page` / `main` | 09/10/2026–11/11/2026 | Felixb14 | 1 | Botones de descarga hacia el vínculo de Firebase App Distribution; commit `6258035`. |
| `Logix-OptiFlow-Mobile` / `develop` | 09/10/2026–11/11/2026 | Felixb14 | 45 | Aplicación Kotlin conectada a `/api/v1` y versión 1.0; commit `22bf023`. |

Los 88 commits del backend abarcan seguridad, inventario, pagos, mensajería, reportes, pruebas y documentación. Entre los últimos cambios están los PR #22 y #23, que corrigen el tratamiento de errores y el acceso del personal a las citas, y el PR #30, que invalida los tokens del personal desactivado. La Landing Page se publica con GitHub Pages; Flutter tiene tres commits en `main`. Los 45 commits de la aplicación Kotlin cubren la conexión con la API, la organización por capas, los menús por rol, el mapa, el escáner, el probador, las notificaciones, el modo sin conexión y la firma del release.

Las Figuras 209, 210, 211 y 212 muestran los paneles de contribuciones de [backend](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/graphs/contributors), [Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/graphs/contributors), [Landing Page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/graphs/contributors) y [aplicación Kotlin](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/graphs/contributors). Las tres primeras se capturaron el 10/11/2026 y la de la aplicación Kotlin, el 11/11/2026. Los gráficos muestran los últimos tres meses sin merges, por eso sus totales no coinciden con los de la Tabla 138.

<a id="figura-209"></a>

**Figura 209**

*GitHub Insights: contribuciones al backend develop*

![GitHub Insights: contribuciones al backend develop](assets/cap4/sprint2/revision-20261110/backend-contributors.png)

<a id="figura-210"></a>

**Figura 210**

*GitHub Insights: contribuciones al cliente Flutter main*

![GitHub Insights: contribuciones al cliente Flutter main](assets/cap4/sprint2/revision-20261110/flutter-contributors.png)

<a id="figura-211"></a>

**Figura 211**

*GitHub Insights: contribuciones a la Landing Page main*

![GitHub Insights: contribuciones a la Landing Page main](assets/cap4/sprint2/revision-20261110/landing-contributors.png)

<a id="figura-212"></a>

**Figura 212**

*GitHub Insights: contribuciones a la aplicación Kotlin develop, 11/11/2026*

![GitHub Insights: contribuciones a la aplicación Kotlin develop, 11/11/2026](assets/cap4/sprint2/revision-20261111/mobile-contributors.png)

El backend y la aplicación Kotlin están publicados y probados. El cliente Flutter termina de conectarse a la API `/api/v1` según la Tabla 132.

<div style="break-before: page; page-break-before: always;"></div>

### 4.2.3. Sprint 3

El Sprint 3 reúne el cierre de TB2 de OptiFlow. Se mantiene la experiencia de pacientes y personal en Kotlin y Flutter sobre la API `/api/v1`, y se incorporan las tareas de idiomas, accesibilidad, términos, aprendizaje autónomo, validación y publicación. El alcance y los responsables siguen la repartición del equipo; las evidencias se asocian con la versión que se revisa.

#### 4.2.3.1. Sprint Planning 3

La Tabla 139 registra la planificación del cierre. Las horas son estimaciones del trabajo; los resultados se verifican mediante código, pruebas, capturas y sesiones de validación.

<a id="tabla-139"></a>

**Tabla 139**

*Sprint Planning 3*

<table>
<tbody>
<tr><th>Sprint #</th><td>Sprint 3 — TB2 / Release Review.</td></tr>
<tr><th colspan="2">Sprint Planning Background</th></tr>
<tr><th>Date</th><td>29/11/2026 — registro del plan de cierre.</td></tr>
<tr><th>Time</th><td>Coordinación asíncrona.</td></tr>
<tr><th>Location</th><td>Repositorios de la organización Logix en GitHub.</td></tr>
<tr><th>Prepared By</th><td>Celis Berrospi, Eslander.</td></tr>
<tr><th>Attendees (to planning meeting)</th><td>Responsables del plan: Atoche Gonzales, Nicolas Fernando; Becerra Ttito, Felix Orlando; Celis Berrospi, Eslander; Morocho Pinedo, Mariana; Quispe Llacsahuanga, César Augusto.</td></tr>
<tr><th>Sprint 2 Review Summary</th><td>Se conserva la publicación de Kotlin, la API y la Landing, junto con sus evidencias. Flutter 1.1.0+2 ya utiliza el contrato versionado, sesiones y permisos; la revisión de 231e941 aprobó 53 pruebas. Las entrevistas registradas aportan observaciones sobre navegación, reserva y selección de días. El cierre de TB2 incorpora la comprobación de ambas aplicaciones y su distribución.</td></tr>
<tr><th>Sprint 2 Retrospective Summary</th><td>El informe y el código deben revisarse con el mismo corte para evitar describir una versión anterior del cliente. Cada evidencia identifica plataforma, revisión y entorno. El trabajo se divide por tarea para que los cambios puedan revisarse sin afectar el avance de los demás integrantes.</td></tr>
<tr><th colspan="2">Sprint Goal &amp; User Stories</th></tr>
<tr><th>Sprint 3 Goal</th><td><strong>Our focus is on</strong> completing the TB2 release of OptiFlow for patients and optical-store staff. <strong>We believe it delivers</strong> a consistent, accessible and localized experience across Kotlin and Flutter, backed by the same API. <strong>This will be confirmed when</strong> the US01–US21 acceptance matrix identifies the result in each client, English and Latin American Spanish are available, terms acceptance is recorded, automated checks pass, the APKs can be installed from the distribution channel, and the validation videos and release evidence identify the reviewed versions.</td></tr>
<tr><th>Sprint 3 Velocity</th><td>Capacidad planificada: 170 horas para 23 tareas. Equivale a los 42,5 puntos de esfuerzo del reparto, donde un punto representa aproximadamente medio día. La velocidad real se calcula al revisar las historias aceptadas.</td></tr>
<tr><th>Sum of Story Points</th><td>El Product Backlog funcional US01–US21 suma 119 Story Points. El Sprint 3 revisa el cierre del conjunto y la regresión de los incrementos anteriores; esos 119 puntos no se presentan como velocidad completada ni se vuelven a sumar por tarea.</td></tr>
</tbody>
</table>

#### 4.2.3.2. Aspect Leaders and Collaborators

La Tabla 140 conserva la división de responsabilidades del plan. L identifica a quien coordina el aspecto y C a quienes colaboran o revisan los cambios.

<a id="tabla-140"></a>

**Tabla 140**

*Líderes y colaboradores del Sprint 3*

| Team Member (Last Name, First Name) | GitHub Username | Planificación y documentación | Idiomas y accesibilidad | Integración y aprendizaje autónomo | Pruebas y distribución | Diseño, validación y presentación |
|---|---|:---:|:---:|:---:|:---:|:---:|
| Atoche Gonzales, Nicolas Fernando | `THECOMAX` | C | **L** | C | C | C |
| Becerra Ttito, Felix Orlando | `Felixb14` | C | C | C | **L** | C |
| Celis Berrospi, Eslander | `Eslander-Celis` | **L** | C | C | C | C |
| Morocho Pinedo, Mariana | `Patto04` | C | C | C | C | **L** |
| Quispe Llacsahuanga, César Augusto | `user20-bit` | C | C | **L** | C | C |

La coordinación de idiomas y accesibilidad se distribuye además por producto: Becerra trabaja Kotlin; Celis, Flutter; y Atoche, la Landing y los servicios. Esta división permite revisar los mismos criterios en las tres experiencias.

#### 4.2.3.3. Sprint Backlog 3

La Tabla 141 reúne las 23 tareas del plan TB2. Las estimaciones suman 170 horas: Atoche, 36; Becerra, 36; Celis, 34; Morocho, 32; y Quispe, 32. El alcance funcional se relaciona con US01–US21; las tareas de documentación y publicación se registran como actividades adicionales.

**To-do:** tarea planificada. **In-Process:** trabajo iniciado. **To-Review:** existen avances para contrastar con sus criterios. **Done:** los criterios y la evidencia de cierre están comprobados.

<a id="tabla-141"></a>

**Tabla 141**

*Sprint Backlog 3*

<table>
<thead>
<tr><th>Sprint #</th><th colspan="7">Sprint 3</th></tr>
<tr><th colspan="2">User Story</th><th colspan="6">Work-Item / Task</th></tr>
<tr><th>Id</th><th>Title</th><th>Id</th><th>Title</th><th>Description</th><th>Estimation<br>(Hours)</th><th>Assigned To</th><th>Status<br>(To-do / In-Process / To-Review / Done)</th></tr>
</thead>
<tbody>
<tr><td>—</td><td>Organización del Sprint</td><td>A1</td><td>Planificación y colaboración</td><td>Registrar meta, responsables, backlog y actividad de GitHub.</td><td>8</td><td>Celis Berrospi, Eslander</td><td>To-Review</td></tr>
<tr><td>US01–US21</td><td>Servicios y pruebas</td><td>A2</td><td>Desarrollo, pruebas y servicios</td><td>Relacionar commits, suites y OpenAPI con las historias del Sprint 3.</td><td>12</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>US01–US21</td><td>Ejecución y publicación</td><td>A3</td><td>Evidencias del incremento</td><td>Registrar vistas finales, video, Render, Pages y APK distribuido.</td><td>8</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>US01–US21</td><td>Idiomas</td><td>B1</td><td>Idiomas del cliente Kotlin</td><td>Inglés por defecto, español latinoamericano, recursos y selector.</td><td>6</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>US01–US21</td><td>Idiomas</td><td>B2</td><td>Idiomas del cliente Flutter</td><td>Recursos ARB, en_US/es_419, preferencia guardada y pruebas.</td><td>6</td><td>Celis Berrospi, Eslander</td><td>To-Review</td></tr>
<tr><td>—</td><td>Idiomas de servicios y web</td><td>B3</td><td>Idiomas de Landing y API</td><td>Resolver textos y errores en inglés y español latinoamericano.</td><td>8</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>US01–US21</td><td>Accesibilidad</td><td>C1</td><td>Accesibilidad móvil</td><td>Revisar etiquetas, Semantics, contraste, áreas táctiles y TalkBack.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>—</td><td>Accesibilidad web</td><td>C2</td><td>Accesibilidad de la Landing</td><td>Revisar ARIA, navegación por teclado, foco y resultados de auditoría.</td><td>6</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>—</td><td>Ética y responsabilidad</td><td>D1</td><td>Términos y condiciones</td><td>Redactar términos, publicarlos y relacionarlos con ética y protección de datos.</td><td>8</td><td>Morocho Pinedo, Mariana</td><td>To-do</td></tr>
<tr><td>US02</td><td>Registro de pacientes</td><td>D2</td><td>Aceptación de términos</td><td>Exigir la aceptación de los Términos de Servicio y la Política de Privacidad antes del registro en ambos clientes.</td><td>6</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>US21</td><td>Probador virtual</td><td>E</td><td>Aprendizaje autónomo</td><td>Documentar alternativas, investigación, integración y prueba física del detector.</td><td>12</td><td>Quispe Llacsahuanga, César Augusto</td><td>To-Review</td></tr>
<tr><td>US01–US21</td><td>Integración</td><td>F1</td><td>Contrato y permisos de Flutter</td><td>Comprobar API versionada, sesión Bearer y recorridos con cuentas separadas.</td><td>12</td><td>Quispe Llacsahuanga, César Augusto</td><td>To-Review</td></tr>
<tr><td>US01–US21</td><td>Release móvil</td><td>F2</td><td>Distribución y cobertura</td><td>Construir APK firmado, distribuirlo y verificar la matriz funcional por cliente.</td><td>8</td><td>Becerra Ttito, Felix Orlando</td><td>Done</td></tr>
<tr><td>—</td><td>Historias del Sprint</td><td>G1</td><td>Spike y Technical Stories</td><td>Registrar SPI-I18N-01, historias técnicas y asignación del Product Backlog.</td><td>8</td><td>Celis Berrospi, Eslander</td><td>To-Review</td></tr>
<tr><td>—</td><td>Diseño y publicación</td><td>G2</td><td>Style Guidelines y ASO</td><td>Documentar estilos Web/Mobile y los elementos de la ficha de tienda.</td><td>8</td><td>Morocho Pinedo, Mariana</td><td>To-do</td></tr>
<tr><td>—</td><td>Cierre del informe</td><td>H1</td><td>Versiones, Insights y Student Outcome</td><td>Actualizar el registro TB2 y relacionar las acciones individuales con evidencias.</td><td>4</td><td>Celis Berrospi, Eslander</td><td>In-Process</td></tr>
<tr><td>—</td><td>Presentación del producto</td><td>H2</td><td>Videos y exposición</td><td>Publicar videos finales, tiempos y capturas, y enlazar la exposición.</td><td>8</td><td>Quispe Llacsahuanga, César Augusto</td><td>In-Process</td></tr>
<tr><td>—</td><td>Validación</td><td>H3</td><td>Entrevistas y heurísticas</td><td>Completar entre tres y cinco sesiones por segmento y revisar hallazgos.</td><td>8</td><td>Morocho Pinedo, Mariana</td><td>In-Process</td></tr>
<tr><td>—</td><td>Resultados</td><td>H4</td><td>Conclusiones y evidencias</td><td>Contrastar Lean UX con las validaciones y actualizar el alcance de Flutter.</td><td>8</td><td>Celis Berrospi, Eslander</td><td>In-Process</td></tr>
<tr><td>—</td><td>Sustento</td><td>H5</td><td>Bibliografía</td><td>Comprobar fuentes, cuartiles, fechas y citas de las publicaciones.</td><td>4</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>—</td><td>Documento final</td><td>H6</td><td>Formato y exportación</td><td>Revisar plantilla, índice, numeración, enlaces y PDF completo.</td><td>4</td><td>Atoche Gonzales, Nicolas Fernando</td><td>To-do</td></tr>
<tr><td>—</td><td>Material de exposición</td><td>H7</td><td>Keynote y Performance Report</td><td>Preparar presentación y participación con las valoraciones del equipo.</td><td>8</td><td>Morocho Pinedo, Mariana</td><td>To-do</td></tr>
<tr><td>—</td><td>Entrega</td><td>H8</td><td>Archivos y ensayo de la demo</td><td>Preparar nomenclatura, artefactos, cuentas y recorrido en celular físico.</td><td>4</td><td>Becerra Ttito, Felix Orlando</td><td>To-do</td></tr>
</tbody>
</table>

Las evidencias de desarrollo, pruebas y servicios corresponden a A2, y las de ejecución y despliegue a A3. La distribución del APK se contrasta con la matriz funcional de F2. La rama de una tarea y su commit permiten localizar el cambio que se revisa.

#### 4.2.3.4. Development Evidence for Sprint Review

Los datos salen del historial de cada repositorio entre el 12/11/2026, día siguiente al corte del Sprint 2, y el 30/11/2026, con fechas en hora de Lima. No se incluyen los commits de merge. Los mensajes de commit se copian tal como están y la columna Commit Message Body explica el cambio en español. La Landing Page registra un commit en ese periodo, del 12/11/2026, que agrega los videos del producto y del equipo.

Todos los commits de la tabla están integrados en `develop` y en `main`. Las tareas B1, B2 y D2 se desarrollaron en ramas propias y se integraron mediante pull requests que conservan los identificadores de sus commits. La versión 2.0.0 de las dos aplicaciones se publicó en `main` con los pull requests de release (Kotlin #26 y Flutter #21).

<a id="tabla-142"></a>

**Tabla 142**

*Commits de desarrollo del Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [366a4b2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/366a4b2c1db1b5fd67f76be353b56fbd10ec12e4) | `feat: add patient profile update endpoint` | Agrega `PATCH /api/v1/patients/{patientId}` para que el paciente actualice nombre, teléfono y fecha de nacimiento, con sus pruebas de acceso. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [b044248](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/b0442481faba7545a6e981f757bb650db3ff3c56) | `feat: allow sales advisor to cancel appointments` | Permite que el asesor de ventas cancele citas y comprueba el permiso en la suite de autorización. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [9540f89](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/9540f89257c09e9b0a890864087d5e0667e7356b) | `fix: patient profile, settings and booking screens` | Conecta la edición del perfil del paciente con el nuevo `PATCH /api/v1/patients/{patientId}` y corrige la configuración y la reserva. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [0e27914](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/0e27914d2b10db4e0c8c7978a4de317f5a8ae71e) | `fix: staff appointment cancel, prescription and settings` | Permite al asesor de ventas cancelar citas y corrige la receta y la configuración del personal. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [ec569c7](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/ec569c77d4465f8bf71ca3a6d28c976d946b9001) | `fix: block reschedule when stores fail to load` | Impide reprogramar una cita cuando no se pudieron cargar las ópticas. | 24/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [db26f2d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/db26f2dda40eec5bf33f2650091e32b8b81307bf) | `fix: confirm before cancelling an appointment` | Pide confirmación antes de cancelar una cita. | 24/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [3134da1](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/3134da16676368414466df9b98cc3969a6ac8810) | `fix: align alerts screen with other staff screens` | Alinea la pantalla de alertas con el resto de pantallas del personal. | 24/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [d6a6b18](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/d6a6b187aa9064707c657bc8cd49d861b16bd495) | `fix: open ready orders from alerts` | Abre las órdenes listas para entrega desde la alerta correspondiente. | 24/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [9daeef1](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/9daeef1aeb2d758886af1e6a2f2cc22e5d31cf16) | `chore: remove unused resources and functions` | Elimina recursos y funciones que ya no se usaban. | 24/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [45bc2b4](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/45bc2b495aac883aed090823365324ba05f7caba) | `chore: bump app version to 1.1` | Sube la versión de la aplicación a 1.1. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [8fc7a62](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/8fc7a6243e084e04500f03c54dbbcb9651b89399) | `feat(i18n): add english and spanish with in-app language picker` | Incorpora inglés (por defecto) y español latinoamericano con recursos de Android, selector en el acceso y en Configuración, y envío de `Accept-Language`. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [7c4569a](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/7c4569aa4f14b8dc4b797b91cd426e77bef3d96f) | `feat(auth): link registration terms and privacy policy` | Enlaza los Términos de Servicio y la Política de Privacidad desde el registro y amplía su contenido en ambos idiomas. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [77b9447](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/77b9447bb51b291315fbb494f81dd97f3b9ede61) | `fix(i18n): translate production stages and appointment time range` | Traduce las etapas del tablero de producción y el rango horario de las citas. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [b996060](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/b9960604af87076b6d4452a1fe166a4b0aeaad0c) | `test: add unit tests for network, roles and translations` | Agrega 50 pruebas JVM: red y sesión, contrato de la API, permisos por rol, reglas del dominio, casos de uso y recursos en inglés y español. | 30/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [fd1b144](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/fd1b144c338d0d6a49391ab5a7865167a46fdfd8) | `chore: bump app version to 2.0.0` | Sube la versión a 2.0.0 (código 3) y muestra en Configuración la versión real de la aplicación. | 30/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [7bf319a](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/7bf319a58a7fbc857f7b36c7d8de1dd5a6b3a868) | `refactor: organize code by bounded context with get_it` | Organiza el código por bounded context con `get_it` y un caso de uso por archivo. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [df92895](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/df92895e2b08106bd836d8d44d4b6c16caaefabd) | `refactor: split app state into view models` | Reemplaza el controlador global por ViewModels con estado inmutable por área. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [3ec741d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/3ec741d39039562ad1e2fa2efa721c024edf9f98) | `chore: replace demo data with api data` | Sustituye los datos de demostración por datos de la API. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [351bd07](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/351bd072d9e6298e824e91c456fcd60049d86e3d) | `feat: add kotlin design system` | Adopta el sistema de diseño del cliente Kotlin: colores, tipografías y componentes. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [01f8b3c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/01f8b3c4ec6c07afa4155eb1c7b0ccadb7234fb5) | `feat: add patient home and notifications` | Agrega el inicio del paciente y sus notificaciones. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [981be2f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/981be2f7864aae2f10c8d30ab55d441c728006b1) | `feat: add store search with map and location` | Agrega la búsqueda de ópticas con mapa y ubicación. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [a72ca4c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a72ca4c310b1539d58fcca99dc0fc0957dc17be2) | `feat: add frame catalog and detail` | Agrega el catálogo de monturas y su detalle. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [fbac682](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/fbac682bf6de18a692c39f44b2079c7e0070bb56) | `feat: add patient appointments flow` | Agrega el flujo de citas del paciente: reservar, reprogramar y cancelar. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [c3835bf](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/c3835bffb6daf158bff11b51000c0b60e232b57c) | `feat: use spanish material localizations` | Usa las traducciones de Material en español para fechas y diálogos. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [7862536](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/7862536a556ff163a030d93c41e6607fe73933c2) | `feat: add patient prescriptions list and detail` | Agrega la lista y el detalle de recetas del paciente. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [8195721](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/8195721dfefb8d5655ed5f2799fc743b0f5b882a) | `feat: add patient orders tracking and purchases payment` | Agrega el seguimiento de pedidos y el pago de compras del paciente. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [41eecff](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/41eecff946777d8675521ce20bb01d4a09ab2041) | `feat: add patient profile, settings and info screens` | Agrega perfil, configuración y pantallas de información del paciente. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [3d0e550](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/3d0e5501a63d7950ed67ccbc3c368c94ad77670a) | `feat: add staff home and agenda design` | Agrega el inicio y la agenda del personal. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [2fa9712](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/2fa9712a8ad489ebdcfb10a551ac8e730592c85c) | `feat: add staff patients, record and new appointment design` | Agrega pacientes, ficha y nueva cita del personal. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [0d1f3cf](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/0d1f3cf2a9982d9d0cce5b3aaa0bfa34d0ce7d4b) | `feat: add clinical care design` | Agrega la atención clínica: antecedentes y receta. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [9fdad11](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/9fdad11070068fe536bd756fb1b8c31a40be09c3) | `feat: add quote and sale design with open sales in patient record` | Agrega cotización y venta, con las ventas abiertas en la ficha del paciente. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [1fa3bd5](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/1fa3bd58e5af53c2951c7977fb8e46ac4e85d261) | `feat: add barcode scanner with camera` | Agrega el escáner de códigos de barras con la cámara. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [7cbcd35](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/7cbcd355079ae459f526fb6b8a63cc72af718ba9) | `feat: add work order tracking and production board` | Agrega el seguimiento de órdenes de trabajo y el tablero de producción. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [54f0478](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/54f0478301bd69a9f32d375a511fbaf508acd29b) | `feat: add inventory design and new frame form` | Agrega el inventario y el formulario de nueva montura. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [f6b2113](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/f6b2113ee4d519b39087fd424d537088c85309ec) | `feat: add alerts and reports design with csv export` | Agrega alertas y reportes con exportación CSV. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [789c35d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/789c35d6966a8dc3f339497d060745ad1c26867e) | `feat: add staff, suppliers and schedule management` | Agrega la gestión de personal, proveedores y horarios. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [38fc291](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/38fc291fe47a9e2ab571fb46da8e4d12e77ac3d3) | `feat: add offline cache with sqflite` | Guarda en `sqflite` las últimas lecturas para consultarlas sin conexión. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [a9ff1e6](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a9ff1e60fd001174be885a5c2230527cd4e5a545) | `fix: load patient purchases when profile opens after login` | Carga las compras del paciente al abrir el perfil después del inicio de sesión. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [98be27c](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/98be27cb0ccc6999480ada7c142d196c0de854f4) | `fix: show patient dates in Lima time` | Muestra las fechas del paciente en hora de Lima. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [1391ce1](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/1391ce123249c9f29bd9555403cef3ca353be63c) | `feat: add push notifications with firebase messaging` | Recibe notificaciones push con Firebase Cloud Messaging. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [7131386](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/713138622ec097fc7131252dd32b98faf0f162c1) | `feat: add virtual frame try-on with face detection` | Agrega el probador virtual de monturas con detección de rostro. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [17f1265](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/17f12658a74717c83539b68ac3ab504d97a264e6) | `chore: add iOS camera and location permission texts` | Agrega los textos de permiso de cámara y ubicación para iOS. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [2263b4d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/2263b4d8614ebcbd5476045b2879a764cb11898c) | `chore: add release signing, version 1.1.0 and build guide` | Agrega la firma release, la versión 1.1.0 y la guía de compilación. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [30660fe](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/30660fe88b2219bec4c7963f56e0717c1770c677) | `chore: use optiflow launcher icon and app name` | Usa el ícono y el nombre de OptiFlow en el lanzador. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [9d07c42](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/9d07c420414d295fed07ccac00429b65b02c73d1) | `fix: improve ios support` | Mejora el soporte de iOS. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [53c6d25](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/53c6d250774b17292ef986b8a791124aae9ebc65) | `fix: home card overflow` | Corrige el desborde de una tarjeta del inicio. | 26/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [2d8ef8d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/2d8ef8d336973eb2f958ec001c647c0fa28af93c) | `feat: Add staff help and agenda navigation` | Agrega la ayuda del personal y la navegación por semanas de la agenda. | 27/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [81edf5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/81edf5d98a39fe68a694487d125f36f32e9f4c39) | `feat: Fix iOS face detection in virtual try-on` | Corrige la detección de rostro del probador virtual en iOS. | 27/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [a0c610d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a0c610d55db4d857463d23c06e2fc0b3a4a18c36) | `feat(i18n): incorporar inglés y español latinoamericano en Flutter` | Incorpora inglés y español latinoamericano con recursos ARB, `gen-l10n`, preferencia guardada y pruebas de idioma. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [2117264](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/2117264e30a24d0c3a0e896c83a678f9cdf40f90) | `feat(auth): link registration terms and privacy policy` | Enlaza los Términos de Servicio y la Política de Privacidad desde el registro y amplía su contenido en ambos idiomas. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [321c805](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/321c80549abe16390a606f7eec63a1bf88228366) | `fix(i18n): translate remaining texts` | Traduce los textos que quedaban en español: etiquetas, validaciones clínicas, errores y textos de personal. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [2962631](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/2962631165dc1942be6609c7480b675614e0e4e0) | `fix(i18n): fit patient home card and tab labels in english` | Ajusta la tarjeta del inicio y las pestañas del paciente a los textos en inglés. | 30/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [408f01f](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/408f01f63469a815d5c48c68ec3bb46a0c9391f6) | `chore: bump app version to 2.0.0` | Sube la versión a 2.0.0+3. | 30/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page) | `main` | [ab60d46](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/commit/ab60d466dee48e3f34058668f61efe2256f45624) | `feat: Add product and team videos` | Agrega a la Landing Page los videos del producto y del equipo. | 12/11/2026 |

El Sprint 3 completa en Flutter las pantallas de paciente y personal que ya tenía el cliente Kotlin, con el mismo sistema de diseño y la API `/api/v1`. Los dos clientes incorporan inglés como idioma por defecto y español latinoamericano. La API responde siempre en inglés (`LocaleConfiguration`, commit `d31fb04` del 09/11/2026), y cada cliente traduce los mensajes con sus propios recursos: `strings_app.xml` en Kotlin y archivos ARB en Flutter. El backend solo agrega en este Sprint la actualización del perfil del paciente y el permiso del asesor para cancelar citas.

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

Las pruebas se ejecutaron el 29/11/2026 y el 30/11/2026 sobre las revisiones que se indican en cada caso. La Tabla 143 muestra los commits del Sprint 3 que agregan o modifican pruebas.

<a id="tabla-143"></a>

**Tabla 143**

*Commits relacionados con pruebas del Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [366a4b2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/366a4b2c1db1b5fd67f76be353b56fbd10ec12e4) | `feat: add patient profile update endpoint` | Agrega a `AuthenticationAuthorizationApiTest` los casos de actualización del propio perfil y el rechazo del perfil de otro paciente. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [b044248](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/b0442481faba7545a6e981f757bb650db3ff3c56) | `feat: allow sales advisor to cancel appointments` | Agrega a la misma suite la cancelación de citas por el asesor de ventas. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [7bf319a](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/7bf319a58a7fbc857f7b36c7d8de1dd5a6b3a868) | `refactor: organize code by bounded context with get_it` | Adapta las pruebas existentes a la nueva organización por contexto. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [df92895](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/df92895e2b08106bd836d8d44d4b6c16caaefabd) | `refactor: split app state into view models` | Ajusta las pruebas de flujos a los ViewModels por área. | 25/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter) | `develop` | [a0c610d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/a0c610d55db4d857463d23c06e2fc0b3a4a18c36) | `feat(i18n): incorporar inglés y español latinoamericano en Flutter` | Agrega `test/localization_test.dart`, con ocho pruebas de idioma por defecto, cambio de idioma y formatos regionales. | 29/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile) | `develop` | [b996060](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/commit/b9960604af87076b6d4452a1fe166a4b0aeaad0c) | `test: add unit tests for network, roles and translations` | Agrega las primeras pruebas del cliente Kotlin: 50 pruebas JVM con JUnit 4, `kotlinx-coroutines-test` y MockWebServer, en nueve suites de red, dominio e idiomas. | 30/11/2026 |

##### Suites de pruebas del Sprint 3

La Tabla 144 relaciona las suites con las historias técnicas de la Tabla TS-TB2 ([2.4.5](Capitulo2.md#tabla-ts-tb2)) y con las historias de usuario.

<a id="tabla-144"></a>

**Tabla 144**

*Suites que comprueban las historias técnicas del Sprint 3*

| Historia técnica | Suites del backend | Suites del cliente Flutter | Suites del cliente Kotlin | Resultado |
|---|---|---|---|---|
| TS-API-01. Autenticación y autorización por rol | `AuthenticationAuthorizationApiTest` (22), `JwtTokenServiceTest` (2), `ApiRequestErrorsTest` (9) | `api_auth_test.dart` (6), `controller_auth_test.dart` (3), `session_test.dart` (4), `route_access_test.dart` (4) | `AuthInterceptorTest` (4), `UnauthorizedInterceptorTest` (3), `SafeApiCallTest` (3), `RoleAccessTest` (7) | Aprobada: 401 sin token, 403 por rol, perfil propio y cancelación del asesor. |
| TS-API-02. Disponibilidad y reserva | `SearchAndBookingApiTest` (8), `AppointmentBookingRulesTest` (5), `SearchBookingAcceptanceTest` (4 escenarios), `GeoLocationTest` (2), `FromOpticalStoreQueryParamsAssemblerTest` (5), `PhoneNumberTest` (20) | `booking_flow_test.dart` (10), `status_test.dart` (1) | `SearchBookingApiTest` (9); casos de franjas y distancia de `DomainRulesTest`; casos de horarios y personal de `UseCasesTest` | Aprobada: 201 con `Location` y 409 ante un horario ya reservado. |
| TS-API-03. Historia, receta, cotización y venta | `ClinicalCommercialRulesTest` (7), `ClinicalCommercialApiTest` (3), `CheckoutApiTest` (5), `PaymentGatewayAdapterTest` (6) | `clinical_care_test.dart` (3), `commerce_test.dart` (3) | — | Aprobada. |
| TS-API-04. Catálogo, stock y movimientos | `StoreInventoryApiTest` (2) | `inventory_test.dart` (7) | Casos de alta de monturas con stock inicial de `UseCasesTest` | Aprobada. |
| TS-API-05. Órdenes de trabajo y transiciones | `ProductionTrackingRulesTest` (5), `ProductionTrackingApiTest` (3) | `staff_flows_test.dart` (8) | `ProductionApiTest` (3); casos de etapas del taller de `DomainRulesTest` | Aprobada. |
| TS-API-06. Dispositivos, avisos y preferencias | `NotificationApiTest` (4), `NotificationApplicationServiceTest` (6), `NotificationAndLoyaltyRulesTest` (4), `NotificationPersistenceIntegrationTest` (1), `SendPushNotificationHandlerTest` (3), `FirebaseMessagingAdapterTest` (2), `ScheduledNotificationDispatcherTest` (2), `BirthdayDiscountSchedulerTest` (1), `GetPatientsByBirthdayQueryServiceTest` (1) | — | — | Aprobada. |
| TS-API-07. Métricas con periodo explícito | Casos de reportes dentro de `ClinicalCommercialApiTest`, `ProductionTrackingApiTest` y `StoreInventoryApiTest`: periodo sin datos, exportación CSV y 400 cuando la fecha inicial es posterior a la final | `route_access_test.dart`: solo el administrador abre los reportes | `RoleAccessTest`: solo el administrador abre los reportes | Aprobada. |
| TS-API-08. Idioma de los mensajes y términos | `ApiRequestErrorsTest` (9) comprueba que los errores se responden en inglés aunque se pida `es-PE` | `localization_test.dart` (8) | `StringResourcesTest` (5): mismas claves y datos variables en inglés y español | Aprobada: la API responde en inglés; los clientes traducen los mensajes y exigen los términos antes del registro. |

`DataSeederTest` (1) comprueba los datos iniciales del entorno local. En Kotlin, las pruebas de la API usan MockWebServer: levantan un servidor local que responde como el backend y revisan la ruta, el verbo, los encabezados y el cuerpo de cada solicitud. Las pruebas de dominio y de casos de uso no necesitan red ni emulador.

##### Resultados de ejecución

**Backend.** El 29/11/2026 se ejecutó `mvn -B test` sobre `develop` en `05e61d2`, con Java 21.0.11 y Maven 3.9.16. Maven terminó con **BUILD SUCCESS: 135 pruebas, 0 fallos, 0 errores y 0 omitidas**, en 27 suites. Son dos pruebas más que en el Sprint 2 (133), y corresponden a los commits `366a4b2` y `b044248`. El detalle por suite está en [backend-tests-05e61d2.txt](assets/cap4/sprint3/a2/backend-tests-05e61d2.txt).

**Flutter.** El 30/11/2026, en `main`, commit `060976c` (versión 2.0.0+3), `flutter analyze` terminó sin observaciones (*No issues found!*) y `flutter test` aprobó **61 pruebas en 11 archivos** (*All tests passed!*), con Flutter 3.47.7. Son las 53 pruebas de `develop` (`231e941`) más las ocho de `localization_test.dart`. El resultado está en [flutter-tests-060976c.txt](assets/cap4/sprint3/a2/flutter-tests-060976c.txt). La misma suite ya había aprobado el 29/11/2026 en `321c805` ([flutter-tests-321c805.txt](assets/cap4/sprint3/a2/flutter-tests-321c805.txt)).

**Kotlin.** El 30/11/2026, en `main`, commit `a2bb026` (versión 2.0.0), `./gradlew :app:testLocalDebugUnitTest` terminó con **BUILD SUCCESSFUL: 50 pruebas, 0 fallos, 0 errores y 0 omitidas**, en nueve suites. El detalle por suite y por caso está en [kotlin-tests-a2bb026.txt](assets/cap4/sprint3/a2/kotlin-tests-a2bb026.txt). Además, en el emulador Pixel 8 y con el backend local se recorrieron en inglés las pantallas de paciente, optometrista y administrador, y en español las del administrador. Se comprobó lo siguiente:

- el cambio de idioma desde el acceso y desde Configuración;
- que la sesión se conserva al reiniciar la aplicación con el nuevo idioma;
- el enlace a los términos desde el registro.

Los roles de asesor de ventas y técnico comparten esas pantallas y no se recorrieron por separado; sus permisos se comprueban en `RoleAccessTest`.

##### Reproducción de la ejecución

Desde el backend en `develop`, commit `05e61d2`:

```powershell
mvn -B test
```

Desde el cliente Flutter en `main`, commit `060976c`:

```powershell
flutter pub get
flutter gen-l10n
flutter analyze
flutter test
```

Desde el cliente Kotlin en `main`, commit `a2bb026`:

```powershell
./gradlew :app:testLocalDebugUnitTest
```

El informe HTML de Kotlin queda en `app/build/reports/tests/testLocalDebugUnitTest/index.html`.

#### 4.2.3.6. Execution Evidence for Sprint Review

**Resumen del sprint.** El Sprint 3 cierra el incremento que se presenta en el Release Review del TB2. Su alcance está en el Sprint Backlog 3 (4.2.3.3). Frente al Sprint 2, el cliente Flutter pasa de la versión 1.1.0 a la 2.0.0 con las mismas pantallas de paciente y personal que Kotlin, conectadas a la API `/api/v1`, y se compila también para iOS. Las dos aplicaciones están en inglés por defecto y en español es-419, exigen aceptar los términos y condiciones al registrarse y se publican como versión 2.0.0 en Firebase App Distribution. Kotlin incorpora sus primeras 50 pruebas automatizadas y el backend agrega la actualización del perfil del paciente y la cancelación de citas por el asesor. La Landing Page también queda en inglés y español es-419, con el enlace a los términos en su pie. No se midió todavía el efecto del producto en los tiempos de la óptica, y el backend no guarda la fecha en que el paciente aceptó los términos: la aceptación se exige en el registro de cada cliente.

**Web Services.** El servicio publicado en Render ejecuta el commit `05e61d2` de `develop`. El 30/11/2026 su especificación en `/v3/api-docs` tenía las mismas 71 operaciones sobre 61 rutas que la versión local, incluido `PATCH /api/v1/patients/{patientId}`. La Figura 213 muestra su Swagger UI.

<a id="figura-213"></a>

**Figura 213**

*Swagger UI del backend publicado en Render, Sprint 3*

![Swagger UI del backend publicado en Render, Sprint 3](assets/cap4/sprint3/swagger-render.png)

**Aplicación Android (Kotlin).** La versión 2.0.0 (3), firmada para release desde `main` (`a2bb026`), se instaló en el emulador Pixel 8 con el mismo APK que se publicó en Firebase App Distribution y se conectó al backend de Render. Las vistas finales de cada rol se muestran en 4.2.2.6; en este Sprint cambian los textos, que ahora están en inglés por defecto y en español es-419, y el registro, que exige aceptar los términos (Figura 216).

**Aplicación Flutter.** La versión 2.0.0+3 (`main`, `060976c`) usa las rutas de `/api/v1`, inicia sesión con el formato de sesión actual y envía el encabezado `Authorization: Bearer` en las operaciones protegidas. Muestra pantallas distintas para el paciente y para el personal, que se probaron con cuentas separadas en un iPhone 14 Pro y en el emulador Pixel 8. En el iPhone se instaló un `.ipa` sin firmar de la misma revisión, compilado con GitHub Actions en macOS e instalado con Sideloadly.

**Landing Page.** Las Figuras 214 y 215 muestran la Landing Page del commit `ab60d46`. La primera la muestra en escritorio y en inglés, su idioma por defecto (`lang="en"`); la segunda, en ancho de celular y en español es-419 después de usar el selector de idioma. Los textos están en archivos de traducción, uno por idioma.

<a id="figura-214"></a>

**Figura 214**

*Landing Page en inglés abierta en escritorio, Sprint 3*

![Landing Page en inglés abierta en escritorio](assets/cap4/sprint3/landing%20english.png)

<a id="figura-215"></a>

**Figura 215**

*Landing Page en español es-419 abierta en ancho de celular, Sprint 3*

![Landing Page en español es-419 abierta en ancho de celular](assets/cap4/sprint3/landing-mobile-spanish.png)

##### Términos y condiciones

Los términos y condiciones se publican como una página enlazada desde el pie de la Landing Page (Figura 217) y se muestran en el registro de las aplicaciones mediante una casilla obligatoria en Kotlin y en Flutter (Figura 216). El botón para crear la cuenta no envía la solicitud mientras la casilla no esté marcada, y los enlaces de la casilla abren cada documento dentro de la aplicación. Su redacción considera la protección de los datos personales y de los datos sensibles de salud según la Ley 29733 (Congreso de la República del Perú, 2011) y los principios de conducta profesional del código de ética de la ACM (Association for Computing Machinery, 2018). El contenido completo está en el [Anexo N](Anexos.md#anexo-n-términos-y-condiciones-de-optiflow) y su relación con los códigos de ética se explica en la sección [4.5](#45-ética-y-responsabilidad-profesional).

<a id="figura-216"></a>

**Figura 216**

*Registro con la casilla de términos y condiciones en Kotlin (izquierda) y Flutter (derecha), versión 2.0.0 en inglés*

![Registro con la casilla de términos y condiciones en Kotlin y Flutter](assets/cap4/sprint3/registro-terminos-kotlin-flutter.png)

<a id="figura-217"></a>

**Figura 217**

*Pie de la Landing Page con el enlace a la página de términos y condiciones*

![Pie de la Landing Page con el enlace a términos y condiciones](assets/cap4/sprint3/pie%20de%20pagina.png)

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

La documentación OpenAPI 3.1 de `develop` en `05e61d2` contiene **71 operaciones sobre 61 rutas** bajo `/api/v1`. Se contaron el 29/11/2026 en la especificación que genera el backend local. Frente a las 70 operaciones del Sprint 2 (4.2.2.7) se agrega `PATCH /api/v1/patients/{patientId}`, y no se elimina ninguna. La especificación está guardada como [OpenAPI de 05e61d2](assets/cap4/sprint3/a2/openapi-local-05e61d2.json) y se puede abrir en [Swagger UI en Render](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html).

La Tabla 145 muestra los endpoints que cambian o que usan las tareas del Sprint 3. La sintaxis es `<VERBO> https://logix-optiflow-back-end.onrender.com<ruta>`; localmente se usa `http://127.0.0.1:8080<ruta>`. Los ejemplos de respuesta están resumidos.

<a id="tabla-145"></a>

**Tabla 145**

*Endpoints relacionados con el Sprint 3*

| Endpoint / acción | Verbo HTTP | Parámetros y autorización | Response (ejemplo y explicación) | Documentación | User Story |
|---|:---:|---|---|---|---|
| `/api/v1/patients/{patientId}`<br>Actualizar perfil | PATCH | Path: `patientId`; body: `name` (2 a 80 caracteres), `phone`, `birthDate` opcional. Bearer del propio paciente. | 200 con el paciente actualizado: `{ "id": "<uuid>", "name": "Valeria Morales", "phone": "<teléfono>" }`. 403 si el perfil es de otro paciente; 400 con datos inválidos; 404 si no existe. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Patients/updateProfile) | US02 |
| `/api/v1/appointments/{id}/status`<br>Cancelar cita | PATCH | Path: `id`; body: `status`. Bearer de paciente, optometrista o administrador y, desde este Sprint, también del asesor de ventas. | 200 con la cita y su nuevo estado: `{ "id": "<uuid>", "status": "CANCELLED" }`. 409 si la transición no es válida. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Appointments/updateStatus_4) | US06 |
| `/api/v1/patients`<br>Registrar paciente | POST | Body: `name`, `email`, `phone`, `password`; `birthDate` opcional. Pública. Los clientes solo envían la solicitud después de aceptar los términos. | 201, `Location` y paciente sin contraseña. 409 si el correo ya existe; 400 con datos inválidos. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Patients/register_3) | US02, D2 |
| `/api/v1/auth/tokens`<br>Crear token | POST | Body: `email`, `password`. Pública. Kotlin envía `Accept-Language` con el idioma elegido. | 201 con `token`, `expiresAt`, `userId` y `role`. 401 con credenciales inválidas; el mensaje llega en inglés y el cliente lo traduce. | [Swagger](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html#/Search%20%26%20Booking%20-%20Authentication/create) | US01, B1, B2 |

**Mensajes de error e idioma.** Todas las operaciones responden sus errores en inglés, sin importar el idioma que pida el cliente. Esto lo comprueba `ApiRequestErrorsTest`. El cliente Kotlin reconoce esos mensajes en `ApiErrorParser` y los muestra en el idioma elegido; Flutter hace lo mismo con sus recursos ARB. Así el contrato de la API no depende del idioma de la interfaz.

Ejemplo de actualización del perfil (los valores son de ejemplo):

```http
PATCH /api/v1/patients/{patientId}
Authorization: Bearer <token>
Content-Type: application/json

{"name":"Valeria Morales","phone":"<teléfono>","birthDate":"1998-05-14"}
```

```json
{
  "id": "<UUID del paciente>",
  "name": "Valeria Morales",
  "email": "<correo>",
  "phone": "<teléfono>",
  "birthDate": "1998-05-14",
  "createdAt": "<instante de registro>"
}
```

##### Cambios relacionados con la documentación del Sprint 3

La Tabla 146 muestra los commits del Sprint 3 que cambiaron la API documentada.

<a id="tabla-146"></a>

**Tabla 146**

*Commits que cambian la API del Sprint 3*

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [366a4b2](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/366a4b2c1db1b5fd67f76be353b56fbd10ec12e4) | `feat: add patient profile update endpoint` | Agrega `PATCH /api/v1/patients/{patientId}` y el esquema `UpdatePatientProfileRequest`. | 12/11/2026 |
| [BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End) | `develop` | [b044248](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/commit/b0442481faba7545a6e981f757bb650db3ff3c56) | `feat: allow sales advisor to cancel appointments` | Amplía los roles autorizados en `PATCH /api/v1/appointments/{id}/status`. | 12/11/2026 |
#### 4.2.3.8. Software Deployment Evidence for Sprint Review

Las evidencias de GitHub Pages, Render y Firebase App Distribution del Sprint 1 están en 4.2.1.8 y las del Sprint 2, en 4.2.2.8. Para el Sprint 3 se indica el commit o la versión final que tiene publicada cada producto en el Release Review.

La Tabla 147 muestra la versión de cada producto y dónde está publicada.

<a id="tabla-147"></a>

**Tabla 147**

*Versión publicada de cada producto en el Sprint 3*

| Producto | Revisión de código | Resultado | Despliegue Sprint 3 |
|---|---|---|---|
| Landing Page | `main`, `ab60d46`. | [Ejecución #4](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/actions/runs/43228914741) del workflow de Pages, terminada con `success`. | Publicada en GitHub Pages; capturas en las Figuras 218 y 219. |
| Backend | `develop`, `05e61d2`. | 135 pruebas aprobadas con `mvn -B test` ([detalle](assets/cap4/sprint3/a2/backend-tests-05e61d2.txt)) y 71 operaciones documentadas. | `05e61d2` activo en Render; Swagger publicado en la Figura 213. |
| Android/Kotlin | `main`, `a2bb026`, versión 2.0.0 (3). | APK release firmado (`assembleProdRelease`), con 50 pruebas aprobadas, instalado en el emulador Pixel 8 y conectado a Render. | Firebase App Distribution, versión del 30/11/2026 distribuida al grupo `optiflow-testers` (Figura 220). |
| Flutter | `main`, `060976c`, versión 2.0.0+3. | APK release firmado, con 61 pruebas aprobadas, instalado en el emulador Pixel 8 y conectado a Render; `.ipa` sin firmar de la misma revisión, probado en un iPhone 14 Pro. | Firebase App Distribution, versión del 30/11/2026 distribuida al grupo `optiflow-testers` (Figura 220). |

##### Publicación de la Landing Page

La [ejecución #4](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/actions/runs/43228914741) del workflow `Deploy static content to Pages` se inició el 12/11/2026 a las 08:36 (hora de Lima) para `main` y el commit `ab60d46`, y terminó con `success`. La Figura 218 muestra la ejecución. La [Landing pública](https://bl-app-movil-1acc0238-2620-4951.github.io/Logix-OptiFlow-landing-page/) estaba en línea el 30/11/2026; la Figura 219 es una captura de esa URL.

<a id="figura-218"></a>

**Figura 218**

*Workflow de GitHub Pages del commit del Sprint 3 completado correctamente*

![Workflow de GitHub Pages del commit del Sprint 3 completado correctamente](assets/cap4/sprint3/workflow-pages.png)

<a id="figura-219"></a>

**Figura 219**

*Landing Page pública de OptiFlow, Sprint 3*

![Landing Page pública de OptiFlow](assets/cap4/sprint3/landing%20URL.png)

##### Despliegue del backend en Render

Todo el backend se ejecuta en Render: el servicio con el commit `05e61d2` de `develop` y su base de datos PostgreSQL. La documentación de la API se publica con Swagger UI en [https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html](https://logix-optiflow-back-end.onrender.com/swagger-ui/index.html) y contiene 71 operaciones; la Figura 213 la muestra publicada en esa dirección.

##### Distribución de las aplicaciones

Las dos aplicaciones se publican en Firebase App Distribution, en el proyecto de OptiFlow, como versión 2.0.0 (código 3). Los APK se firmaron para release con el mismo certificado, se compilaron desde `main` (Kotlin `a2bb026` y Flutter `060976c`) y apuntan al backend de Render. El 30/11/2026 se subieron y se distribuyeron al grupo `optiflow-testers`, con notas de versión en inglés. La Figura 220 muestra las dos versiones en la consola, con los cuatro testers invitados, y la Tabla 148 resume cada publicación.

<a id="tabla-148"></a>

**Tabla 148**

*Versiones 2.0.0 publicadas en Firebase App Distribution*

| Aplicación | Paquete | Versión | Fecha de publicación | Enlace para testers |
|---|---|---|---|---|
| OptiFlow Android (Kotlin) | `com.logix.optiflow` | 2.0.0 (3) | 30/11/2026, 03:19 (hora de Lima) | [Invitación de Firebase App Distribution](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8) |
| OptiFlow Flutter | `com.logix.logix_optiflow` | 2.0.0+3 | 30/11/2026, 03:20 (hora de Lima) | [Invitación de Firebase App Distribution](https://appdistribution.firebase.dev/i/5e18cd4d3fbc92c8) |

El enlace de invitación pertenece al grupo de testers y da acceso a las dos aplicaciones. Para iOS, la misma revisión de Flutter se compiló en GitHub Actions con macOS como `.ipa` sin firmar (versión 2.0.0, compilación 3) y se instaló con Sideloadly en un iPhone 14 Pro.

<a id="figura-220"></a>

**Figura 220**

*Versiones 2.0.0 de Kotlin (arriba) y Flutter (abajo) distribuidas en Firebase App Distribution, 30/11/2026*

![Versiones 2.0.0 de Kotlin y Flutter en Firebase App Distribution](assets/cap4/sprint3/firebase-app-distribution-2.0.0.png)

##### Matriz de aceptación US01–US21

La Tabla 149 relaciona cada historia del Product Backlog ([Tabla 17](Capitulo2.md#tabla-17)) con la pantalla que la resuelve en cada cliente de la versión 2.0.0 y con las pruebas automatizadas que la cubren. Las pantallas se recorrieron en el emulador Pixel 8 con el backend local y las cuentas de cada rol; las que necesitan cámara, red o un iPhone se comprobaron de forma manual.

<a id="tabla-149"></a>

**Tabla 149**

*Matriz de aceptación US01–US21 por cliente, versión 2.0.0*

| User Story | Título | Kotlin (`main`, `a2bb026`) | Flutter (`main`, `060976c`) | Pruebas automatizadas | Resultado |
|---|---|---|---|---|---|
| US01 | Inicio de sesión | Acceso con selección de paciente o personal (`AuthScreen`) | Acceso con selector de idioma (`features/auth`) | `AuthInterceptorTest`, `SearchBookingApiTest`; `api_auth_test.dart` | Disponible en ambos clientes |
| US02 | Registro de pacientes | Registro del personal desde Pacientes y autorregistro con términos (Figura 216) | Registro desde Pacientes del personal y autorregistro con términos (Figura 216) | `SearchBookingApiTest`; `controller_auth_test.dart` | Disponible en ambos clientes |
| US03 | Historia clínica electrónica | Atención clínica con antecedentes y receta (`ClinicalCareScreen`) | Atención clínica (`staff_care_screens.dart`) | `clinical_care_test.dart` | Disponible en ambos clientes |
| US04 | Historial clínico y receta | Recetas del paciente (`PrescriptionScreen`) | Lista y detalle de recetas | `clinical_care_test.dart` | Disponible en ambos clientes |
| US05 | Búsqueda de ópticas | Búsqueda con mapa y ubicación (`StoreSearchScreen`, `StoreMapScreen`) | Búsqueda con mapa y ubicación | `SearchBookingApiTest`, `DomainRulesTest`; `booking_flow_test.dart` | Disponible en ambos clientes |
| US06 | Reserva de cita | Reservar, reprogramar y cancelar (`BookingScreen`, `AppointmentScreens`) | Reservar, reprogramar y cancelar | `SearchBookingApiTest`, `UseCasesTest`; `booking_flow_test.dart` | Disponible en ambos clientes |
| US07 | Escáner de inventario | Escáner con ML Kit (`BarcodeScanner`) | Escáner con la cámara (`staff_scanner_screen.dart`) | Prueba manual con cámara | Disponible en ambos clientes |
| US08 | Cotización con receta | Cotización desde la ficha (`QuoteScreens`) | Cotización desde la ficha del paciente | `commerce_test.dart` | Disponible en ambos clientes |
| US09 | Catálogo de monturas | Catálogo, detalle y nueva montura (`CatalogScreens`) | Catálogo, detalle y nueva montura | `UseCasesTest`; `inventory_test.dart` | Disponible en ambos clientes |
| US10 | Órdenes de trabajo | Tablero de producción por etapas (`WorkOrderScreen`) | Tablero de producción | `ProductionApiTest`, `DomainRulesTest`; `staff_flows_test.dart` | Disponible en ambos clientes |
| US11 | Seguimiento de pedidos | Pedidos del paciente (`OrderScreens`) | Seguimiento de pedidos | `staff_flows_test.dart` | Disponible en ambos clientes |
| US12 | Notificaciones de pedidos | Avisos y push con Firebase Cloud Messaging (`NotificationsScreen`) | Avisos y push con Firebase Cloud Messaging | Pruebas del backend (TS-API-06) | Disponible en ambos clientes |
| US13 | Recordatorios de control | Recordatorios de citas en avisos y push | Preferencia de recordatorios en Configuración | Pruebas del backend (TS-API-06) | Disponible en ambos clientes |
| US14 | Alertas de stock crítico | Alertas del administrador | Alertas del administrador | `inventory_test.dart` | Disponible en ambos clientes |
| US15 | Movimientos de inventario | Historial de movimientos por fechas | Historial de movimientos | `inventory_test.dart` | Disponible en ambos clientes |
| US16 | Permisos por roles | Gestión del personal y pantallas según el rol | Gestión del personal y rutas según el rol | `RoleAccessTest`; `route_access_test.dart` | Disponible en ambos clientes |
| US17 | Ventas y pagos | Venta y pago desde la cotización (`SaleScreen`, `PurchaseScreens`) | Venta y pago de compras | `commerce_test.dart` | Disponible en ambos clientes |
| US18 | Dashboard de métricas | Reportes del administrador con periodo | Reportes con métricas por periodo | `RoleAccessTest`; `route_access_test.dart` | Disponible en ambos clientes |
| US19 | Exportación de reportes | Exportación CSV | Exportación CSV | Pruebas del backend (TS-API-07) | Disponible en ambos clientes |
| US20 | Consulta sin conexión | Última respuesta guardada con Room | Últimas lecturas guardadas con `sqflite` | Prueba manual sin red | Disponible en ambos clientes |
| US21 | Probador virtual | Probador con detección de rostro (`FaceCamera`) | Probador con detección de rostro, probado en iPhone 14 Pro (Figura 231) | Prueba física (Tabla 158) | Disponible en ambos clientes |


#### 4.2.3.9. Team Collaboration Insights during Sprint

La Tabla 150 resume la actividad sin merges incluida en las ramas de referencia entre el 13/11/2026 y el 30/11/2026, después de AV2. Los recuentos proceden del historial de cada repositorio; no equivalen a horas ni a historias aceptadas.

<a id="tabla-150"></a>

**Tabla 150**

*Actividad registrada después de AV2, corte del 30/11/2026*

| Repositorio | Rama | Autor registrado | Commits sin merge | Alcance observado |
|---|---|---|:---:|---|
| Logix-OptiFlow-Report | `develop` | `user20-bit` | 9 | Aprendizaje autónomo, prueba del probador en iPhone, videos y campos pendientes de AV2. |
| Logix-OptiFlow-Report | `develop` | `Patto04` | 6 | Entrevistas de AV2, evaluación heurística, guías de estilo, ASO y bibliografía. |
| Logix-OptiFlow-Report | `develop` | `THECOMAX` | 4 | Entrevistas, correcciones y capturas de ejecución y despliegue. |
| Logix-OptiFlow-Report | `develop` | `Eslander-Celis` | 4 | Planificación del Sprint 3, historias técnicas, registro TB2 y resultados de Lean UX. |
| Logix-OptiFlow-Report | `develop` | `Felixb14` | 2 | Evidencias de desarrollo, pruebas y servicios, e idioma de la API. |
| Logix-OptiFlow-Flutter | `main` | `Felixb14` | 35 | Pantallas de paciente y personal, integración con la API, términos, textos en inglés y versión 2.0.0. |
| Logix-OptiFlow-Flutter | `main` | `user20-bit` | 2 | Ayuda del personal y detección de rostro en iOS. |
| Logix-OptiFlow-Flutter | `main` | `Eslander-Celis` | 1 | Inglés y español latinoamericano. |
| Logix-OptiFlow-Mobile | `main` | `Felixb14` | 11 | Correcciones de citas y alertas, idiomas, términos, 50 pruebas y versión 2.0.0. |
| Logix-OptiFlow-Back-End | `develop` | — | 0 | Sin nuevos commits; los dos cambios del Sprint son del 12/11/2026. |
| Logix-OptiFlow-landing-page | `main` | — | 0 | Sin nuevos commits; el último (`ab60d46`) es del 12/11/2026. |

Las Figuras 221 a 225 muestran los paneles Contributors de GitHub de Report, Flutter, Kotlin, backend y Landing. Los de Report, Flutter y Kotlin se capturaron el 30/11/2026, con la versión 2.0.0 ya integrada; los de backend y Landing, el 29/11/2026, porque esos repositorios no cambiaron después. Cada panel muestra su propio periodo y rama (`main` en Flutter y Landing, `develop` en los demás); por ello, sus totales pueden incluir actividad anterior al intervalo de la Tabla 150.

<a id="figura-221"></a>

**Figura 221**

*GitHub Insights del repositorio Logix-OptiFlow-Report, 30/11/2026*

![Contribuciones al repositorio Report](assets/cap4/sprint3/report-insights-20261130.png)

[Consultar el panel](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Report/graphs/contributors).

<a id="figura-222"></a>

**Figura 222**

*GitHub Insights del repositorio Logix-OptiFlow-Flutter, 30/11/2026*

![Contribuciones al repositorio Flutter](assets/cap4/sprint3/flutter-insights-20261130.png)

[Consultar el panel](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/graphs/contributors).

<a id="figura-223"></a>

**Figura 223**

*GitHub Insights del repositorio Logix-OptiFlow-Mobile (Kotlin), 30/11/2026*

![Contribuciones al repositorio Mobile](assets/cap4/sprint3/mobile-insights-20261130.png)

[Consultar el panel](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Mobile/graphs/contributors).

<a id="figura-224"></a>

**Figura 224**

*GitHub Insights del repositorio Logix-OptiFlow-Back-End, 29/11/2026*

![Contribuciones al repositorio Back-End](assets/cap4/sprint3/backend-insights-20261129.png)

[Consultar el panel](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Back-End/graphs/contributors).

<a id="figura-225"></a>

**Figura 225**

*GitHub Insights del repositorio Logix-OptiFlow-landing-page, 29/11/2026*

![Contribuciones al repositorio landing-page](assets/cap4/sprint3/landing-insights-20261129.png)

[Consultar el panel](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-landing-page/graphs/contributors).

<div style="break-before: page; page-break-before: always;"></div>

## 4.3. Validation Interviews

### 4.3.1. Diseño de entrevistas

Preguntas generales:

1.  Datos de perfil: ¿Podrías indicarme tu nombre, edad, estado civil y ocupación exacta?
2.  Contexto personal: ¿En qué distrito resides?
3.  Entorno digital: ¿Qué dispositivo utilizas con mayor frecuencia para navegar por internet y cómo describirías tu experiencia con páginas web de servicios similares (agendamiento, gestión de pedidos o atención al cliente)?

**Primer Segmento: *Staff de la óptica (Optómetras y Asesores comerciales)***

Tareas del Landing Page: explorar libremente la página, buscar las funciones que le servirían en su óptica, localizar el botón de llamada a la acción dirigido a su segmento y revisar la información disponible para decidir si probaría OptiFlow.

4.  Después de recorrer el Landing Page, explícame con tus propias palabras qué es OptiFlow, qué ofrece a una óptica y qué fue lo primero que te llamó la atención.
5.  Cuéntame cómo fue buscar en la página las funciones que te servirían en tu óptica (gestión de pacientes, inventario, cotizaciones, órdenes de trabajo): ¿dónde las buscaste, qué encontraste y qué te faltó saber?
6.  Menciona con tus palabras qué significa cada sección, menú y botón por los que pasaste, y señala cuáles interpretaste de forma distinta a lo esperado o te costó ubicar.
7.  Describe qué esperabas que ocurriera al presionar el botón de llamada a la acción dirigido a tu segmento y qué pensaste al ver adónde te llevó.
8.  ¿Qué información necesitarías ver en la página (precios, planes, testimonios, demostración del producto) para decidir probar OptiFlow en tu óptica? Cuéntame por qué.
9.  Describe cómo se ve y se lee la página en tu celular y en una computadora (texto, colores, imágenes, botones) y qué situaciones se te harían difíciles de leer o de usar.
10. Si pudieras rediseñar este Landing Page, ¿qué cambiarías, quitarías o agregarías y por qué? ¿Qué tendría que mostrar la página para que confíes en OptiFlow y contactes al equipo?

**Segundo Segmento: *Clientes de la óptica (Pacientes)***

Tareas del Landing Page: explorar libremente la página, buscar cómo reservar una cita o consultar el estado de un pedido, localizar el botón de llamada a la acción dirigido a su segmento y revisar la información disponible para decidir si usaría OptiFlow.

4.  Después de recorrer el Landing Page, explícame con tus propias palabras qué es OptiFlow, qué podrías hacer con él como paciente y qué fue lo primero que te llamó la atención.
5.  Cuéntame cómo fue buscar en la página la forma de reservar una cita o consultar el estado de tu pedido: ¿dónde lo buscaste, qué encontraste y qué te faltó saber?
6.  Menciona con tus palabras qué significa cada sección, menú y botón por los que pasaste, y señala cuáles interpretaste de forma distinta a lo esperado o te costó ubicar.
7.  Describe qué esperabas que ocurriera al presionar el botón de llamada a la acción dirigido a los clientes y qué pensaste al ver adónde te llevó.
8.  ¿Qué información o elementos (opiniones de otros usuarios, video del producto, imágenes de la aplicación) te darían confianza para registrarte? Cuéntame por qué.
9.  Describe cómo se ve y se lee la página en tu celular y en una computadora (tamaño de letra, colores, imágenes, botones) y qué dificultades imaginas que tendría un familiar de mayor edad al usarla sin ayuda.
10. Si pudieras rediseñar este Landing Page, ¿qué cambiarías, quitarías o agregarías y por qué? ¿Qué haría que quieras usar OptiFlow y recomendarlo a tus familiares o amigos?

#### Tareas de validación de la aplicación móvil

La sesión utiliza una cuenta de prueba y la versión de AV2 identificada al inicio. El participante recibe el objetivo de cada tarea y elige cómo resolverla. El entrevistador observa el recorrido y registra los comentarios sin indicar qué botón presionar. Todos usan los mismos datos de prueba para que las sesiones se puedan comparar.

**Recorrido del paciente**

1. **P01 — Acceso:** iniciar sesión y reconocer las opciones de la cuenta. Se comprueba si el participante distingue el acceso a su perfil y comprende los mensajes ante credenciales incorrectas.
2. **P02 — Búsqueda y reserva:** encontrar una óptica, consultar un horario y confirmar una cita. El resultado esperado es una confirmación visible y la posibilidad de localizar después esa cita en su listado.
3. **P03 — Historial y receta:** localizar sus antecedentes y la receta disponible. También se revisa la comprensión del mensaje mostrado cuando la cuenta no tiene registros.
4. **P04 — Seguimiento:** localizar un pedido e interpretar su estado. Se observa si el participante identifica el avance y la información disponible sobre la entrega, o comprende que todavía no tiene pedidos.

**Recorrido del personal de la óptica**

1. **S01 — Acceso por rol:** iniciar sesión con una cuenta del personal y reconocer las funciones habilitadas. También se entra con una cuenta de paciente para ver que no tenga esas funciones.
2. **S02 — Consulta del paciente:** localizar una cuenta de prueba y revisar la información clínica o las citas disponibles en la versión evaluada. Se registra si la identificación del paciente y la navegación resultan claras.
3. **S03 — Consulta operativa:** revisar una cita o una orden, interpretar su estado y ubicar la siguiente acción disponible. Los módulos de demostración se identifican al inicio del recorrido.

**Preguntas durante la sesión**

Después de cada tarea se pregunta: ¿qué intentaste hacer primero?, ¿qué esperabas que ocurriera?, ¿qué te indicó que habías terminado? y ¿en qué paso necesitaste ayuda? Al finalizar se consulta qué información fue difícil de encontrar, qué mensaje o término causó dudas y qué cambio facilitaría repetir el recorrido. Para cerrar, el participante explica qué función le sería más útil y qué tendría que mejorar antes de usar OptiFlow en su atención habitual.

**Criterios de evaluación**

Cada tarea se registra como completada sin ayuda, completada con ayuda o no completada. Se anota el tiempo empleado, el punto de bloqueo, el mensaje encontrado y el comentario del participante. El flujo P02 se cronometra desde el inicio de la búsqueda hasta la confirmación y se compara con el límite de cinco minutos del Sprint Goal.

Después de cada reserva se revisa que la cita exista en el backend. En el historial y los pedidos se revisa que los datos vengan del backend y no sean de demostración. En el acceso por rol se revisa el permiso y si el mensaje que ve el usuario se entiende. Así se sabe si una dificultad viene de la interfaz, de la integración o de los datos.

#### Alcance de la validación de AV2

En cada sesión se anota la aplicación usada, la versión del APK, el dispositivo y el commit del backend. Si se evalúa Flutter, se instala y se recorre por separado de Kotlin.

Se consideran dos participantes de cada segmento como mínimo. En el registro de cada participante se anotan nombres y apellidos, edad, distrito, fecha, versión y dispositivo, enlace del video, inicio y duración, captura representativa y resumen de sus comentarios. Sus observaciones se comparan con los problemas de usabilidad ya encontrados y se vuelven a revisar en la versión corregida.

**Cliente, versión y dispositivo usados en AV2:** aplicación Android/Kotlin, versión 1.0 (1), commit `22bf023`, instalada desde Firebase App Distribution en celulares Android y conectada al backend `71ed60c` en Render. El cliente Flutter no se utilizó en las sesiones de AV2.

<div style="break-before: page; page-break-before: always;"></div>

### 4.3.2. Registro de entrevistas

Los videos de las entrevistas anteriores están en el [Anexo H](Anexos.md#anexo-h-entrevistas-de-validación). En AV2, cada sesión se registra con la aplicación y la versión que se probaron.

**Video de entrevistas de validación:** [evidencia audiovisual en el Anexo H](Anexos.md#anexo-h-entrevistas-de-validación). La Figura 226 es una captura de ese video.

<a id="figura-226"></a>

**Figura 226**

*Captura del video de las entrevistas de validación anteriores*

![captura entrevistas.png](assets/cap3/entrevistas/captura%20entrevistas.png)

#### Registro de sesiones de AV2

La validación contempla dos entrevistas por segmento, dos con pacientes y dos con personal de óptica. La Tabla 151 registra los datos del participante, la versión evaluada y el video de cada sesión.

<a id="tabla-151"></a>

**Tabla 151**

*Registro de entrevistas de validación de AV2*

| ID | Segmento | Nombre y apellidos | Edad | Distrito                      | Fecha      | Versión / dispositivo | URL del video                                                                                               | Inicio y duración     | Resumen de tareas y comentarios                                                                      | Captura del cuadro de video |
|---|---|--------------------|------|-------------------------------|------------|-----------------------|-------------------------------------------------------------------------------------------------------------|-----------------------|------------------------------------------------------------------------------------------------------|-----------------------------|
| V2-P01 | Paciente | Juan Pablo         | 20   | Lima                          | 12/11/2026 | Android / Móvil       | [Video V2-P01](https://drive.google.com/file/d/1HvduPGEgaxsbCoU6wP-B1a5vP6F-LBwt/view?usp=sharing)    | 0:00 - 13:00 (13 min) | Explicó que la propuesta de la aplicación le pareció interesante para la reserva y gestión de citas. | [Figura 229](#figura-229)   |
| V2-P02 | Paciente | Ana Córdoba        | 47   | Villa María del Triunfo, Lima | 25/11/2026 | Android / Móvil       | [Video V2-P02](https://drive.google.com/file/d/1-d9QjnjQtGbrVn9lOCbGhwe_SVqCZGw2/view?usp=sharing) | 0:00 - 14:36 (14 min) | Tuvo algunas dificultades para navegar entre las pantallas de la aplicación. | [Figura 228](#figura-228)   |
| V2-S01 | Personal de óptica | Camila Gutiérrez   | 35   | Chorrillos, Lima              | 12/11/2026 | Android / Móvil       | [Video V2-S01](https://drive.google.com/file/d/1q51NqsGhTk0uyQjnSMAkDzWZMivnve6G/view?usp=drive_link) | 0:00 - 19:00 (19 min) | Le pareció una buena aplicación y recomendó añadir consejos de ópticas.                              | [Figura 227](#figura-227)   |
| V2-S02 | Personal de óptica | Mauro Barreto      | 45   | Chiclayo, Lambayeque          | 28/11/2026 | Android / Móvil       | [Video V2-S02](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202411521_upc_edu_pe/IQDTrE_RB5hrTYuvV2xewfk1AV-2gHNV2CisUrz3hbV8NDQ?e=VSfK5a) | 0:00 - 8:00 (8 min)   | Le pareció una buena aplicación y recomendó mejorar la selección de días.                           | [Figura 230](#figura-230)   |


**Capturas de los cuadros de video de AV2:**

<a id="figura-227"></a>

**Figura 227**

*Captura del video de la entrevista V2-S01 de AV2 (Camila Gutiérrez - Personal de óptica)*

![Entrevista 1](assets/cap4/entrevistas/entrevista_1.jpg)

<a id="figura-228"></a>

**Figura 228**

*Captura del video de la entrevista V2-P02 de AV2 (Ana Córdoba - Paciente)*

![Entrevista 3](assets/cap4/entrevistas/entrevista_3.png)

<a id="figura-229"></a>

**Figura 229**

*Captura del video de la entrevista V2-P01 de AV2 (Juan Pablo - Paciente)*

![Entrevista 2](assets/cap4/entrevistas/entrevista_2.jpg)

<a id="figura-230"></a>

**Figura 230**

*Captura del video de la entrevista V2-S02 de AV2 (Mauro Barreto - Personal de óptica)*

![Entrevista 2 de óptica](assets/cap4/entrevistas/entrevista_2_optica.jpg)

<div style="break-before: page; page-break-before: always;"></div>

### 4.3.3. Evaluaciones según heurísticas

La evaluación de OptiFlow considera las diez heurísticas de usabilidad de Jakob Nielsen para las experiencias del paciente y del personal de óptica. Las Tablas 152 y 153 muestran las observaciones y recomendaciones de los recorridos en la aplicación Android/Kotlin. Las capturas y el detalle de cada hallazgo están en el [Anexo K](Anexos.md#anexo-k-registro-de-evaluación-heurística).

#### OptiFlow - Pacientes

<a id="tabla-152"></a>

**Tabla 152**

*Evaluación heurística de la experiencia del paciente*

| Heurística | Descripción | Observaciones en la experiencia del paciente | Recomendaciones de mejora |
|---|---|---|---|
| **Visibilidad del estado del sistema** | Comunicar qué ocurrió y mostrar el estado de la información que consulta el usuario. | En Inicio se muestran dos recetas activas y un pedido en camino para una cuenta nueva; el número de recetas tampoco coincide con Perfil ([problema 12](Anexos.md#problema-12)). | Obtener los contadores de la cuenta autenticada y mostrar un estado vacío cuando no existan registros. |
| **Correspondencia entre el sistema y el mundo real** | Usar términos, fechas y formatos cercanos a la experiencia del usuario. | Los accesos “Mis recetas”, “Mis pedidos” e “Historial” usan términos relacionados con la atención óptica y aparecen agrupados en Inicio (ver [captura](Anexos.md#figura-k11)). | Mantener estos nombres en el menú, los títulos y las respuestas del servicio. |
| **Control y libertad del usuario** | Permitir salir de un flujo y corregir o deshacer una acción. | La cancelación de una cita se realiza con un toque y vuelve al listado; no ofrece confirmación ni una opción para deshacer ([problema 7](Anexos.md#problema-7)). | Pedir confirmación con la fecha y hora de la cita y permitir volver al detalle sin cancelarla. |
| **Consistencia y estándares** | Dar el mismo nombre y comportamiento a elementos que cumplen la misma función. | Inicio y Perfil presentan cantidades distintas para las recetas de una misma cuenta ([problema 12](Anexos.md#problema-12)). | Usar una misma fuente de datos y actualizar ambas pantallas después de cada cambio. |
| **Prevención de errores** | Anticipar equivocaciones antes de confirmar cambios o registrar información. | La acción “Cancelar cita” libera el horario inmediatamente, lo que permite una cancelación accidental ([problema 7](Anexos.md#problema-7)). | Separar la selección de la acción y su confirmación; impedir envíos repetidos mientras se procesa la solicitud. |
| **Reconocimiento antes que recuerdo** | Mantener las opciones y los datos necesarios a la vista durante la tarea. | La barra inferior identifica Inicio, Buscar, Citas, Pedidos y Perfil. En cambio, algunos botones de solo ícono carecen de etiqueta accesible ([problema 14](Anexos.md#problema-14)). | Conservar los rótulos de navegación y añadir descripciones para campana, volver y configuración. |
| **Flexibilidad y eficiencia de uso** | Facilitar las tareas frecuentes y evitar pasos que no aportan al recorrido. | Inicio incluye accesos directos a recetas, pedidos e historial. Los contadores incorrectos dificultan decidir qué información revisar ([problema 12](Anexos.md#problema-12)). | Mantener los accesos y mostrar cantidades reales para que conduzcan a información de la misma cuenta. |
| **Estética y diseño minimalista** | Priorizar el contenido útil y reducir elementos que compiten con la tarea. | La pantalla inicial reúne una promoción de prueba virtual, la próxima cita, accesos rápidos y monturas destacadas (ver [captura](Anexos.md#figura-k11)). | Dar prioridad a la próxima cita y al seguimiento; mantener las promociones por debajo de las tareas de atención. |
| **Ayuda para reconocer, diagnosticar y recuperarse de errores** | Explicar el problema y ofrecer una forma concreta de resolverlo. | Tras cancelar se muestra “Cita cancelada”, pero la acción no se puede revertir desde ese mensaje ([problema 7](Anexos.md#problema-7)). | Ofrecer una salida desde la confirmación y explicar cómo volver a reservar cuando la cancelación ya se haya registrado. |
| **Ayuda y documentación** | Ofrecer orientación accesible desde el punto en que el usuario la necesita. | Las opciones de ayuda y documentación llevan a Configuración o no abren contenido ([problema 11](Anexos.md#problema-11)). | Incluir ayuda para reserva, cancelación y consulta de pedidos, con un canal de contacto visible. |

#### OptiFlow - Personal de óptica

<a id="tabla-153"></a>

**Tabla 153**

*Evaluación heurística de la experiencia del personal de óptica*

| Heurística | Descripción | Observaciones en la experiencia del personal de óptica | Recomendaciones de mejora |
|---|---|---|---|
| **Visibilidad del estado del sistema** | Comunicar qué ocurrió y mostrar el estado de la información que consulta el usuario. | Nueva cita presenta un horario seleccionado, pero conserva una fecha fija de junio de 2025 y no permite cambiarla ([problema 8](Anexos.md#problema-8)). | Mostrar la fecha elegida y la disponibilidad del servicio; actualizar el resumen antes de confirmar. |
| **Correspondencia entre el sistema y el mundo real** | Usar términos, fechas y formatos cercanos a la experiencia del usuario. | El registro de pacientes usa ejemplos de teléfono y RUT de Chile; cotizaciones y reportes muestran montos con “$” ([problemas 9](Anexos.md#problema-9) y [15](Anexos.md#problema-15)). | Usar ejemplos de DNI o CE, teléfono peruano y montos en soles con configuración regional es-PE. |
| **Control y libertad del usuario** | Permitir salir de un flujo y corregir o deshacer una acción. | Los campos Servicio, Óptica/sucursal y Fecha parecen selectores, pero no responden al tocarlos ([problema 8](Anexos.md#problema-8)). | Permitir cambiar cada selección y regresar a la agenda sin guardar una cita. |
| **Consistencia y estándares** | Dar el mismo nombre y comportamiento a elementos que cumplen la misma función. | El acceso “Nuevo paciente” abre una pantalla titulada “Nuevo Cliente”, cuyo encabezado vuelve a decir “Registro rápido de paciente” ([problema 10](Anexos.md#problema-10)). | Usar “paciente” en el acceso, el título, los campos y la confirmación del registro. |
| **Prevención de errores** | Anticipar equivocaciones antes de confirmar cambios o registrar información. | Los ejemplos de datos extranjeros pueden inducir al personal a registrar información con un formato incorrecto ([problema 9](Anexos.md#problema-9)). | Acompañar cada campo con un ejemplo local y validar el formato antes de guardar. |
| **Reconocimiento antes que recuerdo** | Mantener las opciones y los datos necesarios a la vista durante la tarea. | Nueva cita mantiene visibles el paciente, el servicio, la sucursal, la fecha y las horas en una sola pantalla (ver [captura](Anexos.md#figura-k8)). | Conservar el resumen de la selección e identificar los datos que faltan antes de habilitar la confirmación. |
| **Flexibilidad y eficiencia de uso** | Facilitar las tareas frecuentes y evitar pasos que no aportan al recorrido. | La fecha y la sucursal fijas impiden adaptar la reserva a otra atención desde el mismo formulario ([problema 8](Anexos.md#problema-8)). | Cargar los horarios disponibles según la sede y la fecha, evitando que el personal tenga que reiniciar el recorrido. |
| **Estética y diseño minimalista** | Priorizar el contenido útil y reducir elementos que compiten con la tarea. | El formulario Nueva cita organiza los datos en una columna y presenta una acción principal de confirmación al final (ver [captura](Anexos.md#figura-k8)). | Mantener esta jerarquía y limitar las indicaciones secundarias a las que ayudan a completar la reserva. |
| **Ayuda para reconocer, diagnosticar y recuperarse de errores** | Explicar el problema y ofrecer una forma concreta de resolverlo. | El registro de hallazgos no documenta mensajes de error al guardar pacientes o cotizaciones. | Comprobar los mensajes de campo inválido, horario ocupado y fallo de conexión; indicar cómo corregir el dato sin perder lo ingresado. |
| **Ayuda y documentación** | Ofrecer orientación accesible desde el punto en que el usuario la necesita. | En el menú Más, la opción de ayuda y documentación no abre contenido ([problema 11](Anexos.md#problema-11)). | Incorporar instrucciones breves para registrar pacientes, agendar citas, generar cotizaciones y consultar soporte. |

<div style="break-before: page; page-break-before: always;"></div>

## 4.4. Autonomous Learning Feature

Como feature de aprendizaje autónomo se eligió la detección de rostros en el dispositivo con Google ML Kit (Google, s. f.-h), aplicada al probador virtual de monturas (US21) del cliente Flutter en iOS. El curso trabajó Kotlin, Flutter, los Web Services y la distribución de la aplicación, pero no el análisis de la cámara en tiempo real con modelos de visión que se ejecutan en el celular.

El probador virtual se integró primero en Android. La aplicación Kotlin usa `com.google.mlkit:face-detection` 16.1.7 desde el Sprint 2 y el cliente Flutter incorporó el paquete `google_mlkit_face_detection` 1.0.3 con el commit [7131386](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/713138622ec097fc7131252dd32b98faf0f162c1) (26/11/2026, Becerra Ttito, Felix Orlando). En iOS, la cámara se abría pero el detector no devolvía rostros, por lo que la montura no se dibujaba. Quispe Llacsahuanga, César Augusto investigó el problema y lo resolvió en el commit [81edf5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/81edf5d98a39fe68a694487d125f36f32e9f4c39), integrado en `develop` con el PR #17 en la revisión [231e941](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/231e941c4936a82e6d0024809948073fd75d549e) (29/11/2026).

<div style="break-before: page; page-break-before: always;"></div>

### 4.4.1. Alternativas evaluadas

Se compararon tres opciones de Google para ubicar una montura sobre el rostro. La Tabla 154 resume los criterios revisados en la documentación de cada una.

<a id="tabla-154"></a>

**Tabla 154**

*Comparación de alternativas para la detección del rostro en el probador virtual*

| Criterio | ML Kit Face Detection | MediaPipe Face Landmarker | ARCore Augmented Faces |
|---|---|---|---|
| Plataformas y Flutter | Android e iOS. En Flutter se usa el paquete `google_mlkit_face_detection`, publicado por flutter-ml.dev (flutter-ml.dev, s. f.). | Android, iOS, web y Python; para Flutter ofrece el paquete `mediapipe_vision` (Google, s. f.-d). | Android, iOS, Unity y Unreal Engine (Google, s. f.-a). La guía no incluye una opción para Flutter. |
| Datos del rostro | Coordenadas de ojos, orejas, mejillas, nariz y boca, contornos y ángulos de giro de la cabeza (Google, s. f.-c). | 478 puntos 3D del rostro y 52 coeficientes de expresión. | Malla 3D de 468 puntos y poses por región del rostro. |
| Ejecución | En el celular y en tiempo real, sin enviar imágenes al backend. | En el celular. | Dentro de una sesión de realidad aumentada de ARCore. |
| Ajuste al probador | Con la posición de los ojos y el giro de la cabeza basta para ubicar, escalar e inclinar la montura. | Entrega muchos más puntos de los que usa el probador; habría que rehacer el cálculo de la montura. | Está pensada para modelos 3D sobre una malla; exigiría rehacer el probador y sus monturas. |
| Experiencia del equipo | Ya se usa en la aplicación Kotlin con la misma lógica de ojos. | Nueva para el equipo. | Nueva para el equipo. |
| Decisión | **Elegida.** Mantiene la misma lógica en Kotlin y Flutter. | Descartada para este incremento. | Descartada para este incremento. |

<div style="break-before: page; page-break-before: always;"></div>

### 4.4.2. Spike Story

La Tabla 155 presenta la Spike Story que guió la investigación, con su contexto, criterios de aceptación y Definition of Done.

<a id="tabla-155"></a>

**Tabla 155**

*Spike Story de la detección de rostros en iOS*

| Campo | Contenido |
|---|---|
| ID | SP01 |
| Contexto | El probador virtual (US21) detecta el rostro en Android, pero en iOS el detector no devuelve rostros. No se sabe si la causa está en la configuración del proyecto iOS, en el formato de los cuadros de la cámara o en el paquete de Flutter. |
| Historia | **Como** desarrollador del cliente Flutter, **quiero** investigar cómo ejecutar ML Kit Face Detection en iOS **para** que el probador virtual ubique la montura igual que en Android. |
| Criterios de aceptación | **Escenario 1:** Detección en iOS. **Dado que** el cliente se ejecuta en un iPhone con cámara frontal, **cuando** el detector procesa los cuadros de la cámara, **entonces** devuelve la posición de ambos ojos del rostro principal.<br><br>**Escenario 2:** Coordenadas consistentes. **Dado que** el detector devuelve los ojos, **cuando** el cliente convierte las coordenadas a la vista de la cámara, **entonces** las posiciones coinciden con el rostro sin giros ni reflejos de más, en iOS y en Android.<br><br>**Escenario 3:** Fallas repetidas. **Dado que** el detector falla en quince cuadros seguidos, **cuando** ocurre la última falla, **entonces** el cliente informa el error una sola vez y deja de esperar el rostro. |
| Definition of Done | La causa queda documentada; el cambio está en un commit identificable ([81edf5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/81edf5d98a39fe68a694487d125f36f32e9f4c39)); `flutter analyze` no reporta observaciones y `flutter test` se aprueba; el probador se prueba en un iPhone físico con captura; otro integrante revisa e integra el Pull Request (PR #17). |
| Tiempo asignado | Unas 6 horas, con pausas, el 27/11/2026. |

<div style="break-before: page; page-break-before: always;"></div>

### 4.4.3. Proceso de aprendizaje y hallazgos

La investigación partió de la guía de ML Kit (Google, s. f.-c) y de la página del paquete en pub.dev (flutter-ml.dev, s. f.). La Tabla 156 relaciona cada hallazgo con el cambio aplicado en el commit [81edf5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/81edf5d98a39fe68a694487d125f36f32e9f4c39).

<a id="tabla-156"></a>

**Tabla 156**

*Hallazgos de la investigación y cambios aplicados*

| Hallazgo | Qué se aprendió | Cambio aplicado |
|---|---|---|
| Recursos del modelo | En iOS, el detector necesita el paquete de recursos `GoogleMVFaceDetectorResources.bundle` dentro de la aplicación, como indica la guía del paquete. | Se copiaron los doce archivos del modelo en `ios/Runner/GoogleMVFaceDetectorResources.bundle`, se agregaron a los recursos de `Runner` en `project.pbxproj` y se marcaron como binarios en `.gitattributes`. |
| Enlazado del SDK | La guía del paquete pide las opciones de enlazado `-ObjC` y `-all_load` cuando las dependencias de iOS se integran con Swift Package Manager. | Se agregaron a `OTHER_LDFLAGS` en las configuraciones Debug, Release y Profile. |
| Orientación de los cuadros | En iOS, el plugin `camera` entrega cada cuadro derecho y en espejo, y ML Kit para iOS no usa la rotación que se le pasa. En Android, el cuadro llega acostado según el sensor. | En iOS se envía una rotación de 0° y no se vuelve a reflejar la imagen; en Android se conservan la orientación del sensor y el reflejo de la cámara frontal. |
| Diagnóstico en el celular | Los errores del detector se descartaban sin registro, por lo que no se sabía por qué no aparecía el rostro. | Se agregó el modo `--dart-define=TRYON_DEBUG=true`, que muestra los cuadros analizados, los rostros vistos, los fallos seguidos, el tamaño, formato y rotación del cuadro y el último error. Tras quince fallos seguidos, `onDetectorError` avisa a la pantalla. |
| Simulador de iOS | El simulador no tiene cámara, así que la prueba exige un iPhone físico. | El README del repositorio indica que el probador avisa que no está disponible en el simulador. |

**Registro personal de aprendizaje.** La Tabla 157 resume las actividades, los errores y las fuentes de la investigación.

<a id="tabla-157"></a>

**Tabla 157**

*Registro de aprendizaje de la feature autónoma*

| Fecha | Actividad | Resultado o error encontrado | Fuente consultada |
|---|---|---|---|
| 27/11/2026 | Revisar la guía de instalación para iOS del paquete `google_mlkit_face_detection`. | El proyecto iOS no incluía el paquete de recursos `GoogleMVFaceDetectorResources.bundle` ni las opciones de enlazado `-ObjC` y `-all_load`. | flutter-ml.dev (s. f.) |
| 27/11/2026 | Agregar el modo de diagnóstico `TRYON_DEBUG` y probar el probador en el iPhone. | En iOS el plugin `camera` entrega cada cuadro derecho y en espejo, y ML Kit para iOS no usa la rotación del sensor que se le enviaba. | Google (s. f.-c) y código de `face_camera.dart` |
| 27/11/2026 | Usar rotación de 0° y no reflejar la imagen en iOS, y avisar a la pantalla tras quince fallos seguidos. | El detector encuentra el rostro y la montura se dibuja sobre los ojos en el iPhone ([Figura 231](#figura-231)). | Commit [81edf5d](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/81edf5d98a39fe68a694487d125f36f32e9f4c39) |
| 29/11/2026 | Revisión e integración del PR #17 por Morocho Pinedo, Mariana. | El cambio queda en `develop`, revisión [231e941](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/231e941c4936a82e6d0024809948073fd75d549e). | Repositorio Logix-OptiFlow-Flutter |

<div style="break-before: page; page-break-before: always;"></div>

### 4.4.4. Integración y pruebas

El cambio se integró en `develop` con el PR #17, en la revisión [231e941](https://github.com/BL-App-Movil-1ACC0238-2620-4951/Logix-OptiFlow-Flutter/commit/231e941c4936a82e6d0024809948073fd75d549e) del 29/11/2026. Ese día se ejecutaron sobre esa revisión, con Flutter 3.47.9 y Dart 3.13.7, `flutter pub get`, que resolvió las dependencias; `flutter analyze`, que terminó sin observaciones (*No issues found!*), y `flutter test`, que aprobó las 53 pruebas (*All tests passed!*). Las pruebas automatizadas no cubren la cámara ni el detector, por lo que el probador se comprueba en dispositivos físicos, como muestra la Tabla 158.

<a id="tabla-158"></a>

**Tabla 158**

*Pruebas del probador virtual en dispositivos físicos*

| Dispositivo | Sistema operativo | Resultado | Evidencia |
|---|---|---|---|
| iPhone 14 Pro, app instalada como "Logix OptiFlow" | iOS 27.2.1 | Cumple. La etiqueta "Rostro detectado" aparece con la cámara frontal y la montura Oakley Pitchman se dibuja sobre los ojos, alineada con el giro de la cabeza. | [Figuras 231](#figura-231) y [232](#figura-232) |
| Android | — | No se repitió en Android: el cambio solo modifica la rama de iOS y la detección en Android ya funcionaba desde el commit `7131386`. | — |

<a id="figura-231"></a>

**Figura 231**

*Probador virtual del cliente Flutter en un iPhone físico con el rostro detectado*

<img src="assets/cap4/tb2/flutter-ios-probador.png" alt="Probador virtual en iPhone con la montura Oakley Pitchman sobre el rostro y la etiqueta Rostro detectado" width="300">

<a id="figura-232"></a>

**Figura 232**

*Aplicación Logix OptiFlow instalada en el iPhone de prueba*

<img src="assets/cap4/tb2/flutter-ios-icono.png" alt="Ícono de la aplicación Logix OptiFlow en la pantalla de inicio del iPhone" width="200">

*Nota.* Capturas propias tomadas en el iPhone de Quispe Llacsahuanga, César Augusto, con la revisión que incluye el commit 81edf5d.

<div style="break-before: page; page-break-before: always;"></div>

## 4.5. Ética y responsabilidad profesional

OptiFlow maneja información de salud visual de pacientes y datos comerciales de ópticas, por lo que cada decisión sobre cómo se guarda, quién la ve y qué se promete al usuario tiene un componente ético además del técnico. El equipo redactó los términos y condiciones del [Anexo N](Anexos.md#anexo-n-términos-y-condiciones-de-optiflow) tomando como referencia el Código de Ética y Conducta Profesional de la ACM (Association for Computing Machinery, 2018), el Código de Ética del IEEE (IEEE, 2020), el Código de Ética del Colegio de Ingenieros del Perú (Colegio de Ingenieros del Perú, s. f.) y la Ley N.° 29733 con su reglamento (Congreso de la República del Perú, 2011, Ministerio de Justicia y Derechos Humanos, 2024). La Tabla 159 relaciona cada principio con la decisión del producto que lo refleja.

<a id="tabla-159"></a>

**Tabla 159**

*Principios éticos y legales aplicados en OptiFlow*

| Fuente y principio | Decisión de OptiFlow | Dónde se aplica |
| --- | --- | --- |
| ACM 1.6, respetar la privacidad | Se recogen solo los datos necesarios para la cita, la receta y el pedido, y no se venden ni se usan para publicidad | Anexo N, sección 3 |
| ACM 1.7, respetar la confidencialidad | La historia clínica y la receta solo las ven el paciente y el personal con rol autorizado | Permisos de la Tabla 50 y Anexo N, sección 4 |
| ACM 1.3, ser honesto y confiable | Los términos y la ficha de Google Play describen solo funciones disponibles, y aclaran que el probador virtual es una referencia | Anexo N, sección 6, y Tablas 101 y 102 |
| ACM 2.9, diseñar sistemas seguros | El backend exige token Bearer y responde HTTP 403 cuando el rol no tiene permiso | `SecurityConfiguration` (2.6.1.4) |
| IEEE I.1, priorizar la salud y el bienestar del público y proteger la privacidad | La responsabilidad clínica queda en el optómetra y OptiFlow no emite diagnósticos ni recetas | Anexo N, sección 6 |
| IEEE I.5, ser realista al presentar afirmaciones | Los textos de la Landing Page y de la tienda no prometen resultados clínicos | Tablas 101 y 102 |
| CIP, anteponer el interés público y guardar reserva de la información del cliente | El acceso a datos de pacientes se limita a la óptica que los atiende | Tabla 50 y Anexo N, sección 5 |
| Ley 29733, consentimiento | El registro no avanza si la persona no marca la aceptación de los términos | Pantalla de registro de la aplicación Flutter |
| Ley 29733, datos sensibles | La información de salud visual se trata como dato sensible con consentimiento expreso | Anexo N, sección 4 |
| Ley 29733, derechos ARCO | El paciente corrige sus datos en Mi Perfil y presenta las demás solicitudes en su óptica o por la Landing Page | Anexo N, sección 3 |

El consentimiento es la decisión más visible para el paciente. En la aplicación Flutter, el formulario de registro muestra la casilla `AuthTermsRow` con enlaces a los "Términos de Servicio" y a la "Política de Privacidad", y el `SessionViewModel` impide crear la cuenta si la casilla no está marcada, mostrando el mensaje "Acepta los Términos de Servicio para continuar.". De este modo la aceptación queda como un acto del usuario y no como un supuesto. Si bien la aplicación ya exige esa aceptación, el backend todavía no guarda qué versión de los términos aceptó cada paciente, por lo que el equipo registró como tarea pendiente agregar la versión y la fecha de aceptación al recurso `Patient`, para que de esa forma OptiFlow pueda demostrar qué condiciones regían cuando la persona se registró y volver a pedir la aceptación cuando cambie la versión.

El trato de la historia clínica como dato sensible se apoya en el acceso por rol que ya funciona en el backend. Debido a que el optómetra registra la atención, el asesor comercial consulta la receta para cotizar y el técnico solo necesita la orden de trabajo, cada rol recibe únicamente las rutas que su tarea exige, y un paciente solo puede consultar sus propias citas, recetas y pedidos. Esta separación responde al principio 1.7 de la ACM y al deber de reserva que la Ley General de Salud establece sobre la información del acto médico (Congreso de la República del Perú, 1997), para que de este modo un error de configuración en la aplicación no exponga datos de otros pacientes.

Por último, los términos dejan claro qué le corresponde a cada parte. OptiFlow organiza la agenda, la información y el seguimiento, pero la evaluación visual y la receta siguen siendo responsabilidad del profesional de la óptica. Esta aclaración evita que el paciente atribuya a la plataforma una decisión clínica y, por lo tanto, mantiene al equipo dentro de lo que puede garantizar como ingenieros de software, tal como piden los códigos de la ACM, del IEEE y del CIP.
