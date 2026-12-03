[← Capítulo IV](40-chapter-4-product-design.md) · [Contenido](../README.md#contenido) · [Conclusiones →](90-conclusions.md)

<a id="capitulo-v-product-implementation-validation-deployment"></a>
# Capítulo V: Product Implementation, Validation & Deployment

<a id="51-software-configuration-management"></a>
## 5.1. Software Configuration Management.

En esta sección se establecen las decisiones y convenciones que permiten mantener la consistencia del producto a lo largo de su ciclo de vida. Son acuerdos de equipo, no preferencias individuales: su valor está en que los cinco integrantes trabajen sobre los mismos repositorios, con las mismas herramientas y las mismas convenciones, de modo que cualquiera pueda continuar el trabajo de otro sin renegociar cómo se hace.

<a id="511-software-development-environment-configuration"></a>
### 5.1.1. Software Development Environment Configuration.

A continuación se detallan los productos de software que el equipo utiliza, organizados por tipo de actividad, indicando el propósito de uso en el proyecto y la ruta de referencia para los servicios en la nube o de descarga para los productos que se ejecutan en el computador de cada integrante.

#### Project Management

| Producto | Propósito de uso en el proyecto | Ruta de referencia |
|:---|:---|:---|
| **Trello** | Gestión del Product Backlog y de los Sprint Backlogs. Cada User Story se registra como una tarjeta con su identificador, descripción y Story Points, y las listas representan el estado de avance dentro de cada sprint. | https://trello.com |
| **GitHub Projects** | Seguimiento de las tareas de implementación asociadas a cada rama de trabajo. | https://github.com/features/issues |
| **Discord** | Comunicación diaria del equipo y coordinación de las sesiones de trabajo remoto. | https://discord.com/download |

#### Requirements Management

| Producto | Propósito de uso en el proyecto | Ruta de referencia |
|:---|:---|:---|
| **UXPressia** | Elaboración de los User Personas, User Journey Maps, Empathy Maps e Impact Mapping de las secciones 2.3 y 3.2. | https://uxpressia.com |
| **Microsoft Stream** | Alojamiento de los videos de entrevistas de needfinding y de validación, enlazados desde el informe. | https://www.microsoft365.com/launch/stream |

#### Product UX/UI Design

| Producto | Propósito de uso en el proyecto | Ruta de referencia |
|:---|:---|:---|
| **Figma** | Elaboración de los wireframes, mock-ups y prototipos navegables del Landing Page y de la Web Application, y definición del design system descrito en la sección 4.1. | https://www.figma.com |
| **FigJam** | Elaboración de los wireflow diagrams, user flow diagrams y de las sesiones de EventStorming de las secciones 2.4 y 4.6.1. | https://www.figma.com/figjam |

#### Software Development

| Producto | Propósito de uso en el proyecto | Ruta de referencia o de descarga |
|:---|:---|:---|
| **IntelliJ IDEA** | Entorno de desarrollo del Backend RESTful API en Java con Spring Boot. | https://www.jetbrains.com/idea/download |
| **WebStorm** | Entorno de desarrollo de la Frontend Web Application en Angular y TypeScript. | https://www.jetbrains.com/webstorm/download |
| **Visual Studio Code** | Edición del Landing Page en HTML5, CSS3 y JavaScript, y del informe en Markdown. | https://code.visualstudio.com/download |
| **JDK 21 (LTS)** | Plataforma de ejecución y compilación del Backend RESTful API. | https://adoptium.net/temurin/releases |
| **Apache Maven** | Gestión de dependencias y construcción del Backend RESTful API. | https://maven.apache.org/download.cgi |
| **Node.js LTS y npm** | Entorno de ejecución y gestión de dependencias de la Frontend Web Application. | https://nodejs.org/en/download |
| **Angular CLI** | Generación de componentes, servicios y módulos, y construcción de la Web Application. | https://angular.dev/tools/cli |
| **PostgreSQL** | Motor de base de datos relacional de la solución, según el diseño de la sección 4.8. | https://www.postgresql.org/download |
| **Git** | Sistema de control de versiones distribuido. | https://git-scm.com/downloads |
| **Postman** | Verificación manual de los endpoints del Backend RESTful API durante el desarrollo. | https://www.postman.com/downloads |

#### Software Deployment

| Producto | Propósito de uso en el proyecto | Ruta de referencia |
|:---|:---|:---|
| **GitHub Pages** | Publicación del Landing Page y de la Frontend Web Application como sitios estáticos a partir de sus repositorios. | https://pages.github.com |
| **Render** | Publicación temporal de la API simulada con json-server que consume la Web Application mientras el Backend RESTful API no está desplegado. | https://render.com |
| **Docker** | Empaquetado del Backend RESTful API como imagen de contenedor con su propio entorno de ejecución de Java, y base de datos PostgreSQL local con Docker Compose. | https://www.docker.com/products/docker-desktop |
| **GitHub Container Registry** | Registro de la imagen del Backend RESTful API, publicada desde el propio repositorio `Web-Services`. | https://docs.github.com/packages |
| **Azure Container Apps** | Ejecución del Backend RESTful API a partir de su imagen de contenedor, con dirección pública HTTPS. | https://azure.microsoft.com/products/container-apps |
| **Azure Database for PostgreSQL** | Instancia gestionada de PostgreSQL que soporta la persistencia de la solución. | https://azure.microsoft.com/products/postgresql |
| **Azure CLI** | Creación del entorno y de la aplicación de Azure Container Apps desde la terminal. | https://learn.microsoft.com/cli/azure/install-azure-cli |
| **GitHub Actions** | Automatización de la construcción, las pruebas y la publicación de cada producto al integrar cambios en la rama correspondiente. | https://github.com/features/actions |

**Decisión de diseño: un proveedor por naturaleza de la carga.** El Landing Page y la Web Application son, una vez construidos, sitios estáticos, y se publican en GitHub Pages, que forma parte de la misma plataforma donde residen los repositorios. La Web Application requiere un proceso de construcción de Angular, que ejecuta un flujo de trabajo de GitHub Actions antes de publicarla. El Backend RESTful API es un proceso Java persistente con una base de datos relacional detrás, y GitHub Pages no lo admite, por lo que se aloja en **Azure**, donde Azure Container Apps y Azure Database for PostgreSQL cubren ambas necesidades en la misma suscripción. El backend se publica como imagen de contenedor: la imagen incluye su propio entorno de ejecución de Java, de modo que el despliegue no depende de las versiones de Java que ofrezca la plataforma, y la misma imagen que se prueba en local es la que se ejecuta en Azure. La imagen se construye y se publica en GitHub Container Registry desde el repositorio `Web-Services`, junto al código que la origina. El equipo dispone de acceso mediante Azure for Students. Hasta que el Backend RESTful API esté desplegado, la Web Application consume una API simulada con json-server alojada en **Render**, que sirve los mismos recursos bajo el prefijo `/api/v1`.

#### Software Documentation

| Producto | Propósito de uso en el proyecto | Ruta de referencia |
|:---|:---|:---|
| **GitHub** | Alojamiento del informe en formato Markdown, que constituye el entregable evaluado, y de los repositorios de los tres productos. | https://github.com |
| **Structurizr** | Elaboración de los diagramas C4 de la sección 4.6 a partir del archivo `workspace.dsl`. | https://structurizr.com |
| **Mermaid** | Elaboración de los diagramas de base de datos de la sección 4.8. Su código fuente se versiona en `report/assets/diagrams/database/` y el informe los incluye como imagen. | https://mermaid.js.org |
| **OpenAPI y Swagger UI** | Documentación de los endpoints del Backend RESTful API, generada mediante springdoc-openapi y accesible desde el propio servicio. | https://swagger.io/tools/swagger-ui |

---

<a id="512-source-code-management"></a>
### 5.1.2. Source Code Management.

El equipo utiliza **Git** como sistema de control de versiones y **GitHub** como plataforma de alojamiento. Todos los repositorios pertenecen a la organización pública **`1ASI0729-2620-16692-BitMeisters`**.

#### Repositorios del proyecto

| Producto | Repositorio |
|:---|:---|
| Landing Page | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-website |
| Frontend Web Application | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-application |
| Web Services | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services |
| Informe | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-report |
| Curso de Java (trabajo de responsabilidad social) | https://github.com/1ASI0729-2620-16692-BitMeisters/java-fundamentals-course-bitmeisters |

El repositorio de **Web Services** contiene el proyecto de Spring Boot junto con sus pruebas unitarias y de integración, organizadas bajo `src/test/java` conforme a la estructura estándar de Maven. Las pruebas de integración se ejecutan contra una base PostgreSQL real, tanto en local como en el flujo de entrega continua.

#### Implementación de GitFlow

Se adopta **GitFlow**, según el modelo descrito por Vincent Driessen, con las siguientes ramas:

| Rama | Propósito | Origen | Destino |
|:---|:---|:---|:---|
| `main` | Contiene únicamente versiones publicadas y estables. Cada integración recibe un tag de versión. | — | — |
| `develop` | Rama de integración del trabajo en curso. Es el punto de partida y de llegada de toda funcionalidad. | `main` | `main` (vía `release`) |
| `feature/*` | Una rama por cada funcionalidad o sección en desarrollo. | `develop` | `develop` |
| `release/*` | Preparación de una versión: correcciones finales y actualización de la documentación. | `develop` | `main` y `develop` |
| `hotfix/*` | Corrección urgente sobre una versión ya publicada. | `main` | `main` y `develop` |

**Convenciones de nombres de rama.** El nombre se compone del tipo, una barra y una descripción breve en inglés, en minúsculas y con guiones como separador. Además de `feature/*`, las ramas de trabajo que parten de `develop` usan el mismo tipo que sus commits cuando no añaden funcionalidad: `fix/*`, `refactor/*` y `chore/*`. Ejemplos tomados de los repositorios:

```
feature/<descripción-breve>      feature/vehicle-documentation
                                 feature/iam-sign-in
fix/<descripción-breve>          fix/microsecond-timestamps
refactor/<descripción-breve>     refactor/evaluation-persistence
chore/<descripción-breve>        chore/mock-vehicle-uuids
release/<versión>                release/1.1.0
```

Las ramas `hotfix/<descripción-breve>` se reservan para corregir una versión ya publicada; hasta ahora no ha hecho falta ninguna.

**Ninguna funcionalidad se integra directamente en `main` ni en `develop`.** Cada repositorio tiene la regla `dev-policy`, que protege ambas ramas: impide borrarlas y reescribir su historia, y exige que todo cambio entre mediante un Pull Request. Una versión se publica con una rama `release/<versión>` que se integra en `main` por Pull Request; sobre ese merge se crea el tag `v<versión>` y su GitHub Release, y un último Pull Request de `main` a `develop` devuelve la versión a la rama de integración.

#### Semantic Versioning

Las versiones publicadas se nombran conforme a **Semantic Versioning 2.0.0**, con el formato `MAJOR.MINOR.PATCH`:

| Componente | Se incrementa cuando |
|:---|:---|
| `MAJOR` | se introduce un cambio incompatible con la versión anterior |
| `MINOR` | se añade funcionalidad manteniendo la compatibilidad |
| `PATCH` | se corrige un defecto sin alterar la funcionalidad |

Cada producto lleva su propia versión, porque cada uno cambia a su ritmo. El Landing Page, publicado desde la primera entrega, está en `1.x` (`v1.1.0` incorporó la traducción por claves y las páginas legales); la Web Application y el Backend RESTful API, todavía en construcción, están en `0.x` (`v0.3.0` y `v0.1.0`) y pasarán a `1.0.0` cuando completen sus bounded contexts. El informe registra sus propias versiones en el registro de versiones.

#### Conventional Commits

Los mensajes de commit siguen la especificación **Conventional Commits**, con la estructura `<tipo>(<alcance>): <descripción>`. La descripción se redacta en **inglés**, en modo imperativo, en minúsculas y sin punto final.

| Tipo | Se utiliza para |
|:---|:---|
| `feat` | funcionalidad nueva perceptible por el usuario |
| `fix` | corrección de un defecto |
| `refactor` | cambio que no altera el comportamiento |
| `docs` | cambios en el informe o en la documentación |
| `test` | incorporación o modificación de pruebas |
| `build` | dependencias, configuración de construcción o despliegue |
| `chore` | tareas que no encajan en las anteriores |

El alcance identifica el bounded context o el producto afectado —`inspection`, `evaluation`, `fleet`, `landing`— y no la capa técnica. Ejemplos tomados del histórico de los repositorios del proyecto:

```
feat(documentation): register vehicle documents and list the ones about to expire
feat(iam): sign in with the platform account and protect the routes
fix(inspection): expose the audit timestamps of inspection items
refactor(documentation): keep the calendar out of the rest layer and cover the daily recalculation
docs(openapi): add the vehicle documentation contract
chore(config): set the vehicle documentation time zone and status recalculation schedule
```

---

<a id="513-source-code-style-guide-and-conventions"></a>
### 5.1.3. Source Code Style Guide and Conventions.

El equipo adopta guías de estilo ya establecidas en lugar de definir convenciones propias, de modo que el código resulte familiar para cualquier desarrollador ajeno al equipo y las decisiones de formato no sean objeto de discusión.

| Lenguaje o artefacto | Guía adoptada | Referencia |
|:---|:---|:---|
| HTML | HTML Style Guide and Coding Conventions · Google HTML/CSS Style Guide | https://www.w3schools.com/html/html5_syntax.asp · https://google.github.io/styleguide/htmlcssguide.html |
| CSS | Google HTML/CSS Style Guide | https://google.github.io/styleguide/htmlcssguide.html |
| JavaScript | Google JavaScript Style Guide | https://google.github.io/styleguide/jsguide.html |
| TypeScript | Google TypeScript Style Guide · Angular coding style guide | https://google.github.io/styleguide/tsguide.html · https://angular.dev/style-guide |
| Java | Google Java Style Guide · Spring Boot Features | https://google.github.io/styleguide/javaguide.html · https://docs.spring.io/spring-boot/reference/features |
| Criterios de aceptación | Gherkin Conventions for Readable Specifications | https://cucumber.io/docs/bdd/better-gherkin |

#### Nomenclatura

**Todo el código se escribe en inglés**: nombres de clases, métodos, variables, archivos, ramas, tablas, columnas y endpoints. Los nombres del dominio proceden del Ubiquitous Language de la sección 2.5, de modo que un mismo concepto se llama igual en la interfaz, en la API y en la base de datos.

| Elemento | Convención | Ejemplo |
|:---|:---|:---|
| Clase Java | `PascalCase`, sustantivo singular | `OperationalAuthorization` |
| Método Java | `camelCase`, verbo en infinitivo | `evaluateInspection()` |
| Constante Java | `UPPER_SNAKE_CASE` | `MAX_INSPECTION_ITEMS` |
| Paquete Java | minúsculas, por bounded context | `pe.bitmeisters.fleetsafe.inspection` |
| Tabla de base de datos | `snake_case`, plural | `operational_authorizations` |
| Columna de base de datos | `snake_case`, singular | `override_reason` |
| Endpoint REST | `kebab-case`, sustantivo plural | `/api/v1/operational-authorizations` |
| Componente Angular | `kebab-case` en el archivo, `PascalCase` en la clase | `inspection-form.component.ts` · `InspectionFormComponent` |
| Servicio Angular | sufijo `Service` | `InspectionService` |
| Clase CSS | `kebab-case` | `.inspection-item-row` |
| Identificador HTML | `kebab-case` | `id="vehicle-status"` |

#### Convenciones propias de la solución

- **Los endpoints se versionan** bajo el prefijo `/api/v1`, de modo que un cambio incompatible pueda publicarse sin romper a los consumidores existentes.
- **Los paquetes del backend se organizan por bounded context**, no por capa técnica, en coherencia con el diagrama de componentes de la sección 4.6.4. Cada paquete contiene sus propias capas en el interior.
- **Los textos de la interfaz no se escriben en el marcado**: se resuelven mediante los archivos de traducción de `en_US` y `es_419`, conforme a lo establecido en la sección 4.1.2.
- **Los criterios de aceptación se redactan en Gherkin**, en tiempo presente y tercera persona, sin referencias a detalles de interfaz, según la sección 3.1.

---

<a id="514-software-deployment-configuration"></a>
### 5.1.4. Software Deployment Configuration.

A continuación se especifican los pasos necesarios para lograr, a partir de los repositorios de código fuente, la publicación de cada uno de los productos de la solución.

#### Landing Page — GitHub Pages

El Landing Page es un sitio estático compuesto por HTML5, CSS3 y JavaScript, por lo que se publica directamente desde su repositorio sin proceso de construcción.

1. En el repositorio `Landing-Page`, acceder a **Settings › Pages**.
2. En *Build and deployment*, seleccionar como origen la rama **`main`** y la carpeta **`/ (root)`**.
3. Confirmar con *Save*. GitHub Pages construye y publica el sitio, y devuelve la URL pública `https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/`.
4. Cada integración en `main` vuelve a publicar el sitio de forma automática.

#### Frontend Web Application — GitHub Pages con GitHub Actions

La Web Application requiere un proceso de construcción previo. Un flujo de trabajo de GitHub Actions, versionado en el propio repositorio, la construye y la publica en GitHub Pages.

1. En el repositorio `Frontend-Web-Application`, acceder a **Settings › Pages** y seleccionar como origen **GitHub Actions**. A diferencia del Landing Page, no se publica una rama tal cual, sino el resultado de la construcción.
2. Versionar el flujo de trabajo `.github/workflows/deploy.yml`, que se ejecuta con cada integración en `main` y también a demanda (`workflow_dispatch`). Consta de dos trabajos:
   - **build**: prepara Node.js 24 con caché de npm, instala las dependencias con `npm ci`, construye la aplicación con `ng build --base-href /Frontend-Web-Application/` —la aplicación se publica en una subruta del dominio de la organización—, copia `index.html` como `404.html` para que una ruta interna de Angular, como `/inspections/new`, cargue la aplicación al recargar la página, y sube `dist/frontend-web-application/browser` como artefacto de Pages.
   - **deploy**: publica el artefacto en el entorno `github-pages` mediante `actions/deploy-pages`.
3. Registrar en `src/environments/environment.ts`, que es el archivo de configuración de producción, la dirección del API en `platformProviderApiBaseUrl`. Cada recurso se configura en el mismo archivo con su ruta, por ejemplo `platformProviderInspectionsEndpointPath: '/inspections'`.
4. Publicar una versión: integrar la rama `release/*` en `main` mediante un Pull Request. El flujo de trabajo construye y publica la aplicación en `https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/`, y la versión se etiqueta en GitHub con su número de SemVer.

#### API simulada — Render

Mientras el Backend RESTful API no está desplegado, la Web Application consume una API simulada con **json-server**, construida a partir de `server/db.json` y `server/routes.json` del mismo repositorio.

1. Iniciar sesión en Render con la cuenta de GitHub y crear un **Web Service** a partir del repositorio `Frontend-Web-Application`, rama `main`.
2. Configurar el servicio:
   - *Runtime*: **Node**
   - *Build Command*: `npm ci`
   - *Start Command*: `npx json-server server/db.json --routes server/routes.json --host 0.0.0.0 --port $PORT`
   - *Instance Type*: **Free**, en la región **Virginia**, la más cercana a Perú entre las disponibles.
3. Render publica el servicio en `https://fleetsafe-api.onrender.com`, y los recursos quedan disponibles bajo `https://fleetsafe-api.onrender.com/api/v1`. Esa es la dirección registrada en `platformProviderApiBaseUrl`.
4. `server/routes.json` reescribe el prefijo con la regla `"/api/v1/*": "/$1"`, de modo que `/api/v1/inspections/{id}` llega a la colección `inspections`. Una ruta particular, como `/api/v1/drivers/me/vehicle-assignment`, se declara antes de esa regla general.

La API simulada no persiste los cambios entre reinicios del servicio, y en el plan gratuito se suspende tras quince minutos sin uso, por lo que la primera petición posterior tarda en responder. Ambas limitaciones son aceptables para la demostración de la Web Application y desaparecen al sustituirla por el Backend RESTful API.

#### Web Services — Azure Container Apps

El Backend RESTful API se empaqueta como una imagen de contenedor, se publica en GitHub Container Registry y se ejecuta en Azure Container Apps, con la persistencia en Azure Database for PostgreSQL. Todos los recursos de Azure se agrupan en el grupo de recursos `rg-fleetsafe`, en la región `Chile Central`, la más cercana a Perú, y llevan las etiquetas `project`, `component`, `environment` y `course` para identificar su coste.

**Preparación de la suscripción**

1. En *Subscription › Resource providers*, comprobar que están registrados `Microsoft.DBforPostgreSQL`, `Microsoft.App` y `Microsoft.OperationalInsights`.

**Preparación de la base de datos**

1. Crear un servidor **Azure Database for PostgreSQL – Flexible Server** con PostgreSQL 18, la misma versión que la base local, en el nivel *Burstable* `Standard_B1ms` con 32 GiB de almacenamiento, sin alta disponibilidad ni crecimiento automático del almacenamiento.
2. Elegir la autenticación **PostgreSQL authentication only**, con un usuario administrador y su contraseña.
3. En *Networking*, habilitar el acceso público y la regla **Allow public access from any Azure service within Azure to this server**, de modo que Azure Container Apps pueda alcanzar la base. No se añade la regla `0.0.0.0 – 255.255.255.255`, que la abriría a cualquier dirección.
4. Crear la base de datos `fleetsafe` en *Settings › Databases*. El esquema descrito en la sección 4.8 lo genera Spring Data JPA a partir de las entidades al arrancar el servicio.

**Publicación de la imagen**

1. El `Dockerfile` del repositorio compila el proyecto con un JDK 27 y ejecuta el `.jar` sobre un JRE 27 con un usuario sin privilegios, en el puerto 8080.
2. El flujo de trabajo `delivery.yml` ejecuta las pruebas contra una base PostgreSQL 18 temporal en cada Pull Request y en cada integración en `develop` o `main`. Si las pruebas pasan, construye la imagen y la publica en `ghcr.io/1asi0729-2620-16692-bitmeisters/web-services`, con la etiqueta `develop` para la rama de desarrollo y con la versión de Semantic Versioning para cada release.
3. Hacer **pública** la visibilidad del paquete, para que Azure Container Apps pueda descargar la imagen sin credenciales. La imagen no contiene secretos: las credenciales de la base se entregan en tiempo de ejecución.

**Publicación del servicio**

1. Crear el entorno de Azure Container Apps, que genera también su espacio de trabajo de Log Analytics para los registros:

   ```bash
   az containerapp env create --name cae-fleetsafe --resource-group rg-fleetsafe --location chilecentral
   ```

2. Crear la aplicación a partir de la imagen, con la contraseña de la base registrada como **secreto** y referenciada desde la variable de entorno:

   ```bash
   az containerapp create --name fleetsafe-api --resource-group rg-fleetsafe --environment cae-fleetsafe \
     --image ghcr.io/1asi0729-2620-16692-bitmeisters/web-services:develop \
     --target-port 8080 --ingress external --cpu 0.5 --memory 1.0Gi --min-replicas 0 --max-replicas 1 \
     --secrets db-password=<contraseña> \
     --env-vars "DATABASE_URL=jdbc:postgresql://<servidor>.postgres.database.azure.com:5432/fleetsafe?sslmode=require" \
       DATABASE_USER=<usuario> DATABASE_PASSWORD=secretref:db-password
   ```

   | Variable | Valor |
   |:---------|:------|
   | `DATABASE_URL` | `jdbc:postgresql://<servidor>.postgres.database.azure.com:5432/fleetsafe?sslmode=require` |
   | `DATABASE_USER` | usuario administrador del servidor |
   | `DATABASE_PASSWORD` | referencia al secreto `db-password` |
   | `CORS_ALLOWED_ORIGINS` | opcional; por defecto admite `https://1asi0729-2620-16692-bitmeisters.github.io` y `http://localhost:4200` |

3. Verificar que la documentación OpenAPI queda accesible en `https://<aplicación>/swagger-ui/index.html`.
4. Registrar la dirección pública resultante en `platformProviderApiBaseUrl` de `src/environments/environment.ts` de la Web Application, en sustitución de la API simulada.

**Nota sobre la suscripción.** El despliegue se realiza con **Azure for Students**, que no requiere tarjeta de crédito. El servidor `Standard_B1ms` con 32 GiB entra en la capa gratuita de PostgreSQL Flexible Server, y la aplicación se configura con un mínimo de cero réplicas, de modo que se detiene cuando no recibe peticiones y no consume crédito mientras tanto. La primera petición después de un periodo sin uso tarda unos segundos más, mientras la réplica arranca.

#### Consideraciones comunes

- **Ningún secreto se versiona.** Las credenciales y cadenas de conexión se registran como variables de entorno en la plataforma de despliegue, y los archivos `.env` figuran en el `.gitignore` de cada repositorio.
- **Solo `main` publica a producción.** GitHub Pages no ofrece despliegues de vista previa por rama, por lo que el trabajo de `feature/*` y `develop` se verifica en local, contra la API simulada, antes de integrarse.
- **Cada versión publicada lleva su tag de SemVer**, de modo que una publicación pueda revertirse volviendo al tag anterior.

<a id="52-landing-page-services-applications-implementation"></a>
## 5.2. Landing Page, Services & Applications Implementation.

<a id="521-sprint-1"></a>
### 5.2.1. Sprint 1

<a id="5211-sprint-planning-1"></a>
#### 5.2.1.1. Sprint Planning 1.

| Sprint 1 | Sprint 1 |
|---|---|
| **Sprint Planning Background** | |
| **Date** | 2026-09-18 |
| **Time** | 11:00 pm |
| **Location** | Via discord |
| **Prepared By** | Palacin Lazo, Gerardo Valentin |
| **Attendees to planning meeting** | Palacin Lazo, Gerardo Valentin; Santos Torres, Juan Manuel; Apaza Bocanegra, Elizabeth Noelia; Aguilar Untiveros, Rodrigo Fabrizio; Espino Flores, Alejandro |
| **Sprint 1 Review Summary** | Durante este sprint el equipo avanzó en la construcción de la base del producto FleetSafe. Se completó la documentación de arquitectura y diseño, incluyendo los diagramas C4 de contexto, contenedores y componentes, los diagramas de clases organizados por bounded context y los diagramas de base de datos correspondientes a los contextos del dominio. Asimismo, se desarrolló el wireframe y el mock-up de alta fidelidad de la Landing Page, definiendo sus diez secciones en versión Desktop. La Landing Page fue implementada como parte del producto y se documentó su configuración para el despliegue mediante GitHub Pages. |
| **Sprint 1 Retrospective Summary** | Durante la retrospectiva el equipo identificó que una parte importante del tiempo del sprint se concentró en completar y corregir la documentación técnica y el diseño del producto. A partir de la autocrítica realizada, se corrigieron aspectos del análisis competitivo, del diseño de base de datos, de la arquitectura C4 y del diseño orientado a objetos. También se identificó la necesidad de cerrar previamente el diseño de las funcionalidades antes de iniciar su implementación, así como considerar el esfuerzo de documentación dentro de la estimación del trabajo del sprint. |
| **Sprint Goal & User Stories** | |
| **Sprint 1 Goal** | **Nuestro enfoque está en** que los visitantes conozcan en el sitio web la propuesta de FleetSafe, sus funcionalidades y sus beneficios, y puedan solicitar contacto o una demostración, además de dejar diseñado cómo se registrarán las personas y cómo ingresarán según su rol. **Creemos que esto entrega** información clara para evaluar la solución y un medio para comunicarse con el equipo **a** los visitantes de las empresas de transporte de carga, los supervisores de flota y los conductores; y una base clara sobre cómo se controlará quién accede a la plataforma **a** las empresas de transporte de carga. **Esto se confirmará cuando** en el sitio web publicado, un visitante de cada segmento encuentre en menos de 2 minutos la propuesta de valor, las funcionalidades, los beneficios y la opción para solicitar contacto o una demostración, y el equipo tenga diseñados el registro de usuarios, la selección de rol, el inicio de sesión y el cierre de sesión. |
| **Sprint 1 Velocity** | 8 |
| **Sum of Story Points** | 27 |

<a id="5212-aspect-leaders-and-collaborators"></a>
#### 5.2.1.2. Aspect Leaders and Collaborators.

Durante este sprint, el equipo BitMeisters se enfocó principalmente en consolidar la propuesta de FleetSafe, priorizando la resolución de errores y observaciones identificadas en los avances previos, el fortalecimiento de la arquitectura y el diseño del producto, así como el refinamiento de las funcionalidades planteadas para la plataforma.

Con el objetivo de optimizar la organización y la colaboración del equipo, se actualizó la matriz de Liderazgo y Colaboración (LACX), la cual asigna responsabilidades y roles específicos a cada miembro del equipo en relación con los aspectos abordados durante este sprint.

| Team Member (Last Name, First Name) | Github Username | Resolución de errores de sprints previos Leader (L) / Collaborator (C) | Arquitectura, diseño y optimización de FleetSafe Leader (L) / Collaborator (C) | Refinamiento de funcionalidades y ajustes finales Leader (L) / Collaborator (C) |
|---|---|---|---|---|
| Palacin Lazo, Gerardo Valentin | GerardoPalacin03 | C | C | L |
| Santos Torres, Juan Manuel | JuanManuel312 | L | L | C |
| Apaza Bocanegra, Elizabeth Noelia | Elizabeth-Apaza | C | C | L |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | L | L | C |
| Espino Flores, Alejandro | CafecitoSKR | C | L | C |


<a id="5213-sprint-backlog-1"></a>
#### 5.2.1.3. Sprint Backlog 1.

| Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|---:|---|---|
| US-01 | Visualizar página de inicio | UT-01 | Diseñar wireframe de la página de inicio | Diseñar la estructura inicial de la Landing Page de FleetSafe, definiendo la distribución de sus principales secciones. | 3 | Gerardo Palacin | Done |
| US-01 | Visualizar página de inicio | UT-02 | Diseñar mock-up de alta fidelidad | Elaborar en Figma el diseño visual de alta fidelidad de la página de inicio de FleetSafe. | 4 | Gerardo Palacin | Done |
| US-01 | Visualizar página de inicio | UT-03 | Implementar Landing Page | Implementar la Landing Page de FleetSafe a partir del diseño aprobado, incluyendo su estructura y navegación. | 5 | Juan Manuel | Done |
| US-02 | Conocer las funcionalidades de nuestro producto | UT-01 | Diseñar sección de funcionalidades | Diseñar la sección de la Landing Page que presenta las principales funcionalidades ofrecidas por FleetSafe. | 3 | Elizabeth Noelia | Done |
| US-02 | Conocer las funcionalidades de nuestro producto | UT-02 | Implementar sección de funcionalidades | Implementar las tarjetas y elementos visuales que presentan las funcionalidades principales de FleetSafe. | 3 | Juan Manuel | Done |
| US-03 | Conocer beneficio por segmento | UT-01 | Diseñar sección de segmentos objetivo | Diseñar las secciones orientadas a los segmentos objetivo de FleetSafe, mostrando los beneficios de la solución para cada uno. | 3 | Rodrigo Fabrizio | Done |
| US-03 | Conocer beneficio por segmento | UT-02 | Implementar beneficios por segmento | Implementar en la Landing Page la presentación de los beneficios de FleetSafe según cada segmento objetivo. | 3 | Juan Manuel | Done |
| US-04 | Solicitar contacto o demostración | UT-01 | Diseñar sección de contacto | Diseñar la sección de contacto de la Landing Page para permitir al visitante solicitar información o una demostración de FleetSafe. | 2 | Alejandro | Done |
| US-04 | Solicitar contacto o demostración | UT-02 | Implementar llamada a la acción | Implementar los botones y elementos de llamada a la acción que permitan al visitante solicitar contacto o una demostración. | 2 | Juan Manuel | Done |
| US-08 | Asignar rol a usuario | UT-01 | Diseñar selector de rol | Diseñar en Figma el componente que permite seleccionar el rol correspondiente al usuario dentro de FleetSafe. | 2 | Gerardo Palacin | Done |
| US-08 | Asignar rol a usuario | UT-02 | Definir roles del sistema | Definir la representación de los roles de usuario y su relación con las funcionalidades de la plataforma. | 2 | Elizabeth Noelia | Done |
| US-09 | Iniciar sesión | UT-01 | Diseñar pantalla de inicio de sesión | Diseñar en Figma la pantalla de inicio de sesión de FleetSafe, incluyendo los campos y elementos necesarios para la autenticación. | 2 | Gerardo Palacin | Done |
| US-09 | Iniciar sesión | UT-02 | Definir flujo de autenticación | Definir el flujo de acceso del usuario desde el formulario de inicio de sesión hacia la plataforma. | 2 | Rodrigo Fabrizio | Done |
| US-10 | Cerrar sesión | UT-01 | Diseñar opción de cierre de sesión | Diseñar la opción de cierre de sesión dentro de la interfaz de FleetSafe. | 1 | Alejandro | Done |
| US-10 | Cerrar sesión | UT-02 | Definir flujo de cierre de sesión | Definir el comportamiento esperado al finalizar la sesión activa del usuario. | 1 | Elizabeth Noelia | Done |
| US-07 | Registrar nuevo usuario | UT-01 | Diseñar pantalla de registro de usuario | Diseñar en Figma el formulario para registrar nuevos usuarios dentro de una empresa. | 3 | Rodrigo Fabrizio | Done |
| US-07 | Registrar nuevo usuario | UT-02 | Definir datos del usuario | Definir los datos necesarios para el registro de un nuevo usuario y su relación con la empresa. | 2 | Alejandro | Done |
| US-06 | Visualizar información de contacto y redes | UT-01 | Diseñar sección de contacto y redes | Diseñar la sección de la Landing Page que presenta la información de contacto y las redes sociales de FleetSafe. | 2 | Alejandro | Done |
| US-06 | Visualizar información de contacto y redes | UT-02 | Implementar enlaces de contacto y redes | Implementar los elementos visuales y enlaces correspondientes a los canales de contacto y redes sociales de FleetSafe. | 2 | Juan Manuel | Done |

link: https://trello.com/invite/b/6aadf6a6e6949ba68c504edf/ATTI9ae2353a166b688a7c7b163c68cf7fedE24284AE/sprint-1-fleetsafe

<a id="5214-development-evidence-for-sprint-review"></a>
#### 5.2.1.4. Development Evidence for Sprint Review.

Durante el Sprint 1, el desarrollo se concentró en la implementación de la Landing Page de FleetSafe. La Web Application y los Web Services no fueron implementados durante este Sprint, por encontrarse fuera del alcance de desarrollo establecido para esta iteración.

<a id="5215-execution-evidence-for-sprint-review"></a>
#### 5.2.1.5. Execution Evidence for Sprint Review.

Se evidencia el avance del primer sprint por medio del desarrollo del los capitulos del reporte asi tambien como la creación de un landing page que evidencia nos de a conocer y el modelo de negocio. Por medio de este enlace:
https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/

<a id="5216-services-documentation-evidence-for-sprint-review"></a>
#### 5.2.1.6. Services Documentation Evidence for Sprint Review.

En el primer Sprint solamente se ha desarrollado la Landing Page por lo que no se ha hecho uso de servicios web.

<a id="5217-software-deployment-evidence-for-sprint-review"></a>
#### 5.2.1.7. Software Deployment Evidence for Sprint Review.

Durante el Sprint 1 se realizó el proceso de implementación y despliegue de la primera versión funcional de la Landing Page de FleetSafe, correspondiente al alcance definido para este sprint. De acuerdo con el alcance establecido, durante esta iteración se priorizó contar con una versión publicada y accesible de la Landing Page.

Para el despliegue se utilizó GitHub Pages, aprovechando el repositorio destinado al desarrollo de la Landing Page. La publicación permitió disponer de una versión accesible mediante una URL pública, facilitando la revisión de la solución y la validación de la navegación y el contenido implementado.

El proceso realizado durante el Sprint comprendió las siguientes actividades:

1. Desarrollo y organización de los archivos correspondientes a la Landing Page de FleetSafe.
2. Integración de la estructura, contenido y estilos definidos para la primera versión.
3. Implementación de las principales secciones de la Landing Page de FleetSafe.
4. Verificación de la navegación entre las principales secciones de la Landing Page.
5. Revisión de la visualización en diferentes dimensiones de pantalla, considerando el enfoque responsive.
6. Configuración del repositorio para la publicación mediante GitHub Pages.
7. Publicación de la versión desarrollada en la rama configurada para el despliegue.
8. Verificación del acceso mediante la URL pública de la Landing Page.
9. Comprobación final de las principales secciones y llamadas a la acción disponibles en la versión desplegada.

**Información del despliegue**

| Producto | Repositorio / Plataforma | Tecnología | Plataforma de despliegue | Estado | URL |
|---|---|---|---|---|---|
| Landing Page | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-website | HTML5, CSS3 y JavaScript | GitHub Pages | Desplegado | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/ |

La Landing Page fue desarrollada utilizando HTML5, CSS3 y JavaScript, tecnologías establecidas para la implementación de la primera versión del producto. Asimismo, el uso de GitHub Pages permitió centralizar el proceso de publicación y disponer de una versión accesible de la Landing Page para su revisión durante el Sprint Review.


<a id="5218-team-collaboration-insights-during-sprint"></a>
#### 5.2.1.8. Team Collaboration Insights during Sprint.

![S1TCI](assets/teamCollaborationInsights/sprint1-teamCollaborationInsights.png)

<a id="522-sprint-2"></a>
### 5.2.2. Sprint 2

<a id="5221-sprint-planning-2"></a>
#### 5.2.2.1. Sprint Planning 2.

El Sprint 2 tiene como propósito la primera versión desplegada de la Frontend Web Application, exigida para la entrega TB1. En la reunión de planificación, realizada por Google Meet, el equipo revisó lo alcanzado en el Sprint 1, identificó lo que faltaba para la entrega y acordó implementar los flujos que sostienen la propuesta de valor de FleetSafe: la inspección preoperacional del conductor, el registro y seguimiento de incidencias, el control de la documentación vehicular y la consulta de la flota. A partir de esa reunión, la coordinación continuó de forma asíncrona: cada integrante tomó un bounded context y la integración se acordó mediante Pull Requests en GitHub.

| Sprint 2 | Sprint 2 |
|---|---|
| **Sprint Planning Background** | |
| **Date** | 2026-10-07 |
| **Time** | 07:00 PM |
| **Location** | Reunión virtual por Google Meet |
| **Prepared By** | Espino Flores, Alejandro |
| **Attendees (to planning meeting)** | Espino Flores, Alejandro / Palacin Lazo, Gerardo Valentin / Aguilar Untiveros, Rodrigo Fabrizio / Santos Torres, Juan Manuel / Apaza Bocanegra, Elizabeth Noelia |
| **Sprint 1 Review Summary** | En el Sprint 1 se completaron los capítulos I a IV del informe y se publicó la primera versión del Landing Page en GitHub Pages. La revisión de la entrega señaló que el Product Backlog no permitía rastrear las User Stories ni su asignación a sprints, lo que se corrigió en la versión 0.9.3 del informe. |
| **Sprint 1 Retrospective Summary** | El equipo identificó como acierto la organización por bounded context, que permitió repartir el trabajo sin bloqueos entre integrantes. Como oportunidad de mejora, cada integrante había resuelto de forma distinta las mismas decisiones técnicas —tipo de identificador, configuración de entornos, simulación de la API y manejo de errores—, lo que impedía integrar las ramas. Se acordó adoptar como referencia común el proyecto `learning-center` del curso y acordar las decisiones compartidas antes de implementar cada contexto. |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | **Nuestro enfoque está en** que en la aplicación web los conductores registren la inspección de su vehículo antes de salir, y que los supervisores de flota consulten sus vehículos, den seguimiento a las incidencias y controlen la vigencia de los documentos. **Creemos que esto entrega** una forma ordenada de registrar el estado de cada elemento de su vehículo **a** los conductores; visibilidad de sus unidades, de los problemas con sus acciones correctivas y de los documentos por vencer **a** los supervisores de flota; y mayor control preventivo sobre su flota **a** las empresas de transporte de carga. **Esto se confirmará cuando** en la aplicación web publicada, un conductor registre su kilometraje y el estado de los 42 elementos de inspección en menos de 5 minutos, y un supervisor registre una incidencia con su acción correctiva en menos de 3 minutos e identifique en menos de 1 minuto los documentos que vencen en los próximos 30 días. |
| **Sprint 2 Velocity** | 31 |
| **Sum of Story Points** | 31 |

Las User Stories implementadas en el Sprint 2 son US13, US17, US18, US27, US28, US30, US32, US33 y US34. El Product Backlog de la sección 3.3 asignaba al Sprint 2 los epics de Identity and Access (EP02) y Fleet Management (EP03); el equipo priorizó los contextos del núcleo del dominio y dejó Identity and Access para el siguiente sprint, por lo que la columna *Sprint* de la sección 3.3 debe actualizarse en consecuencia.

<a id="5222-aspect-leaders-and-collaborators"></a>
#### 5.2.2.2. Aspect Leaders and Collaborators.

Los aspectos del Sprint 2 corresponden a los bounded contexts implementados en la Web Application, más dos aspectos transversales: la base compartida (`shared`), que todos los contextos utilizan, y el despliegue. Cada contexto tiene un líder responsable de su implementación, y la base compartida se alineó con el proyecto de referencia del curso antes de integrar los contextos.

| Team Member (Last Name, First Name) | GitHub Username | Pre-Operational Inspection Leader (L) / Collaborator (C) | Incident Management Leader (L) / Collaborator (C) | Fleet Management Leader (L) / Collaborator (C) | Vehicle Documentation Leader (L) / Collaborator (C) | Shared y Layout Leader (L) / Collaborator (C) | Deployment Leader (L) / Collaborator (C) |
|---|---|---|---|---|---|---|---|
| Espino Flores, Alejandro | CafecitoSKR | L | C | C | C | L | L |
| Apaza Bocanegra, Elizabeth Noelia | Elizabeth-Apaza | C | — | — | — | — | — |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | — | L | — | — | C | — |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | — | — | L | — | C | — |
| Santos Torres, Juan Manuel | JuanManuel312 | — | — | — | L | — | — |

<a id="5223-sprint-backlog-2"></a>
#### 5.2.2.3. Sprint Backlog 2.

El objetivo del Sprint 2 es que la Web Application permita al conductor iniciar y registrar su inspección preoperacional, y al supervisor de flota gestionar incidencias, consultar la documentación vehicular y la flota, todo ello desplegado y accesible por una URL pública. El Sprint Backlog incluye las tareas derivadas de estas User Stories y las que no dependen de ninguna en particular, como la base compartida, la API simulada y el despliegue.

Las horas de cada tarea se estimaron a partir de la actividad registrada en sus commits: cada sesión de trabajo cuenta su duración más dos horas de trabajo previo a su primer commit, y una pausa de más de noventa minutos entre commits inicia una nueva sesión.

Tablero del Sprint 2: https://trello.com/b/UPVJLXVw/fleetsafe-sprint-2

<img src="assets/sprint2/backlog-trello-board.png" width="700" alt="Tablero del Sprint Backlog 2 en Trello con las veinte tareas completadas">

| Sprint # | Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|---|---:|---|---|
| Sprint 2 | — | Base compartida | T01 | Construir y alinear la base compartida con el proyecto de referencia | Crear la estructura inicial de la aplicación e implementar `BaseEntity`, `BaseResource`, `BaseAssembler`, `BaseApiEndpoint`, `ErrorHandlingEnabledBaseType` y `BaseApi` según el proyecto `learning-center`. | 20 | Gerardo Palacin, Alejandro Espino | Done |
| Sprint 2 | — | Base compartida | T02 | Configurar la internacionalización | Cargar las traducciones `en-US` y `es-419` con `@ngx-translate/http-loader` y añadir el selector de idioma. | 6 | Alejandro Espino | Done |
| Sprint 2 | — | Base compartida | T03 | Rediseñar el layout con la identidad de marca | Implementar el menú lateral por categoría de bounded context, la barra superior y el pie de página, y adaptarlos a pantallas pequeñas. | 7 | Rodrigo Aguilar, Alejandro Espino | Done |
| Sprint 2 | — | API simulada | T04 | Publicar el contrato OpenAPI | Publicar en el repositorio Web Services el contrato de Identity and Access y de Pre-Operational Inspection. | 7 | Alejandro Espino | Done |
| Sprint 2 | — | API simulada | T05 | Construir la API simulada con json-server | Definir `server/db.json` y `server/routes.json` con los recursos de los cuatro contextos bajo el prefijo `/api/v1`. | 9 | Alejandro Espino | Done |
| Sprint 2 | US13 | Consultar listado de vehículos | T06 | Implementar el dominio y la infraestructura de flota | Implementar las entidades, assemblers y endpoints de empresas, flotas, vehículos, conductores y asignaciones. | 5 | Gerardo Palacin | Done |
| Sprint 2 | US13 | Consultar listado de vehículos | T07 | Implementar el resumen de flota y la lista de vehículos | Implementar la vista de resumen de flota y la tabla de vehículos con su estado. | 2 | Gerardo Palacin | Done |
| Sprint 2 | US17 | Iniciar inspección preoperacional | T08 | Implementar el dominio y la infraestructura de inspección | Implementar las entidades de inspección, el catálogo de 42 elementos SUTRAN agrupados por sistema y sus endpoints. | 7 | Alejandro Espino | Done |
| Sprint 2 | US17 | Iniciar inspección preoperacional | T09 | Cargar el catálogo de elementos de inspección | Construir el catálogo de elementos de inspección y sus textos a partir de la normativa SUTRAN. | 3 | Elizabeth Apaza | Done |
| Sprint 2 | US17 | Iniciar inspección preoperacional | T10 | Implementar la vista del vehículo asignado | Mostrar el vehículo asignado al conductor y solicitar el odómetro antes de iniciar la inspección. | 8 | Alejandro Espino | Done |
| Sprint 2 | US18 | Registrar estado de elementos de inspección | T11 | Implementar el checklist por sistema | Implementar el recorrido por sistema con el selector Conforme, Observado y Falla, el progreso y el guardado de cada respuesta. | 5 | Alejandro Espino | Done |
| Sprint 2 | US27 | Registrar incidencia | T12 | Implementar el dominio y la infraestructura de incidencias | Implementar el aggregate de incidencia, sus comandos y los endpoints de incidencias y tipos de incidencia. | 4 | Rodrigo Aguilar | Done |
| Sprint 2 | US27 | Registrar incidencia | T13 | Implementar el formulario de incidencia | Implementar el registro y la edición de una incidencia con su origen, severidad y tipo. | 2 | Rodrigo Aguilar | Done |
| Sprint 2 | US28 | Consultar incidencias registradas | T14 | Implementar la lista y el detalle de incidencias | Implementar la tabla paginada de incidencias y la vista de detalle con acciones, reparaciones y seguimientos. | 4 | Rodrigo Aguilar | Done |
| Sprint 2 | US30 | Registrar acción correctiva | T15 | Implementar los formularios de seguimiento | Implementar el registro de acciones correctivas, la programación de reparaciones y los seguimientos de una incidencia. | 2 | Rodrigo Aguilar | Done |
| Sprint 2 | US32 | Registrar documento vehicular | T16 | Implementar el registro de documentos | Implementar el formulario de registro con validación de fechas y del enlace al documento digital. | 2 | Juan Manuel Santos | Done |
| Sprint 2 | US33 | Consultar documentos próximos a vencer | T17 | Implementar el panel de vigencia | Implementar los contadores por estado, los filtros por vehículo y estado, y la lista de documentos próximos a vencer. | 2 | Juan Manuel Santos | Done |
| Sprint 2 | US34 | Actualizar documento vehicular | T18 | Implementar la actualización de documentos | Permitir actualizar un documento y recalcular su estado de vigencia. | 2 | Juan Manuel Santos | Done |
| Sprint 2 | US32–US34 | Documentación vehicular | T19 | Alinear la documentación vehicular con la base compartida | Reemplazar el servidor propio por los endpoints, assemblers y store de la base compartida. | 2 | Alejandro Espino | Done |
| Sprint 2 | — | Despliegue | T20 | Desplegar la Web Application y la API simulada | Configurar GitHub Pages con GitHub Actions y el servicio de Render, y publicar las versiones con su tag. | 7 | Alejandro Espino | Done |

<a id="5224-development-evidence-for-sprint-review"></a>
#### 5.2.2.4. Development Evidence for Sprint Review.

Durante el Sprint 2 se implementó la Frontend Web Application con cuatro bounded contexts —Pre-Operational Inspection, Incident Management, Fleet Management y Vehicle Documentation— sobre una base compartida alineada con el proyecto de referencia del curso, y se publicó en el repositorio Web Services el contrato OpenAPI que la Web Application consume. El Landing Page no recibió cambios en este sprint. Cada contexto se desarrolló en su propia rama `feature/*` y se integró en `develop` mediante Pull Request, conservando la autoría de cada commit; las correcciones posteriores al despliegue se integraron como ramas `fix/*` y `hotfix/*`, y cada versión publicada se preparó en una rama `release/*`.

La tabla recoge los commits del sprint, sin los commits de merge, en orden cronológico.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| Frontend-Web-Application | develop | 42fe307 | chore: initialize angular project | — | 2026-09-29 |
| Frontend-Web-Application | develop | 4567bd1 | build: add angular material | — | 2026-09-29 |
| Frontend-Web-Application | feature/configuration | da1f405 | build(i18n): add ngx-translate with en-US and es-419 | — | 2026-09-29 |
| Frontend-Web-Application | feature/vehicle-documentation | 823a046 | chore: rename translation directories. | — | 2026-10-04 |
| Frontend-Web-Application | develop | 2e2ead2 | chore: rename translation directories. | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 4ef3fbc | chore: initial commit. | — | 2026-10-04 |
| Frontend-Web-Application | develop | 32dea71 | chore: initial commit. | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 2362104 | chore: implement server directory with db and routes.json | — | 2026-10-04 |
| Frontend-Web-Application | develop | 1eaec14 | chore: implement server directory with db and routes.json | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 2a0fa71 | chore: implement enviroment for developers. | — | 2026-10-04 |
| Frontend-Web-Application | develop | f6c78ef | chore: implement enviroment for developers. | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 156c084 | feat(shared): add base entity with numeric identifier. | — | 2026-10-04 |
| Frontend-Web-Application | develop | 05ae06d | feat(shared): add base entity with numeric identifier. | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | f1ba497 | feat(shared): add base response and resource. | — | 2026-10-04 |
| Frontend-Web-Application | develop | 1437aba | feat(shared): add base response and resource. | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 06f562c | feat(shared): add base assembler | — | 2026-10-04 |
| Frontend-Web-Application | develop | ad52323 | feat(shared): add base assembler | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 579b7fd | feat(shared): update translations for the web application | — | 2026-10-04 |
| Frontend-Web-Application | develop | df8ea9e | feat(shared): update translations for the web application | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 83b4d23 | feat(shared): update visual material | — | 2026-10-04 |
| Frontend-Web-Application | develop | e17d76a | feat(shared): update visual material | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 296f2be | feat(shared): update logic and redundant lines of coding from infrastructure layer | — | 2026-10-04 |
| Frontend-Web-Application | develop | 18d77f6 | feat(shared): update logic and redundant lines of coding from infrastructure layer | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 103fde3 | feat(shared): correct placement for footer, language switcher and layout | — | 2026-10-04 |
| Frontend-Web-Application | develop | ce7f530 | feat(shared): correct placement for footer, language switcher and layout | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 76719d9 | chore: update angular version | — | 2026-10-04 |
| Frontend-Web-Application | develop | e6aa255 | chore: update angular version | — | 2026-10-04 |
| Frontend-Web-Application | feature/vehicle-documentation | 3418d69 | chore: update files for shared directory new logic | — | 2026-10-04 |
| Frontend-Web-Application | develop | 55deb36 | chore: update files for shared directory new logic | — | 2026-10-04 |
| Frontend-Web-Application | feature/incident-management | 7c247b6 | feat(incident): add incident aggregate and value objects | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 9abaf5a | feat(incident): add incident domain commands | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 8ff79d6 | feat(incident): add incident and incident type rest endpoints | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 7fd081e | feat(incident): add corrective action registration endpoint | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | b47f3b1 | feat(incident): add repair scheduling and completion endpoints | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | eb05659 | feat(incident): add follow-up and resolution endpoints | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | d30d945 | feat(incident): add incident endpoints to environment configuration | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | f1b0ded | feat(incident): add signal-based store for incident management | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 54abaad | feat(incident): add incident list, form and detail views | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 9b407fd | feat(incident): add corrective action, repair and follow-up forms with routes | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 9dfd7a1 | feat(i18n): add incident management translations to es and en | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | dbf80c4 | fix(shared): update page-not-found to display current url on navigation | — | 2026-10-05 |
| Frontend-Web-Application | feature/incident-management | 809450b | feat(app): integrate incident routes, spanish locale and updated bundle budget | — | 2026-10-05 |
| Frontend-Web-Application | feature/layout-redesign | 028a94f | feat(shared): redesign sidebar, topbar and footer with brand identity | — | 2026-10-05 |
| Frontend-Web-Application | feature/layout-redesign | 7877f77 | feat(shared): restyle language switcher and add bilingual tagline | — | 2026-10-05 |
| Frontend-Web-Application | feature/vehicle-documentation | 63fc766 | feat(vehicle-documentation): define document models and date-based validity rules | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | 742d8f1 | feat(vehicle-documentation): add REST facade and configurable integration contract | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | 52895db | feat(vehicle-documentation): coordinate loading and document registration state | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | 5cb9ca3 | feat(vehicle-documentation): implement validated registration and update form | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | b3fddce | feat(vehicle-documentation): add validity dashboard filters and document actions | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | bf23f71 | feat(vehicle-documentation): integrate lazy routes and bilingual interface | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | dc6ce26 | feat(vehicle-documentation): provide persistent isolated demo REST server | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | 5b7d8fd | test(vehicle-documentation): cover validity boundaries and registration requirements | — | 2026-10-06 |
| Frontend-Web-Application | feature/vehicle-documentation | a5f106c | docs(vehicle-documentation): explain local setup requirements and team integration | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | fabcb66 | feat(shared): update files for shared directory new logic | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | fc8dabf | feat(fleet): update environment rules | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | ae122d1 | feat(fleet): update initial project configuration. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 353ed8b | feat(fleet): add company, driver, fleet, vehicle, vehicle-assignment entities in domain layer. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | dbc14c2 | feat(fleet): add company response, api endpoint and assembler in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 5af7735 | feat(fleet): add drivers response, api endpoint and assembler in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | e096c4b | feat(fleet): add fleets response, api endpoint and assembler in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 120b908 | feat(fleet): add vehicles response, api endpoint and assembler in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | c9510fd | feat(fleet): add vehicle assignments response, api endpoint and assembler in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 54c50b0 | feat(fleet): add fleet api to manipulate endpoints in domain infrastructure. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 703588a | feat(fleet): update translations. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | f3c1be8 | feat(fleet): add server files to test. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 94ea3ac | feat(fleet): update entities in domain layer. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | f8b188c | feat(fleet): add fleet.store to application layer. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 518c826 | feat(fleet): update content from fleet api, vehicle response and assembler in infrastructure layer. | — | 2026-10-06 |
| Frontend-Web-Application | develop | 2171ede | refactor(i18n): load translations per bounded context with en-US and es-419 | — | 2026-10-06 |
| Frontend-Web-Application | develop | 244509d | feat(shared): handle http errors globally and notify through snack bars | — | 2026-10-06 |
| Frontend-Web-Application | develop | a5a35fe | build: remove the unused ngx-translate http loader | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | dfa79dc | build(i18n): update language switcher following i18n directives. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 6c43fa6 | build: update materials. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | a99d979 | feat(fleet): add driver, fleet, vehicle assignment, vehicle directories for presentation layer | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | d76d74f | feat(fleet): update fleet routes in presentation layer. | — | 2026-10-06 |
| Frontend-Web-Application | feature/fleet-management | 24aa14a | feat(fleet): integrate bounded context fleet management in app directory. | — | 2026-10-06 |
| Frontend-Web-Application | develop | a426aee | refactor(shared): identify entities with uuid strings | — | 2026-10-06 |
| Frontend-Web-Application | develop | 2c5bf74 | build: configure the api base url per environment | — | 2026-10-06 |
| Frontend-Web-Application | develop | 0c5951a | build: add the contract mock and the stateful mock | — | 2026-10-06 |
| Frontend-Web-Application | develop | 83fca4b | feat(shared): expose the current user through a port | — | 2026-10-06 |
| Frontend-Web-Application | develop | 5893ee1 | fix(shared): redirect the empty path to home | — | 2026-10-06 |
| Frontend-Web-Application | feature/pre-operational-inspection | 08a5067 | feat(inspection): model the inspection aggregate and its rules | — | 2026-10-06 |
| Frontend-Web-Application | develop | 63d21a0 | refactor(shared): model entities and auditable aggregate roots as abstract classes | — | 2026-10-06 |
| Frontend-Web-Application | feature/pre-operational-inspection | 645f954 | refactor(inspection): extend the shared domain base classes | — | 2026-10-06 |
| Frontend-Web-Application | feature/pre-operational-inspection | e513b08 | refactor(inspection): keep the entities to their state until use cases need behavior | — | 2026-10-06 |
| Frontend-Web-Application | feature/shared-api-client | 6c42a13 | feat(shared): compose api calls through a client that resolves the base url | — | 2026-10-06 |
| Frontend-Web-Application | feature/pre-operational-inspection | 016781e | feat(inspection): consume the inspection api needed to start an inspection | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | df3d364 | fix(inspection): remove a stray character from the assigned vehicle assembler | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 10dd34a | feat(inspection): add the inspection store to start an inspection | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 734f80b | fix(inspection): mark the inspection as starting only when the request is sent | — | 2026-10-07 |
| Frontend-Web-Application | feature/shared-auth-interceptor | ca8a3d7 | feat(shared): send the access token with every api request | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 6c93479 | feat(shared): provide the material defaults of the application | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 3e68bea | feat(inspection): let the driver start an inspection from the assigned vehicle | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 9ce44fd | fix(inspection): keep the error state icon apart from the start error styles | — | 2026-10-07 |
| Frontend-Web-Application | feature/shared-theme | 7872bfa | build: disable angular cli analytics for the project | — | 2026-10-07 |
| Frontend-Web-Application | feature/shared-theme | 40ecb76 | feat(shared): theme angular material with the fleetsafe brand | — | 2026-10-07 |
| Frontend-Web-Application | feature/shared-theme | 97379cf | feat(shared): show notifications as toasts with a severity icon | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | f121f2d | feat(inspection): populate SUTRAN inspection catalog items and mock inspection history | Added inspection items and inspection records to db.json for vehicle safety checks. | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 1c8e683 | feat(inspection): add inspection translation keys to es-419 dictionary | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | b7b4d21 | feat(inspection): add inspection translation keys to en-US dictionary | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 6381317 | refactor(inspection): move the inspection translations to their bounded context | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | fe97ba1 | build(inspection): shape the mock data after the inspection and fleet contracts | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 82ea8e4 | fix(inspection): surface unexpected errors when starting an inspection | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | f598da3 | build: replace json-server and the installed prism with msw and prism on demand | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | ac2c78d | feat(shared): start the mock api in development before the application | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 7e2df57 | feat(inspection): mock the inspection api with the sutran catalog | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 224b971 | feat(inspection): mock registering and correcting checklist results | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | b4b9493 | build(inspection): assign each mock catalog item to its vehicle system | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | ae52f1f | feat(inspection): add the checklist texts and the vehicle system names | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 95d4337 | feat(inspection): let the driver answer each item of the checklist | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | bf690c2 | feat(inspection): walk the checklist one vehicle system at a time | — | 2026-10-07 |
| Frontend-Web-Application | refactor/shared-learning-center | d093188 | refactor(shared): rename the shared views folder as in the reference | — | 2026-10-07 |
| Frontend-Web-Application | refactor/shared-learning-center | 16d1879 | refactor(shared): align the shared kernel with the learning center reference | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | a72d449 | build: return to json-server as the mock api of the reference | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 9f6b931 | refactor(inspection): keep the inspection texts in the single dictionary per language | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 2e11fa7 | build: lock the dependencies of the reference mock api | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | b27d269 | refactor(inspection): model the inspection domain with private fields as in the reference | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 1b5ce47 | refactor(inspection): reach the api through reference endpoints and assemblers | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | bd21a2f | refactor(inspection): manage the inspection state as the reference stores do | — | 2026-10-07 |
| Frontend-Web-Application | feature/pre-operational-inspection | 5af6f59 | refactor(inspection): drive the screens through the reference store and forms | — | 2026-10-07 |
| Frontend-Web-Application | feature/incident-management | 9dc462d | refactor(incident): identify incidents with string ids as the shared kernel does | — | 2026-10-07 |
| Frontend-Web-Application | feature/fleet-management | 1ab8f13 | refactor(fleet): reach the fleet api through the shared endpoint without an id type | — | 2026-10-07 |
| Frontend-Web-Application | release/0.2.0 | a6b895a | chore(release): prepare version 0.2.0 | — | 2026-10-07 |
| Frontend-Web-Application | feature/deployment | a3217e5 | ci: deploy the web application to github pages | — | 2026-10-08 |
| Frontend-Web-Application | feature/deployment | 7bb6bf0 | build: point the production environment to the deployed mock api | — | 2026-10-08 |
| Frontend-Web-Application | release/0.2.1 | 55160f3 | chore(release): prepare version 0.2.1 | — | 2026-10-08 |
| Frontend-Web-Application | hotfix/0.2.2 | d007744 | fix(shared): load the translations without the http interceptors | — | 2026-10-08 |
| Frontend-Web-Application | hotfix/0.2.2 | 5d98fbb | chore(release): prepare version 0.2.2 | — | 2026-10-08 |
| Frontend-Web-Application | hotfix/0.2.2 | 12f78cd | style(shared): format the translation loader configuration | — | 2026-10-08 |
| Frontend-Web-Application | fix/deployed-screens | 07d6906 | fix(shared): show every sidebar label over the brand color | — | 2026-10-08 |
| Frontend-Web-Application | fix/deployed-screens | 958d407 | fix(shared): show the released version in the sidebar | — | 2026-10-08 |
| Frontend-Web-Application | fix/deployed-screens | 6d82d65 | fix(incident): seed the mock api with incidents and their types | — | 2026-10-08 |
| Frontend-Web-Application | fix/deployed-screens | 0e3ce44 | refactor(vehicle-documentation): reach the shared mock api through the reference endpoints and store | — | 2026-10-08 |
| Frontend-Web-Application | release/0.2.3 | 4e8d7d6 | chore(release): prepare version 0.2.3 | — | 2026-10-08 |
| Frontend-Web-Application | hotfix/0.2.4 | 94571b9 | fix(shared): rewrite the mock api paths so requests by id reach their collection | — | 2026-10-08 |
| Frontend-Web-Application | hotfix/0.2.4 | 075aab6 | chore(release): prepare version 0.2.4 | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | 3a1ad1d | fix(incident): return i18n error keys from store | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | bc0d0fe | fix(incident): translate error message in list view | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | 3ab4c67 | fix(incident): add loadFailed and notFound i18n keys | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | b26dea9 | fix(incident): use origin and severity label keys in form | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | e2e2e8f | fix(incident): use label keys for origin, severity and status in detail view | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-i18n-translations | 1bcfaae | fix(incident): add origin, severity and status label i18n keys | — | 2026-10-08 |
| Frontend-Web-Application | fix/mobile-layout | e16fee3 | fix(shared): collapse the sidebar behind a menu button on small screens | — | 2026-10-08 |
| Frontend-Web-Application | release/0.2.5 | 5d86b85 | chore(release): prepare version 0.2.5 | — | 2026-10-08 |
| Frontend-Web-Application | fix/result-selector-narrow | 463eac8 | fix(inspection): fit the result selector on narrow checklist cards | — | 2026-10-08 |
| Frontend-Web-Application | release/0.2.6 | fd94877 | chore(release): prepare version 0.2.6 | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-form-improvements | 0d3823f | fix(shared): point incident sidebar link to the real route | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-form-improvements | 8eadff4 | style(incident): center form layout and align action buttons | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-form-improvements | 155e819 | style(incident): use mat-flat-button for the primary form action | — | 2026-10-08 |
| Frontend-Web-Application | fix/incident-form-improvements | 878790e | style(shared): tune button hover, focus and pressed state opacities | — | 2026-10-08 |
| Frontend-Web-Application | fix/fleet-assignments-mock | 7645d69 | fix(fleet): serve the vehicle assignments under the path the fleet api requests | — | 2026-10-08 |
| Frontend-Web-Application | release/0.2.7 | cb4416f | chore(release): prepare version 0.2.7 | — | 2026-10-08 |
| Web-Services | develop | 38aec67 | chore: initialize repository | — | 2026-09-29 |
| Web-Services | feature/openapi-contracts | 7a49570 | feat(api): add the shared components and the root document of the contract | — | 2026-10-06 |
| Web-Services | feature/openapi-contracts | 3c0a8b0 | feat(iam): add the identity and access contract | — | 2026-10-06 |
| Web-Services | feature/openapi-contracts | 5b94c4c | feat(inspection): add the pre-operational inspection contract | — | 2026-10-06 |
| Web-Services | feature/openapi-contracts | 4289d3e | docs(api): describe the license and the tags of the contract | — | 2026-10-06 |
| Web-Services | fix/inspection-item-audit | a90bfff | fix(inspection): expose the audit timestamps of inspection items | — | 2026-10-06 |
| Web-Services | feature/driver-vehicle-assignment | 3c44080 | feat(fleet): expose the active vehicle assignment of the signed-in driver | — | 2026-10-06 |

<a id="5225-execution-evidence-for-sprint-review"></a>
#### 5.2.2.5. Execution Evidence for Sprint Review.

Al cierre del Sprint 2, la Web Application está desplegada en https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/ en su versión 0.2.7. El conductor puede consultar su vehículo asignado, iniciar una inspección preoperacional registrando el odómetro y recorrer el checklist de 42 elementos agrupados en ocho sistemas, marcando cada uno como Conforme, Observado o Falla; la interfaz señala que los elementos no conformes requieren una observación, cuyo registro se implementa en el Sprint 3. El supervisor de flota puede registrar incidencias, consultar su detalle con las acciones correctivas, reparaciones y seguimientos, controlar la vigencia de la documentación vehicular y consultar el resumen de su flota. Toda la interfaz está disponible en inglés y en español, y se adapta a pantallas de escritorio y de teléfono.

**Flujo del conductor — inspección preoperacional (teléfono)**

| Vehículo asignado | Menú de navegación | Checklist al iniciar | Checklist con respuestas |
|:---:|:---:|:---:|:---:|
| <img src="assets/sprint2/execution-mobile-start-inspection-en.png" width="200" alt="Vista del vehículo asignado en teléfono"> | <img src="assets/sprint2/execution-mobile-menu-en.png" width="200" alt="Menú lateral abierto en teléfono"> | <img src="assets/sprint2/execution-mobile-checklist-start-en.png" width="200" alt="Checklist de inspección al iniciar"> | <img src="assets/sprint2/execution-mobile-checklist-answered-es.png" width="200" alt="Checklist con elementos respondidos, en español"> |

**Flujo del conductor — inspección preoperacional (escritorio)**

![Inicio de la inspección con el odómetro registrado](assets/sprint2/execution-start-inspection-filled-en.png)

![Checklist de inspección con elementos respondidos, en español](assets/sprint2/execution-inspection-checklist-answered-es.png)

**Incident Management**

![Lista de incidencias registradas](assets/sprint2/execution-incidents-en.png)

![Detalle de una incidencia con sus acciones correctivas, reparaciones y seguimientos, en español](assets/sprint2/execution-incident-detail-es.png)

**Vehicle Documentation**

![Panel de vigencia de la documentación vehicular](assets/sprint2/execution-vehicle-documentation-en.png)

**Fleet Management**

![Resumen de la flota](assets/sprint2/execution-fleet-en.png)

![Lista de vehículos de la flota, en español](assets/sprint2/execution-fleet-vehicles-es.png)

Video de la navegación lograda: https://youtu.be/xfpyuPoml0A?si=wCobu-tC12ya4j89

<a id="5226-services-documentation-evidence-for-sprint-review"></a>
#### 5.2.2.6. Services Documentation Evidence for Sprint Review.

El Backend RESTful API se implementa a partir del Sprint 3. En este sprint se publicó en el repositorio Web Services el contrato OpenAPI que lo especifica, para los contextos de Identity and Access y Pre-Operational Inspection, y la Web Application consume una API simulada con json-server que sirve los mismos recursos bajo el prefijo `/api/v1`. El contrato se valida con Redocly y puede servirse en local con Prism mediante `npm run mock:contract` en el repositorio de la Web Application.

- Contrato: https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services/blob/develop/openapi/openapi.yaml
- API simulada desplegada: https://fleetsafe-api.onrender.com/api/v1

| Endpoint | Acciones implementadas | Verbo HTTP | Sintaxis de llamada | Parámetros | Response |
|---|---|---|---|---|---|
| `/drivers/me/vehicle-assignment` | Consultar la asignación activa del conductor | GET | `GET /api/v1/drivers/me/vehicle-assignment` | — | `200` con la asignación y el vehículo: `{ "id", "driverId", "assignedFrom", "vehicle": { "id", "plate": "ABC-123", "brand": "Volvo", "model": "FH 460" } }`. `404` si el conductor no tiene vehículo asignado. |
| `/inspection-items` | Consultar el catálogo de elementos de inspección | GET | `GET /api/v1/inspection-items` | — | `200` con los 42 elementos: `[{ "id", "code": "SAF-01", "name": "Brake system", "system": "BRAKES", "isSafetyComponent": true, "requiresEvidence": true, "displayOrder": 1, "isActive": true }, …]` |
| `/inspections` | Iniciar una inspección | POST | `POST /api/v1/inspections` | Cuerpo: `id`, `vehicleId`, `driverId`, `status: "IN_PROGRESS"`, `odometer`, `startedAt`, `results: []` | `201` con la inspección creada. |
| `/inspections/{id}` | Consultar una inspección | GET | `GET /api/v1/inspections/{id}` | `id`: UUID de la inspección | `200` con la inspección y sus resultados; `404` si no existe. |
| `/inspections/{id}` | Registrar el estado de un elemento | PUT | `PUT /api/v1/inspections/{id}` | `id` y la inspección con el resultado añadido en `results` (`inspectionItemId`, `itemName`, `itemCategory`, `result`: `OK` · `OBSERVED` · `FAIL`) | `200` con la inspección actualizada. |
| `/incidents` | Registrar y consultar incidencias | GET · POST | `GET /api/v1/incidents` · `POST /api/v1/incidents` | Cuerpo de `POST`: `vehicleId`, `incidentTypeId`, `origin`, `description`, `severity`, `reportedBy` | `200` con la lista de incidencias, cada una con `correctiveActions`, `repairs` y `followUps`; `201` con la incidencia creada. |
| `/incident-types` | Consultar los tipos de incidencia | GET | `GET /api/v1/incident-types` | — | `200` con `[{ "id", "code": "MECHANICAL", "name": "Mechanical failure", "isActive": true }, …]` |
| `/vehicle-documents` | Registrar, consultar y actualizar documentos | GET · POST · PUT | `GET /api/v1/vehicle-documents` · `POST /api/v1/vehicle-documents` · `PUT /api/v1/vehicle-documents/{id}` | Cuerpo: `vehicleId`, `documentTypeId`, `number`, `issueDate`, `expirationDate`, `fileUrl` | `200` con la lista; `201` o `200` con el documento registrado o actualizado. |
| `/document-types` | Consultar los tipos de documento | GET | `GET /api/v1/document-types` | — | `200` con `[{ "id", "code": "SOAT", "name": "SOAT", "isRequired": true }, …]` |
| `/fleets` · `/vehicles` · `/drivers` | Consultar la flota, sus vehículos y conductores | GET | `GET /api/v1/fleets` · `GET /api/v1/vehicles` · `GET /api/v1/drivers` | — | `200` con la lista de cada recurso. |

Contrato publicado, visualizado con Swagger UI a partir del archivo `openapi.yaml` del repositorio:

![Contrato OpenAPI de FleetSafe con las operaciones de Identity and Access, Fleet Management y Pre-Operational Inspection](assets/sprint2/services-openapi-overview.png)

Operación de consulta del catálogo de elementos de inspección, con sus parámetros y el ejemplo de respuesta:

![Operación GET /inspection-items documentada con sus parámetros y ejemplos de respuesta](assets/sprint2/services-openapi-inspection-items.png)

Operación para iniciar una inspección, con el cuerpo de la petición, la respuesta `201` y las respuestas de error con datos de muestra:

![Operación POST /inspections documentada con el cuerpo de la petición y sus respuestas](assets/sprint2/services-openapi-start-inspection.png)

Operación de consulta de la asignación activa del conductor:

![Operación GET /drivers/me/vehicle-assignment documentada con su respuesta](assets/sprint2/services-openapi-vehicle-assignment.png)

Respuesta de la API simulada desplegada al consultar el catálogo de elementos de inspección:

![Respuesta JSON del catálogo de elementos de inspección en la API simulada](assets/sprint2/deployment-mock-api-response.png)

Commits del repositorio Web Services relacionados con la documentación de este sprint (https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services):

| Commit Id | Commit Message |
|---|---|
| 7a49570 | feat(api): add the shared components and the root document of the contract |
| 3c0a8b0 | feat(iam): add the identity and access contract |
| 5b94c4c | feat(inspection): add the pre-operational inspection contract |
| 4289d3e | docs(api): describe the license and the tags of the contract |
| a90bfff | fix(inspection): expose the audit timestamps of inspection items |
| 3c44080 | feat(fleet): expose the active vehicle assignment of the signed-in driver |

<a id="5227-software-deployment-evidence-for-sprint-review"></a>
#### 5.2.2.7. Software Deployment Evidence for Sprint Review.

En el Sprint 2 se desplegaron la Frontend Web Application y la API simulada que consume, siguiendo la configuración descrita en la sección 5.1.4. El Landing Page continúa publicado en GitHub Pages desde el Sprint 1.

| Producto | Repositorio | Plataforma | Estado | URL |
|---|---|---|---|---|
| Landing Page | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-website | GitHub Pages | Desplegado (Sprint 1) | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/ |
| Frontend Web Application | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-application | GitHub Pages con GitHub Actions | Desplegado, versión 0.2.7 | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/ |
| API simulada (json-server) | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-application | Render | Desplegado | https://fleetsafe-api.onrender.com/api/v1 |
| Backend RESTful API | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services | Azure Container Apps | Contrato publicado; despliegue en el Sprint 3 | — |

**1. Configuración de GitHub Pages.** En el repositorio de la Web Application se seleccionó como origen de publicación GitHub Actions, de modo que lo publicado es el resultado de la construcción de Angular y no el contenido de una rama.

![Configuración de GitHub Pages con origen GitHub Actions](assets/sprint2/deployment-github-pages-settings.png)

**2. Automatización del despliegue.** El flujo de trabajo `deploy.yml` se ejecuta con cada integración en `main`. Su trabajo `build` instala las dependencias y construye la aplicación con la subruta del repositorio, y su trabajo `deploy` la publica en el entorno `github-pages`.

![Ejecuciones del flujo de trabajo de despliegue](assets/sprint2/deployment-actions-runs.png)

![Detalle de una ejecución con los trabajos build y deploy completados](assets/sprint2/deployment-actions-run-detail.png)

**3. Creación del servicio de la API simulada en Render.** Se creó un Web Service a partir del mismo repositorio, en la región de Virginia y con el plan gratuito.

![Servicio fleetsafe-api en Render](assets/sprint2/deployment-render-general.png)

**4. Configuración de construcción y arranque.** Render instala las dependencias con `npm ci` desde la rama `main` y arranca json-server con los datos de `server/db.json` y las reglas de `server/routes.json`.

![Configuración de construcción del servicio en Render](assets/sprint2/deployment-render-build.png)

![Comando de arranque y despliegue automático del servicio en Render](assets/sprint2/deployment-render-deploy.png)

**5. Publicación de versiones.** Cada versión desplegada se preparó en una rama `release/*` o `hotfix/*`, se integró en `main` mediante Pull Request y se publicó como release de GitHub con su tag de Semantic Versioning y sus notas, tomadas del `CHANGELOG.md` del repositorio.

![Releases de la Web Application](assets/sprint2/deployment-releases.png)

![Notas de la release v0.2.0](assets/sprint2/deployment-release-v0.2.0.png)

| Versión | Contenido |
|---|---|
| v0.1.0 | Base de la aplicación previa a la alineación con el proyecto de referencia. |
| v0.2.0 | Base compartida alineada con `learning-center` e integración de los cuatro bounded contexts. |
| v0.2.1 | Despliegue de la Web Application en GitHub Pages y de la API simulada en Render. |
| v0.2.2 | Carga de las traducciones en el entorno desplegado. |
| v0.2.3 | Menú lateral, versión visible, datos de incidencias y documentación vehicular sobre la API simulada. |
| v0.2.4 | Reescritura de rutas de la API simulada para las consultas por identificador. |
| v0.2.5 | Menú lateral en pantallas pequeñas y etiquetas de incidencias. |
| v0.2.6 | Selector de resultados de inspección en pantallas estrechas. |
| v0.2.7 | Asignaciones de vehículos en la API simulada, formulario de incidencias y estados de los botones. |

<a id="5228-team-collaboration-insights-during-sprint"></a>
#### 5.2.2.8. Team Collaboration Insights during Sprint.

Cada integrante desarrolló su bounded context en una rama propia a partir de `develop`. Antes de integrar los contextos, la base compartida se alineó con el proyecto de referencia del curso, y cada rama se integró después en `develop` mediante su Pull Request, conservando la autoría de cada commit. Durante el sprint se registraron 159 commits sin contar los de merge: 152 en el repositorio de la Web Application y 7 en el de Web Services.

| Integrante | GitHub Username | Commits en la Web Application | Aporte principal |
|---|---|---:|---|
| Espino Flores, Alejandro | CafecitoSKR | 69 | Base compartida, Pre-Operational Inspection, API simulada, despliegue y contrato OpenAPI |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | 46 | Fleet Management |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | 25 | Incident Management y rediseño del layout |
| Santos Torres, Juan Manuel | JuanManuel312 | 9 | Vehicle Documentation |
| Apaza Bocanegra, Elizabeth Noelia | Elizabeth-Apaza | 3 | Catálogo de elementos de inspección |

![Contribuidores del repositorio de la Web Application](assets/sprint2/collaboration-contributors.png)

![Actividad de commits del repositorio de la Web Application](assets/sprint2/collaboration-commit-activity.png)

![Pull Requests integrados durante el sprint](assets/sprint2/development-pull-requests.png)

<a id="523-sprint-3"></a>
### 5.2.3. Sprint 3

<a id="5231-sprint-planning-3"></a>
#### 5.2.3.1. Sprint Planning 3.

El Sprint 3 tiene como propósito la primera versión del Backend RESTful API de FleetSafe, exigida para la entrega AV2. En la reunión de planificación, realizada por Google Meet, el equipo acordó que cada integrante implemente en el backend el bounded context que desarrolló en la Web Application, sobre una base común construida con los patrones del proyecto de referencia del curso, y que Alejandro Espino se encargue de Identity and Access y de Vehicle Documentation.

<img src="assets/sprint3/planning-meeting.png" width="800" alt="Reunión de planificación del Sprint 3 por Google Meet con cuatro integrantes del equipo">

| Sprint 3 | Sprint 3 |
|---|---|
| **Sprint Planning Background** | |
| **Date** | 2026-10-23 |
| **Time** | 09:57 AM |
| **Location** | Reunión virtual por Google Meet |
| **Prepared By** | Espino Flores, Alejandro |
| **Attendees (to planning meeting)** | Espino Flores, Alejandro / Apaza Bocanegra, Elizabeth Noelia / Palacin Lazo, Gerardo Valentin / Aguilar Untiveros, Rodrigo Fabrizio |
| **Sprint 2 Review Summary** | En el Sprint 2 se desplegó la primera versión de la Web Application en GitHub Pages, con los bounded contexts de Pre-Operational Inspection, Incident Management, Fleet Management y Vehicle Documentation, alineados con el proyecto de referencia del curso, y una API simulada en Render. Se reorganizó el código del Landing Page y se documentó el sprint con evidencias de desarrollo, ejecución, servicios, despliegue y colaboración. |
| **Sprint 2 Retrospective Summary** | Como acierto, el equipo destacó que construir primero una base compartida permitió integrar las ramas de cada bounded context. Como oportunidades de mejora, identificó que cada integrante había resuelto de forma distinta las mismas decisiones técnicas antes de esa base, que los commits se concentraron al final del trabajo y que los Pull Requests se integraron sin revisión de otro integrante. Para el Sprint 3 se acordó partir de la base común del backend antes de implementar cada bounded context, registrar las horas de cada tarea durante el sprint y revisar los Pull Requests antes de integrarlos. |
| **Sprint Goal & User Stories** | |
| **Sprint 3 Goal** | **Nuestro enfoque está en** que los visitantes conozcan FleetSafe desde el sitio web y pasen a la aplicación web; que en ella cada usuario trabaje con su propia cuenta según su rol, para gestionar la flota, inspeccionar los vehículos y saber cuáles pueden salir; y que los developers puedan conectar otras soluciones con las funciones de FleetSafe. **Creemos que esto entrega** información en su idioma, acceso a las condiciones de uso y privacidad y un camino directo a la aplicación **a** los visitantes del sitio web; control sobre quién accede a su información y decisiones sobre cada vehículo basadas en sus reglas **a** las empresas de transporte de carga; visibilidad de los vehículos, su estado de habilitación, sus documentos y sus incidencias con seguimiento **a** los supervisores de flota; una forma de respaldar con observaciones y fotografías lo que encuentran en su inspección y de consultar sus resultados **a** los conductores; y la posibilidad de integrar y probar, con ayuda de la documentación, las funciones de acceso, vehículos, inspecciones, habilitación, incidencias y documentos **a** los developers. **Esto se confirmará cuando** en los productos publicados, un visitante lea el sitio web en español o inglés, consulte los términos de uso y la política de privacidad y llegue a la aplicación web con 1 clic; el administrador registre un usuario con su rol en menos de 2 minutos; un conductor termine en menos de 5 minutos una inspección con al menos una fotografía, el vehículo quede habilitado, observado o no habilitado según las reglas de la empresa, y el supervisor lo encuentre en menos de 1 minuto al filtrar por estado; la inspección siga disponible al volver a ingresar; y un developer ajeno al equipo, con una cuenta de prueba y solo la documentación publicada, ingrese y consulte si un vehículo puede salir en menos de 15 minutos. |
| **Sprint 3 Velocity** | 92 |
| **Sum of Story Points** | 92 |

El Sprint 3 compromete las Technical Stories del Backend RESTful API de cada bounded context y las User Stories de la Web Application que completan esos mismos contextos. Cada integrante asume las de su bounded context:

| Integrante | Bounded context | Backend RESTful API | Web Application | Story Points |
|---|---|---|---|---:|
| Espino Flores, Alejandro | Identity and Access · Evaluation and Authorization · Vehicle Documentation | US38, US42, US44 | US07 – US11, US23 – US25 | 51 |
| Palacin Lazo, Gerardo Valentin | Fleet Management | US40 | US12, US14 – US16 | 19 |
| Apaza Bocanegra, Elizabeth Noelia | Pre-Operational Inspection | US41 | US19 – US22 | 17 |
| Aguilar Untiveros, Rodrigo Fabrizio | Incident Management | US43 | — | 5 |

Las User Stories de Incident Management y Vehicle Documentation en la Web Application se entregaron en el Sprint 2, y US12, US14 – US16 de Fleet Management y US07 – US11 de Identity and Access pasan del Sprint 2 a este sprint.

<a id="5232-aspect-leaders-and-collaborators"></a>
#### 5.2.3.2. Aspect Leaders and Collaborators.

Los aspectos del Sprint 3 son los bounded contexts implementados en el Backend RESTful API y en la Web Application, y la base compartida del backend. Cada integrante lidera en el backend el bounded context que desarrolló en la Web Application, y Alejandro Espino lidera además Vehicle Documentation y la base compartida, sobre la que se construyen todos los demás.

| Team Member (Last Name, First Name) | GitHub Username | Identity and Access Leader (L) / Collaborator (C) | Evaluation and Authorization Leader (L) / Collaborator (C) | Pre-Operational Inspection Leader (L) / Collaborator (C) | Incident Management Leader (L) / Collaborator (C) | Fleet Management Leader (L) / Collaborator (C) | Vehicle Documentation Leader (L) / Collaborator (C) | Base compartida del backend Leader (L) / Collaborator (C) |
|---|---|---|---|---|---|---|---|---|
| Espino Flores, Alejandro | CafecitoSKR | L | L | C | C | C | L | L |
| Apaza Bocanegra, Elizabeth Noelia | Elizabeth-Apaza | — | — | L | — | — | — | C |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | — | — | — | L | — | — | C |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | — | — | — | — | L | — | C |

El 2026-11-07, a cinco días de la entrega, el equipo revisó el avance de cada bounded context y reasignó el trabajo pendiente. Elizabeth Apaza construyó el dominio de Pre-Operational Inspection y el catálogo de elementos de inspección completo, y Alejandro Espino asumió los endpoints de las inspecciones, el almacenamiento de sus fotografías y la integración con Evaluation and Authorization. Desde el 2026-11-08, Alejandro Espino completó también las partes que seguían pendientes en los demás bounded contexts: corrigió e integró el backend de Incident Management de Rodrigo Aguilar, y conectó con el backend las pantallas de Pre-Operational Inspection, Fleet Management, Incident Management y Vehicle Documentation de la Web Application. La matriz conserva a cada integrante como líder del bounded context que asumió en la planificación; el Sprint Backlog registra quién terminó cada tarea.

<a id="5233-sprint-backlog-3"></a>
#### 5.2.3.3. Sprint Backlog 3.

El objetivo del Sprint 3 es que cada usuario entre con su propia cuenta, que lo que registra se conserve y que FleetSafe indique qué vehículos pueden salir. Para lograrlo, la Web Application deja la API simulada y pasa a trabajar sobre su propio Backend RESTful API, desplegado y documentado. El Sprint Backlog incluye una tarea por cada User Story comprometida en la planificación y la base compartida del backend, sobre la que se construyen los bounded contexts.

Las horas de cada tarea terminada se estimaron con el mismo método del Sprint 2, a partir de la actividad registrada en sus commits: cada sesión de trabajo cuenta su duración más dos horas de trabajo previo a su primer commit, y una pausa de más de noventa minutos entre commits inicia una nueva sesión. Las tareas pendientes registran sus horas al terminar.

Tablero del Sprint 3: https://trello.com/b/6WgfBLcZ/fleetsafe-sprint-3

<img src="assets/sprint3/backlog-trello-board.png" width="700" alt="Tablero del Sprint Backlog 3 en Trello con las tareas en To-do, In-Process, To-Review y Done">

| Sprint # | Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|---|---:|---|---|
| Sprint 3 | — | Base compartida | T01 | Construir la base compartida del Backend RESTful API | Proyecto Spring Boot sobre PostgreSQL con la estructura del proyecto de referencia del curso: patrón `Result`, nombres de tablas, manejo global de errores traducido, agregados sin dependencias de JPA, imagen Docker y entrega continua a GitHub Container Registry. | 8 | Alejandro Espino | Done |
| Sprint 3 | US38 | API de autenticación | T02 | Implementar la autenticación y la gestión de usuarios | Inicio de sesión con JWT, Spring Security con roles, administrador sembrado al arrancar y los endpoints `/tokens` y `/users`. | 2 | Alejandro Espino | Done |
| Sprint 3 | US09 | Iniciar sesión | T03 | Implementar el inicio de sesión en la Web Application | Pantalla de inicio de sesión, sesión guardada hasta que caduca el token, interceptor que envía el token y guard en las rutas. | 1 | Alejandro Espino | Done |
| Sprint 3 | US10 | Cerrar sesión | T04 | Implementar el cierre de sesión | Nombre y rol del usuario en la barra superior y botón para cerrar sesión. | 1 | Alejandro Espino | Done |
| Sprint 3 | US07 | Registrar nuevo usuario | T05 | Implementar el alta de usuarios | Formulario de alta de usuario con su rol, solo para el administrador. | 1 | Alejandro Espino | Done |
| Sprint 3 | US08 | Asignar rol a usuario | T06 | Implementar el cambio de rol y de estado | Cambio de rol y activación o desactivación de cada usuario desde el listado. | 1 | Alejandro Espino | Done |
| Sprint 3 | US11 | Consultar listado de usuarios | T07 | Implementar el listado de usuarios | Listado paginado de los usuarios de la empresa con filtro por rol y estado. | 1 | Alejandro Espino | Done |
| Sprint 3 | US42 | API de evaluación y habilitación | T08 | Implementar la evaluación y la habilitación operativa | Reglas de evaluación, habilitación del vehículo, historial y levantamiento de bloqueos. Al completarse una inspección, Pre-Operational Inspection publica un evento de integración y Evaluation and Authorization la evalúa a través de una fachada; `POST /inspections/{id}/evaluate` permite repetir la evaluación. | 10 | Alejandro Espino | Done |
| Sprint 3 | US23 | Evaluar resultados de inspección | T09 | Mostrar el resultado de la evaluación de una inspección | Vista del resultado al enviar la inspección, con el estado en que queda el vehículo. | 1 | Alejandro Espino | Done |
| Sprint 3 | US24 | Determinar estado del vehículo | T10 | Mostrar el estado operativo del vehículo | Tablero con el estado habilitado, observado o no habilitado de cada vehículo de la flota. | 2 | Alejandro Espino | Done |
| Sprint 3 | US25 | Consultar vehículos por estado | T11 | Implementar la consulta de vehículos por estado | Filtro del tablero por estado operativo. | 1 | Alejandro Espino | Done |
| Sprint 3 | US44 | API de documentación vehicular | T12 | Implementar la documentación vehicular | Tipos de documento, documentos de cada vehículo con su vigencia, documentos próximos a vencer y recálculo diario del estado. | 2 | Alejandro Espino | Done |
| Sprint 3 | US41 | API de inspecciones preoperacionales | T13 | Implementar el dominio y el catálogo de elementos de inspección | Agregados, objetos de valor, servicios y persistencia de las inspecciones, y el CRUD completo del catálogo de elementos de inspección. | 7 | Elizabeth Apaza | Done |
| Sprint 3 | US19 | Registrar observaciones | T14 | Implementar el registro de observaciones | Registro de una observación sobre cada elemento marcado como observado o con falla, contra el backend. | 1 | Alejandro Espino | Done |
| Sprint 3 | US20 | Adjuntar evidencia fotográfica | T15 | Implementar la evidencia fotográfica | Fotografías JPEG o PNG de cada observación, guardadas en un contenedor privado de Azure Blob Storage. | 1 | Alejandro Espino | Done |
| Sprint 3 | US21 | Finalizar inspección preoperacional | T16 | Implementar el cierre de la inspección | Resumen de la inspección antes de enviarla y cierre cuando todos los elementos tienen resultado. | 1 | Alejandro Espino | Done |
| Sprint 3 | US22 | Consultar inspecciones realizadas | T17 | Implementar el historial de inspecciones | Historial de inspecciones de cada vehículo leído del backend. | 1 | Alejandro Espino | Done |
| Sprint 3 | US40 | API de gestión de vehículos | T18 | Implementar la gestión de vehículos | Empresa, flotas y vehículos con sus endpoints. Las asignaciones de vehículos pasan al Sprint 4. | 2 | Gerardo Palacin | Done |
| Sprint 3 | US12 | Registrar vehículo | T19 | Implementar el registro de vehículos | Formulario de registro de vehículo. | 1 | Gerardo Palacin | Done |
| Sprint 3 | US14 | Consultar detalle de vehículo | T20 | Implementar el detalle de vehículo | Vista de detalle de un vehículo. | 1 | Gerardo Palacin | Done |
| Sprint 3 | US15 | Actualizar información de vehículo | T21 | Implementar la edición de vehículos | Edición de la información de un vehículo. | 1 | Gerardo Palacin | Done |
| Sprint 3 | US16 | Asignar vehículo a conductor | T22 | Implementar la asignación de vehículos | Asignación de un vehículo a un conductor en la Web Application, todavía sobre la API simulada hasta que el backend la implemente en el Sprint 4. | 1 | Gerardo Palacin | Done |
| Sprint 3 | US43 | API de gestión de incidencias | T23 | Implementar la gestión de incidencias | Incidencias, tipos de incidencia, acciones correctivas, reparaciones y seguimientos con sus endpoints. | 3 | Rodrigo Aguilar | Done |
| Sprint 3 | US41 | API de inspecciones preoperacionales | T24 | Exponer las inspecciones y guardar sus fotografías | Endpoints para iniciar, responder, observar, adjuntar fotografías y completar una inspección; almacenamiento en Azure Blob Storage y publicación del evento de inspección completada. | 2 | Alejandro Espino | Done |
| Sprint 3 | US43 | API de gestión de incidencias | T25 | Integrar el backend de incidencias | Mensajes en inglés y español, roles por operación, respuesta `409` en cambios de estado inválidos, contrato OpenAPI, prueba de integración, tipos de incidencia de demostración, nombres de los usuarios a través de Identity and Access y evidencia de las acciones correctivas como archivo. | 5 | Alejandro Espino | Done |
| Sprint 3 | — | Base compartida | T26 | Guardar archivos de cualquier bounded context | Servicio de almacenamiento compartido sobre un contenedor privado de Azure Blob Storage, con enlaces de lectura de una hora, y fachada de Identity and Access para consultar el nombre de un usuario. | 2 | Alejandro Espino | Done |
| Sprint 3 | US12 – US15 | Gestión de vehículos | T27 | Conectar Fleet Management con el backend | La empresa, las flotas y los vehículos de la Web Application dejan la API simulada y se leen y registran en el backend. | 4 | Alejandro Espino | Done |
| Sprint 3 | US43 | API de gestión de incidencias | T28 | Conectar Incident Management con el backend | Incidencias, acciones correctivas, reparaciones y seguimientos contra el backend, con selección del vehículo por placa y de la inspección de origen, el usuario de la sesión como responsable, la evidencia como archivo y las acciones de completar reparaciones y resolver incidencias. | 4 | Alejandro Espino | Done |
| Sprint 3 | US44 | API de documentación vehicular | T29 | Conectar Vehicle Documentation con el backend | Tipos y documentos de cada vehículo contra el backend, con el documento escaneado adjunto como archivo. | 5 | Alejandro Espino | Done |

<a id="5234-development-evidence-for-sprint-review"></a>
#### 5.2.3.4. Development Evidence for Sprint Review.

Durante el Sprint 3 se construyó la primera versión del Backend RESTful API en el repositorio Web Services: la base compartida alineada con el proyecto de referencia del curso, el bounded context de Identity and Access con autenticación por JWT y gestión de usuarios, el de Evaluation and Authorization con sus reglas, habilitaciones y levantamiento de bloqueos, y el de Vehicle Documentation con el control de vigencia de los documentos, además de la imagen Docker y el flujo de entrega continua que la publica. En la Web Application se completó el bounded context de Fleet Management, se incorporaron el inicio y cierre de sesión contra el backend y la gestión de usuarios. Asimismo, el footer del componente `FooterContent`, ubicado en `src/app/shared/presentation/components/footer-content/footer-content.html`, enlaza los términos de uso y la política de privacidad mediante las rutas `landingPageUrl + '/terms.html'` y `landingPageUrl + '/privacy.html'`. En el Landing Page, la página `terms.html` contiene los términos de uso en español e inglés, y está enlazada desde el footer de `index.html`, junto con la página `privacy.html`. Las traducciones de estos textos se encuentran en `assets/i18n/es-419.js` y `assets/i18n/en-US.js`.

En la segunda mitad del sprint se integraron los bounded contexts restantes. En el backend se incorporaron Fleet Management, con la empresa, sus flotas y sus vehículos; Pre-Operational Inspection, con el catálogo de elementos, las inspecciones, sus observaciones y sus fotografías en Azure Blob Storage; e Incident Management, con sus acciones correctivas, reparaciones y seguimientos. Al completarse una inspección, Evaluation and Authorization la evalúa a través de una fachada y actualiza el estado operativo del vehículo. En la Web Application, los módulos de inspección, flota, incidencias y documentación dejaron la API simulada y trabajan contra el backend, y se añadió el tablero del estado operativo de los vehículos.

La tabla recoge los commits del sprint integrados en los repositorios, sin los commits de merge, en orden cronológico. La columna *Branch* indica la rama del Pull Request con el que cada commit se integró en `develop`.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| Web-Services | feature/platform-foundation | a06bb5b | build: set up the spring boot platform on postgresql | — | 2026-10-23 |
| Web-Services | feature/platform-foundation | de152bb | feat(shared): add the result pattern, the table naming strategy and the global exception handler | — | 2026-10-23 |
| Web-Services | feature/platform-foundation | 8316cb0 | docs: describe how to run and extend the platform | — | 2026-10-23 |
| Web-Services | feature/platform-foundation | c6548b3 | build: pin lombok to the release that supports java 27 | — | 2026-10-23 |
| Web-Services | chore/pom-developers | 0f636de | build: list the team members as developers of the platform | — | 2026-10-23 |
| Web-Services | feature/shared-auditable-base | fe3669f | feat(shared): add the auditable aggregate root and model with uuid identifiers | — | 2026-10-23 |
| Web-Services | feature/evaluation-rules | 705bef3 | feat(evaluation): define and deactivate the evaluation rules of the company | — | 2026-10-23 |
| Web-Services | chore/docker-compose | 462a67f | build: run postgresql 18 locally with docker compose | — | 2026-10-23 |
| Frontend-Web-Application | feature/fleet-management | 0e70c5d | feat(fleet-management): add policies, commands and enum values to domain layer | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 2e16bf6 | feat(fleet-management): update entities in domain layer | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 15c6463 | feat(fleet-management): add vehicle inspection, response and assembler in infrastructure layer | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 0d0f4d2 | feat(fleet-management): update fleet api and vehicle assigment in infrastructure layer | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | e801796 | feat(fleet-management): update fleet internationalization terms | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 3c6f4f0 | feat(fleet-management): complete the fleet store with vehicle and assignment use cases | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 7a57caf | feat(fleet-management): add the vehicle status badge component | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 04d8004 | feat(fleet-management): show the fleet overview with vehicle counts by status | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 14b5d96 | feat(fleet-management): add search, status filter and pagination to the vehicle list | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 31daf1f | feat(fleet-management): add the vehicle form to register and update vehicles | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 7808b20 | feat(fleet-management): add the vehicle detail with assignment history | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 7945aed | feat(fleet-management): show license status and assigned vehicle in the driver list | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | b7ba5e7 | feat(fleet-management): add the assignment form with history and end action | — | 2026-10-24 |
| Frontend-Web-Application | feature/fleet-management | 6bf160f | feat(fleet-management): add titles to the fleet routes | — | 2026-10-24 |
| Web-Services | feature/inspection-evaluation | eee3ddc | feat(evaluation): evaluate inspections and keep the operational status of each vehicle | — | 2026-10-26 |
| Web-Services | feature/lift-block | 6fbe634 | feat(evaluation): lift the block of a vehicle with a reason and a responsible user | — | 2026-10-26 |
| Web-Services | feature/evaluation-contract | aed9296 | docs(openapi): add the evaluation and authorization contract | — | 2026-10-26 |
| Web-Services | feature/missing-message-fallback | 5774c91 | fix(shared): answer with the message key when a translation is missing | — | 2026-10-26 |
| Web-Services | feature/docker-image | 52465ff | build: package the platform as a java 27 docker image | — | 2026-10-26 |
| Web-Services | feature/cors-and-openapi-info | 8bb8ebf | feat(shared): allow the web application origins and describe the api in swagger | — | 2026-10-26 |
| Web-Services | feature/container-delivery | a5614c6 | ci: test the platform and publish its image to the github container registry | — | 2026-10-26 |
| Web-Services | fix/microsecond-timestamps | 8a39e9b | fix(shared): generate timestamps at the precision postgresql stores | — | 2026-10-26 |
| Web-Services | feature/iam-users | 63af39d | feat(iam): model the users of the platform | — | 2026-10-26 |
| Web-Services | feature/iam-users | 6ca58a0 | feat(iam): sign in the users with a json web token | — | 2026-10-26 |
| Web-Services | feature/iam-users | 7584da5 | test(iam): translate the user errors and verify the user flow against postgresql | — | 2026-10-26 |
| Web-Services | feature/iam-users | d3bf99b | feat(iam): hash the passwords of the users with bcrypt | — | 2026-10-26 |
| Web-Services | feature/iam-users | fb7bda9 | feat(iam): persist and manage the users of each company | — | 2026-10-26 |
| Web-Services | refactor/evaluation-persistence | d40aa80 | refactor(evaluation): keep the evaluation rules free of persistence concerns | — | 2026-10-26 |
| Web-Services | refactor/evaluation-persistence | 528f656 | refactor(evaluation): keep evaluations and authorizations free of persistence concerns | — | 2026-10-26 |
| Web-Services | refactor/evaluation-persistence | dbecc1f | refactor(shared): drop the persistence-aware base classes of the domain | — | 2026-10-26 |
| Web-Services | feature/iam-endpoints | b016a51 | feat(iam): require a valid bearer token on every protected endpoint | — | 2026-10-26 |
| Web-Services | feature/iam-endpoints | f3840a6 | feat(iam): seed the first administrator at startup | — | 2026-10-26 |
| Web-Services | feature/iam-endpoints | 7336b6c | feat(iam): sign in through the authentication endpoint | — | 2026-10-26 |
| Web-Services | feature/iam-endpoints | 15c5b3d | docs: explain how to sign in and call the protected endpoints | — | 2026-10-26 |
| Web-Services | feature/iam-endpoints | 6d454a0 | feat(iam): manage the users of each company through the users endpoint | — | 2026-10-26 |
| Web-Services | feature/evaluation-endpoints | 065de85 | feat(evaluation): expose the evaluation rules endpoints | — | 2026-10-26 |
| Web-Services | feature/evaluation-endpoints | d82e805 | feat(evaluation): expose the operational status, history and block lifts of each vehicle | — | 2026-10-26 |
| Landing-Page | feature/i18n-by-keys | dbf32a8 | feat: translate the landing page by keys with english as the default language | — | 2026-10-26 |
| Landing-Page | feature/i18n-by-keys | 8e13e3a | feat: link the terms of use and the privacy policy from the footer | — | 2026-10-26 |
| Landing-Page | feature/i18n-by-keys | 8180446 | fix: darken the orange of buttons and small text to meet wcag aa contrast | — | 2026-10-26 |
| Frontend-Web-Application | feature/legal-footer-links | d34e227 | feat: link the terms of use and the privacy policy from the footer | — | 2026-10-26 |
| Frontend-Web-Application | release/0.3.0 | 9ebea94 | chore(release): prepare version 0.3.0 | — | 2026-10-26 |
| Web-Services | feature/vehicle-documentation | c46be97 | chore(config): set the vehicle documentation time zone and status recalculation schedule | — | 2026-10-28 |
| Web-Services | feature/vehicle-documentation | dddba3e | feat(documentation): register vehicle documents and list the ones about to expire | — | 2026-10-28 |
| Web-Services | feature/vehicle-documentation | fa053fb | docs(openapi): add the vehicle documentation contract | — | 2026-10-28 |
| Web-Services | feature/vehicle-documentation | 6ff56fd | refactor(documentation): keep the calendar out of the rest layer and cover the daily recalculation | — | 2026-10-28 |
| Web-Services | feature/vehicle-documentation | acf69e6 | docs(openapi): drop the days until expiration from the vehicle document | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-sign-in | de6ffb2 | chore(config): add the url of the platform backend | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-sign-in | 302c1eb | feat(iam): sign in with the platform account and protect the routes | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-sign-in | 35b222f | feat(iam): show the signed-in user and sign out from the top bar | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-users | 6cbdd01 | chore(config): point local development to the backend running on this machine | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-users | 9b159dd | chore(config): add the path of the users endpoint | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-users | d8e04bb | feat(iam): list the users of the company by role and status | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-users | 7eb02f3 | feat(iam): let the administrator open accounts in the company | — | 2026-10-28 |
| Frontend-Web-Application | feature/iam-users | 807ea00 | feat(iam): let the administrator change the role and status of an account | — | 2026-10-28 |
| Frontend-Web-Application | chore/mock-vehicle-uuids | a649948 | chore(server): identify the mock vehicles by uuid like the platform backend | — | 2026-10-28 |
| Web-Services | feature/incident | 70ab5b3 | feat(incident): add incident type aggregate | — | 2026-10-29 |
| Web-Services | feature/incident | 3162e2c | feat(incident): add incident aggregate | — | 2026-10-29 |
| Web-Services | feature/incident | c526a32 | feat(incident): add incident status value object | — | 2026-10-29 |
| Web-Services | feature/incident | 433fecf | feat(incident): add incident severity value object | — | 2026-10-29 |
| Web-Services | feature/incident | 56f1559 | feat(incident): add incident origin value object | — | 2026-10-29 |
| Web-Services | feature/incident | a65c6a2 | feat(incident): add resolve incident command | — | 2026-10-29 |
| Web-Services | feature/incident | 2649119 | feat(incident): add update incident command | — | 2026-10-29 |
| Web-Services | feature/incident | 19f2208 | feat(incident): add report incident command | — | 2026-10-29 |
| Web-Services | feature/incident | 724ab0a | feat(incident): add repair status value object | — | 2026-10-29 |
| Web-Services | feature/incident | cb22d37 | feat(incident): add schedule repair command | — | 2026-10-29 |
| Web-Services | feature/incident | 0906fcc | feat(incident): add register corrective action command | — | 2026-10-29 |
| Web-Services | feature/incident | 4aaf206 | feat(incident): add update incident type command | — | 2026-10-29 |
| Web-Services | feature/incident | 55797b6 | feat(incident): add register incident type command | — | 2026-10-29 |
| Web-Services | feature/incident | e076a3a | feat(incident): add delete incident command | — | 2026-10-29 |
| Web-Services | feature/incident | e899727 | feat(incident): add get incident by id query | — | 2026-10-29 |
| Web-Services | feature/incident | 27fea3e | feat(incident): add get incidents query | — | 2026-10-29 |
| Web-Services | feature/incident | c0ea534 | feat(incident): add incident follow-up command | — | 2026-10-29 |
| Web-Services | feature/incident | f525bc7 | feat(incident): add complete repair command | — | 2026-10-29 |
| Web-Services | feature/incident | ba441d0 | feat(incident): add get incidents by vehicle query | — | 2026-10-29 |
| Web-Services | feature/incident | f7e054d | feat(incident): add get incidents by status query | — | 2026-10-29 |
| Web-Services | feature/incident | 6512aaf | feat(incident): add get incident follow-ups query | — | 2026-10-29 |
| Web-Services | feature/incident | 8327e44 | feat(incident): add get corrective actions query | — | 2026-10-29 |
| Web-Services | feature/incident | 92e3384 | feat(incident): add corrective action entity | — | 2026-10-29 |
| Web-Services | feature/incident | 0a33612 | feat(incident): add get repairs query | — | 2026-10-29 |
| Web-Services | feature/incident | cbb7519 | feat(incident): add get incident types query | — | 2026-10-29 |
| Web-Services | feature/incident | d5ff554 | feat(incident): add get incident type by id query | — | 2026-10-29 |
| Web-Services | feature/incident | 7689f54 | feat(incident): add corrective action repository contract | — | 2026-10-29 |
| Web-Services | feature/incident | 52d93fa | feat(incident): add incident type repository contract | — | 2026-10-29 |
| Web-Services | feature/incident | 638d52a | feat(incident): add incident repository contract | — | 2026-10-29 |
| Web-Services | feature/incident | 61a37e2 | feat(incident): add repair entity | — | 2026-10-29 |
| Web-Services | feature/incident | 4abc597 | feat(incident): add incident follow-up entity | — | 2026-10-29 |
| Web-Services | feature/incident | 5d150a5 | feat(incident): define incident type command failures | — | 2026-10-29 |
| Web-Services | feature/incident | 7e6dbeb | feat(incident): define incident command service | — | 2026-10-29 |
| Web-Services | feature/incident | 6f52621 | feat(incident): define incident command failures | — | 2026-10-29 |
| Web-Services | feature/incident | 1d31ca1 | feat(incident): add repair repository contract | — | 2026-10-29 |
| Web-Services | feature/incident | b79383d | feat(incident): add incident follow-up repository contract | — | 2026-10-29 |
| Web-Services | feature/incident | 4ad520e | feat(incident): define incident type query service | — | 2026-10-29 |
| Web-Services | feature/incident | 73a51f9 | feat(incident): define incident query service | — | 2026-10-29 |
| Web-Services | feature/incident | b8f0e15 | feat(incident): define incident type command service | — | 2026-10-29 |
| Web-Services | feature/incident | 99743ef | feat(incident): implement incident command service | — | 2026-10-29 |
| Web-Services | feature/incident | e4e223a | feat(incident): implement incident type command service | — | 2026-10-29 |
| Web-Services | feature/incident | 024a945 | feat(incident): add incident type persistence entity | — | 2026-10-29 |
| Web-Services | feature/incident | 7d1ca85 | feat(incident): add incident persistence entity | — | 2026-10-29 |
| Web-Services | feature/incident | 7bc131f | feat(incident): implement incident type query service | — | 2026-10-29 |
| Web-Services | feature/incident | 14c8609 | feat(incident): implement incident query service | — | 2026-10-29 |
| Web-Services | feature/incident | 6dd5978 | feat(incident): add incident JPA repository | — | 2026-10-29 |
| Web-Services | feature/incident | 9941310 | feat(incident): add incident follow-up persistence entity | — | 2026-10-29 |
| Web-Services | feature/incident | 41da6d0 | feat(incident): add repair persistence entity | — | 2026-10-29 |
| Web-Services | feature/incident | 77446e7 | feat(incident): add corrective action persistence entity | — | 2026-10-29 |
| Web-Services | feature/incident | 88acba3 | feat(incident): add incident follow-up JPA repository | — | 2026-10-29 |
| Web-Services | feature/incident | fdd1416 | feat(incident): add repair JPA repository | — | 2026-10-29 |
| Web-Services | feature/incident | ebc7972 | feat(incident): add corrective action JPA repository | — | 2026-10-29 |
| Web-Services | feature/incident | a28d3bb | feat(incident): add incident type JPA repository | — | 2026-10-29 |
| Web-Services | feature/incident | 2ef787e | feat(incident): add repair persistence assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 3f0040b | feat(incident): add corrective action persistence assembler | — | 2026-10-29 |
| Web-Services | feature/incident | b45014c | feat(incident): add incident type persistence assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 64b29dc | feat(incident): add incident persistence assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 8b3cb48 | feat(incident): implement incident repository adapter | — | 2026-10-29 |
| Web-Services | feature/incident | 3f1ac1d | feat(incident): add incident follow-up persistence assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 55b2bae | feat(incident): implement incident type repository adapter | — | 2026-10-29 |
| Web-Services | feature/incident | 826652d | feat(incident): implement repair repository adapter | — | 2026-10-29 |
| Web-Services | feature/incident | 4638f89 | feat(incident): implement incident follow-up repository adapter | — | 2026-10-29 |
| Web-Services | feature/incident | 1de2d69 | feat(incident): implement corrective action repository adapter | — | 2026-10-29 |
| Web-Services | feature/incident | 96089eb | feat(incident): add repair REST resource | — | 2026-10-29 |
| Web-Services | feature/incident | 1b24429 | feat(incident): add corrective action REST resource | — | 2026-10-29 |
| Web-Services | feature/incident | 7799de3 | feat(incident): add incident type REST resource | — | 2026-10-29 |
| Web-Services | feature/incident | cd997c9 | feat(incident): add incident REST resource | — | 2026-10-29 |
| Web-Services | feature/incident | 27db89f | feat(incident): add incident type REST assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 795f4ea | feat(incident): add incident REST assembler | — | 2026-10-29 |
| Web-Services | feature/incident | a72445a | feat(incident): add incident follow-up REST resource | — | 2026-10-29 |
| Web-Services | feature/incident | 92fba9d | feat(incident): add incident type REST controller | — | 2026-10-29 |
| Web-Services | feature/incident | 950490a | feat(incident): add incident REST controller | — | 2026-10-29 |
| Web-Services | feature/incident | 47a1765 | feat(incident): add incident follow-up REST assembler | — | 2026-10-29 |
| Web-Services | feature/incident | d43458c | feat(incident): add repair REST assembler | — | 2026-10-29 |
| Web-Services | feature/incident | 312e900 | feat(incident): add corrective action REST assembler | — | 2026-10-29 |
| Web-Services | feature/incident | fb2826c | feat(incident): add incident operations REST controller | — | 2026-10-29 |
| Web-Services | feature/incident | c1408e8 | docs(incident): document incident endpoints with Swagger | — | 2026-10-29 |
| Web-Services | feature/fleet-management-v2 | 3de741a | feat(fleet-management): add value objects of fleet domain layer | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 6383b3f | feat(fleet-management): add the commands, queries and vehicle registered event | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 2aeeada | feat(fleet-management): add the company, fleet and vehicle aggregates and repository ports | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 56e2382 | feat(fleet-management): add the command services with their failures | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 43d46aa | feat(fleet-management): add the query services | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 65ce869 | feat(fleet-management): add the persistence entities and repositories | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 1e217cd | feat(fleet-management): add the persistence assemblers and repository adapters | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 2357d6b | feat(fleet-management): add the request and response resources | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | c30d21a | feat(fleet-management): add the assemblers between resources, commands and responses | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | 612f6c0 | feat(fleet-management): expose the company, fleet and vehicle endpoints | — | 2026-11-07 |
| Web-Services | feature/fleet-management-v2 | d6aef16 | feat(fleet-management): add the fleet messages in English and Spanish | — | 2026-11-07 |
| Web-Services | chore/virtual-threads | a0616e6 | chore(config): serve requests on virtual threads | — | 2026-11-07 |
| Web-Services | refactor/domain-event-publisher | 898779e | refactor(shared): publish the domain events of every aggregate through one publisher | — | 2026-11-07 |
| Web-Services | chore/config-profiles | 2c9362b | chore(config): split the development and production profiles | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | b91609c | docs(adrs): record the architecture decisions of the platform | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | f4161fa | docs(adrs): describe how restore and token validation actually behave | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | 4bfbd1c | docs: add the contribution guide | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | 54ff0da | docs: take the refactor example from the commit history | — | 2026-11-07 |
| Web-Services | feature/iam-tokens | 694f3de | docs(openapi): sign in through the tokens resource | — | 2026-11-07 |
| Web-Services | feature/iam-tokens | c4bbf56 | feat(iam): sign in by creating a token at the tokens endpoint | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | 10722a7 | docs(adrs): sign in through the tokens resource | — | 2026-11-07 |
| Frontend-Web-Application | feature/iam-tokens | 7d837e7 | chore(config): sign in through the tokens endpoint of the backend | — | 2026-11-07 |
| Web-Services | fix/problem-details-coverage | aa6781d | fix(shared): answer every request error as a translated problem detail | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | 2c45dc8 | docs(adrs): cover the spring mvc and unexpected errors in the error responses | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | dc133df | feat(preoperationalinspection): define domain value objects and enums | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 85864c5 | feat(preoperationalinspection): implement Inspection and InspectionItem domain aggregates | — | 2026-11-07 |
| Web-Services | fix/problem-details-coverage | abfe4cb | fix(shared): keep the spring mvc error messages next to the general errors | — | 2026-11-07 |
| Web-Services | feature/email-notifications | 49727d5 | feat(iam): announce the registration of a user with a domain event | — | 2026-11-07 |
| Web-Services | feature/email-notifications | 8199218 | feat(iam): email new users through resend when their account is opened | — | 2026-11-07 |
| Web-Services | docs/architecture-decisions | 2ccad39 | docs(adrs): record the transactional email through resend | — | 2026-11-07 |
| Frontend-Web-Application | fix/pages-path | d7bbb5b | fix(deploy): serve the web application from the path of the renamed repository | — | 2026-11-07 |
| Landing-Page | fix/web-application-link | 52617eb | fix(cta): point the call to action to the renamed web application | — | 2026-11-07 |
| Web-Services | fix/container-image-name | 77a29a5 | ci: keep publishing the image to the package azure pulls from | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | db05e2b | feat(preoperationalinspection): add commands and queries for inspection item management | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 2f27839 | gifix(preoperationalinspection): fix update method in InspectionItem aggregate | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 8e4f44d | feat(preoperationalinspection): implement application command and query services for inspection items | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 92cf208 | feat(preoperationalinspection): implement JPA persistence for inspection items | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 50de26b | feat(preoperationalinspection): implement JPA persistence for inspection items | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | a65c179 | feat(preoperationalinspection): expose REST endpoints for inspection items catalog | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 3883550 | feat(preoperationalinspection): implement application command and query services for inspections | — | 2026-11-07 |
| Frontend-Web-Application | feature/documentation-backend | 8d9ec44 | feat(vehicle-documentation): manage the vehicle documents through the platform backend | — | 2026-11-07 |
| Web-Services | feature/current-vehicle-statuses | 1a12d56 | docs(openapi): add the current operational status of every vehicle | — | 2026-11-07 |
| Web-Services | feature/current-vehicle-statuses | 54ea17a | feat(evaluation): list the current operational status of every vehicle | — | 2026-11-07 |
| Web-Services | feature/current-vehicle-statuses | bdcf236 | test(evaluation): cover the current operational status of every vehicle | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | 60e0897 | feat(preoperationalinspection): implement JPA persistence and event publishing for inspections | — | 2026-11-07 |
| Frontend-Web-Application | feature/evaluation-status-board | 4f642d6 | feat(evaluation): show the vehicles of the fleet by operational status | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | a242aff | fix(preoperationalinspection): let the database identify new inspection items and inspections | — | 2026-11-07 |
| Web-Services | feature/preoperational-inspection | f37e84f | fix(preoperationalinspection): leave the identifier of new inspection entities to the database | — | 2026-11-07 |
| Web-Services | feature/inspection-endpoints | ee4e368 | feat(preoperationalinspection): expose the inspections, their results, observations and photos | — | 2026-11-07 |
| Web-Services | feature/inspection-endpoints | 62f6c52 | feat(preoperationalinspection): store the photos of the inspections in azure blob storage | — | 2026-11-07 |
| Web-Services | feature/inspection-endpoints | 6b74108 | docs(openapi): start an inspection with its vehicle and list the inspections without pages | — | 2026-11-07 |
| Web-Services | feature/inspection-endpoints | 01bc104 | docs(adrs): record the storage of the inspection photos in azure blob storage | — | 2026-11-07 |
| Web-Services | feature/inspection-evaluation | 040eb4c | feat(preoperationalinspection): announce completed inspections and share their results with other contexts | — | 2026-11-07 |
| Web-Services | feature/inspection-evaluation | 5562680 | feat(evaluation): evaluate every completed inspection and let a supervisor evaluate one on demand | — | 2026-11-07 |
| Web-Services | feature/inspection-evaluation | 1c09e33 | fix(evaluation): type the response of the on demand evaluation | — | 2026-11-07 |
| Frontend-Web-Application | feature/inspection-backend | 4ab4ba5 | feat(inspection): run the inspection checklist against the platform backend | — | 2026-11-07 |
| Frontend-Web-Application | feature/inspection-backend | d2b2b85 | fix(fleet): read the inspection history of a vehicle from the platform backend | — | 2026-11-07 |
| Frontend-Web-Application | feature/inspection-backend | 28bc3da | feat(inspection): review and submit the inspection and show the resulting condition of the vehicle | — | 2026-11-07 |
| Frontend-Web-Application | feature/inspection-backend | 2f95378 | feat(inspection): record the observation and photos of each finding | — | 2026-11-07 |
| Web-Services | feature/demo-data | 0ba48ea | feat(shared): load demo data for the company of the administrator on demand | — | 2026-11-07 |
| Frontend-Web-Application | feature/fleet-backend | 1327c4f | feat(fleet): read the company, fleets and vehicles from the platform backend | — | 2026-11-07 |
| Web-Services | feature/demo-data | efd9ba6 | chore(data): load the demo data with psql instead of at startup | — | 2026-11-07 |
| Frontend-Web-Application | feature/evaluation-status-board | ce15ede | feat(evaluation): read the vehicles of the status board from the platform backend | — | 2026-11-07 |
| Web-Services | feature/incident | 5fa5dfd | feat(incident): translate the messages of the incident management context | — | 2026-11-07 |
| Web-Services | feature/incident | 57ce0bc | feat(incident): restrict the management of incidents to supervisors and administrators | — | 2026-11-07 |
| Web-Services | feature/incident | b8b0bd5 | fix(incident): answer conflict instead of failing when an incident or repair cannot change its status | — | 2026-11-07 |
| Web-Services | feature/incident | 5ff6ebc | test(incident): cover the lifecycle of an incident, its roles and its translated errors | — | 2026-11-07 |
| Frontend-Web-Application | feature/incident-backend | 02f12f5 | feat(incident): manage the incidents through the platform backend | — | 2026-11-07 |
| Web-Services | docs/incident-contract | 8f7b83b | docs(openapi): add the incident management contract | — | 2026-11-07 |
| Web-Services | docs/incident-contract-lists | e495ce5 | docs(openapi): describe the incident lists as the objects the api returns | — | 2026-11-08 |
| Web-Services | feature/demo-incident-types | 56d48d1 | feat(incident): load four incident types with the demo data | — | 2026-11-08 |
| Frontend-Web-Application | feature/incident-usable-forms | bb6086e | feat(incident): choose the vehicle and inspection of an incident, and complete repairs and resolve incidents | — | 2026-11-08 |
| Frontend-Web-Application | feature/incident-usable-forms | 945d965 | fix(incident): schedule a repair with its full start date and no end date | — | 2026-11-08 |
| Web-Services | feature/readable-incidents-and-files | 1a9d0a9 | feat(shared): store files in a private azure blob container and expose user names to other contexts | — | 2026-11-08 |
| Web-Services | feature/readable-incidents-and-files | 9be9c32 | feat(documentation): attach the scanned file of a vehicle document | — | 2026-11-08 |
| Web-Services | feature/readable-incidents-and-files | b5422f6 | feat(incident): name the users of an incident and attach the evidence file of a corrective action | — | 2026-11-08 |
| Frontend-Web-Application | feature/readable-incidents-and-files | c584c79 | fix(fleet): hide the account identifier from the driver list | — | 2026-11-08 |
| Frontend-Web-Application | feature/readable-incidents-and-files | dbdf3fb | feat(vehicle-documentation): attach the scanned file of a document instead of typing its link | — | 2026-11-08 |
| Frontend-Web-Application | feature/readable-incidents-and-files | f4bf57c | feat(incident): show the names of the users and the plate instead of identifiers, and attach the evidence of a corrective action | — | 2026-11-08 |
| Web-Services | feature/readable-incidents-and-files | abe732c | fix(documentation): keep the attached file when a document is edited | — | 2026-11-08 |

<a id="5235-execution-evidence-for-sprint-review"></a>
#### 5.2.3.5. Execution Evidence for Sprint Review.

Al cierre del Sprint 3, la Web Application está desplegada en https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/ en su versión 0.5.1 y trabaja sobre el Backend RESTful API 0.3.0. Cada usuario entra con su propia cuenta y ve solo las opciones de su rol. El recorrido de las capturas usa los datos de demostración: el conductor Carlos Mamani inspecciona el vehículo ABC-123, encuentra desgaste en el disco de freno y lo registra con una fotografía; al enviar la inspección, las reglas de la empresa dejan el vehículo no habilitado, y la supervisora Lucía Ramos lo encuentra en el tablero de estado y registra la incidencia con su acción correctiva, su reparación y su seguimiento.

**Sprint 3 Application Navigation Demo**

La siguiente captura muestra la navegación de la Web Application durante la demostración de cierre del Sprint 3.

![Sprint 3. Application Navigation Demo](assets/sprint3/sprint3-application-navigation-demo.png)

*Figura. Captura de la demostración de navegación de la aplicación durante el Sprint 3.*

> **Grabación de la demostración**
>
> [Consultar video completo — FleetSafe Sprint 3 Application Navigation Demo](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318309_upc_edu_pe/IQBR1trVqNIMT7Vryn42qWAlASr0szvBtfCXglX5edArsqs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OlcCoP)

**Identity and Access**

![Inicio de sesión con la cuenta de la plataforma](assets/sprint3/execution-sign-in-en.png)

![Usuarios de la empresa con su rol y estado, vistos por el administrador, en español](assets/sprint3/execution-users-es.png)

**Pre-Operational Inspection — flujo del conductor**

| Vehículo asignado (teléfono) | Resumen antes de enviar (teléfono) | Resultado (teléfono) |
|:---:|:---:|:---:|
| <img src="assets/sprint3/execution-mobile-start-inspection-es.png" width="220" alt="Vehículo asignado al conductor con el odómetro por registrar"> | <img src="assets/sprint3/execution-mobile-inspection-summary-es.png" width="220" alt="Resumen de la inspección con una falla en frenos y su fotografía"> | <img src="assets/sprint3/execution-mobile-inspection-result-es.png" width="220" alt="Resultado de la inspección con el vehículo no habilitado"> |

![Checklist de la inspección con 38 de 42 elementos respondidos, en español](assets/sprint3/execution-inspection-checklist-es.png)

![Resultado de la inspección enviada: el vehículo queda no habilitado](assets/sprint3/execution-inspection-result-en.png)

**Evaluation and Authorization**

![Tablero del estado operativo de los vehículos con ABC-123 no habilitado](assets/sprint3/execution-vehicle-status-board-en.png)

**Incident Management**

![Lista de incidencias con la incidencia de frenos de ABC-123, en español](assets/sprint3/execution-incidents-es.png)

![Detalle de la incidencia con el vehículo, el origen en la inspección y quién la reportó, en español](assets/sprint3/execution-incident-detail-es.png)

![Acción correctiva con su evidencia, reparación programada y seguimiento de la incidencia](assets/sprint3/execution-incident-actions-en.png)

**Vehicle Documentation**

![Documentos de ABC-123 con el SOAT vigente y su archivo, y el CITV próximo a vencer](assets/sprint3/execution-vehicle-documents-en.png)

**Fleet Management**

![Resumen de la flota leída del backend, en español](assets/sprint3/execution-fleet-es.png)

<a id="5236-services-documentation-evidence-for-sprint-review"></a>
#### 5.2.3.6. Services Documentation Evidence for Sprint Review.

En el Sprint 3 el Backend RESTful API deja de ser un contrato y pasa a estar implementado, con los seis bounded contexts de FleetSafe. Springdoc genera su documentación OpenAPI a partir de los controladores y la publica con Swagger UI en el propio servicio desplegado; cada operación indica los roles que la pueden ejecutar y las respuestas de error, que siguen el formato Problem Details y se traducen según la cabecera `Accept-Language`. El contrato escrito a mano del repositorio se amplió con los bounded contexts implementados en este sprint.

- Documentación del servicio desplegado: https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui/index.html
- Contrato: https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services/blob/develop/openapi/openapi.yaml

Todas las rutas cuelgan de `/api/v1`. Salvo `/tokens`, todas exigen el token de acceso en la cabecera `Authorization: Bearer <token>`: sin él responden `401`, y con un rol que no tiene permiso, `403`.

| Endpoint | Acciones implementadas | Verbo HTTP | Sintaxis de llamada | Parámetros | Response |
|---|---|---|---|---|---|
| `/tokens` | Iniciar sesión | POST | `POST /api/v1/tokens` | Cuerpo: `email`, `password` | `200` con `accessToken`, `tokenType`, `expiresIn` y el usuario (`id`, `companyId`, `email`, `firstName`, `lastName`, `role`, `isActive`). `401` si el correo o la contraseña no son correctos, o la cuenta está inactiva. |
| `/users` | Consultar los usuarios de la empresa | GET | `GET /api/v1/users?role=DRIVER&isActive=true&page=0&size=20&sort=lastName,asc` | Opcionales: `role`, `isActive`, `page`, `size` (1–100), `sort` (`lastName`, `email` o `createdAt`) | `200` con `content` (los usuarios) y `page` (`number`, `size`, `totalElements`, `totalPages`). Solo `ADMINISTRATOR`. |
| `/users` | Registrar un usuario en la empresa del administrador | POST | `POST /api/v1/users` | Cuerpo: `email`, `password` (8–72 caracteres), `firstName`, `lastName`, `role` (`ADMINISTRATOR` · `FLEET_SUPERVISOR` · `DRIVER`) | `201` con el usuario creado; `400` si los datos no son válidos; `409` si el correo ya está registrado. Solo `ADMINISTRATOR`. |
| `/users/{id}` | Consultar un usuario | GET | `GET /api/v1/users/{id}` | `id`: UUID del usuario | `200` con el usuario; `403` si no es la propia cuenta ni la consulta un administrador; `404` si no existe en la empresa. |
| `/users/{id}` | Cambiar el nombre, el rol o el estado de un usuario | PATCH | `PATCH /api/v1/users/{id}` | `id`; cuerpo con al menos uno de `firstName`, `lastName`, `role`, `isActive` | `200` con el usuario actualizado; `400` si el cuerpo está vacío o no es válido; `404` si no existe. Solo `ADMINISTRATOR`. |
| `/evaluation-rules` | Consultar las reglas de evaluación activas | GET | `GET /api/v1/evaluation-rules` | — | `200` con `[{ "id", "inspectionItemId", "name", "foundResult", "resultingImpact", "description", "isActive" }, …]`. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/evaluation-rules` | Definir una regla de evaluación | POST | `POST /api/v1/evaluation-rules` | Cuerpo: `inspectionItemId`, `name`, `foundResult` (`OK` · `OBSERVED` · `FAIL`), `resultingImpact` (`NONE` · `OBSERVED` · `BLOCKING`), `description` | `201` con la regla; `409` si ya hay una regla activa para ese elemento y resultado. Solo `ADMINISTRATOR`. |
| `/evaluation-rules/{id}` | Consultar una regla | GET | `GET /api/v1/evaluation-rules/{id}` | `id`: UUID de la regla | `200` con la regla; `404` si no existe. |
| `/evaluation-rules/{id}/deactivation` | Desactivar una regla | POST | `POST /api/v1/evaluation-rules/{id}/deactivation` | `id` | `200` con la regla inactiva; `404` si no existe; `409` si ya estaba inactiva. Solo `ADMINISTRATOR`. |
| `/vehicles/{id}/status` | Consultar si un vehículo puede operar | GET | `GET /api/v1/vehicles/{id}/status` | `id`: UUID del vehículo | `200` con la habilitación vigente: `status` (`ENABLED` · `OBSERVED` · `NOT_ENABLED`), `isOverride`, `authorizedAt`…; `404` si el vehículo aún no tiene habilitación. |
| `/vehicles/{id}/authorizations` | Consultar el historial de habilitaciones | GET | `GET /api/v1/vehicles/{id}/authorizations` | `id` | `200` con las habilitaciones del vehículo, de la más reciente a la más antigua. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/vehicles/{id}/block-lifts` | Levantar el bloqueo de un vehículo no habilitado | POST | `POST /api/v1/vehicles/{id}/block-lifts` | `id`; cuerpo: `reason` | `201` con la nueva habilitación, marcada como excepción y con el usuario del token como responsable; `404` si no tiene habilitación; `409` si no está bloqueado. |
| `/operational-authorizations/overrides` | Consultar los bloqueos levantados en un periodo | GET | `GET /api/v1/operational-authorizations/overrides?from=2026-10-01T00:00:00Z&to=2026-10-31T23:59:59Z` | `from`, `to` en ISO-8601 | `200` con las excepciones del periodo; `400` si el periodo no es válido. |
| `/document-types` | Consultar y registrar tipos de documento | GET · POST | `GET /api/v1/document-types` · `POST /api/v1/document-types` | Cuerpo de `POST`: `code`, `name`, `description`, `isRequired` | `200` con el catálogo; `201` con el tipo creado; `409` si el código ya existe. `POST` solo `ADMINISTRATOR`. |
| `/vehicles/{vehicleId}/documents` | Registrar y consultar los documentos de un vehículo | POST · GET | `POST /api/v1/vehicles/{vehicleId}/documents` · `GET /api/v1/vehicles/{vehicleId}/documents` | `vehicleId`; cuerpo de `POST`: `documentTypeId`, `number`, `issueDate`, `expirationDate` | `201` con el documento y su `status` (`VALID` · `EXPIRING` · `EXPIRED`), calculado a partir del vencimiento; `200` con los documentos ordenados por vencimiento; `422` si el tipo de documento no existe. |
| `/vehicles/{vehicleId}/documents/{documentId}` | Actualizar un documento | PUT | `PUT /api/v1/vehicles/{vehicleId}/documents/{documentId}` | `vehicleId`, `documentId`; el mismo cuerpo que al registrar | `200` con el documento y su estado recalculado; conserva el archivo adjunto; `404` si el vehículo no tiene ese documento. |
| `/vehicles/{vehicleId}/documents/{documentId}/file` | Adjuntar el documento escaneado | POST | `POST /api/v1/vehicles/{vehicleId}/documents/{documentId}/file` | `vehicleId`, `documentId`; cuerpo `multipart/form-data` con `file` (JPEG, PNG o PDF) | `200` con el documento y `fileUrl`, un enlace de lectura válido por una hora; `400` si el archivo no es JPEG, PNG o PDF; `503` si no se pudo guardar. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/documents` | Consultar los documentos de todos los vehículos | GET | `GET /api/v1/documents` | — | `200` con los documentos ordenados por vencimiento. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/documents/expiring` | Consultar los documentos próximos a vencer | GET | `GET /api/v1/documents/expiring?days=30` | Opcional: `days` (0–365, por defecto 30) | `200` con los documentos que vencen entre hoy y ese número de días; `400` si `days` está fuera de rango. |
| `/operational-authorizations/current` | Consultar el estado operativo vigente de todos los vehículos | GET | `GET /api/v1/operational-authorizations/current?status=NOT_ENABLED` | Opcional: `status` (`ENABLED` · `OBSERVED` · `NOT_ENABLED`) | `200` con la habilitación más reciente de cada vehículo evaluado; `400` si el estado no existe. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/companies` | Registrar la empresa del administrador | POST | `POST /api/v1/companies` | Cuerpo: `name`, `taxId`, `address`, `phone`, `email` | `201` con la empresa, que toma el identificador de la empresa del administrador; `409` si ya existe. Solo `ADMINISTRATOR`. |
| `/companies/me` | Consultar la empresa del usuario | GET | `GET /api/v1/companies/me` | — | `200` con `id`, `name`, `taxId`, `address`, `phone`, `email`; `404` si la empresa aún no se registró. |
| `/fleets` | Consultar y crear las flotas de la empresa | GET · POST | `GET /api/v1/fleets` · `POST /api/v1/fleets` | Cuerpo de `POST`: `name`, `description` | `200` con las flotas ordenadas por nombre; `201` con la flota creada. `POST` solo `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/vehicles` | Consultar y registrar los vehículos de la empresa | GET · POST | `GET /api/v1/vehicles?status=ENABLED` · `POST /api/v1/vehicles` | Opcional en `GET`: `status`. Cuerpo de `POST`: `fleetId`, `plate`, `brand`, `model`, `year`, `type`, `capacity` | `200` con los vehículos ordenados por placa; `201` con el vehículo; `409` si la placa ya existe; `422` si la flota no es de la empresa. `POST` solo `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/vehicles/{vehicleId}` | Consultar y actualizar un vehículo | GET · PUT | `GET /api/v1/vehicles/{vehicleId}` · `PUT /api/v1/vehicles/{vehicleId}` | `vehicleId`; cuerpo de `PUT`: `brand`, `model`, `year`, `type`, `capacity` | `200` con el vehículo; `404` si no existe. `PUT` solo `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/inspection-items` | Consultar y crear los elementos del catálogo de inspección | GET · POST | `GET /api/v1/inspection-items?system=BRAKES&active=true` · `POST /api/v1/inspection-items` | Opcionales en `GET`: `system`, `active`. Cuerpo de `POST`: `code`, `name`, `description`, `category`, `system`, `isSafetyComponent`, `requiresEvidence`, `displayOrder` | `200` con los elementos; `201` con el elemento creado; `409` si el código ya existe. `POST` solo `ADMINISTRATOR`. |
| `/inspection-items/{id}` | Consultar y actualizar un elemento | GET · PUT | `GET /api/v1/inspection-items/{id}` · `PUT /api/v1/inspection-items/{id}` | `id`; cuerpo de `PUT`: los mismos campos salvo `code` | `200` con el elemento; `404` si no existe. `PUT` solo `ADMINISTRATOR`. |
| `/inspection-items/{id}/deactivation` | Desactivar un elemento | POST | `POST /api/v1/inspection-items/{id}/deactivation` | `id` | `200` con el elemento inactivo, que deja de aparecer en las inspecciones; `409` si ya estaba inactivo. Solo `ADMINISTRATOR`. |
| `/inspections` | Consultar e iniciar inspecciones | GET · POST | `GET /api/v1/inspections?vehicleId={id}` · `POST /api/v1/inspections` | Opcional en `GET`: `vehicleId`. Cuerpo de `POST`: `vehicleId`, `odometer` | `200` con las inspecciones, de la más reciente a la más antigua; el conductor solo ve las suyas. `201` con la inspección en `IN_PROGRESS`; el conductor sale del token; `409` si el vehículo ya tiene una inspección en curso. `POST` solo `DRIVER`. |
| `/inspections/{id}` | Consultar y completar una inspección | GET · PATCH | `GET /api/v1/inspections/{id}` · `PATCH /api/v1/inspections/{id}` | `id`; cuerpo de `PATCH`: `status` = `COMPLETED` | `200` con la inspección, sus resultados, observaciones y fotografías; al completarla se evalúa y el vehículo queda habilitado, observado o no habilitado. `409` si falta el resultado de algún elemento activo, la observación de un resultado observado o con falla, o la fotografía de un elemento que la exige. |
| `/inspections/{id}/results` | Registrar el resultado de un elemento | POST | `POST /api/v1/inspections/{id}/results` | `id`; cuerpo: `inspectionItemId`, `result` (`OK` · `OBSERVED` · `FAIL`) | `201` con el resultado. Solo el `DRIVER` que realiza la inspección, mientras está `IN_PROGRESS`. |
| `/inspections/{id}/results/{resultId}` | Cambiar el resultado de un elemento | PATCH | `PATCH /api/v1/inspections/{id}/results/{resultId}` | `id`, `resultId`; cuerpo: `result` | `200` con el resultado; `404` si no existe. |
| `/inspections/{id}/results/{resultId}/observations` | Registrar una observación | POST | `POST /api/v1/inspections/{id}/results/{resultId}/observations` | `id`, `resultId`; cuerpo: `description` | `201` con la observación. `DRIVER` que realiza la inspección o `FLEET_SUPERVISOR`. |
| `/inspections/{id}/results/{resultId}/observations/{observationId}/evidences` | Adjuntar una fotografía | POST | `POST /api/v1/inspections/{id}/results/{resultId}/observations/{observationId}/evidences` | Cuerpo `multipart/form-data` con `file` (JPEG o PNG) | `201` con la evidencia y un enlace de lectura válido por una hora; `400` si no es JPEG o PNG; `503` si no se pudo guardar. |
| `/inspections/{id}/evaluate` | Volver a evaluar una inspección completada | POST | `POST /api/v1/inspections/{id}/evaluate` | `id` | `200` con la nueva habilitación del vehículo; `404` si la inspección no existe o no está completada. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incident-types` | Consultar y registrar tipos de incidencia | GET · POST | `GET /api/v1/incident-types` · `POST /api/v1/incident-types` | Cuerpo de `POST`: `code`, `name`, `description` | `200` con `{ "incidentTypes": […] }`; `201` con el tipo creado. `POST` solo `ADMINISTRATOR`. |
| `/incident-types/{id}` | Consultar y actualizar un tipo de incidencia | GET · PUT | `GET /api/v1/incident-types/{id}` · `PUT /api/v1/incident-types/{id}` | `id`; cuerpo de `PUT`: `incidentTypeId`, `code`, `name`, `description`, `active` | `200` con el tipo; `404` si no existe. `PUT` solo `ADMINISTRATOR`. |
| `/incidents` | Consultar y reportar incidencias | GET · POST | `GET /api/v1/incidents` · `POST /api/v1/incidents` | Cuerpo de `POST`: `vehicleId`, `incidentTypeId`, `inspectionId` (opcional), `origin` (`INSPECTION` · `OPERATION`), `description`, `severity` (`LOW` · `MEDIUM` · `HIGH`), `reportedBy` | `200` con `{ "incidents": […] }`, cada una con sus acciones correctivas, reparaciones, seguimientos y el nombre de quien la reportó; `201` con la incidencia en `REGISTERED`; `404` si el tipo no existe. `POST`: `DRIVER`, `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incidents/vehicle/{vehicleId}` · `/incidents/status/{status}` | Consultar las incidencias de un vehículo o en un estado | GET | `GET /api/v1/incidents/vehicle/{vehicleId}` · `GET /api/v1/incidents/status/REGISTERED` | `vehicleId` o `status` (`REGISTERED` · `IN_REVIEW` · `RESOLVED` · `CLOSED`) | `200` con `{ "incidents": […] }`. |
| `/incidents/{id}` | Consultar, actualizar y eliminar una incidencia | GET · PUT · DELETE | `GET /api/v1/incidents/{id}` · `PUT /api/v1/incidents/{id}` · `DELETE /api/v1/incidents/{id}` | `id`; cuerpo de `PUT`: el de `POST` más `incidentId` | `200` con la incidencia; `204` al eliminarla; `404` si no existe; `409` si ya está resuelta. `PUT` y `DELETE`: `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incidents/{id}/resolve` | Resolver una incidencia | PATCH | `PATCH /api/v1/incidents/{id}/resolve` | `id`; cuerpo: `incidentId`, `resolutionType`, `resolvedAt` | `200` con la incidencia en `RESOLVED`; `409` si ya estaba resuelta. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incidents/{id}/corrective-actions` | Registrar una acción correctiva | POST | `POST /api/v1/incidents/{id}/corrective-actions` | `id`; cuerpo: `incidentId`, `description`, `performedBy`, `performedAt` | `201` con la acción y el nombre de quien la realizó. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incidents/{id}/corrective-actions/{correctiveActionId}/evidence` | Adjuntar la evidencia de una acción correctiva | POST | `POST /api/v1/incidents/{id}/corrective-actions/{correctiveActionId}/evidence` | Cuerpo `multipart/form-data` con `file` (JPEG, PNG o PDF) | `200` con la acción y `evidenceUrl`, un enlace de lectura válido por una hora; `400` si el tipo de archivo no se admite; `503` si no se pudo guardar. |
| `/incidents/{id}/repairs` · `/incidents/{id}/repairs/{repairId}/complete` | Programar y completar una reparación | POST · PATCH | `POST /api/v1/incidents/{id}/repairs` · `PATCH /api/v1/incidents/{id}/repairs/{repairId}/complete` | Cuerpo de `POST`: `incidentId`, `workshop`, `cost`, `startedAt`; de `PATCH`: `incidentId`, `repairId`, `finishedAt` | `201` con la reparación en `SCHEDULED`; `200` con la reparación en `COMPLETED`; `409` si ya estaba completada. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |
| `/incidents/{id}/follow-ups` | Agregar un seguimiento | POST | `POST /api/v1/incidents/{id}/follow-ups` | `id`; cuerpo: `incidentId`, `note`, `createdBy`, `createdAt` | `201` con el seguimiento y el nombre de quien lo escribió. `FLEET_SUPERVISOR` y `ADMINISTRATOR`. |

Commits del repositorio Web Services relacionados con la documentación de este sprint (https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services):

| Commit Id | Commit Message |
|---|---|
| 8316cb0 | docs: describe how to run and extend the platform |
| aed9296 | docs(openapi): add the evaluation and authorization contract |
| 8bb8ebf | feat(shared): allow the web application origins and describe the api in swagger |
| fa053fb | docs(openapi): add the vehicle documentation contract |
| acf69e6 | docs(openapi): drop the days until expiration from the vehicle document |
| b91609c | docs(adrs): record the architecture decisions of the platform |
| f4161fa | docs(adrs): describe how restore and token validation actually behave |
| 694f3de | docs(openapi): sign in through the tokens resource |
| 10722a7 | docs(adrs): sign in through the tokens resource |
| 2c45dc8 | docs(adrs): cover the spring mvc and unexpected errors in the error responses |
| 2ccad39 | docs(adrs): record the transactional email through resend |
| 1a12d56 | docs(openapi): add the current operational status of every vehicle |
| 6b74108 | docs(openapi): start an inspection with its vehicle and list the inspections without pages |
| 01bc104 | docs(adrs): record the storage of the inspection photos in azure blob storage |
| 8f7b83b | docs(openapi): add the incident management contract |
| e495ce5 | docs(openapi): describe the incident lists as the objects the api returns |
| b5422f6 | feat(incident): name the users of an incident and attach the evidence file of a corrective action |
| 9be9c32 | feat(documentation): attach the scanned file of a vehicle document |

<a id="5237-software-deployment-evidence-for-sprint-review"></a>
#### 5.2.3.7. Software Deployment Evidence for Sprint Review.

En el Sprint 3 se desplegó la primera versión del Backend RESTful API en Azure, siguiendo la configuración descrita en la sección 5.1.4. La imagen del servicio se construye y se publica desde el repositorio `Web-Services`, y se ejecuta en Azure Container Apps sobre una base Azure Database for PostgreSQL. El Landing Page y la Web Application continúan publicados en GitHub Pages.

| Producto | Repositorio | Plataforma | Estado | URL |
|---|---|---|---|---|
| Landing Page | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-website | GitHub Pages | Desplegado | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/ |
| Frontend Web Application | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-application | GitHub Pages con GitHub Actions | Desplegado | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/ |
| Backend RESTful API | https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services | Azure Container Apps, con la imagen en GitHub Container Registry | Desplegado, versión 0.3.0 | https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui/index.html |
| Base de datos | — | Azure Database for PostgreSQL – Flexible Server | Desplegada | `fleet-safe-db.postgres.database.azure.com` |
| Fotografías y archivos | — | Azure Blob Storage, contenedor privado | Desplegado | Cuenta `fleetsafeevidences`, contenedor `evidences` |

**1. Registro de los proveedores de recursos.** Antes de crear los recursos se comprobó que la suscripción Azure for Students tiene registrados los proveedores que necesitan: `Microsoft.DBforPostgreSQL` para la base de datos, `Microsoft.App` para Azure Container Apps y `Microsoft.OperationalInsights` para los registros.

![Proveedores de recursos registrados en la suscripción](assets/sprint3/deployment-01-subscription-resource-providers.png)

**2. Configuración del servidor de base de datos.** Se creó el servidor `fleet-safe-db` con PostgreSQL 18 en el grupo de recursos `rg-fleetsafe`, región `Chile Central`. Se eligió el nivel *Burstable* `Standard_B1ms` con 32 GiB de almacenamiento, que entran en la capa gratuita, sin alta disponibilidad, y la autenticación con usuario y contraseña de PostgreSQL, que es la que utiliza el servicio.

![Cómputo, almacenamiento y autenticación del servidor PostgreSQL](assets/sprint3/deployment-02-postgresql-compute-and-authentication.png)

**3. Configuración de red.** El servidor admite conexiones desde los servicios de Azure, que es como lo alcanza Azure Container Apps, sin abrirlo a cualquier dirección de internet.

![Configuración de red del servidor PostgreSQL](assets/sprint3/deployment-03-postgresql-networking.png)

![Despliegue del servidor PostgreSQL completado](assets/sprint3/deployment-04-postgresql-deployment-succeeded.png)

**4. Creación de la base de datos.** Sobre el servidor se creó la base `fleetsafe`, cuyas tablas genera Spring Data JPA al arrancar el servicio.

![Base de datos fleetsafe creada en el servidor](assets/sprint3/deployment-05-postgresql-fleetsafe-database.png)

**5. Construcción y publicación de la imagen.** El flujo de trabajo `Delivery` de GitHub Actions ejecuta las pruebas del servicio contra una base PostgreSQL 18 temporal en cada Pull Request y, al integrar en `develop`, construye la imagen y la publica en GitHub Container Registry.

![Ejecuciones del flujo de trabajo Delivery](assets/sprint3/deployment-06-github-actions-delivery-runs.png)

![Imagen web-services publicada en GitHub Container Registry](assets/sprint3/deployment-07-ghcr-package.png)

**6. Visibilidad de la imagen.** El paquete se hizo público para que Azure Container Apps descargue la imagen sin credenciales. La imagen solo contiene el código compilado, que ya es público en el repositorio; las credenciales de la base se entregan como secreto en tiempo de ejecución.

![Visibilidad pública del paquete web-services](assets/sprint3/deployment-08-ghcr-package-public.png)

**7. Creación del entorno de Azure Container Apps.** El entorno `cae-fleetsafe` se creó con Azure CLI en la misma región que la base de datos, y generó su espacio de trabajo de Log Analytics para los registros.

![Creación del entorno cae-fleetsafe con Azure CLI](assets/sprint3/deployment-09-container-apps-environment.png)

**8. Creación de la aplicación.** La aplicación `fleetsafe-api` se creó con Azure CLI a partir de la imagen `develop`, con ingreso externo al puerto 8080, entre cero y una réplica, y la contraseña de la base como secreto. El primer intento falló porque la variable con la contraseña estaba vacía en la terminal y el secreto no llegó a crearse; tras leerla de nuevo, la aplicación se creó y devolvió su dirección pública.

![Creación de la aplicación fleetsafe-api con Azure CLI](assets/sprint3/deployment-10-container-app-created.png)

**9. Verificación del servicio.** La documentación OpenAPI responde en la dirección pública con el nombre, la versión y la descripción del servicio. Todavía no muestra operaciones, porque los controladores REST se incorporan en este mismo sprint.

![Documentación OpenAPI del servicio desplegado](assets/sprint3/deployment-11-swagger-deployed.png)

**10. Recursos desplegados.** El grupo de recursos `rg-fleetsafe` reúne el servidor de base de datos, el entorno y la aplicación de Azure Container Apps, y el espacio de trabajo de Log Analytics.

![Recursos del grupo rg-fleetsafe](assets/sprint3/deployment-12-resource-group.png)

![Vista general de la aplicación fleetsafe-api en ejecución](assets/sprint3/deployment-13-container-app-overview.png)

**11. Configuración de la aplicación.** Las variables `DATABASE_URL` y `DATABASE_USER` se registraron como valores, y `DATABASE_PASSWORD` como referencia al secreto `db-password`, de modo que la contraseña no aparece en la configuración.

![Variables de entorno del contenedor con la contraseña como secreto](assets/sprint3/deployment-14-container-app-environment-variables.png)

**12. Registros del arranque.** El registro en tiempo real muestra que el servicio se conectó a la base `fleetsafe`, levantó Tomcat en el puerto 8080 y terminó de arrancar.

![Registros del arranque del servicio en Azure Container Apps](assets/sprint3/deployment-15-container-app-log-stream.png)

**13. Almacenamiento de fotografías y archivos.** Las fotografías de las inspecciones, las evidencias de las acciones correctivas y los documentos escaneados se guardan en la cuenta de Azure Storage `fleetsafeevidences`, en el contenedor privado `evidences`. Ningún archivo es público: el servicio entrega un enlace de lectura con firma de acceso compartido, válido por una hora, cada vez que devuelve un registro con archivo. La cadena de conexión se registró en la aplicación como el secreto `storage-connection-string`, referenciado por la variable `AZURE_STORAGE_CONNECTION_STRING`.

![Contenedor privado evidences de la cuenta fleetsafeevidences con la fotografía, la evidencia y el documento de la demostración](assets/sprint3/deployment-18-blob-storage-evidences.png)

**14. Versiones del servicio.** Cada versión se publica con GitFlow: la rama `release` se integra en `main`, se etiqueta con su número y el flujo de trabajo `Delivery` publica la imagen con esa etiqueta. La aplicación se actualiza después a la imagen de la versión, primero `web-services:0.2.0` y al cierre del sprint `web-services:0.3.0`, y la documentación del servicio desplegado informa esa misma versión.

**15. Datos de demostración.** Para las pruebas con usuarios se cargó una sola vez el script `db/demo-data.sql` con `psql`, después de que el servicio creara sus tablas: la empresa, su flota, dos vehículos, los tipos de documento, los 42 elementos de inspección, seis reglas de evaluación y cuatro tipos de incidencia. Para conectarse desde fuera de Azure se abrió de forma temporal el firewall del servidor para una sola dirección IP, que se retiró al terminar.

**16. API simulada.** Los conductores y las asignaciones de vehículos siguen en la API simulada de Render hasta el Sprint 4. Se volvió a desplegar con la versión 0.5.0 de la Web Application para que el vehículo asignado al conductor coincida con uno de los vehículos de demostración.

| Producto | Versión al cierre del Sprint 3 |
|---|---|
| Landing Page | 1.1.1 |
| Frontend Web Application | 0.5.1 |
| Backend RESTful API | 0.3.0 |
| Informe | 0.14.0 |

![Documentación OpenAPI del servicio desplegado en su versión 0.3.0](assets/sprint3/deployment-16-swagger-version-030.png)

![Versiones etiquetadas del Backend RESTful API](assets/sprint3/deployment-17-web-services-tags.png)

<a id="5238-team-collaboration-insights-during-sprint"></a>
#### 5.2.3.8. Team Collaboration Insights during Sprint.

Cada bounded context se desarrolló en una rama propia a partir de `develop` y se integró mediante su Pull Request, que en el backend debía pasar las pruebas automáticas contra PostgreSQL antes de integrarse; las versiones se publicaron en `main` con ramas `release`. Durante el sprint se integraron 82 Pull Requests: 41 en el Backend RESTful API, 20 en la Web Application, 6 en el Landing Page y 15 en el informe, y se registraron 249 commits sin contar los de merge.

Desde el 2026-11-07, con la reasignación descrita en la sección 5.2.3.2, Alejandro Espino completó el trabajo pendiente de los demás bounded contexts; los commits de cada integrante se conservan con su autoría en el historial de cada repositorio.

| Integrante | GitHub Username | Commits en el Backend RESTful API | Commits en la Web Application | Commits en el Landing Page | Commits en el informe | Aporte principal |
|---|---|---:|---:|---:|---:|---|
| Espino Flores, Alejandro | CafecitoSKR | 73 | 31 | 4 | 21 | Base compartida, Identity and Access, Evaluation and Authorization, Vehicle Documentation, endpoints e integración de las inspecciones, almacenamiento de archivos, integración de Incident Management, conexión de la Web Application con el backend y despliegue |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | 77 | — | — | — | Incident Management en el backend |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | 11 | 14 | — | 8 | Fleet Management en el backend y en la Web Application |
| Apaza Bocanegra, Elizabeth Noelia | Elizabeth-Apaza | 10 | — | — | — | Dominio de Pre-Operational Inspection y catálogo de elementos de inspección |

![Contribuidores del repositorio del Backend RESTful API](assets/sprint3/collaboration-contributors-web-services.png)

![Contribuidores del repositorio de la Web Application](assets/sprint3/collaboration-contributors-web-application.png)

![Pull Requests integrados en el Backend RESTful API durante el sprint](assets/sprint3/collaboration-pull-requests-web-services.png)

<a id="524-sprint-4"></a>

### 5.2.4. Sprint 4

<a id="5241-sprint-planning-4"></a>

#### 5.2.4.1. Sprint Planning 4.

El Sprint 4 tiene como propósito que cada segmento pueda usar FleetSafe de principio a fin, con la comparación de planes y el contacto con ventas, la suscripción de la empresa, el panel de la flota, la reevaluación de vehículos, los historiales y reportes y las correcciones de la inspección y poder escoger su suscripción en base a sus necesidades.

| Sprint 4 | Sprint 4 |
|---|---|
| **Sprint Planning Background** | |
| **Date** | 2026-11-27 |
| **Time** | 11:47 AM |
| **Location** | Reunión virtual por Google Meet|
| **Prepared By** | Espino Flores, Alejandro|
| **Attendees (to planning meeting)** | Espino Flores, Alejandro / Aguilar Untiveros, Rodrigo Fabrizio / Palacin Lazo, Gerardo Valentin / Diaz Vargas, Fernanda Ysabella / Romero Veliz, Matthias Alonso / Valladolid Jimenez, Arturo Fernando |
| **Sprint 3 Review Summary** | En el Sprint 3 se desplegó la primera versión del Backend RESTful API en Azure (0.3.0) y la Web Application (0.5.1) pasó a trabajar sobre él: cada usuario entra con su propia cuenta y ve las opciones de su rol. Los conductores y las asignaciones de vehículos siguieron en la API simulada. |
| **Sprint 3 Retrospective Summary** | Como acierto, las pruebas automáticas contra PostgreSQL en cada Pull Request del backend detectaron errores antes de que llegaran a producción, y GitFlow permitió publicar versiones y corregir fallas sin detener el trabajo en `develop`. Como oportunidad de mejora, a cinco días de la entrega quedaba trabajo pendiente que tuvo que reasignarse, y Alejandro Espino completó las partes que faltaban de otros bounded contexts. Para el Sprint 4 se recomienda que cada Pull Request sea revisado por otro integrante antes de integrarse y que todo cambio en una ruta del backend actualice en el mismo Sprint el contrato OpenAPI y la Web Application. |
| **Sprint Goal & User Stories** | |
| **Sprint 4 Goal** | **Nuestro enfoque está en** que cada segmento pueda hacer con FleetSafe lo que necesita de principio a fin: que los visitantes del sitio web comparen los planes y contacten a ventas; que las empresas de transporte de carga se suscriban a un plan y vean el estado de su flota en un panel; que los supervisores de flota sigan cada incidencia hasta reevaluar el vehículo y consulten historiales y reportes; que los conductores completen su inspección sin trabarse; que los usuarios reconozcan en la aplicación web la identidad del sitio web; y que los developers puedan integrar con otras soluciones los historiales, reportes y suscripciones. **Creemos que esto entrega** información para elegir un plan y una vía para pedir una propuesta **a** los visitantes del sitio web; claridad sobre lo contratado y el estado de su flota **a** las empresas de transporte de carga; seguimiento e información histórica para decidir sobre cada vehículo **a** los supervisores de flota; una inspección que pueden continuar y completar **a** los conductores; y la posibilidad de integrar y probar estas funciones con ayuda de la documentación **a** los developers. **Esto se confirmará cuando** en los productos publicados, un visitante compare los tres planes y envíe una solicitud a ventas en menos de 3 minutos; un administrador suscriba su empresa a un plan en menos de 3 minutos y consulte el plan, su estado y la fecha de renovación; un supervisor reevalúe un vehículo después de una acción correctiva, vea el cambio en su historial y genere el reporte de la flota para un periodo; un conductor continúe una inspección en curso y la complete con observaciones sin errores en el 100 % de las pruebas; y un developer ajeno al equipo, con una cuenta de prueba y solo la documentación publicada, consulte el historial de un vehículo y la suscripción de la empresa en menos de 15 minutos. |
| **Sprint 4 Velocity** | 55 |
| **Sum of Story Points** | 55 |

<a id="5242-aspect-leaders-and-collaborators-4"></a>

#### 5.2.4.2. Aspect Leaders and Collaborators.

Los aspectos del Sprint 4 son los bounded contexts con trabajo planificado en el Backend RESTful API y en la Web Application: Evaluation and Authorization, Incident Management, Pre-Operational Inspection, Fleet Management y el nuevo Subscriptions. A ellos se suman el Landing Page, con la comparación de planes y el contacto con ventas, y la homologación del diseño de la Web Application con el sitio web. Según el tablero del Sprint al 2026-11-30, Fernanda Diaz Vargas tiene asignadas las tareas de US26; Matthias Romero Veliz, las de US48, US49 y US50 y la integración con un servicio externo; Gerardo Palacin Lazo, la tarea de US52; y Arturo Valladolid Jimenez, las de US35. Al 2026-12-02, Arturo Valladolid Jimenez asumió además las tareas de US31 y US37. Los líderes y colaboradores de cada aspecto se registran en la matriz.

| Team Member (Last Name, First Name) | GitHub Username | Identity and Access Leader (L) / Collaborator (C) | Evaluation and Authorization Leader (L) / Collaborator (C) | Pre-Operational Inspection Leader (L) / Collaborator (C) | Incident Management Leader (L) / Collaborator (C) | Fleet Management Leader (L) / Collaborator (C) | Vehicle Documentation Leader (L) / Collaborator (C) | Base compartida del backend Leader (L) / Collaborator (C) | Subscriptions Leader (L) / Collaborator (C) | Landing Page Leader (L) / Collaborator (C) |
|---|---|---|---|---|---|---|---|---|---|---|
| Espino Flores, Alejandro | CafecitoSKR | L | L | L | - | - | - | C | - | C |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | C | C| C | L | - | - | C | - | C |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | - | - | C | C | L | C| L| - | C|
| Diaz Vargas, Fernanda Ysabella | Fern9901 | - | - | - | C | - | - | -| C| - |
| Romero Veliz, Matthias Alonso | AlonsoVelizUpc | - | L | - | C | - | - | - | L | - |
| Valladolid Jimenez, Arturo Fernando | artuvall | — | C | L | C | C | — | — | - | — |

<a id="5243-sprint-backlog-4"></a>

#### 5.2.4.3. Sprint Backlog 4.

El objetivo del Sprint 4 es que cada segmento pueda hacer con FleetSafe lo que necesita de principio a fin. El alcance registrado en el tablero comprende 14 historias, que suman 55 Story Points, desglosadas en 21 tareas por producto. Las tareas se identifican en el informe de T01 a T21 según su orden de planificación. Las horas de la columna *Estimation (Hours)* son estimaciones de planificación, calculadas a razón de 1,2 horas por Story Point (la razón de US35, de 6 horas para 5 Story Points) y repartidas por igual entre las tareas de una misma historia; no son horas registradas.

Tablero del Sprint 4: https://trello.com/b/OUVEdBp3


| Sprint # | Story Id | Story Title | Task Id | Task Title | Task Description | Estimation (Hours) | Assigned To | Status (To-do / In-Process / To-Review / Done) |
|---|---|---|---|---|---|---:|---|---|
| Sprint 4 | US26 | Reevaluar vehículo tras acción correctiva | T01 | Reevaluar vehículo tras acción correctiva — Backend | Permitir que el supervisor pida reevaluar un vehículo no habilitado cuando la acción correctiva o la reparación de su incidencia ya está completada. Recalcular el estado operativo con las reglas vigentes y guardarlo como una nueva evaluación, sin borrar la anterior. Rechazar la reevaluación si la incidencia sigue abierta, con su mensaje en inglés y español. Solo supervisor y administrador. Prueba de integración del flujo. | 3 | Diaz Vargas, Fernanda | To-Review |
| Sprint 4 | US26 | Reevaluar vehículo tras acción correctiva | T02 | Reevaluar vehículo tras acción correctiva — Web App | Botón "Reevaluar" en el detalle del vehículo o de la incidencia, visible solo cuando la acción correctiva o la reparación está completada. Mostrar el nuevo estado (habilitado, observado o no habilitado) y el motivo si sigue sin habilitar. Mostrar el mensaje traducido cuando el backend rechaza la reevaluación. | 3 | Diaz Vargas, Fernanda | To-Review |
| Sprint 4 | US29 | Actualizar estado de incidencia | T03 | Actualizar estado de incidencia — Backend | El backend ya permite cambiar el estado de una incidencia: verificar que solo acepte las transiciones válidas (registrada → en revisión → resuelta) y que responda con mensaje traducido cuando no. Registrar quién y cuándo cambió el estado, para el historial (US31). Completar la prueba de integración con un cambio inválido. | 2 | Diaz Vargas, Fernanda | In-Process |
| Sprint 4 | US29 | Actualizar estado de incidencia | T04 | Actualizar estado de incidencia — Web App | En el detalle de la incidencia, ofrecer solo las acciones permitidas según su estado actual (pasar a revisión, resolver). Actualizar la pantalla con el nuevo estado sin recargar y mostrar el error traducido si el cambio no se permite. | 2 | Diaz Vargas, Fernanda | In-Process |
| Sprint 4 | US31 | Consultar historial de incidencias por vehículo | T05 | Consultar historial de incidencias por vehículo — Backend | Consultar todas las incidencias de un vehículo, de la más reciente a la más antigua, con su estado, severidad, acciones correctivas y reparaciones. Revisar si la consulta por vehículo ya existe y completarla si falta información. | 2 | Valladolid Jimenez, Arturo | To-Review |
| Sprint 4 | US31 | Consultar historial de incidencias por vehículo | T06 | Consultar historial de incidencias por vehículo — Web App | Sección "Historial de incidencias" en el detalle del vehículo, con fecha, tipo, severidad y estado de cada incidencia. Abrir el detalle de una incidencia desde el historial. | 2 | Valladolid Jimenez, Arturo | To-Review |
| Sprint 4 | US35 | Consultar historial de inspecciones | T07 | Consultar historial de inspecciones — Backend | Consultar las inspecciones completadas de un vehículo con su fecha, conductor, cantidad de ítems conformes, observados y en falla, y el resultado de su evaluación. Permitir filtrar por rango de fechas. | 3 | Valladolid Jimenez, Arturo | Done |
| Sprint 4 | US35 | Consultar historial de inspecciones | T08 | Consultar historial de inspecciones — Web App | Sección "Historial de inspecciones" en el detalle del vehículo, con filtro por fechas. Abrir una inspección pasada en modo lectura, con sus observaciones y fotos. | 3 | Valladolid Jimenez, Arturo | Done |
| Sprint 4 | US36 | Generar reporte de estado de flota | T09 | Generar reporte de estado de flota — Backend | Armar el reporte de la flota: cantidad de vehículos por estado operativo, lista de los no habilitados con su causa, incidencias abiertas por vehículo y documentos vencidos o por vencer. Obtener los datos de los otros contextos a través de sus fachadas, sin acceder a sus repositorios. Permitir filtrar por flota. | [Completar] | Por asignar | To-do |
| Sprint 4 | US36 | Generar reporte de estado de flota | T10 | Generar reporte de estado de flota — Web App | Vista "Reporte de flota" con los totales por estado, la tabla de vehículos no habilitados y los documentos por vencer. Filtro por flota y opción para imprimir o descargar el reporte. | [Completar] | Por asignar | To-do |
| Sprint 4 | US37 | Consultar historial de estados de vehículo | T11 | Consultar historial de estados de vehículo — Backend | Obtener cada cambio de estado operativo de un vehículo (evaluación, reevaluación o levantamiento de bloqueo) a partir de las autorizaciones operativas ya registradas, sin crear una tabla nueva, con su fecha, el estado anterior, el nuevo y el motivo. Consultar ese historial por vehículo, del más reciente al más antiguo. Solo supervisor y administrador. | 2 | Valladolid Jimenez, Arturo | To-Review |
| Sprint 4 | US37 | Consultar historial de estados de vehículo | T12 | Consultar historial de estados de vehículo — Web App | Línea de tiempo de estados en el detalle del vehículo: fecha, estado, motivo y quién lo originó (inspección, reevaluación o levantamiento de bloqueo). | 2 | Valladolid Jimenez, Arturo | To-Review |
| Sprint 4 | US45 | API de historial y reportes | T13 | API de historial y reportes — Backend | Documentar en OpenAPI las consultas de historial y el reporte de flota de US31, US35, US36 y US37. Restringir cada consulta por rol y responder con mensajes traducidos. Prueba de integración de cada consulta, incluido un rol sin permiso. | [Completar] | Por asignar | To-do |
| Sprint 4 | US46 | Comparar planes de suscripción | T14 | Comparar planes de suscripción — Landing Page | Convertir la sección de planes en una comparación clara de Free, Premium y Enterprise: qué incluye cada uno y para qué tamaño de flota. Botón de acción por plan: Free y Premium llevan a la Web App; Enterprise abre el contacto con ventas (US47). Textos en inglés y español, y atributos ARIA. | [Completar] | Por asignar | To-Review |
| Sprint 4 | US47 | Contactar a ventas desde el plan Enterprise | T15 | Contactar a ventas desde el plan Enterprise — Landing Page | Formulario "Contactar ventas" (nombre, empresa, correo, tamaño de flota y mensaje) que se abre desde el plan Enterprise. Validar los campos antes de enviar y confirmar al visitante que su solicitud llegó. Definir a dónde llega la solicitud: un servicio de formularios externo o el backend. Textos en inglés y español, y atributos ARIA. | [Completar] | Por asignar | To-Review |
| Sprint 4 | US48 | Suscribir la empresa a un plan | T16 | Suscribir la empresa a un plan — Web App | Pantalla "Planes" para el administrador, con los tres planes y el botón para suscribirse. Confirmación antes de suscribir y mensaje de éxito o de error traducido. Si se elige una pasarela de pago como integración externa, el pago en modo prueba va en este flujo. | [Completar] | Romero Veliz, Matthias | Done |
| Sprint 4 | US49 | Consultar la suscripción actual | T17 | Consultar la suscripción actual — Web App | Sección "Mi suscripción" para el administrador: plan actual, estado y fecha de renovación. Acceso desde ahí a cambiar de plan (pantalla de US48). | [Completar] | Romero Veliz, Matthias | Done |
| Sprint 4 | US50 | API de suscripciones | T18 | API de suscripciones — Backend | Crear el bounded context Subscriptions con sus capas, siguiendo la base compartida. Catálogo de planes (Free, Premium y Enterprise) con lo que incluye cada uno. Suscribir la empresa a un plan, con estado (activa, cancelada) y fechas de inicio y renovación. Consultar la suscripción actual de la empresa. Solo el administrador de la empresa suscribe. Mensajes en inglés y español, OpenAPI y prueba de integración. | [Completar] | Romero Veliz, Matthias | Done |
| Sprint 4 | US51 | Panel de estado de la flota (dashboard) | T19 | Panel de estado de la flota (dashboard) — Backend | Entregar en una sola consulta el resumen que muestra el panel: vehículos habilitados, observados, no habilitados y sin inspeccionar; incidencias abiertas; documentos por vencer. Calcularlo en el backend con los datos de cada contexto a través de sus fachadas, en vez de que la Web App junte varias consultas. El resumen muestra solo los datos de la empresa del usuario. | [Completar] | Por asignar | To-do |
| Sprint 4 | US51 | Panel de estado de la flota (dashboard) | T20 | Panel de estado de la flota (dashboard) — Web App | Pantalla de inicio con tarjetas de totales por estado, la lista de incidencias abiertas y los documentos por vencer. Cada tarjeta lleva a la lista filtrada correspondiente. Tomar como base el dashboard del PR #81 y conectarlo al resumen del backend. | [Completar] | Por asignar | To-Review |
| Sprint 4 | US52 | Homologar el diseño de la Web App con el website | T21 | Homologar el diseño de la Web App con el website — Web App | Llevar a la Web App la paleta de colores, la tipografía y el logo del website. Unificar botones, tarjetas y encabezados con el estilo del website, manteniendo Angular Material. Revisar el contraste (WCAG AA) después del cambio. | [Completar] | Palacin Lazo, Gerardo | To-Review |

El tablero registra además las siguientes tareas de diagnóstico y corrección, sin horas ni Story Points. La integración con un servicio externo figura como una tarea aparte: se resolvió con la pasarela de pago Stripe, en modo de prueba, para cobrar el plan Premium antes de suscribir a la empresa (US48 y US50). En la columna *Estado*, *Pendiente* indica que la tarjeta continúa en la lista *Tareas*.

| Tarjeta | Título | Descripción | Estado |
|---|---|---|---|
| T-D1 | Diagnosticar los flujos de punta a punta por rol | Recorrer en producción los flujos del administrador, el supervisor y el conductor, y registrar cada falla encontrada (pantalla, pasos, mensaje y respuesta del backend). Cada falla se convierte en una tarea de corrección. | In-Process |
| T-F1 | Inspección en curso: mostrar el mensaje y permitir continuarla | Al iniciar una inspección de un vehículo que ya tiene una en curso, el backend responde 409 (inspection.error.vehicle-has-ongoing-inspection) y la Web App muestra "Failed to create entity: 409". Debe mostrar el mensaje traducido y abrir la inspección existente. Pre-Operational Inspection · Web Application | Done |
| T-F2 | Exigir la observación de los ítems observados o en falla | Un resultado OBSERVED o FAIL sin observación impide completar la inspección (inspection.complete.error.missing-observation) y la Web App no lo indica. Debe pedir la observación antes de enviar y mostrar el error traducido. Pre-Operational Inspection · Web Application | Done |
| T-F3 | Publicar el backend 0.4.0 junto con la Web App | El backend 0.4.0 tiene las rutas cortas que ya usa develop de la Web App; producción sigue con el backend 0.3.0 y la Web App de main con las rutas viejas. Publicar las dos versiones a la vez para no romper Incident. | Pendiente |
| T-F4 | Integrar conductores y asignaciones (US16) | La US16 está implementada en las ramas feature/fleet-fixes (backend) y feature/fleet-driver-assignments (Web App) sin PR ni integración a develop. Abrir los PR, revisarlos e integrarlos. Fleet Management | Done |
| T-F5 | Backend dormido en producción | El backend en Azure Container Apps tiene 0 réplicas mínimas: la primera petición después de una pausa tarda unos 30 segundos y falla con 503. Decidir réplica mínima 1 para la presentación y volver a 0 después. | Pendiente |
| T-F6 | Rutas inexistentes devuelven 500 en vez de 404 | El GlobalExceptionHandler trata una ruta que no existe como error inesperado (500). Debe responder 404. Shared | Pendiente |

La tarea de US47 figura en revisión, pero a la fecha de esta documentación el formulario de contacto no tiene configurado el destino de las solicitudes, por lo que todavía no las envía.

<a id="5244-development-evidence-for-sprint-review-4"></a>

#### 5.2.4.4. Development Evidence for Sprint Review.

La siguiente tabla registra los commits integrados en develop durante el Sprint 4, desde el 2026-11-14, sin considerar los commits de integración de ramas. Los commits del repositorio del informe se resumen en la sección 5.2.4.8.

La tabla siguiente registra los commits del Sprint.

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Commited on (Date) |
|---|---|---|---|---|---|
| Web-Services | feature/us35-inspection-history | 5dd1ae9 | docs(openapi): describe the period filter and item counts of the inspection history | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | 7374984 | feat(inspection): filter the inspections of a vehicle by period | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | d8ab13d | feat(inspection): count the conforming, observed and failed items of an inspection | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | dd95813 | feat(evaluation): list the evaluations of the inspections of a vehicle | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | 592cd5b | test(inspection): cover the inspection history filter and counts | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | d4f4c40 | test(evaluation): cover the evaluations listed for a vehicle | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | ee8db6f | docs: record the inspection history | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | 30e5c8c | feat(i18n): add inspection history texts | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | 9be9628 | feat(fleet): show the item counts of each inspection in the history | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | 598f9c7 | feat(fleet): filter the inspection history of a vehicle by dates | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | c337565 | feat(fleet): show the evaluation result of each inspection in the history | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | 565af49 | feat(fleet): open a past inspection in read-only mode | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | aa991fc | test(fleet): cover the inspection history | — | 2026-12-01 |
| Frontend-Web-Application | feature/us35-inspection-history | 8b20903 | docs: record the inspection history | — | 2026-12-01 |
| Web-Services | feature/us50-subscriptions-api | 1599416 | feat(subscriptions): add the plan catalog and the subscription aggregate | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | e7b45de | feat(subscriptions): subscribe, cancel and read the subscription of a company | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | ee51424 | feat(subscriptions): persist the subscriptions with JPA | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | 9077ff6 | feat(subscriptions): expose the plans and subscriptions endpoints in English and Spanish | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | 68b485d | test(subscriptions): cover the subscription rules and endpoints | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | 2b3b71d | docs(subscriptions): document the plans and subscriptions API | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | 6a5a241 | fix(subscriptions): leave the Premium price and the vehicle limits to be confirmed, as on the landing page | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | 361d22b | feat(subscriptions): price the plans per vehicle with their vehicle limits | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | a8d68f2 | feat(subscriptions): record the vehicles a subscription covers and its monthly total | — | 2026-11-30 |
| Web-Services | feature/us50-subscriptions-api | d98e94b | test(subscriptions): cover the vehicle limits and the monthly total | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | 233b31f | feat(subscriptions): add the plan and subscription domain model | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | f0305fc | feat(subscriptions): connect the plans and subscriptions endpoints | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | 1a321cc | feat(subscriptions): add the subscriptions store | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | 2a9b2dd | feat(subscriptions): show the current subscription of the company | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | d98c916 | feat(subscriptions): let the administrator subscribe the company to a plan | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | d7654a4 | feat(navigation): add the subscription option for administrators | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | b2f59f6 | feat(i18n): add subscription texts | — | 2026-11-30 |
| Frontend-Web-Application | feature/us48-us49-subscriptions | ed2ccdf | test(subscriptions): cover the subscriptions store and the plan prices | — | 2026-11-30 |
| Landing-Page | feature/us46-plan-prices | ead836a | feat(plans): show the price per vehicle and the vehicle limit of each plan | — | 2026-12-01 |
| Landing-Page | feature/us46-plan-prices | 15f2d5f | feat(plans): open the plans screen of the web application from Free and Premium | — | 2026-12-01 |
| Landing-Page | feature/us46-plan-prices | 8891f8d | docs(website): document the plan prices and the plans link | — | 2026-12-01 |
| Web-Services | feature/stripe-test-payment | 76b89cd | feat(subscriptions): connect to Stripe to charge the paid plans in test mode | — | 2026-12-02 |
| Web-Services | feature/stripe-test-payment | 73a8a50 | feat(subscriptions): start the payment of a paid plan | — | 2026-12-02 |
| Web-Services | feature/stripe-test-payment | 4128b98 | feat(subscriptions): subscribe to a paid plan only after its payment succeeds | — | 2026-12-02 |
| Web-Services | feature/stripe-test-payment | 4d474a7 | test(subscriptions): cover the payments of the paid plans | — | 2026-12-02 |
| Web-Services | feature/stripe-test-payment | ab1cc98 | docs(subscriptions): document the payments of the paid plans | — | 2026-12-02 |
| Web-Services | fix/reevaluation-flow-test | 1d1ff8d | test(evaluation): move the incident to review before registering its corrective action | — | 2026-12-02 |
| Frontend-Web-Application | feature/stripe-test-payment | 55e4763 | build(subscriptions): add Stripe.js and the publishable key of the test mode | — | 2026-12-02 |
| Frontend-Web-Application | feature/stripe-test-payment | 22b3234 | feat(subscriptions): start the payment of a paid plan and subscribe with it | — | 2026-12-02 |
| Frontend-Web-Application | feature/stripe-test-payment | aedd153 | feat(subscriptions): pay the paid plans with the payment form of Stripe before subscribing | — | 2026-12-02 |
| Frontend-Web-Application | feature/stripe-test-payment | 3821e18 | feat(i18n): add the texts of the payment of the paid plans | — | 2026-12-02 |
| Frontend-Web-Application | feature/stripe-test-payment | a7de81f | test(subscriptions): cover the payment of the paid plans | — | 2026-12-02 |
| Frontend-Web-Application | docs/stripe-payment-changelog | 105aa90 | docs: record the payment of the paid plans with Stripe | — | 2026-12-02 |
| Web-Services | feature/us31-incident-history | 681d8e3 | docs(openapi): describe the incident history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us31-incident-history | 40770f5 | feat(incident): list the incidents of a vehicle from the latest report to the oldest | — | 2026-12-02 |
| Web-Services | feature/us31-incident-history | 9ce4859 | test(incident): cover the incident history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us31-incident-history | ec8e36e | docs: record the incident history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | 54fa902 | docs(openapi): describe the status history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | 7f6e613 | feat(evaluation): list the status history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | a934a4b | test(evaluation): cover the status history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | 50d7a38 | docs: record the status history of a vehicle | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | 12c15fb | fix(fleet): keep the inspection history of the period applied last | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | 590e971 | fix(fleet): ignore late answers for an inspection that is no longer open | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | 308727b | fix(fleet): narrow the inspection history to the chosen dates on the client | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | b997069 | fix(fleet): show a past inspection only under its own vehicle | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | ec96781 | test(fleet): cover the late answers and the date bounds of the inspection history | — | 2026-12-02 |
| Frontend-Web-Application | fix/us35-inspection-history-review | 88df8c4 | docs: record the inspection history fixes | — | 2026-12-02 |
| Frontend-Web-Application | feature/us31-incident-history | 6dd3c24 | feat(i18n): add incident history texts | — | 2026-12-02 |
| Frontend-Web-Application | feature/us31-incident-history | 86c80a2 | feat(fleet): read the incident history of a vehicle | — | 2026-12-02 |
| Frontend-Web-Application | feature/us31-incident-history | ff4dc2f | feat(fleet): show the incident history in the vehicle detail | — | 2026-12-02 |
| Frontend-Web-Application | feature/us31-incident-history | 48a7b58 | test(fleet): cover the incident history | — | 2026-12-02 |
| Frontend-Web-Application | feature/us31-incident-history | 0e7c081 | docs: record the incident history | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | 72f5f33 | feat(i18n): add status history texts | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | 6d55692 | feat(fleet): read the status history of a vehicle | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | d2feaa4 | feat(fleet): show the status history in the vehicle detail | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | d712a34 | test(fleet): cover the status history | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | 8dcdaa1 | docs: record the status history | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | 7dc7e35 | fix(fleet): show the history errors only on the vehicle that raised them | — | 2026-12-02 |
| Frontend-Web-Application | feature/us37-vehicle-status-history | 4d67642 | test(fleet): cover the history errors of another vehicle | — | 2026-12-02 |
| [Completar] | [Completar] | [Completar] | [Completar] | [Completar] | [Completar] |

<a id="5245-execution-evidence-for-sprint-review-4"></a>

#### 5.2.4.5. Execution Evidence for Sprint Review.


Las capturas muestran la versión 0.7.0 de la Frontend Web Application, visible al pie del menú lateral, consumiendo el Backend RESTful API con datos de prueba. Se usó una cuenta de cada rol de la misma empresa: administrador, supervisor de flota y conductor. Cada rol ve solo los módulos que le corresponden en el menú lateral.

**Inicio de sesión.** El usuario ingresa su correo y su contraseña, que se validan contra el Backend RESTful API. Al autenticarse, la aplicación recibe el token de acceso y muestra solo los módulos que corresponden a su rol: administrador, supervisor de flota o conductor.

<img src="assets/sprint4-execution-evidence/signIn_view.png" alt="Vista de inicio de sesión de la Web Application" width="800">

**Administrador: usuarios y suscripción.** El administrador consulta las cuentas de su empresa con su rol y su estado, y las filtra por rol o por estado. Desde Subscription compara los planes Free, Premium y Enterprise según la cantidad de vehículos: el precio se calcula por vehículo al mes y Enterprise se acuerda con ventas.

<img src="assets/sprint4-execution-evidence/IAM_admin_view.png" alt="Listado de usuarios de la empresa con su rol y su estado, y los filtros por rol y estado" width="800">

<img src="assets/sprint4-execution-evidence/subscription_admin_view.png" alt="Pantalla Planes con Free, Premium y Enterprise, el precio por vehículo al mes y el total para un vehículo" width="800">

**Administrador: panel, evaluación y flota.** El panel resume la flota con los vehículos habilitados, las incidencias abiertas y críticas y las inspecciones registradas, e incluye las últimas inspecciones y las incidencias pendientes. En Evaluation and Authorization se ve el estado operativo de cada vehículo según su última evaluación, y en Fleet Management los totales de flotas, vehículos, conductores y asignaciones, junto con el resumen de cada flota.

<img src="assets/sprint4-execution-evidence/dashboard_admin_view.png" alt="Panel de inicio del administrador con las tarjetas de totales, el estado de la flota, las inspecciones recientes y las incidencias pendientes" width="800">

<img src="assets/sprint4-execution-evidence/evaluation-auth_admin_view.png" alt="Tablero Vehicle status con el estado operativo de cada vehículo y su última evaluación" width="800">

<img src="assets/sprint4-execution-evidence/fleetManagement_admin_view.png" alt="Pantalla Fleet Management con los totales de flotas, vehículos, conductores y asignaciones, y el resumen de la flota Flota Lima" width="800">

**Administrador: documentación e incidencias.** La documentación vehicular muestra cuántos documentos están vigentes, por vencer o vencidos, y permite filtrar por vehículo y por estado; en la captura, el SOAT del vehículo ABC-123 figura como vigente. Las incidencias de la flota se listan con su vehículo, severidad, estado y fecha de reporte.

<img src="assets/sprint4-execution-evidence/vehicleDoc_admin_view.png" alt="Listado de documentos del vehículo ABC-123 con los contadores de vigentes, por vencer y vencidos" width="800">

<img src="assets/sprint4-execution-evidence/incidentManagement_admin_view.png" alt="Listado de incidencias con su vehículo, severidad, estado y fecha de reporte" width="800">

**Supervisor de flota: panel y asignaciones.** El supervisor ve el mismo panel de la flota, pero su menú no incluye Identity and Access ni Subscription. En Vehicle assignments asigna un vehículo a un conductor y revisa el historial de asignaciones, con las fechas de inicio y fin y la opción de finalizar la asignación activa. Cuando todos los conductores ya tienen vehículo, el formulario lo avisa.

<img src="assets/sprint4-execution-evidence/dashboard_supervisor_view.png" alt="Panel de inicio del supervisor de flota con los totales, el estado de la flota y las incidencias pendientes" width="800">

<img src="assets/sprint4-execution-evidence/fleetManagement_supervisor_view.png" alt="Pantalla Vehicle assignments con el formulario de nueva asignación y el historial de asignaciones" width="800">

**Supervisor de flota: documentación e incidencias.** El supervisor registra los documentos de un vehículo indicando su tipo, número, fechas de emisión y vencimiento y el archivo escaneado, y consulta las incidencias reportadas por la flota.

<img src="assets/sprint4-execution-evidence/vehicleDoc_supervisor_view.png" alt="Formulario Register document para registrar un documento del vehículo ABC-123" width="800">

<img src="assets/sprint4-execution-evidence/incidentManagement_supervisor_view.png" alt="Listado de incidencias de la flota visto por el supervisor" width="800">

**Conductor: inspección preoperacional.** Al ingresar, el conductor ve el vehículo que tiene asignado, XYZ-456, e ingresa el odómetro antes de iniciar la inspección. La inspección recorre ocho secciones con 42 elementos. Cada elemento se marca como conforme, observado o con falla, y los observados o con falla exigen una observación antes de continuar.

<img src="assets/sprint4-execution-evidence/preOpsInspection_driver_view.png" alt="Pantalla Mi vehículo asignado con el odómetro y el botón para iniciar la inspección" width="800">

<img src="assets/sprint4-execution-evidence/preOpsInspection2_driver_view.png" alt="Inspección en curso, paso 1 de 8, con elementos conformes, observados y con falla que exigen una observación" width="800">

**Conductor: registro de incidencias.** El conductor reporta una incidencia indicando el vehículo, el tipo de incidencia, su origen, una descripción y la severidad. El botón de registro se habilita solo cuando el formulario está completo.

<img src="assets/sprint4-execution-evidence/incidentManagement_driver_view.png" alt="Formulario Register New Incident del conductor con el vehículo, el tipo, el origen, la descripción y la severidad" width="800">

<a id="5246-services-documentation-evidence-for-sprint-review-4"></a>

#### 5.2.4.6. Services Documentation Evidence for Sprint Review.

El Backend RESTful API expone 70 endpoints, agrupados por recurso en la documentación. En el Sprint 4 se incorpora el bounded context Subscriptions (catálogo de planes, suscripción de la empresa, suscripción vigente y cancelación), los servicios de conductores y de asignaciones de vehículos, y la consulta del historial de inspecciones de un vehículo con filtro por periodo y contadores de elementos, junto con las evaluaciones de esas inspecciones. También se agregan el historial de estados de un vehículo (`GET /status-changes`) y el orden del historial de incidencias de un vehículo, de la más reciente a la más antigua (`GET /incidents?vehicleId=`); estas dos consultas están integradas en `develop` y se publican con la siguiente versión del backend, porque la versión desplegada al 2026-12-02 es la 0.6.0. La documentación OpenAPI se genera con Springdoc a partir del código y se consulta con Swagger UI; el contrato se mantiene también en la carpeta `openapi` del repositorio, con un archivo por bounded context, entre ellos `subscriptions.yaml`.

- Documentación desplegada (Swagger UI): https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui.html#

- Contrato: https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services/blob/develop/openapi/openapi.yaml
- Repositorio de los Web Services: https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services

Todas las rutas cuelgan de `/api/v1`. Todas, salvo `POST /tokens`, exigen el token de acceso en la cabecera `Authorization: Bearer <token>`; en Swagger UI se ingresa una sola vez con el botón **Authorize**. Los errores responden con los códigos indicados en cada fila y con un mensaje en inglés o en español, según el idioma de la solicitud.

**Servicios agregados**

| Endpoint | Acciones implementadas | Verbo HTTP | Sintaxis de llamada | Parámetros | Response |
|---|---|---|---|---|---|
| `/plans` | Consultar el catálogo de planes | GET | `GET /api/v1/plans` | — | `200` con cada plan: `code`, `monthlyPricePerVehicle`, `currency`, `maxVehicles`, `selfService` y `features`. |
| `/subscriptions` | Suscribir la empresa a un plan | POST | `POST /api/v1/subscriptions` | Cuerpo: `planCode`, `vehicles` (mínimo 1) | `201` con la suscripción; `400` datos no válidos; `403` rol sin permiso; `409` misma suscripción ya activa; `422` el plan no cubre esa cantidad o se acuerda con ventas. Solo `ADMINISTRATOR`. |
| `/subscriptions/current` | Consultar la suscripción vigente | GET | `GET /api/v1/subscriptions/current` | — | `200` con `planCode`, `vehicles`, `monthlyTotal`, `status` y fechas; `404` si no hay una suscripción activa. |
| `/subscriptions/{id}` | Cancelar una suscripción | PATCH | `PATCH /api/v1/subscriptions/{id}` | `id`; cuerpo: `status` = `CANCELLED` | `200` con la suscripción cancelada; `400`; `403`; `404` no existe en la empresa; `409` ya cancelada. Solo `ADMINISTRATOR`. |
| `/drivers` | Registrar un conductor | POST | `POST /api/v1/drivers` | Cuerpo: `userId`, `licenseNumber` (máximo 20), `licenseExpirationDate` | `201` con el conductor; `400`; `409` la cuenta ya es de un conductor; `422` la cuenta no existe. Supervisor y administrador. |
| `/drivers` | Consultar los conductores de la empresa | GET | `GET /api/v1/drivers` | — | `200` con los conductores. Supervisor y administrador. |
| `/drivers/me/vehicle-assignment` | Consultar la asignación activa del conductor | GET | `GET /api/v1/drivers/me/vehicle-assignment` | — | `200` con la asignación y su vehículo; `404` sin vehículo asignado. Solo `DRIVER`. |
| `/vehicle-assignments` | Asignar un vehículo a un conductor | POST | `POST /api/v1/vehicle-assignments` | Cuerpo: `vehicleId`, `driverId` | `201` con la asignación; `400`; `409` vehículo o conductor ya asignado; `422` no existe, vehículo no habilitado o licencia vencida. Supervisor y administrador. |
| `/vehicle-assignments` | Consultar las asignaciones | GET | `GET /api/v1/vehicle-assignments?active=true` | Opcional: `active` | `200` con las asignaciones, de la más reciente a la más antigua. Supervisor y administrador. |
| `/vehicle-assignments/{id}/close` | Finalizar una asignación | POST | `POST /api/v1/vehicle-assignments/{id}/close` | `id` | `200` con la asignación cerrada; `404`; `409` ya cerrada. Supervisor y administrador. |
| `/inspections` | Consultar el historial de inspecciones de un vehículo, con filtro por periodo | GET | `GET /api/v1/inspections?vehicleId={id}&from={inicio}&to={fin}` | `vehicleId`; opcionales `from` y `to` (fecha y hora ISO 8601, ambos incluidos, comparados con el inicio de la inspección) | `200` con las inspecciones, de la más reciente a la más antigua; cada una incluye `okCount`, `observedCount` y `failedCount`; `400` si `from` es posterior a `to` o si se indica un periodo sin `vehicleId`. El conductor solo recibe las inspecciones que realizó. |
| `/evaluations` | Consultar el resultado de la evaluación de cada inspección de un vehículo | GET | `GET /api/v1/evaluations?vehicleId={id}` | `vehicleId` | `200` con `inspectionId`, `evaluationId`, `status` (`ENABLED`, `OBSERVED` o `NOT_ENABLED`) y `evaluatedAt` de cada inspección evaluada. Supervisor y administrador. |
| `/status-changes` | Consultar el historial de estados de un vehículo | GET | `GET /api/v1/status-changes?vehicleId={id}` | `vehicleId` | `200` con los cambios de estado, del más reciente al más antiguo. Cada cambio incluye `authorizationId`, `inspectionId`, `origin` (`INSPECTION`, `REEVALUATION` o `BLOCK_LIFT`), `previousStatus` (`null` en el primer cambio), `status`, `reason` (motivo del levantamiento de bloqueo), `changedBy` y `changedAt`; lista vacía si el vehículo no tiene evaluaciones; `403` para el conductor. Supervisor y administrador. |
| `/incidents` | Consultar el historial de incidencias de un vehículo (cambia el orden de la consulta existente) | GET | `GET /api/v1/incidents?vehicleId={id}` | `vehicleId`; opcional `status` | `200` con las incidencias del vehículo, de la más reciente a la más antigua según su fecha de reporte, con sus acciones correctivas, reparaciones y seguimientos; lista vacía si el vehículo no tiene incidencias. Cualquier usuario autenticado de la empresa. |
Documentación desplegada de estos servicios en Swagger UI: [Subscriptions](https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui.html#/Subscriptions), [Fleet Management](https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui.html#/Fleet%20Management), [Inspections](https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui.html#/Inspections) y [Evaluations](https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/swagger-ui.html#/Evaluations).

**Ejemplos de respuesta.** Los siguientes cuerpos usan datos de muestra y siguen el esquema publicado en el contrato.

`GET /api/v1/plans` responde `200` con una lista; cada plan indica su precio por vehículo al mes, la moneda, el máximo de vehículos que cubre, si se contrata sin pasar por ventas y las funciones que incluye. Un plan Enterprise devuelve `monthlyPricePerVehicle` y `maxVehicles` en `null`, porque se acuerda con ventas y no tiene límite.

```json
{
  "code": "PREMIUM",
  "monthlyPricePerVehicle": 15.00,
  "currency": "PEN",
  "maxVehicles": 50,
  "selfService": true,
  "features": ["PRE_OPERATIONAL_INSPECTION", "FLEET_REGISTRY", "OPERATIONAL_STATUS",
               "ADVANCED_FOLLOW_UP", "INCIDENT_MANAGEMENT", "VEHICLE_DOCUMENTATION"]
}
```

`POST /api/v1/subscriptions` con el cuerpo `{ "planCode": "FREE", "vehicles": 2 }` responde `201` con la suscripción creada. En el plan gratuito el `monthlyTotal` es 0 y `renewsAt` es `null`; en un plan de pago, el `monthlyTotal` es el precio por vehículo multiplicado por los vehículos cubiertos.

```json
{
  "id": "2e0a32cf-a579-4f28-9ff8-80431bbaf2e5",
  "companyId": "d17a43b3-d05a-41ea-906f-5dac972462c0",
  "planCode": "FREE",
  "vehicles": 2,
  "monthlyTotal": 0,
  "currency": "PEN",
  "status": "ACTIVE",
  "startedAt": "2026-12-03T02:10:48.141328Z",
  "renewsAt": null,
  "cancelledAt": null
}
```

Si el plan no cubre esa cantidad de vehículos o se acuerda con ventas, la respuesta es `422` con el formato de error `application/problem+json`; si la empresa ya tiene esa misma suscripción activa, es `409`.

```json
{
  "type": "about:blank",
  "title": "Unprocessable Content",
  "status": 422,
  "detail": "The Enterprise plan is agreed with sales. Contact sales to subscribe to it."
}
```

**Rutas que difieren de las documentadas en el Sprint 3.** Al contrastar la tabla de la sección 5.2.3.6 con el código de la rama `develop` al 2026-12-01, las siguientes rutas figuran allí con otra forma. La ruta vigente es la de la segunda columna, que es la que publica Swagger UI. Los commits `refactor(incident)`, `refactor(inspection)` y `refactor(evaluation)` del 2026-11-12 y 2026-11-13 renombraron rutas de esos tres bounded contexts como recursos, por lo que la tabla del Sprint 3 quedó desactualizada.

| Ruta documentada en el Sprint 3 | Ruta actual en `develop` |
|---|---|
| `GET /documents/expiring` | `GET /documents?expiresWithinDays=` |
| `POST /vehicles/{id}/documents/{documentId}/file` | `POST /documents/{id}/files` |
| `GET /operational-authorizations/current` | `GET /operational-statuses` |
| `GET /vehicles/{id}/status` | `GET /operational-statuses/{vehicleId}` |
| `GET /vehicles/{id}/authorizations` | `GET /authorizations?vehicleId=` |
| `POST /vehicles/{id}/block-lifts` | `POST /block-lifts` (cuerpo: `vehicleId`, `reason`) |
| `GET /operational-authorizations/overrides` | `GET /block-lifts` |
| `POST /evaluation-rules/{id}/deactivation` | `PATCH /evaluation-rules/{id}` |
| `POST /inspections/{id}/evaluate` | `POST /evaluations` |
| `GET /incidents/vehicle/{id}` y `GET /incidents/status/REGISTERED` | `GET /incidents?vehicleId=&status=` |
| `PATCH /incidents/{id}/resolve` | `PATCH /incidents/{id}` |
| `PATCH /incidents/{id}/repairs/{repairId}/complete` | `PATCH /incidents/{id}/repairs/{repairId}` |
| `POST /incidents/{id}/corrective-actions/{actionId}/evidence` | `POST /incidents/{id}/evidences?correctiveActionId=` |
| `POST /inspection-items/{id}/deactivation` | `PATCH /inspection-items/{id}` |
| `POST /inspections/{id}/results/{resultId}/observations` | `POST /inspections/{id}/observations` |
| `POST /inspections/{id}/results/{resultId}/observations/{observationId}/evidences` | `POST /inspections/{id}/evidences` |

**Swagger UI en ejecución.** Las siguientes capturas se tomaron en Swagger UI con las cuentas de prueba del equipo y datos de muestra, autorizadas con el token de acceso, que no se muestra. 

**Vista general.** Swagger UI presenta la versión 0.5.0 de la API con sus 70 endpoints agrupados por recurso, entre ellos Subscriptions, Fleet Management, Inspections y Evaluations.

<table>
<tr>
<td><img src="assets/sprint4-execution-evidence/service-documentation/overview_swagger.png" alt="Swagger UI, vista general de los grupos de servicios, parte 1 de 5" width="260"></td>
<td><img src="assets/sprint4-execution-evidence/service-documentation/overview_swagger2.png" alt="Swagger UI, vista general de los grupos de servicios, parte 2 de 5" width="260"></td>
<td><img src="assets/sprint4-execution-evidence/service-documentation/overview_swagger3.png" alt="Swagger UI, vista general de los grupos de servicios, parte 3 de 5" width="260"></td>
</tr>
<tr>
<td><img src="assets/sprint4-execution-evidence/service-documentation/overview_swagger4.png" alt="Swagger UI, vista general de los grupos de servicios, parte 4 de 5" width="260"></td>
<td><img src="assets/sprint4-execution-evidence/service-documentation/overview_swagger5.png" alt="Swagger UI, vista general de los grupos de servicios, parte 5 de 5" width="260"></td>
<td></td>
</tr>
</table>

**Subscriptions.** `GET /api/v1/plans` devuelve el catálogo de planes, y `POST /api/v1/subscriptions` suscribe a la empresa a un plan para una cantidad de vehículos y responde `201 Created` con la suscripción y su total mensual.

<img src="assets/sprint4-execution-evidence/service-documentation/swagger-plans.png" alt="Respuesta 200 OK de GET /api/v1/plans con el catálogo de planes, desde Swagger UI en el entorno desplegado" width="800">

<img src="assets/sprint4-execution-evidence/service-documentation/swagger-subscription.png" alt="Respuesta 201 Created de POST /api/v1/subscriptions con la suscripción creada, desde Swagger UI en el entorno desplegado" width="800">

**Conductores y asignaciones.** `POST /api/v1/vehicle-assignments` asigna un vehículo a un conductor y responde `201 Created`. Un vehículo no habilitado o un conductor con licencia vencida se rechazan con `422`, y uno que ya tiene asignación, con `409`. En la segunda captura, repetir la misma petición se rechaza con `409` porque el vehículo ya tiene una asignación activa.

<img src="assets/sprint4-execution-evidence/service-documentation/swagger-assignment.png" alt="Respuesta 201 Created de POST /api/v1/vehicle-assignments con la asignación creada, desde Swagger UI en el entorno desplegado" width="800">

<img src="assets/sprint4-execution-evidence/service-documentation/swagger-assignment-error.png" alt="Respuesta 409 Conflict de POST /api/v1/vehicle-assignments cuando el vehículo ya tiene una asignación activa, desde Swagger UI" width="800">

**Commits relacionados con la documentación de los servicios.** Repositorio: https://github.com/1ASI0729-2620-16692-BitMeisters/fleet-safe-web-services

| Repositorio | Rama | Commit | Mensaje | Issue | Fecha |
|---|---|---|---|---|---|
| Web-Services | feature/us50-subscriptions-api | 2b3b71d | docs(subscriptions): document the plans and subscriptions API | — | 2026-11-30 |
| Web-Services | feature/us35-inspection-history | 5dd1ae9 | docs(openapi): describe the period filter and item counts of the inspection history | — | 2026-12-01 |
| Web-Services | feature/us35-inspection-history | ee8db6f | docs: record the inspection history | — | 2026-12-01 |
| Web-Services | feature/us31-incident-history | 681d8e3 | docs(openapi): describe the incident history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us31-incident-history | ec8e36e | docs: record the incident history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | 54fa902 | docs(openapi): describe the status history of a vehicle | — | 2026-12-02 |
| Web-Services | feature/us37-vehicle-status-history | 50d7a38 | docs: record the status history of a vehicle | — | 2026-12-02 |


<a id="5247-software-deployment-evidence-for-sprint-review-4"></a>

#### 5.2.4.7. Software Deployment Evidence for Sprint Review.

En el Sprint 4 se mantuvieron publicados los tres productos de FleetSafe: la Landing Page y la Frontend Web Application en GitHub Pages, y los Web Services en Azure Container Apps. Se publicó la versión de la Frontend Web Application y la versión de los Web Services, que ya incluyen los módulos de planes, suscripciones y pagos de suscripción, conductores y asignaciones.

**Web Services en Azure Container Apps**

1. Se creó la aplicación de contenedor `fleetsafe-api` en Azure Container Apps, construida a partir del `Dockerfile` del repositorio `fleet-safe-web-services`. La imagen se genera en el workflow `Delivery` de GitHub Actions, que ejecuta las pruebas antes de publicarla.

   

2. Se registraron las variables de entorno de la aplicación: la conexión a la base de datos PostgreSQL (`DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD`), el origen permitido por CORS (`CORS_ALLOWED_ORIGINS`), la clave de firma de los tokens (`JWT_SECRET`) y las de los servicios externos. No se guardó ningún secreto en el repositorio. El perfil `prod` de la imagen no inicia si faltan `DATABASE_URL` y `JWT_SECRET`.



3. Se habilitó el ingreso HTTPS público de la aplicación. Al iniciar, Hibernate creó las tablas en PostgreSQL y se registró el primer administrador a partir de `ADMIN_EMAIL`, `ADMIN_PASSWORD` y `ADMIN_COMPANY_ID`. Los datos de demostración (`db/demo-data.sql`) se cargaron una sola vez con `psql`. La API quedó disponible en `https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io` y su documentación en `/swagger-ui/index.html`.


**Frontend Web Application en GitHub Pages**

4. La variable `backendApiBaseUrl` de `src/environments/environment.ts` apunta a `https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/api/v1`, y el backend permite el origen de GitHub Pages mediante `CORS_ALLOWED_ORIGINS`.

5. Al integrar la release en `main`, el workflow `Deploy to GitHub Pages` compiló la aplicación con `ng build --base-href /fleet-safe-web-application/` y la publicó en `https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/`.


**Landing Page en GitHub Pages**

6. La Landing Page se publica desde el repositorio `fleet-safe-website` en `https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/`. Sus botones de acción llevan a la pantalla de inicio de sesión de la aplicación web.


| Producto | Repositorio | Plataforma | Estado | URL |
|---|---|---|---|---|
| Landing Page | `fleet-safe-website` | GitHub Pages | Desplegado | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-website/ |
| Frontend Web Application | `fleet-safe-web-application` | GitHub Pages | Desplegado | https://1asi0729-2620-16692-bitmeisters.github.io/fleet-safe-web-application/ |
| Backend RESTful API | `fleet-safe-web-services` | Azure Container Apps | Desplegado | https://fleetsafe-api.nicesky-02088f36.chilecentral.azurecontainerapps.io/ |

[Completar: pasos del despliegue, con capturas y su explicación.]

<a id="5248-team-collaboration-insights-during-sprint-4"></a>

#### 5.2.4.8. Team Collaboration Insights during Sprint.

El equipo trabajó el Sprint 4 desde el 2026-11-27, fecha de la reunión de planificación por Google Meet, con el tablero de Trello como fuente de las tareas y de su estado. El código se integra con GitFlow: cada tarea se desarrolla en una rama `feature` creada desde `develop`, sus commits siguen Conventional Commits y se incorpora a `develop` mediante un Pull Request; en el backend, cada Pull Request ejecuta las pruebas automáticas contra PostgreSQL. Cada bounded context tiene un integrante líder (sección 5.2.4.2), que coordina los cambios de ese contexto en el Backend RESTful API y en la Web Application.

La siguiente tabla resume los commits registrados en `develop` a nombre de cada integrante durante el Sprint 4, desde el 2026-11-27, sin considerar los commits de integración de ramas:

| Integrante | GitHub | fleet-safe-web-services | fleet-safe-web-application | fleet-safe-website | fleet-safe-report | Total |
|:---|:---|---:|---:|---:|---:|---:|
| Espino Flores, Alejandro | CafecitoSKR | 7 | 5 | 3 | 5 | 20 |
| Aguilar Untiveros, Rodrigo Fabrizio | Rodri2712 | 5 | 3 | 6 | 5 | 19 |
| Palacin Lazo, Gerardo Valentin | GeraldP03 | 4 | 25 | 1 | 10 | 40 |
| Diaz Vargas, Fernanda Ysabella | Fern9901 | 25 | 19 | 0 | 0 | 44 |
| Romero Veliz, Matthias Alonso | AlonsoVelizUpc | 16 | 14 | 3 | 9 | 42 |
| Valladolid Jimenez, Arturo Fernando | artuvall | 15 | 25 | 0 | 4 | 44 |
| **Total** | | **72** | **91** | **13** | **33** | **209** |

Las siguientes capturas corresponden a los analíticos de GitHub. La vista Contributors cubre los últimos tres meses, excluye los commits de integración y considera la rama principal de cada repositorio, por lo que sus totales acumulan Sprints anteriores. La vista Commits muestra la actividad semanal del último año.

**fleet-safe-web-services.** La versión 0.5.0 del Backend RESTful API incorpora el bounded context Subscriptions, los servicios de conductores y de asignaciones de vehículos, el historial de inspecciones con filtro por periodo y la consulta de las evaluaciones de un vehículo, y nombra las rutas como recursos.

<img src="assets/teamCollaborationInsights/sprint4/prueba_webService.png" alt="Vista Contributors del repositorio fleet-safe-web-services" width="800">

<img src="assets/teamCollaborationInsights/sprint4/prueba_webService2.png" alt="Vista Commits del repositorio fleet-safe-web-services durante el último año" width="800">

**fleet-safe-web-application.** La versión 0.7.0 de la Web Application incorpora la comparación de planes y la suscripción de la empresa, el panel de estado de la flota, la reevaluación de vehículos y el cambio de estado de las incidencias, el historial de inspecciones, los conductores y las asignaciones, la continuación de una inspección en curso y el diseño homologado con el website, con un menú propio para cada rol.

<img src="assets/teamCollaborationInsights/sprint4/prueba_webApp.png" alt="Vista Contributors del repositorio fleet-safe-web-application" width="800">

<img src="assets/teamCollaborationInsights/sprint4/prueba_webApp2.png" alt="Vista Commits del repositorio fleet-safe-web-application durante el último año" width="800">

**fleet-safe-website.** 

<img src="assets/teamCollaborationInsights/sprint4/prueba_website1.png" alt="Vista Contributors del repositorio fleet-safe-website" width="800">

<img src="assets/teamCollaborationInsights/sprint4/prueba_website2.png" alt="Vista Commits del repositorio fleet-safe-website durante el último año" width="800">

**fleet-safe-report.** En el Sprint 4 se registran la planificación, el tablero, las evidencias de ejecución y la documentación de los servicios, las entrevistas de validación, el video About-the-Product y las correcciones del informe. 
<img src="assets/teamCollaborationInsights/sprint4/prueba_report.png" alt="Vista Contributors del repositorio fleet-safe-report" width="800">

<img src="assets/teamCollaborationInsights/sprint4/prueba_report2.png" alt="Vista Commits del repositorio fleet-safe-report durante el último año" width="800">

<a id="53-validation-interviews"></a>
## 5.3. Validation Interviews.

Las entrevistas de validación se realizan cuando los segmentos objetivo pueden interactuar con el Landing Page y con la Web Application desplegados. En esta sección se presenta su diseño y el registro de las entrevistas realizadas sobre la primera versión de la Web Application.

<a id="531-diseno-de-entrevistas"></a>
### 5.3.1. Diseño de Entrevistas.

El diseño considera entrevistar a representantes de cada segmento objetivo, preferentemente de quienes participaron en las entrevistas de Needfinding (sección 2.2), para contrastar su situación actual con la experiencia que ofrece FleetSafe. Cada sesión se graba en video con la autorización del participante y comienza con la navegación libre del Landing Page, seguida de la ejecución de las tareas de su segmento en la Web Application, con una cuenta de demostración del rol que le corresponde. Los recorridos siguen los User Flow Diagrams de la sección 4.4.4, planteados desde los User Personas de la sección 2.3.1.

| Segmento | Escenario | Tareas que realiza el participante |
|:---|:---|:---|
| Empresas de transporte de carga | El administrador revisa el estado de su flota y su plan. | Encontrar en el Landing Page la llamada a la acción de su segmento. Comparar los planes y sus precios por vehículo. Consultar en el panel de inicio el estado de la flota. Revisar en Evaluation and Authorization qué vehículos están habilitados. |
| Supervisores o encargados de flota | La supervisora revisa si sus vehículos pueden operar. | Registrar una incidencia de un vehículo. Consultar el estado operativo de los vehículos. Registrar un vehículo y asignarlo a un conductor. Consultar los documentos de un vehículo y sus fechas de vencimiento. |
| Conductores de vehículos de carga | El conductor revisa su vehículo antes de salir. | Consultar el vehículo que tiene asignado. Realizar la inspección preoperacional y registrar una observación en un elemento observado o con falla. Reportar una incidencia. |

Al finalizar las tareas se formulan las siguientes preguntas:

| # | Pregunta |
|:---:|:---|
| 1 | ¿Qué fue lo primero que entendió que hace FleetSafe al ingresar al sitio? |
| 2 | ¿En qué momento dudó sobre qué hacer a continuación? |
| 3 | ¿Qué información esperaba encontrar y no encontró? |
| 4 | ¿Cómo compara esta forma de trabajo con la que utiliza hoy? |
| 5 | ¿Qué cambiaría para utilizarlo durante su jornada? |
| 6 | ¿Lo recomendaría a otra persona de su rubro? ¿Por qué? |

<a id="532-registro-de-entrevistas"></a>
### 5.3.2. Registro de Entrevistas.

La entrevista la realizó Alejandro Espino Flores el 2026-11-14 a las 18:14 h, con una duración de 6 minutos con 48 segundos. Se entrevistó a un representante del segmento de supervisores o encargados de flota, que recorrió el Landing Page y los módulos de Gestión de incidencias, Evaluación y autorización, Gestión de flota y Documentación vehicular de la Web Application, con la cuenta de demostración de supervisora de flota. La sesión se grabó en video. Los segmentos de empresas de transporte de carga y de conductores de vehículos de carga no cuentan todavía con una entrevista de validación.

**Segmento Objetivo 2: Supervisores o encargados de flota**

| # | Nombres y Apellidos | Edad | Distrito | Screenshot | Stream |
|:---:|:---|:---:|:---|:---:|:---|
| 1 | Oscar Taza Cordero | 28 años | Chaclacayo | <img src="assets/sprint3/validation/entrevista-oscar-taza.jpg" alt="Captura de la entrevista de validación con Oscar Taza Cordero" width="100"> | https://upcedupe-my.sharepoint.com/personal/u202122129_upc_edu_pe/_layouts/15/stream.aspx?id=%2Fpersonal%2Fu202122129%5Fupc%5Fedu%5Fpe%2FDocuments%2Fupc%2Dpre%2D202620%2D1asi0729%2D16692%2Dbitmeisters%2Dvalidation%2Dsprint%2D3%2Dentrevista%2Doscar%2Emp4&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E79ac509b%2D19ab%2D4e16%2D8691%2Db3b367e1c982 |

*Resumen de entrevista 1:*

Oscar Taza Cordero, encargado de la gestión de las flotas de su empresa, representa al segmento de supervisores o encargados de flota. Hoy lleva el control de su flota en un cuaderno, con papel y lápiz.

Al abrir el Landing Page, la página se mostró en inglés y pidió cambiarla a español antes de continuar. Entendió que FleetSafe sirve para gestionar vehículos y flotas y lo asoció con reportes de accidentes, sin mencionar la inspección preoperacional, que es la función principal. En Gestión de incidencias identificó que una incidencia es un reporte sobre un vehículo que no puede operar con normalidad, registró un choque como incidencia crítica sin ayuda y calificó el proceso como "nada complicado".

En Gestión de flota interpretó el resumen de flotas como "algo visual" y esperaba poder entrar a la flota desde él. Registró un vehículo sin problemas y propuso agregar un botón para regresar al panel de Gestión de flota desde la lista de vehículos. En Documentación vehicular relacionó los documentos con un registro de incidentes y no identificó que la sección controla el vencimiento de documentos como el SOAT o la revisión técnica. Consideró la aplicación "muy fácil" de usar porque los formularios no son extensos, y la recomendaría a un dueño de flota que necesite una gestión rápida.

**Conclusiones de las entrevistas de validación**

El participante pudo completar sin ayuda las tareas de registrar una incidencia y un vehículo, y valoró la aplicación como fácil de usar por la extensión de sus formularios. Las dudas se concentraron en cómo se presenta el producto y en la navegación entre pantallas.

Las oportunidades de mejora que se desprenden de la entrevista son:

- Mostrar el Landing Page en el idioma del navegador cuando sea español.
- Presentar la inspección preoperacional como la función principal desde el primer contacto.
- Usar el mismo nombre para el estado de un vehículo en todas las pantallas.
- Permitir entrar a una flota desde el resumen de flotas y regresar al panel de Gestión de flota desde la lista de vehículos.
- Explicar que Documentación vehicular controla el vencimiento de los documentos y mostrar sus tipos en el idioma de la interfaz.

La facilidad de uso de los formularios es lo que el participante más valoró. Estos hallazgos se evalúan con las heurísticas de la sección 5.3.3. Los segmentos de empresas de transporte de carga y de conductores de vehículos de carga no cuentan todavía con una entrevista de validación.

<a id="533-evaluaciones-segun-heuristicas"></a>
### 5.3.3. Evaluaciones según heurísticas.

La evaluación aplica el formato de evaluación heurística del proyecto a lo observado en la sesión con Oscar Taza Cordero (5.3.2). La severidad sigue la escala de 1 (problema superficial) a 4 (impide continuar usando la herramienta).

| # | Problema | Escala de severidad | Heurística/Principio violada(o) |
|:---:|:---|:---:|:---|
| 1 | El Landing Page se muestra en inglés a un usuario cuyo navegador está en español | 2 | Inclusive Design: Ofrecer una experiencia comparable |
| 2 | En la primera lectura del Landing Page, el entrevistado asoció el producto con reportes de accidentes y no con la inspección preoperacional | 1 | Information Architecture: Is it findable? |
| 3 | El estado del vehículo se llama "Habilitado" en la lista de vehículos y "No habilitado" en Evaluación y autorización para el mismo vehículo | 3 | Usability: Consistencia y estándares |
| 4 | El resumen de flotas parece una tabla navegable, pero no permite entrar a la flota | 2 | Usability: Consistencia y estándares |
| 5 | No hay un botón para regresar al panel de Gestión de flota desde la lista de vehículos | 2 | Usability: Control y libertad del usuario |
| 6 | El propósito de Documentación vehicular no se entiende y el tipo de documento aparece en inglés en la interfaz en español | 2 | Usability: Coincidencia entre el sistema y el mundo real |

**Problema 1: El Landing Page se muestra en inglés a un usuario cuyo navegador está en español.**
Severidad: 2. Heurística violada: Inclusive Design: Ofrecer una experiencia comparable.
Problema: al abrir el Landing Page, el entrevistado pidió cambiarlo a español antes de leerlo. El inglés es el idioma por defecto del producto, pero un usuario de los segmentos objetivo, que en su mayoría habla español, no ve su idioma en el primer contacto.

<img src="assets/sprint3/validation/problema-landing-ingles.jpg" alt="Landing Page mostrado en inglés al inicio de la sesión" width="600">

Recomendación: usar el idioma del navegador cuando sea español y mantener el inglés como idioma por defecto para el resto; recordar la elección del usuario entre visitas.

**Problema 2: En la primera lectura, el entrevistado asoció el producto con reportes de accidentes y no con la inspección preoperacional.**
Severidad: 1. Heurística violada: Information Architecture: Is it findable?
Problema: la sección principal menciona que se inspecciona y se detectan riesgos, y la sección de funciones explica "Inspecciona desde el dispositivo", pero el entrevistado respondió antes de llegar a ella y describió FleetSafe como una herramienta de reportes de accidentes. La inspección preoperacional, que es el centro de la propuesta, no fue lo primero que percibió.

<img src="assets/sprint3/validation/problema-mensaje-landing.jpg" alt="Sección principal del Landing Page" width="600">

Recomendación: usar el término "inspección preoperacional" en el subtítulo de la sección principal y mostrar en la ilustración el paso del conductor que inspecciona desde su teléfono.

**Problema 3: El estado del vehículo se llama "Habilitado" en la lista de vehículos y "No habilitado" en Evaluación y autorización.**
Severidad: 3. Heurística violada: Usability: Consistencia y estándares.
Problema: durante la sesión, el resumen de flotas indicaba "2 Habilitado" y la lista de vehículos mostraba ABC-123 como "Habilitado" (vehículo activo en el registro), mientras Evaluación y autorización lo mostraba como "No habilitado" para operar. La misma palabra describe dos conceptos distintos, y un supervisor puede tomar la decisión equivocada.

<img src="assets/sprint3/validation/problema-regresar-flota.jpg" alt="Lista de vehículos con todos los vehículos en estado Habilitado" width="600">

Recomendación: llamar "Activo" o "Inactivo" al estado de registro del vehículo y reservar "Habilitado", "Observado" y "No habilitado" para el estado operativo.

**Problema 4: El resumen de flotas parece una tabla navegable, pero no permite entrar a la flota.**
Severidad: 2. Heurística violada: Usability: Consistencia y estándares.
Problema: el entrevistado intentó entrar a "Flota Lima" desde el resumen y concluyó que era "algo visual, no más".

<img src="assets/sprint3/validation/problema-resumen-flotas.jpg" alt="Resumen de flotas en Gestión de flota" width="600">

Recomendación: hacer que cada fila del resumen lleve al detalle de la flota y sus vehículos.

**Problema 5: No hay un botón para regresar al panel de Gestión de flota desde la lista de vehículos.**
Severidad: 2. Heurística violada: Usability: Control y libertad del usuario.
Problema: para volver al panel, el entrevistado tuvo que buscar la opción Gestión de flota en el menú lateral. Fue la mejora que propuso de forma explícita.

<img src="assets/sprint3/validation/problema-regresar-flota.jpg" alt="Lista de vehículos sin botón para regresar" width="600">

Recomendación: agregar un enlace de regreso o una ruta de navegación (Gestión de flota › Vehículos) en las vistas internas del módulo.

**Problema 6: El propósito de Documentación vehicular no se entiende y el tipo de documento aparece en inglés.**
Severidad: 2. Heurística violada: Usability: Coincidencia entre el sistema y el mundo real.
Problema: el entrevistado relacionó la sección con un registro de incidentes. Además, con la interfaz en español, el tipo de documento aparece como "Technical inspection (CITV)".

<img src="assets/sprint3/validation/problema-documentacion.jpg" alt="Documentación vehicular con el tipo de documento en inglés" width="600">

Recomendación: explicar en el subtítulo que la sección avisa qué documentos (SOAT, revisión técnica, tarjeta de propiedad) vencen en los próximos días, y traducir el tipo de documento con las claves de i18n.

**Lo que funcionó:** el registro de incidencias se completó sin ayuda y el entrevistado lo calificó como sencillo; también consideró breves los formularios de registro de vehículos.


<a id="54-video-about-the-product"></a>
## 5.4. Video About-the-Product.

El video About-the-Product presenta FleetSafe a los visitantes del Landing Page: el problema que resuelve, a quién está dirigido y sus funcionalidades principales. Tiene una duración de [Completar: mm:ss], se publica en Microsoft Stream y en YouTube y se incrusta en el Landing Page [Completar: confirmar que está incrustado]. Se produjo en el Sprint 4 sobre la presentación del producto, con las vistas de la Web Application en funcionamiento.

| Video | Nombre del archivo | Duración | YouTube | Stream |
|:---|:---|:---:|:---|:---|
| About-the-Product | upc-pre-202620-1asi0729-16692-bitmeisters-about-the-product-sprint-4 | 06:57 | https://www.youtube.com/watch?v=b9TY4c08-bY | https://upcedupe-my.sharepoint.com/:v:/g/personal/u20211c201_upc_edu_pe/IQDcmxMdo6h_T5FvJifn3K0fAWdPxmb45OQFyC1Q9yuMvfc?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=aJeqkS |

<img src="assets/sprint4-execution-evidence/about-the-product.png" alt="Captura del video About-the-Product de FleetSafe" width="600">

El video recorre la presentación del producto y cada integrante narra una sección:

| Inicio | Fin | Sección | Presenta |
|:---:|:---:|:---|:---|
| 00:00 | 01:19 | Inicio de sesión y rol de administrador: asignar conductores a vehículos, crear flotas y definir sus estados operativos | [Completar] |
| 01:19 | 04:46 | Gestión de flota con el supervisor, inspección preoperacional del conductor (checklist, resultado y versión móvil), estado de los vehículos e incidencias registradas | [Completar] |
| 04:46 | 05:51 | Incidencias: detalle, acciones correctivas con evidencia y programación de reparaciones | [Completar] |
| 05:51 | 06:40 | Documentación vehicular: documentos vigentes, por vencer y vencidos, como el SOAT y la revisión técnica | [Completar] |
| 06:40 | 06:55 | Cierre e invitación a conocer el Landing Page y la Web Application | [Completar] |
<hr>

---

[← Capítulo IV](40-chapter-4-product-design.md) · [Contenido](../README.md#contenido) · [Conclusiones →](90-conclusions.md)
