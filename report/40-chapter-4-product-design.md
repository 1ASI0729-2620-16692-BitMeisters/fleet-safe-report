[← Capítulo III](30-chapter-3-requirements-specification.md) · [Contenido](../README.md#contenido) · [Capítulo V →](50-chapter-5-product-implementation-validation-and-deployment.md)

<a id="capitulo-iv-product-design"></a>
# Capítulo IV: Product Design

<a id="41-style-guidelines"></a>
## 4.1. Style Guidelines.

<a id="411-general-style-guidelines"></a>
### 4.1.1. General Style Guidelines.

En esta sección, el equipo establece las bases visuales y comunicativas de FleetSafe con el fin de contar con un repositorio central y organizado de uso común para todos los integrantes. Esto permite mantener una presentación consistente y enfocada en los tres productos que conforman la solución: la Landing Page, la Web Application y el Backend RESTful API.

Las decisiones que se presentan a continuación se derivan de tres fuentes: el **Ubiquitous Language** definido en la sección 2.5, los **segmentos objetivo** descritos en la sección 1.3 y las **estrategias competitivas** planteadas en la sección 2.1.2. En particular, la Estrategia 5 —localización y acompañamiento local— determina que toda la terminología de la interfaz debe emplear el español latinoamericano y los términos del dominio definidos por el equipo.

---

#### Branding

FleetSafe es una plataforma de seguridad y control preventivo vehicular. Su identidad visual debe comunicar **confiabilidad, control y prevención**, y no velocidad, modernidad o innovación tecnológica por sí mismas. El usuario de FleetSafe —un supervisor de flota o un conductor de vehículo de carga— debe percibir que la plataforma es una herramienta de trabajo seria, no un producto experimental.

<p align="center">
  <img src="assets/brand/logo-fleetsafe-negro.png" alt="Logotipo de FleetSafe" width="420">
</p>

| Elemento | Definición |
|:---|:---|
| **Nombre del producto** | FleetSafe |
| **Startup** | BitMeisters |
| **Concepto de marca** | La unión de los conceptos *fleet* (flota) y *safe* (seguro) sintetiza la propuesta de valor: una flota que opera de forma segura porque su condición ha sido verificada antes de operar. |
| **Logotipo** | Compuesto por el isotipo —una marca de verificación integrada a la silueta de un vehículo de carga— y el logotipo tipográfico "FleetSafe" en una sola palabra, con la "F" y la "S" en mayúscula. La palabra "Fleet" se escribe en azul `#13315C` y "Safe" en verde `#2A9D8F`, colores correspondientes al diseño actual del logotipo. La identidad cromática de las interfaces se define mediante la paleta de la sección 4.1.1. Se emplea la familia tipográfica Inter en peso Bold. |
| **Isotipo** | La marca de verificación, ubicada en la caja de carga del vehículo, representa el resultado de la inspección preoperacional: el vehículo ha sido verificado. El color verde del isotipo pertenece al diseño gráfico del logotipo y es independiente del color semántico utilizado para identificar el estado *habilitado* dentro de la aplicación. |
| **Versión monocromática** | El logotipo cuenta con versiones de un solo color para su uso sobre fondos de color pleno o fotografías. La versión oscura utiliza el azul del diseño gráfico actual (`#13315C`) y la versión clara utiliza blanco para fondos oscuros; en ambas, la marca de verificación se muestra como vacío en la caja de carga. |
| **Área de resguardo** | El logotipo debe mantener un margen libre equivalente a la altura de la letra "F" en todos sus lados. |
| **Tamaño mínimo** | 24 px de alto en interfaces digitales. |
| **Usos incorrectos** | No se debe deformar, rotar, aplicar sombras, degradados ni contornos al logotipo. No se debe alterar la relación entre el isotipo y el logotipo tipográfico. |

Los archivos se encuentran en `report/assets/brand/`. Se recomienda el formato SVG en las interfaces digitales por conservar la nitidez a cualquier tamaño, y el PNG con fondo transparente para documentos.

| Versión | Vista previa | Uso | Archivo |
|:---|:---:|:---|:---|
| Logotipo a color | <img src="assets/brand/fleetsafe-logo.png" alt="Logotipo a color" width="160"> | Versión principal, sobre fondo claro | [`svg`](assets/brand/fleetsafe-logo.svg) · [`png`](assets/brand/fleetsafe-logo.png) |
| Isotipo a color | <img src="assets/brand/fleetsafe-isotype.png" alt="Isotipo a color" width="56"> | Espacios cuadrados: ícono de la pestaña, avatar, aplicación | [`svg`](assets/brand/fleetsafe-isotype.svg) · [`png`](assets/brand/fleetsafe-isotype.png) |
| Logotipo monocromático | <img src="assets/brand/fleetsafe-logo-mono.png" alt="Logotipo monocromático" width="160"> | Un solo color (azul `#13315C` del diseño gráfico actual), sobre fondos claros | [`png`](assets/brand/fleetsafe-logo-mono.png) |
| Logotipo en blanco | <span style="display:inline-block;background:#142A27;padding:10px"><img src="assets/brand/fleetsafe-logo-white.png" alt="Logotipo en blanco" width="160"></span> | Sobre fondos oscuros o fotografías oscuras | [`png`](assets/brand/fleetsafe-logo-white.png) |
| Isotipo monocromático | <img src="assets/brand/fleetsafe-isotype-mono.png" alt="Isotipo monocromático" width="56"> | Mismo uso que el logotipo monocromático, en espacios cuadrados | [`png`](assets/brand/fleetsafe-isotype-mono.png) |
| Isotipo en blanco | <span style="display:inline-block;background:#142A27;padding:10px"><img src="assets/brand/fleetsafe-isotype-white.png" alt="Isotipo en blanco" width="56"></span> | Mismo uso que el logotipo en blanco, en espacios cuadrados | [`png`](assets/brand/fleetsafe-isotype-white.png) |

---

#### Tono de comunicación y lenguaje

El tono de FleetSafe se define a partir de la naturaleza del dominio: se trata de una herramienta de control preventivo cuyas decisiones afectan la seguridad de las personas y la continuidad operativa de una empresa. Esto determina un tono **serio, formal y respetuoso**, pero **no distante ni burocrático**.

| Dimensión | Posición adoptada | Sustento |
|:---|:---|:---|
| Divertido / **Serio** | Serio | La plataforma interviene en decisiones sobre seguridad vehicular. Un tono liviano resultaría inapropiado. |
| **Formal** / Casual | Formal | El usuario principal es un supervisor de flota que reporta a una empresa y cuyas decisiones pueden ser auditadas. |
| **Respetuoso** / Irreverente | Respetuoso | El conductor es el usuario que ejecuta la inspección y no debe sentirse fiscalizado por el sistema. |
| Entusiasta / **Sereno** | Sereno | El sistema comunica estados y consecuencias; la exaltación genera desconfianza en un contexto de control. |

**Principios de redacción aplicados a la interfaz:**

- **Claridad sobre brevedad.** Los mensajes deben indicar qué ocurrió y qué debe hacer el usuario. Ejemplo: *"El vehículo no se encuentra habilitado para operar. Registre una acción correctiva o solicite una autorización de excepción."*
- **Terminología del dominio.** La interfaz emplea los términos del Ubiquitous Language (sección 2.5) y no sinónimos técnicos. Se dice *inspección preoperacional*, no *checklist*; se dice *habilitado*, no *activo*; se dice *incidencia*, no *ticket*.
- **Voz activa y segunda persona.** El sistema se dirige al usuario de forma directa: *"Registre el estado del elemento"*, no *"El estado del elemento debe ser registrado"*.
- **Neutralidad ante el error del usuario.** Los mensajes de error describen la causa y la corrección, sin calificar la acción: *"La placa ya se encuentra registrada"*, no *"Ingresó una placa inválida"*.
- **Sin lenguaje promocional dentro de la aplicación.** Los calificativos como *fácil*, *rápido* o *intuitivo* se reservan para la Landing Page y no se emplean en la Web Application.

**Idioma.** El español latinoamericano es el idioma principal de la solución. El inglés se mantiene como idioma secundario y como idioma de la nomenclatura técnica del modelo de dominio, conforme a lo establecido en la sección 2.5.

---

#### Tipografía

Se adopta **Inter** como familia tipográfica principal y **JetBrains Mono** como familia secundaria para datos técnicos.

| Aspecto | Definición |
|:---|:---|
| **Familia principal** | Inter |
| **Familia secundaria** | JetBrains Mono, para identificadores, placas vehiculares, códigos y valores numéricos |
| **Sustento de la elección** | Inter es una familia de código abierto, optimizada para interfaces digitales y con alta legibilidad en tamaños pequeños, lo que resulta determinante porque el conductor realiza la inspección desde el navegador de un teléfono móvil. JetBrains Mono se emplea donde la distinción entre caracteres similares —`0` y `O`, `1` y `l`— es crítica, como en placas vehiculares y códigos de elemento. |
| **Alternativas de respaldo** | `system-ui`, `-apple-system`, `Segoe UI`, `Roboto`, `sans-serif` |

**Escala tipográfica**

| Token | Tamaño | Altura de línea | Peso | Uso |
|:---|:---|:---|:---|:---|
| `display` | 40 px | 48 px | 700 | Título principal de la Landing Page |
| `heading-1` | 32 px | 40 px | 700 | Título de sección en la Landing Page |
| `heading-2` | 24 px | 32 px | 600 | Encabezado de módulo en la Web Application |
| `heading-3` | 20 px | 28 px | 600 | Encabezado de tarjeta o panel |
| `body-large` | 18 px | 28 px | 400 | Texto introductorio |
| `body` | 16 px | 24 px | 400 | Texto general de la interfaz |
| `body-small` | 14 px | 20 px | 400 | Texto secundario, descripciones de campo |
| `caption` | 12 px | 16 px | 500 | Etiquetas, metadatos, marcas de tiempo |
| `mono-data` | 16 px | 24 px | 500 | Placas, códigos e identificadores |

**Reglas de aplicación:**

- No se emplean más de tres niveles tipográficos en una misma vista.
- Los textos en mayúsculas se reservan para etiquetas cortas y nunca para párrafos completos.
- El peso `700` se reserva para títulos; el peso `600` para encabezados de componente.
- En la Web Application, el tamaño mínimo de texto es `14 px`, con excepción de las etiquetas `caption`.

---

#### Colores

La identidad cromática de FleetSafe se construye sobre una paleta de tonos naturales y contrastantes. El **verde petróleo oscuro** representa la identidad principal de la plataforma y comunica control y confiabilidad. El **naranja intenso** funciona como color de acento para destacar llamadas a la acción y elementos relevantes. Los tonos de **verde natural y verde lima** refuerzan la asociación con prevención, seguridad y habilitación vehicular.

La paleta se complementa con fondos cálidos y superficies claras que mantienen la legibilidad y reducen la dureza del contraste en las interfaces.

**Colores de marca**

| Token | Valor | Uso |
|:---|:---|:---|
| `color-primary-900` | `#142A27` | Verde petróleo oscuro; fondos principales, navegación y encabezados |
| `color-primary-700` | `#19302D` | Variación del verde petróleo para componentes y superficies oscuras |
| `color-accent-500` | `#DD471A` | Naranja de marca; llamadas a la acción, énfasis y elementos destacados |
| `color-secondary-700` | `#246143` | Verde natural; textos destacados, elementos secundarios e indicadores positivos |
| `color-secondary-100` | `#DCE8DF` | Verde claro; fondos de indicadores y elementos de confirmación |
| `color-highlight-100` | `#E2ECCD` | Verde lima pálido; detalles de confirmación y acentos suaves |

**Colores de fondo y superficie**

| Token | Valor | Uso |
|:---|:---|:---|
| `color-background-warm` | `#F4F2EC` | Fondo cálido principal de la Landing Page |
| `color-background-soft` | `#E8EBE3` | Fondo de secciones y bloques de contenido |
| `color-surface` | `#F9FBF7` | Tarjetas, paneles y superficies de la Web Application |
| `color-border` | `#D7DCD3` | Bordes, divisores y separadores |

**Colores de estado del vehículo**

Los estados funcionales mantienen una codificación semántica diferenciada de los colores de marca. Esta distinción permite reconocer rápidamente la condición operativa de cada vehículo.

| Estado | Token | Valor | Uso |
|:---|:---|:---|:---|
| **Habilitado** | `color-status-enabled` | `#2A9D8F` | Indicador de vehículo habilitado para operar |
| **Observado** | `color-status-observed` | `#E9C46A` | Indicador de vehículo que requiere atención o seguimiento |
| **No habilitado** | `color-status-not-enabled` | `#E76F51` | Indicador de vehículo que no puede operar |

**Colores de resultado de inspección**

| Resultado | Token | Valor | Uso |
|:---|:---|:---|:---|
| Conforme (`OK`) | `color-result-ok` | `#2A9D8F` | Resultado satisfactorio |
| Observado (`OBSERVED`) | `color-result-observed` | `#E9C46A` | Resultado que requiere seguimiento |
| No conforme (`FAIL`) | `color-result-fail` | `#E76F51` | Resultado crítico |
| No aplica (`N/A`) | `color-result-na` | `#8D99AE` | Elemento no aplicable |

**Colores neutros y semánticos**

| Token | Valor | Uso |
|:---|:---|:---|
| `color-neutral-900` | `#142A27` | Texto principal sobre fondos claros |
| `color-neutral-700` | `#4A5B56` | Texto secundario y descripciones |
| `color-neutral-400` | `#97A199` | Texto deshabilitado y elementos de baja jerarquía |
| `color-neutral-200` | `#D7DCD3` | Bordes y separadores |
| `color-info` | `#3A86FF` | Mensajes informativos puntuales |
| `color-success` | `#246143` | Confirmación de operaciones exitosas |
| `color-warning` | `#E9C46A` | Advertencias que no impiden continuar |
| `color-error` | `#E76F51` | Errores que impiden completar una operación |

**Reglas de aplicación:**

- El verde petróleo oscuro y el naranja constituyen los colores principales de identidad visual de FleetSafe.
- El naranja se reserva principalmente para llamadas a la acción y elementos que requieren atención; no debe sustituir los colores semánticos de los estados.
- Los verdes naturales y claros se emplean para comunicar confirmación y condiciones favorables.
- Los fondos cálidos y las superficies claras deben conservar suficiente contraste con los textos y elementos interactivos.
- Los colores de estado del vehículo (`enabled`, `observed`, `not-enabled`) se aplican de forma consistente en listados, tarjetas, detalles e historial.
- El color nunca es el único portador de significado. Todo indicador de estado debe acompañarse de texto o de un ícono.
- Los colores de marca y los colores semánticos pueden coexistir, pero no deben intercambiar sus funciones.

---

#### Espaciado

Se adopta una **escala base de 4 px**, que permite mantener ritmo vertical consistente y facilita la adaptación a distintas densidades de pantalla.

| Token | Valor | Uso típico |
|:---|:---|:---|
| `space-1` | 4 px | Separación entre ícono y etiqueta |
| `space-2` | 8 px | Separación interna de un componente |
| `space-3` | 12 px | Separación entre campos de un formulario |
| `space-4` | 16 px | Padding interno de tarjetas |
| `space-5` | 24 px | Separación entre bloques de una vista |
| `space-6` | 32 px | Separación entre secciones |
| `space-7` | 48 px | Separación entre secciones de la Landing Page |
| `space-8` | 64 px | Margen superior e inferior de bloques de la Landing Page |

**Reglas de aplicación:**

- El espaciado entre secciones siempre es mayor que el espaciado entre componentes de una misma sección.
- Las tarjetas emplean `space-4` como padding interno y `space-5` como separación entre ellas.
- En la Web Application, la densidad de espaciado es mayor que en la Landing Page, porque el usuario debe poder revisar varios elementos sin desplazarse.

---

#### Radios, bordes y elevación

| Token | Valor | Uso |
|:---|:---|:---|
| `radius-sm` | 4 px | Campos de formulario, etiquetas |
| `radius-md` | 8 px | Botones, tarjetas |
| `radius-lg` | 16 px | Paneles y modales |
| `border-width` | 1 px | Bordes de campos y separadores |
| `shadow-sm` | `0 1px 2px rgba(0,0,0,0.06)` | Tarjetas en reposo |
| `shadow-md` | `0 4px 8px rgba(0,0,0,0.08)` | Tarjetas en hover, menús desplegables |
| `shadow-lg` | `0 8px 24px rgba(0,0,0,0.12)` | Modales y paneles flotantes |

---

#### Iconografía

| Aspecto | Definición |
|:---|:---|
| **Set seleccionado** | Lucide Icons |
| **Sustento** | Es un set de código abierto, con trazo uniforme, que mantiene coherencia visual con la familia Inter y no requiere licencia. |
| **Tamaños** | 16 px (en línea con texto), 20 px (en botones), 24 px (en encabezados) |
| **Grosor de trazo** | 1.5 px, constante en todos los tamaños |
| **Regla** | Los íconos acompañan al texto y no lo reemplazan. Ningún ícono debe ser el único medio para identificar una acción. |

---

#### Accesibilidad

Las decisiones anteriores se complementan con los siguientes criterios mínimos, considerando que la inspección se realiza frecuentemente desde el navegador de un teléfono móvil, en exteriores y bajo luz solar directa.

| Criterio | Definición |
|:---|:---|
| **Contraste** | Todo texto debe alcanzar una relación de contraste mínima de 4.5:1 sobre su fondo, conforme al nivel AA de WCAG 2.1. |
| **Área táctil** | Los elementos interactivos deben tener un área mínima de 44 × 44 px, para su uso con guantes o con una sola mano. |
| **Foco visible** | Todo elemento interactivo debe presentar un indicador de foco perceptible para la navegación por teclado. |
| **Independencia del color** | Ningún estado se comunica exclusivamente mediante color, según lo establecido en la sección de colores. |
| **Tamaño de texto** | El tamaño mínimo de texto en la Web Application es de 14 px, con excepción de las etiquetas `caption`. |
| **Movimiento** | Las animaciones son breves y no interfieren con la ejecución de una tarea. |

---

#### Repositorio de assets

Los recursos visuales del proyecto se organizan de la siguiente manera dentro del repositorio, en coherencia con la estructura de archivos presentada al inicio de este informe:

| Ruta | Contenido |
|:---|:---|
| `report/assets/UPC.png` | Logotipo institucional, empleado en la portada del informe |
| `report/assets/team-members/` | Fotografías de los integrantes del equipo |
| `report/assets/bigPictureEventStorming/` | Imágenes del Big Picture EventStorming (sección 2.4) |
| `report/assets/designLevelEventStorming/` | Imágenes del Design-level Event Storming (sección 4.6.1) |
| `report/assets/logos/` | Logotipos de FleetSafe y de los competidores analizados en la sección 2.1 |
| `report/assets/brand/` | Logotipo e isotipo de FleetSafe |
| `report/assets/webapp/` | Wireframes y mock-ups de la Web Application (sección 4.4) |
| `report/assets/database-design/` | Diagramas de base de datos de la sección 4.8, generados desde `report/assets/diagrams/database/` |

---


<a id="412-web-style-guidelines"></a>
### 4.1.2. Web Style Guidelines.

Esta sección define los estándares visuales y de interacción aplicables a las interfaces web responsive de FleetSafe: la Landing Page y la Web Application. Los lineamientos aquí establecidos complementan los General Style Guidelines de la sección 4.1.1 y se aplican de forma diferenciada según el producto, en coherencia con la distinción entre ambos establecida en la sección 1.1.1.

---

#### Principios de diseño responsive

La solución se ejecuta íntegramente en el navegador, sin requerir instalación ni hardware, conforme a la Estrategia 3 planteada en la sección 2.1.2. Esto determina que la interfaz debe adaptarse correctamente a los siguientes contextos de uso:

| Contexto | Producto | Dispositivo típico | Condición de uso |
|:---|:---|:---|:---|
| Presentación | Landing Page | Computadora de escritorio, laptop, tablet | El visitante evalúa la propuesta de valor en un entorno controlado. |
| Supervisión | Web Application | Computadora de escritorio, laptop | El supervisor revisa estados, gestiona incidencias y consulta historial. |
| Inspección | Web Application | Teléfono móvil | El conductor realiza la inspección junto al vehículo, frecuentemente en exteriores y bajo luz solar directa. |

El tercer contexto es el más restrictivo y es el que condiciona las decisiones de esta sección: la inspección preoperacional debe poder completarse desde el navegador de un teléfono móvil, con una sola mano y en condiciones de luz adversas.

---

#### Breakpoints

Se adopta un enfoque **mobile-first** para la Web Application y un enfoque **desktop-first** para la Landing Page, dado que los contextos de uso de cada producto son distintos.

| Token | Rango | Aplicación |
|:---|:---|:---|
| `bp-mobile` | 320 px – 639 px | Web Application: inspección preoperacional |
| `bp-tablet` | 640 px – 1023 px | Web Application: supervisión en tablet |
| `bp-desktop` | 1024 px – 1439 px | Landing Page y Web Application: supervisión |
| `bp-wide` | 1440 px en adelante | Landing Page: presentación |

---

#### Grilla y layout

| Aspecto | Landing Page | Web Application |
|:---|:---|:---|
| **Columnas** | 12 columnas | 12 columnas |
| **Ancho máximo de contenido** | 1200 px | 1440 px |
| **Gutter** | `space-5` (24 px) | `space-4` (16 px) |
| **Margen lateral** | `space-7` (48 px) en desktop, `space-4` en móvil | `space-4` en todas las resoluciones |
| **Estructura** | Secciones apiladas verticalmente, cada una de ancho completo | Barra lateral de navegación fija más área de contenido |

**Estructura de la Web Application**

En resoluciones de escritorio, la Web Application emplea una barra lateral de navegación fija de 240 px y un área de contenido que ocupa el resto del ancho. En resoluciones móviles, la barra lateral se reemplaza por un menú colapsable, y el área de contenido ocupa el ancho completo, dado que el conductor debe concentrarse en la inspección y no en la navegación.

---

#### Componentes de interfaz

Los componentes que se describen a continuación se emplean de forma consistente en toda la Web Application, en correspondencia con las funcionalidades definidas en las User Stories de la sección 3.1.

**Botones**

| Variante | Uso | Ejemplo de aplicación |
|:---|:---|:---|
| `primary` | Acción principal de una vista | Finalizar inspección (US21) |
| `secondary` | Acción alternativa | Cancelar, volver |
| `danger` | Acción destructiva o de bloqueo | Marcar vehículo como no habilitado |
| `ghost` | Acción terciaria o dentro de una tabla | Consultar detalle (US14) |

**Campos de formulario**

| Aspecto | Definición |
|:---|:---|
| **Altura** | 44 px en móvil, 40 px en escritorio |
| **Borde** | `1 px solid color-neutral-200`, con `radius-sm` |
| **Estado de foco** | Borde `color-primary-500` con anillo de foco perceptible |
| **Estado de error** | Borde `color-error` acompañado de mensaje de texto descriptivo |
| **Validación** | Se ejecuta al perder el foco y al enviar el formulario, nunca mientras el usuario escribe |
| **Etiquetas** | Siempre visibles sobre el campo, nunca como *placeholder* únicamente |

**Indicadores de estado del vehículo**

El estado del vehículo es la información más relevante de la interfaz, porque responde a la pregunta principal de FleetSafe: *¿este vehículo cumple las condiciones necesarias para operar?* Por ello, todo indicador de estado debe presentarse como una etiqueta que combine color, ícono y texto.

| Estado | Presentación |
|:---|:---|
| **Habilitado** | Fondo `color-status-enabled` al 10 %, texto e ícono en `color-status-enabled`, etiqueta "Habilitado" |
| **Observado** | Fondo `color-status-observed` al 10 %, texto e ícono en `color-status-observed`, etiqueta "Observado" |
| **No habilitado** | Fondo `color-status-not-enabled` al 10 %, texto e ícono en `color-status-not-enabled`, etiqueta "No habilitado" |

**Tarjetas de elemento de inspección**

Cada elemento del catálogo de inspección se presenta al conductor como una tarjeta que contiene el nombre del elemento, su categoría y tres opciones de resultado: Conforme, Observado y No conforme. Cuando el conductor selecciona Observado o No conforme, la tarjeta se expande y solicita la observación y, si corresponde, la evidencia fotográfica, conforme a los criterios de aceptación de US18, US19 y US20.

**Tablas de datos**

Las vistas de supervisión —listado de vehículos, incidencias e historial— emplean tablas con las siguientes características:

- Encabezado fijo al desplazarse verticalmente.
- Filtros por estado y por vehículo, conforme a US13, US25 y US28.
- Paginación cuando el número de filas supera las 20.
- En resoluciones móviles, la tabla se transforma en una lista de tarjetas apiladas.

---

#### Estados de la interfaz

Toda vista que consulte datos debe contemplar los siguientes estados, con el fin de evitar que el usuario interprete una ausencia de información como un error del sistema.

| Estado | Presentación | Ejemplo |
|:---|:---|:---|
| **Carga** | Indicador de progreso o esqueleto de la estructura | Consulta del listado de vehículos (US13) |
| **Vacío** | Mensaje descriptivo que indica la ausencia de datos y, cuando corresponde, la acción para generarlos | "El vehículo no tiene inspecciones registradas" (US14) |
| **Error** | Mensaje que describe la causa y ofrece una acción de recuperación | Fallo al cargar el listado de incidencias (US28) |
| **Éxito** | Confirmación breve de la operación realizada | "Inspección finalizada. El vehículo ha sido evaluado." (US21) |

---

#### Interacción y retroalimentación

| Aspecto | Definición |
|:---|:---|
| **Transiciones** | Entre 150 ms y 250 ms, con curva de aceleración suave |
| **Confirmación de acciones destructivas** | Toda acción irreversible requiere confirmación explícita del usuario |
| **Mensajes de validación** | Se presentan junto al campo que originó el error, no en un bloque global |
| **Notificaciones** | Se emplean únicamente para informar el resultado de una operación, nunca para promociones ni mensajes ajenos a la tarea |
| **Autoguardado** | La inspección en progreso se conserva localmente para evitar pérdida de información ante una interrupción de conectividad |

El último aspecto es determinante para el conductor: una inspección puede realizarse en una zona con conectividad limitada, y la pérdida de los resultados registrados obligaría a repetir el proceso completo.

---

#### Formato de datos

| Tipo de dato | Formato | Ejemplo |
|:---|:---|:---|
| Fecha | `DD/MM/AAAA` | 11/09/2026 |
| Fecha y hora | `DD/MM/AAAA HH:mm` | 11/09/2026 14:30 |
| Placa vehicular | Mayúsculas, sin separadores, en `mono-data` | ABC123 |
| Identificador | UUID truncado en vistas de listado | a3f2…9c1b |
| Estado | Etiqueta con color, ícono y texto | Habilitado |

El formato de fecha `DD/MM/AAAA` se adopta por corresponder a la convención empleada en el Perú y en el resto de la región, conforme a la Estrategia 5 de la sección 2.1.2.

---

#### Accesibilidad en la web

Además de los criterios establecidos en la sección 4.1.1, se aplican las siguientes consideraciones específicas de la interfaz web.

| Criterio | Definición |
|:---|:---|
| **Navegación por teclado** | Toda funcionalidad debe ser accesible mediante teclado, sin excepción |
| **Orden de tabulación** | Debe seguir el orden lógico de lectura de la interfaz |
| **Estructura semántica** | Uso correcto de `header`, `nav`, `main`, `section`, `article` y `footer` |
| **Etiquetas ARIA** | Se emplean cuando el elemento nativo no comunica adecuadamente su propósito |
| **Textos alternativos** | Toda imagen informativa debe incluir texto alternativo |
| **Zoom** | La interfaz debe permanecer funcional con un zoom del 200 % |

---

#### Convenciones de implementación

| Aspecto | Definición |
|:---|:---|
| **Unidades** | `rem` para tipografía y espaciado, `px` para bordes y radios |
| **Metodología CSS** | BEM (Block, Element, Modifier) para la nomenclatura de clases |
| **Tokens** | Los valores definidos en la sección 4.1.1 se implementan como variables CSS |
| **Nomenclatura de componentes** | PascalCase para componentes, kebab-case para archivos |
| **Framework** | Angular, conforme a lo establecido en la sección 4.6.3 |
| **Responsive** | Media queries basadas en los breakpoints definidos en esta sección |

---


<a id="42-information-architecture"></a>
## 4.2. Information Architecture.

La arquitectura de información de FleetSafe define cómo se organiza, etiqueta, estructura y navega el contenido de la Landing Page y de la Web Application, con el fin de que los usuarios de los tres segmentos objetivo —empresas de transporte de carga, supervisores de flota y conductores— encuentren la información y ejecuten las tareas que les corresponden según su rol.

Las decisiones que se presentan en esta sección se derivan de las siguientes fuentes:

- Los **segmentos objetivo** definidos en la sección 1.3.
- Los **roles de la plataforma** establecidos en la sección 1.1.1: Administrador, Supervisor de flota y Conductor.
- Las **Epics y User Stories** definidas en la sección 3.1, que determinan las funcionalidades que cada rol debe poder ejecutar.
- El **Ubiquitous Language** definido en la sección 2.5, que establece la terminología que debe emplearse en las etiquetas de la interfaz.
- Las **Web Style Guidelines** establecidas en la sección 4.1.2, que condicionan la presentación de la información según el dispositivo.

**Estructura general de la solución**

FleetSafe está compuesta por tres productos, cada uno con una arquitectura de información diferenciada:

| Producto | Audiencia | Propósito | Enfoque de arquitectura |
|:---|:---|:---|:---|
| **Landing Page** | Visitantes externos | Presentar la propuesta de valor y captar contactos | Secuencial, orientado a la narrativa de presentación |
| **Web Application** | Usuarios autenticados | Ejecutar las funcionalidades según el rol | Jerárquico, orientado a tareas por rol |
| **Backend RESTful API** | Desarrolladores | Exponer la lógica de negocio | Recursos RESTful, orientado a endpoints |

Esta sección se concentra en los dos primeros productos, dado que el tercero se documenta en la sección 5.2.1.6.

---

<a id="421-organization-systems"></a>
### 4.2.1. Organization Systems.

Los sistemas de organización determinan cómo se estructura y presenta la información a los usuarios. Para FleetSafe se emplean distintos esquemas según el producto y el tipo de contenido, en coherencia con las tareas que cada rol debe ejecutar.

---

#### Esquemas de organización aplicados

Se emplean los siguientes esquemas, cada uno sustentado en la naturaleza del contenido que organiza y en la tarea que el usuario debe realizar sobre él.

| Esquema | Producto | Contenido al que se aplica | Sustento |
|:---|:---|:---|:---|
| **Jerárquico** | Web Application | Navegación principal por módulos según el rol del usuario | Cada rol accede únicamente a las funcionalidades que le corresponden, conforme a los roles definidos en la sección 1.1.1 y a las User Stories de la sección 3.1. |
| **Secuencial** | Web Application | Flujo de inspección preoperacional | La inspección es un proceso ordenado que debe completarse paso a paso: iniciar (US17), registrar elementos (US18), registrar observaciones (US19), adjuntar evidencia (US20) y finalizar (US21). |
| **Secuencial** | Landing Page | Narrativa de presentación | La Landing Page sigue el recorrido de un visitante que primero reconoce su problema, luego conoce la plataforma, comprende cómo funciona, identifica su rol y decide actuar: problema, plataforma, proceso, perfiles y llamada a la acción (US01 a US04). |
| **Por audiencia** | Landing Page | Sección de perfiles | Los perfiles se presentan diferenciados por rol —conductores, supervisores de flota y administradores— conforme a US03. |
| **Por tarea** | Web Application | Vistas de supervisión | El supervisor accede a las vistas en función de la tarea que debe ejecutar: registrar vehículo (US12), consultar estado (US25), gestionar incidencias (US28), consultar historial (US35). |
| **Por estado** | Web Application | Listado de vehículos | Los vehículos se agrupan por estado operativo —habilitado, observado, no habilitado— conforme a US25, dado que el estado es la información que determina la decisión del supervisor. |
| **Cronológico** | Web Application | Historial de inspecciones, incidencias y estados | El historial se presenta en orden cronológico descendente, conforme a US31, US35 y US37, porque el usuario necesita conocer primero lo más reciente. |
| **Alfabético** | Web Application | Catálogo de elementos de inspección | El catálogo se presenta en el orden definido por `display_order` y, en su defecto, alfabéticamente, para facilitar la localización de un elemento durante la inspección. |

---

#### Organización por rol

La Web Application organiza su contenido principal según el rol del usuario autenticado. Cada rol accede a un conjunto diferenciado de módulos, conforme a las User Stories definidas en la sección 3.1.

| Rol | Módulos accesibles | User Stories relacionadas |
|:---|:---|:---|
| **Administrador** | Usuarios y roles, configuración del catálogo de inspección, reglas de evaluación, suscripción de la empresa | US07, US08, US11, US48, US49 |
| **Supervisor de flota** | Vehículos y flota, inspecciones, evaluación y habilitación, incidencias, documentación vehicular, historial y reportes | US12–US16, US25, US26, US28–US37 |
| **Conductor** | Inspección preoperacional, incidencias propias, consulta de sus inspecciones | US17–US22, US27 |

Esta organización jerárquica por rol tiene dos consecuencias directas sobre la interfaz:

- El conductor accede únicamente al vehículo que tiene asignado, conforme a la Estrategia 4 planteada en la sección 2.1.2, que busca reducir al mínimo los pasos necesarios para completar una inspección.
- El supervisor no visualiza las funcionalidades administrativas, porque su tarea se concentra en el control preventivo y no en la configuración de la plataforma.

---

#### Organización del flujo de inspección

El flujo de inspección preoperacional constituye el núcleo del dominio de FleetSafe y se organiza de forma estrictamente secuencial, porque cada paso depende del anterior y el sistema no debe permitir que la inspección se finalice sin haber completado todos los elementos.

| Paso | Acción del conductor | User Story | Condición para avanzar |
|:---|:---|:---|:---|
| 1 | Iniciar la inspección del vehículo asignado | US17 | No debe existir otra inspección en progreso para el mismo vehículo |
| 2 | Registrar el estado de cada elemento del catálogo | US18 | Todos los elementos deben tener un resultado registrado |
| 3 | Registrar observaciones en los elementos no conformes | US19 | La observación no puede estar vacía |
| 4 | Adjuntar evidencia fotográfica cuando corresponda | US20 | El archivo debe tener un formato permitido |
| 5 | Finalizar la inspección | US21 | Todos los elementos deben estar completos |

Al finalizar el paso 5, el sistema inicia automáticamente la evaluación del vehículo, conforme a US23 y US24, y determina su condición operativa.

---

#### Organización del contenido de la Landing Page

La Landing Page organiza su contenido de forma secuencial, siguiendo el recorrido natural de un visitante que evalúa la propuesta de valor de FleetSafe.

| Sección | Contenido | User Story |
|:---|:---|:---|
| 1. Navegación | Logotipo, tres enlaces de anclaje («La plataforma», «Cómo funciona» y «Nuestro equipo») y el botón «Explorar demo» | US05 |
| 2. Hero | Titular, texto de apoyo, botón principal, enlace secundario, ilustración y tres ventajas | US01 |
| 3. Problema | Tres columnas: información dispersa, riesgos sin detectar y decisiones en espera | US01 |
| 4. Plataforma | Vista de ejemplo del panel de la flota y tres capacidades: inspeccionar, evaluar y dar seguimiento | US02 |
| 5. Proceso | Tres pasos secuenciales: inspecciona, evalúa y decide con información | US02 |
| 6. Perfiles | Conductores, supervisores de flota y administradores, con lo que hace cada uno en la plataforma | US03 |
| 7. Equipo | Integrantes de BitMeisters, con fotografía, nombre y carrera | — |
| 8. Preguntas frecuentes | Cuatro preguntas desplegables | — |
| 9. Llamada a la acción | Mensaje de cierre y botón «Conoce FleetSafe» | US04 |
| 10. Pie de página | Logotipo, enlaces de anclaje y aviso de derechos reservados | US06 |

La sección de perfiles se organiza **por audiencia**, dado que cada rol tiene necesidades distintas respecto de la plataforma, conforme a lo establecido en la sección 1.3. El detalle de cada sección se presenta en el wireframe de la sección 4.3.1.

---

#### Estructura de navegación por producto

| Producto | Tipo de navegación | Niveles de profundidad | Sustento |
|:---|:---|:---|:---|
| **Landing Page** | Navegación de una sola página con desplazamiento entre secciones | 1 nivel | El visitante no requiere autenticación ni recorridos profundos. |
| **Web Application** | Navegación jerárquica con barra lateral y rutas anidadas | 3 niveles: módulo, listado, detalle | El supervisor y el conductor requieren acceder a vistas específicas dentro de cada módulo. |

**Estructura de la Web Application**

En la Web Application, los tres niveles de profundidad corresponden a:

- **Nivel 1 — Módulo:** agrupación funcional (por ejemplo, *Vehículos*).
- **Nivel 2 — Listado:** vista consolidada de los objetos del módulo (por ejemplo, listado de vehículos con filtros por estado).
- **Nivel 3 — Detalle:** vista específica de un objeto (por ejemplo, detalle de un vehículo con su historial e incidencias).

Este esquema coincide con la estructura de User Stories de la sección 3.1, donde cada módulo presenta una historia de listado y una historia de detalle.

---

#### Correspondencia con los bounded contexts

La organización de la información en la interfaz guarda correspondencia con los sub-dominios y bounded contexts identificados en la sección 4.6, lo que permite mantener coherencia entre el modelo de dominio y la estructura de navegación.

| Módulo de la interfaz | Bounded context asociado (sección 4.8.1) |
|:---|:---|
| Usuarios y roles | Identity and Access |
| Vehículos y flota | Fleet Management |
| Inspección preoperacional | Pre-Operational Inspection |
| Evaluación y habilitación | Evaluation and Authorization |
| Incidencias | Incident Management |
| Documentación vehicular | Vehicle Documentation |
| Suscripción | Subscriptions |

---

<a id="422-labeling-systems"></a>
### 4.2.2. Labeling Systems.

Los sistemas de etiquetado definen los términos que se emplean en la interfaz para nombrar las secciones, los módulos, las acciones y los estados que el usuario encuentra durante su recorrido por FleetSafe. Su propósito es que el usuario reconozca de inmediato qué hace cada elemento y qué información contiene cada vista, sin necesidad de interpretar términos técnicos ni de aprender una nomenclatura ajena a su actividad.

Las etiquetas que se definen en esta sección se derivan directamente del **Ubiquitous Language** establecido en la sección 2.5, conforme al principio de redacción formulado en la sección 4.1.1, según el cual la interfaz emplea los términos del dominio y no sinónimos técnicos.

---

#### Principios de etiquetado

| Principio | Definición | Ejemplo |
|:---|:---|:---|
| **Terminología del dominio** | Se emplean los términos del Ubiquitous Language y no sinónimos técnicos. | Se emplea *inspección preoperacional*, no *checklist* ni *formulario*. |
| **Orientación a la tarea** | Las etiquetas describen lo que el usuario hace, no la estructura interna del sistema. | Se emplea *Registrar vehículo*, no *Crear entidad de vehículo*. |
| **Consistencia** | Un mismo concepto se nombra siempre con la misma etiqueta en toda la interfaz. | *Habilitado*, *Observado* y *No habilitado* se emplean de forma uniforme en listados, tarjetas y detalles. |
| **Precisión sobre brevedad** | Cuando abreviar introduce ambigüedad, se prefiere la etiqueta completa. | Se emplea *Elementos de inspección*, no *Elementos*. |
| **Idioma del usuario** | Las etiquetas se redactan en español latinoamericano, conforme a la sección 4.1.1. | Se emplea *Conductor*, no *Driver* ni *Chofer*. |
| **Voz activa en acciones** | Las acciones se expresan en infinitivo o en imperativo según el contexto. | *Registrar incidencia* (menú), *Registrar incidencia* (botón). |

---

#### Etiquetas de navegación principal

La navegación principal de la Web Application se organiza por módulos, en correspondencia con los esquemas jerárquicos definidos en la sección 4.2.1 y con los bounded contexts identificados en la sección 4.8.1.

| Etiqueta en la interfaz | Módulo | Bounded context (sección 4.8.1) | Roles con acceso |
|:---|:---|:---|:---|
| **Panel** | Vista inicial con indicadores de estado de la flota | — | Administrador, Supervisor |
| **Usuarios** | Gestión de usuarios y roles | Identity and Access | Administrador |
| **Vehículos** | Registro y consulta de vehículos de la flota | Fleet Management | Administrador, Supervisor |
| **Inspecciones** | Registro y consulta de inspecciones preoperacionales | Pre-Operational Inspection | Supervisor, Conductor |
| **Habilitación** | Estados de habilitación operativa de los vehículos | Evaluation and Authorization | Supervisor |
| **Incidencias** | Registro y seguimiento de incidencias | Incident Management | Supervisor, Conductor |
| **Documentación** | Control de documentos vehiculares y vencimientos | Vehicle Documentation | Supervisor |
| **Reportes** | Historial y reportes de control preventivo | — | Supervisor |

Las etiquetas **Panel** y **Reportes** no corresponden a un bounded context específico, dado que agregan información proveniente de varios de ellos.

---

#### Etiquetas de estados del vehículo

Los tres estados del vehículo constituyen la información más relevante de la interfaz, porque responden a la pregunta principal de FleetSafe planteada en la sección 1.2: *¿este vehículo cumple las condiciones necesarias para operar?* Por esta razón, sus etiquetas deben ser inequívocas y emplearse de forma uniforme en todas las vistas.

| Etiqueta en la interfaz | Valor en el dominio | Descripción |
|:---|:---|:---|
| **Habilitado** | `ENABLED` | El vehículo cumple las condiciones necesarias para operar. |
| **Observado** | `OBSERVED` | El vehículo presenta condiciones que requieren atención o seguimiento, pero no impiden necesariamente su operación. |
| **No habilitado** | `NOT_ENABLED` | El vehículo presenta una condición que impide que sea considerado apto para operar. |

Estas etiquetas se emplean de forma idéntica en listados, tarjetas, vistas de detalle, historial y reportes. No se emplean variantes como *Apto*, *En observación* o *Bloqueado*, porque introducirían ambigüedad respecto de los valores del dominio.

---

#### Etiquetas de estados de la inspección

| Etiqueta en la interfaz | Valor en el dominio | Descripción |
|:---|:---|:---|
| **En progreso** | `IN_PROGRESS` | La inspección ha sido iniciada y aún no ha sido finalizada. |
| **Completada** | `COMPLETED` | La inspección ha sido finalizada y el sistema ha iniciado su evaluación. |
| **Cancelada** | `CANCELLED` | La inspección fue interrumpida y no será considerada en la evaluación. |

---

#### Etiquetas de resultados de inspección

| Etiqueta en la interfaz | Valor en el dominio | Descripción |
|:---|:---|:---|
| **Conforme** | `OK` | El elemento revisado se encuentra en condiciones adecuadas. |
| **Observado** | `OBSERVED` | El elemento revisado presenta una condición que requiere atención. |
| **No conforme** | `FAIL` | El elemento revisado presenta una condición que impide su uso o afecta la seguridad. |
| **No aplica** | `NOT_APPLICABLE` | El elemento no corresponde al vehículo inspeccionado. |

Se emplea **No conforme** en lugar de *Fallido* o *Falla*, porque describe la condición encontrada y no anticipa su causa, conforme al principio de neutralidad formulado en la sección 4.1.1.

---

#### Etiquetas de estados de la incidencia

| Etiqueta en la interfaz | Valor en el dominio | Descripción |
|:---|:---|:---|
| **Registrada** | `REGISTERED` | La incidencia ha sido registrada y aún no ha sido revisada. |
| **En revisión** | `IN_REVIEW` | El supervisor se encuentra revisando la incidencia. |
| **Resuelta** | `RESOLVED` | Se ha registrado la acción correctiva que soluciona el problema. |
| **Cerrada** | `CLOSED` | La incidencia ha sido verificada y no admite nuevas actualizaciones. |

---

#### Etiquetas de estados de la documentación vehicular

| Etiqueta en la interfaz | Valor en el dominio | Descripción |
|:---|:---|:---|
| **Vigente** | `VALID` | El documento se encuentra dentro de su periodo de vigencia. |
| **Próximo a vencer** | `EXPIRING` | El documento se encuentra dentro del umbral de alerta previo a su vencimiento. |
| **Vencido** | `EXPIRED` | El documento ha superado su fecha de vencimiento. |

---

#### Etiquetas de acciones

Las acciones se expresan mediante verbos en infinitivo cuando aparecen en menús o encabezados de vista, y en imperativo cuando constituyen la etiqueta de un botón que el usuario ejecuta en el momento.

| Etiqueta en la interfaz | Acción | User Story |
|:---|:---|:---|
| **Iniciar inspección** | Crea una nueva inspección preoperacional en estado en progreso | US17 |
| **Registrar resultado** | Almacena el resultado de un elemento de inspección | US18 |
| **Agregar observación** | Registra una observación asociada a un elemento no conforme | US19 |
| **Adjuntar evidencia** | Incorpora una fotografía que respalda la condición detectada | US20 |
| **Finalizar inspección** | Cierra la inspección e inicia la evaluación del vehículo | US21 |
| **Registrar vehículo** | Incorpora un nuevo vehículo a la flota | US12 |
| **Asignar conductor** | Vincula un vehículo a un conductor para la inspección | US16 |
| **Registrar incidencia** | Crea una incidencia asociada a un vehículo | US27 |
| **Registrar acción correctiva** | Documenta la acción aplicada a una incidencia | US30 |
| **Solicitar excepción** | Registra el levantamiento de un bloqueo, con responsable y justificación | Estrategia 2 (sección 2.1.2) |

La etiqueta **Solicitar excepción** se incorpora de forma deliberada y no se denomina *Desbloquear vehículo*, porque el dominio exige que el levantamiento de un bloqueo quede registrado con responsable y justificación, conforme a la decisión de diseño establecida en la sección 4.8.1 para la tabla `operational_authorizations`.

---

#### Etiquetas de campos de formulario

| Etiqueta en la interfaz | Campo del modelo (sección 4.7.1) | Observación |
|:---|:---|:---|
| **Placa** | `Vehicle.plate` | Se presenta en mayúsculas y con tipografía `mono-data`. |
| **Marca** | `Vehicle.brand` | — |
| **Modelo** | `Vehicle.model` | — |
| **Año** | `Vehicle.year` | — |
| **Capacidad** | `Vehicle.capacity` | Se indica la unidad de medida en el propio campo. |
| **Número de licencia** | `Driver.licenseNumber` | Se presenta en `mono-data`. |
| **Vencimiento de licencia** | `Driver.licenseExpirationDate` | Formato `DD/MM/AAAA`. |
| **Fecha de vencimiento** | `VehicleDocument.expirationDate` | Formato `DD/MM/AAAA`. |
| **Odómetro** | `Inspection.odometer` | Se indica la unidad de medida en el propio campo. |

---

#### Etiquetas de la Landing Page

| Etiqueta | Sección | User Story |
|:---|:---|:---|
| **La plataforma** | Enlace de anclaje a la sección que muestra el panel de ejemplo y las capacidades | US02 |
| **Cómo funciona** | Enlace de anclaje a la sección de los tres pasos | US02 |
| **Nuestro equipo** | Enlace de anclaje a la sección de integrantes de BitMeisters | US05 |
| **Explorar demo** | Botón de llamada a la acción de la barra superior | US04 |
| **Explorar la plataforma** | Botón principal del Hero | US01 |
| **Así funciona** | Enlace secundario del Hero | US02 |
| **Conoce FleetSafe** | Botón de la llamada a la acción final | US04 |

---

#### Términos que se evitan

Con el fin de mantener la coherencia entre el modelo de dominio y la interfaz, se evitan de forma deliberada los siguientes términos.

| Término evitado | Término adoptado | Motivo |
|:---|:---|:---|
| Checklist | Inspección preoperacional | Anglicismo ajeno al Ubiquitous Language. |
| Formulario | Inspección preoperacional | Describe el soporte, no la actividad del dominio. |
| Activo | Vehículo | Término genérico que diluye el objeto del dominio. |
| Ticket | Incidencia | Anglicismo ajeno al Ubiquitous Language. |
| Bloqueado | No habilitado | Introduce una connotación distinta a la del estado del dominio. |
| Apto | Habilitado | Introduce una valoración que el dominio no establece. |
| Chofer | Conductor | Regionalismo; el Ubiquitous Language adopta *Driver* (Conductor). |
| Usuario final | Conductor, Supervisor de flota | No distingue el rol, que es determinante en FleetSafe. |

---

#### Correspondencia entre etiquetas y User Stories

El siguiente cuadro permite verificar que cada etiqueta definida en esta sección se corresponde con una funcionalidad efectivamente definida en la sección 3.1.

| Grupo de etiquetas | User Stories relacionadas |
|:---|:---|
| Navegación principal | US07–US37 |
| Estados del vehículo | US24, US25, US26, US37 |
| Estados de la inspección | US17, US21, US22 |
| Resultados de inspección | US18, US19, US20 |
| Estados de la incidencia | US27, US29, US30, US31 |
| Estados de la documentación | US32, US33, US34 |
| Acciones | US12, US16, US17–US21, US27, US30 |
| Campos de formulario | US12, US15, US32, US34 |
| Landing Page | US01–US06 |

---

<a id="423-seo-tags-and-meta-tags"></a>
### 4.2.3. SEO Tags and Meta Tags.

Los SEO Tags y Meta Tags son los elementos del código HTML que describen el contenido de cada página a los motores de búsqueda y a los navegadores. Su correcta definición determina que un visitante que busca una solución de control preventivo vehicular encuentre FleetSafe, y que al encontrarla reciba una descripción precisa de lo que la plataforma ofrece.

Las etiquetas definidas en esta sección se aplican a la **Landing Page**, dado que es el único producto de FleetSafe expuesto públicamente. La Web Application se encuentra detrás de autenticación y se excluye de la indexación conforme a la sección de directivas de rastreo.

---

#### Objetivo del etiquetado SEO

El etiquetado de la Landing Page persigue tres objetivos concretos, en coherencia con los segmentos objetivo definidos en la sección 1.3 y con las estrategias competitivas planteadas en la sección 2.1.2:

| Objetivo | Descripción |
|:---|:---|
| **Visibilidad ante búsquedas del dominio** | Que la Landing Page aparezca cuando un responsable de flota busque términos relacionados con inspección preoperacional, control preventivo vehicular o habilitación operativa en el contexto peruano. |
| **Descripción precisa en resultados** | Que el título y la descripción que aparecen en los resultados de búsqueda comuniquen con exactitud qué hace FleetSafe y a quién se dirige. |
| **Coherencia terminológica** | Que los términos empleados en las etiquetas coincidan con el Ubiquitous Language de la sección 2.5 y con las etiquetas de la sección 4.2.2, evitando sinónimos que diluyan el posicionamiento. |

El tercer objetivo es determinante para la Estrategia 1 planteada en la sección 2.1.2: si FleetSafe se posiciona como la solución construida sobre el marco de cumplimiento peruano, la terminología de sus etiquetas debe reflejarlo de forma explícita.

---

#### Meta Tags generales

Estas etiquetas se incorporan en el `<head>` del documento HTML y se aplican a toda la Landing Page.

| Etiqueta | Valor | Propósito |
|:---|:---|:---|
| `<title>` | `FleetSafe — Control preventivo y habilitación operativa de flotas` | Título que aparece en la pestaña del navegador y en los resultados de búsqueda. |
| `<meta charset="UTF-8">` | `UTF-8` | Codificación de caracteres, necesaria para el correcto uso del español. |
| `<meta name="viewport">` | `width=device-width, initial-scale=1.0` | Configuración de la vista responsive, conforme a los breakpoints de la sección 4.1.2. |
| `<meta name="description">` | `Plataforma web de control preventivo vehicular para empresas de transporte de carga. Realice inspecciones preoperacionales digitales y determine si sus vehículos están habilitados para operar.` | Descripción que aparece bajo el título en los resultados de búsqueda. Longitud aproximada: 155 caracteres. |
| `<meta name="keywords">` | `inspección preoperacional, control preventivo vehicular, habilitación operativa, gestión de flotas, seguridad vehicular, transporte de carga, Perú` | Términos que describen el contenido. Su peso en el posicionamiento es limitado en la actualidad, pero se mantiene por completitud. |
| `<meta name="author">` | `BitMeisters` | Identifica a la startup responsable del producto. |
| `<meta name="robots">` | `index, follow` | Indica a los motores de búsqueda que indexen la página y sigan sus enlaces. |
| `<meta name="language">` | `es-PE` | Declara el idioma y la variante regional, en coherencia con la sección 4.1.1. |
| `<link rel="canonical">` | `https://fleetsafe.bitmeisters.com/` | Establece la URL canónica de la Landing Page. |

---

#### Open Graph Tags

Las Open Graph Tags determinan cómo se presenta la Landing Page cuando se comparte en redes sociales y aplicaciones de mensajería. Su correcta definición es relevante porque los segmentos objetivo —supervisores de flota y responsables de empresas de transporte— reciben recomendaciones por canales informales.

| Etiqueta | Valor | Propósito |
|:---|:---|:---|
| `<meta property="og:type">` | `website` | Tipo de contenido. |
| `<meta property="og:title">` | `FleetSafe — Control preventivo y habilitación operativa de flotas` | Título mostrado al compartir el enlace. |
| `<meta property="og:description">` | `Realice inspecciones preoperacionales digitales y determine si sus vehículos están habilitados para operar.` | Descripción mostrada al compartir el enlace. |
| `<meta property="og:url">` | `https://fleetsafe.bitmeisters.com/` | URL canónica del contenido. |
| `<meta property="og:image">` | `https://fleetsafe.bitmeisters.com/img/brand/og-image.png` | Imagen representativa de la plataforma. Dimensiones recomendadas: 1200 × 630 px. |
| `<meta property="og:image:alt">` | `Interfaz de FleetSafe mostrando el estado de habilitación de una flota de vehículos de carga` | Texto alternativo de la imagen. |
| `<meta property="og:locale">` | `es_PE` | Idioma y variante regional del contenido. |
| `<meta property="og:site_name">` | `FleetSafe` | Nombre del sitio. |

---

#### Twitter Card Tags

Complementan las Open Graph Tags para la presentación del enlace en la plataforma X (anteriormente Twitter).

| Etiqueta | Valor | Propósito |
|:---|:---|:---|
| `<meta name="twitter:card">` | `summary_large_image` | Formato de la tarjeta: imagen grande con título y descripción. |
| `<meta name="twitter:title">` | `FleetSafe — Control preventivo y habilitación operativa de flotas` | Título mostrado en la tarjeta. |
| `<meta name="twitter:description">` | `Plataforma web de control preventivo vehicular para empresas de transporte de carga.` | Descripción mostrada en la tarjeta. |
| `<meta name="twitter:image">` | `https://fleetsafe.bitmeisters.com/img/brand/og-image.png` | Imagen mostrada en la tarjeta. |
| `<meta name="twitter:image:alt">` | `Interfaz de FleetSafe mostrando el estado de habilitación de una flota de vehículos de carga` | Texto alternativo de la imagen. |

---

#### Directivas para la Web Application

La Web Application no debe ser indexada por los motores de búsqueda, dado que su contenido requiere autenticación y expone información operativa de la empresa. Por ello, todas sus vistas incorporan la siguiente directiva:

| Etiqueta | Valor | Propósito |
|:---|:---|:---|
| `<meta name="robots">` | `noindex, nofollow` | Impide la indexación de las vistas autenticadas y el seguimiento de sus enlaces. |

Adicionalmente, se configura un archivo `robots.txt` en la raíz del dominio que restringe el rastreo de las rutas de la Web Application:

```text
User-agent: *
Allow: /
Disallow: /app/
Disallow: /api/
```

El archivo `sitemap.xml` incluye únicamente las secciones públicas de la Landing Page.

---

#### Etiquetas por sección de la Landing Page

La Landing Page es un sitio de una sola página con desplazamiento entre secciones. Dado que las secciones no constituyen URLs independientes, se emplean **etiquetas de encabezado semánticas** (`<h1>`, `<h2>`, `<h3>`) y **atributos de anclaje** (`id`) para que los motores de búsqueda identifiquen la estructura del contenido.

| Sección | Encabezado | Anclaje | User Story |
|:---|:---|:---|:---|
| Hero | `<h1>La seguridad empieza antes de arrancar</h1>` | `#inicio` | US01 |
| Problema | `<h2>…</h2>` | — | US01 |
| La plataforma | `<h2>…</h2>` | `#plataforma` | US02 |
| Cómo funciona | `<h2>…</h2>` | `#como-funciona` | US02 |
| Perfiles | `<h2>…</h2>` | — | US03 |
| Nuestro equipo | `<h2>…</h2>` | `#equipo` | US05 |
| Preguntas frecuentes | `<h2>…</h2>` | — | — |
| Llamada a la acción | `<h2>…</h2>` | — | US04 |

**Regla de encabezados:** cada página debe contener exactamente un `<h1>`, y los niveles `<h2>` y `<h3>` deben respetar la jerarquía sin saltos, conforme a las buenas prácticas de accesibilidad establecidas en la sección 4.1.2.

---

#### Datos estructurados

Se incorpora un bloque de datos estructurados en formato JSON-LD que describe la organización y el producto, con el fin de que los motores de búsqueda presenten información enriquecida en los resultados.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "FleetSafe",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web",
  "description": "Plataforma web de control preventivo vehicular para empresas de transporte de carga. Permite realizar inspecciones preoperacionales digitales y determinar si un vehículo se encuentra habilitado para operar.",
  "inLanguage": "es-PE",
  "author": {
    "@type": "Organization",
    "name": "BitMeisters"
  },
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "PEN",
    "description": "Periodo de prueba"
  }
}
```

> **Nota:** los valores de `offers` corresponden al plan Free, que no tiene costo. El modelo de negocio de FleetSafe, una suscripción mensual por vehículo activo con los planes Free, Premium y Enterprise, se describe en la sección 1.1.1.

---

#### Palabras clave por segmento

Las palabras clave se seleccionan a partir de los segmentos objetivo definidos en la sección 1.3 y de los términos del Ubiquitous Language de la sección 2.5.

| Segmento | Palabras clave principales |
|:---|:---|
| **Empresas de transporte de carga** | control preventivo vehicular, seguridad de flota, habilitación operativa, gestión de flotas Perú, cumplimiento normativo transporte |
| **Supervisores de flota** | inspección preoperacional digital, control de vehículos, estado de flota, gestión de incidencias vehiculares, historial de inspecciones |
| **Conductores de vehículos de carga** | inspección de vehículo, revisión preoperacional, reporte de fallas, checklist digital de vehículo |

---

#### Relación con las estrategias competitivas

El etiquetado definido en esta sección sustenta directamente dos de las estrategias planteadas en la sección 2.1.2:

| Estrategia | Relación con el etiquetado |
|:---|:---|
| **Estrategia 1: Especialización en el marco de cumplimiento peruano** | Las palabras clave incorporan la referencia geográfica y las etiquetas mencionan el contexto peruano, lo que permite diferenciar a FleetSafe de soluciones construidas sobre marcos normativos de otros países. |
| **Estrategia 5: Localización y acompañamiento local** | El idioma declarado es `es-PE`, y la terminología empleada en las etiquetas corresponde al español latinoamericano establecido en la sección 4.1.1. |

---

<a id="424-searching-systems"></a>
### 4.2.4. Searching Systems.

Los sistemas de búsqueda definen los mecanismos mediante los cuales el usuario localiza información específica dentro de FleetSafe. Su diseño responde a una condición propia del dominio: el supervisor de flota consulta información operativa con frecuencia y bajo presión de tiempo, mientras que el conductor necesita encontrar el vehículo y los elementos de inspección que le corresponden sin distraerse del proceso.

Las decisiones que se presentan en esta sección se derivan de los esquemas de organización establecidos en la sección 4.2.1 y de las etiquetas definidas en la sección 4.2.2.

---

#### Principios de búsqueda

| Principio | Definición | Sustento |
|:---|:---|:---|
| **Búsqueda contextual** | Los filtros disponibles en cada vista corresponden al tipo de información que esa vista presenta. | Un listado de vehículos no ofrece filtro por tipo de incidencia. |
| **Filtros sobre búsqueda libre** | Se priorizan filtros estructurados sobre campos de texto libre, porque la mayoría de las consultas del dominio se resuelven por estado, por fecha o por vehículo. | Las User Stories US13, US25 y US28 definen filtros, no búsqueda por texto. |
| **Combinación de criterios** | Los filtros se pueden combinar entre sí, y el sistema aplica la intersección de los criterios seleccionados. | US13 y US28 establecen filtros acumulables. |
| **Resultados visibles sin desplazamiento** | Los resultados se presentan en el menor número de pantallas posible, con paginación cuando el volumen lo exige. | Sección 4.1.2, componente de tablas de datos. |
| **Persistencia de filtros** | Los filtros aplicados se conservan mientras el usuario permanece en la vista, y se restablecen al salir de ella. | Evita que el usuario reconstruya el contexto de consulta tras revisar un detalle. |

---

#### Mecanismos de búsqueda por vista

A continuación se detallan los mecanismos disponibles en cada vista de la Web Application, en correspondencia con las User Stories de la sección 3.1.

| Vista | Mecanismo | Criterios disponibles | User Story |
|:---|:---|:---|:---|
| **Listado de vehículos** | Filtros estructurados | Estado, flota, marca, año | US13 |
| **Listado de vehículos por estado** | Filtros estructurados y agrupación | Estado (habilitado, observado, no habilitado) | US25 |
| **Listado de usuarios** | Filtros estructurados | Rol, estado de la cuenta | US11 |
| **Listado de inspecciones** | Filtros estructurados y rango de fechas | Vehículo, conductor, estado, rango de fechas | US22, US35 |
| **Listado de incidencias** | Filtros estructurados y búsqueda por texto | Estado, vehículo, tipo de incidencia, severidad, rango de fechas | US28 |
| **Historial de incidencias por vehículo** | Filtros estructurados | Estado, tipo, rango de fechas | US31 |
| **Listado de documentos vehiculares** | Filtros estructurados | Tipo de documento, estado de vigencia, rango de fechas | US33 |
| **Historial de estados del vehículo** | Filtro por rango de fechas | Rango de fechas | US37 |
| **Catálogo de elementos de inspección** | Búsqueda por texto y orden predefinido | Nombre, código, categoría | US18 |
| **Reporte de estado de flota** | Filtros estructurados | Rango de fechas, flota, estado | US36 |

---

#### Búsqueda por texto libre

La búsqueda por texto libre se emplea únicamente donde los criterios estructurados no permiten resolver la consulta, conforme al principio de filtros sobre búsqueda libre. Se aplica en tres casos concretos:

| Vista | Campo de búsqueda | Campos consultados | User Story |
|:---|:---|:---|:---|
| **Listado de incidencias** | Descripción de la incidencia | Descripción, observaciones asociadas | US28 |
| **Catálogo de elementos de inspección** | Nombre o código del elemento | Nombre, código, descripción | US18 |
| **Listado de vehículos** | Placa del vehículo | Placa | US13 |

**Reglas de aplicación:**

- La búsqueda por texto libre no distingue mayúsculas de minúsculas.
- La búsqueda por texto libre se ejecuta a partir de tres caracteres ingresados.
- Los resultados se presentan en orden de relevancia y se acompañan del criterio de coincidencia aplicado.
- La búsqueda por placa normaliza el texto ingresado: convierte a mayúsculas y elimina guiones y espacios, conforme al formato de datos establecido en la sección 4.1.2.

---

#### Ordenamiento de resultados

Toda vista que presente un listado ofrece ordenamiento por al menos una columna, con un orden predeterminado que responde a la necesidad más frecuente del usuario.

| Vista | Orden predeterminado | Criterios de ordenamiento disponibles |
|:---|:---|:---|
| Listado de vehículos | Placa (ascendente) | Placa, estado, marca, año |
| Listado de inspecciones | Fecha de realización (descendente) | Fecha, vehículo, estado |
| Listado de incidencias | Fecha de registro (descendente) | Fecha, severidad, estado |
| Historial de incidencias | Fecha de registro (descendente) | Fecha, tipo |
| Listado de documentos | Fecha de vencimiento (ascendente) | Vencimiento, tipo, estado |
| Historial de estados | Fecha del cambio (descendente) | Fecha |
| Reporte de estado de flota | Estado (habilitado, observado, no habilitado) | Estado, placa |

El orden predeterminado del listado de documentos se establece como fecha de vencimiento ascendente porque la tarea del supervisor es anticipar los vencimientos próximos, conforme a US33.

---

#### Paginación

| Aspecto | Definición |
|:---|:---|
| **Tamaño de página** | 20 elementos en resoluciones de escritorio, 10 en resoluciones móviles |
| **Navegación** | Anterior, siguiente y número de página |
| **Indicador** | Se muestra el número total de resultados y el rango visible |
| **Persistencia** | El tamaño de página seleccionado por el usuario se conserva durante la sesión |

---

#### Búsqueda dentro del flujo de inspección

El flujo de inspección preoperacional no requiere búsqueda, dado que el conductor accede directamente al vehículo que tiene asignado, conforme a la Estrategia 4 planteada en la sección 2.1.2. Sin embargo, sí se aplican dos mecanismos de localización dentro de la inspección:

| Mecanismo | Propósito | Sustento |
|:---|:---|:---|
| **Orden predefinido del catálogo** | Los elementos de inspección se presentan en el orden establecido por `display_order`, conforme a la sección 4.8.1. | El conductor no necesita buscar; el sistema le presenta los elementos en el orden correcto. |
| **Filtro por categoría** | El conductor puede filtrar los elementos por categoría (componente, elemento de seguridad, documentación). | Permite concentrarse en un grupo de elementos cuando la inspección se realiza por etapas. |

Este diseño responde a la condición de uso del conductor: la inspección se realiza junto al vehículo, frecuentemente con una sola mano y en exteriores. Incorporar un campo de búsqueda añadiría complejidad sin aportar valor, dado que el conjunto de elementos es acotado y conocido.

---

#### Ausencia de resultados

Toda búsqueda o filtro que no arroje resultados debe presentar un mensaje que explique la situación y, cuando corresponda, ofrezca una acción para revertirla, conforme al estado vacío definido en la sección 4.1.2.

| Situación | Mensaje | Acción ofrecida |
|:---|:---|:---|
| Filtro sin coincidencias | "No se encontraron vehículos que cumplan los criterios seleccionados." | Restablecer filtros |
| Búsqueda por texto sin coincidencias | "No se encontraron incidencias que coincidan con la búsqueda." | Limpiar búsqueda |
| Historial sin registros | "El vehículo no tiene inspecciones registradas." | Registrar inspección (según rol) |
| Documentos sin resultados | "No hay documentos que cumplan los criterios seleccionados." | Restablecer filtros |

---

#### Correspondencia con las User Stories

| Mecanismo | User Stories relacionadas |
|:---|:---|
| Filtros por estado | US13, US25, US28, US33, US36 |
| Filtros por vehículo | US28, US31 |
| Filtros por tipo | US28, US31, US33 |
| Filtros por rango de fechas | US28, US31, US33, US35, US36, US37 |
| Búsqueda por texto libre | US13, US18, US28 |
| Ordenamiento | US13, US22, US28, US31, US33, US35, US37 |
| Paginación | US11, US13, US22, US28, US31, US33, US35 |

---

<a id="425-navigation-systems"></a>
### 4.2.5. Navigation Systems.

Los sistemas de navegación definen cómo el usuario se desplaza entre las distintas vistas de FleetSafe, cómo reconoce en qué parte de la aplicación se encuentra y cómo regresa a un punto anterior. Su diseño responde a dos condiciones propias del dominio: el supervisor de flota alterna con frecuencia entre módulos para tomar decisiones, y el conductor debe poder completar la inspección sin desviarse del flujo establecido.

Las decisiones que se presentan en esta sección se derivan de la estructura jerárquica por rol establecida en la sección 4.2.1, de las etiquetas definidas en la sección 4.2.2 y de los componentes de interfaz descritos en la sección 4.1.2.

---

#### Principios de navegación

| Principio | Definición | Sustento |
|:---|:---|:---|
| **Navegación por rol** | Cada usuario accede únicamente a los módulos que corresponden a su rol. | Sección 4.2.1, organización jerárquica por rol. |
| **Orientación permanente** | El usuario debe poder reconocer en todo momento en qué módulo y en qué nivel de profundidad se encuentra. | Se emplean migas de pan y resaltado del elemento activo. |
| **Profundidad acotada** | La navegación no excede los tres niveles: módulo, listado y detalle. | Sección 4.2.1, estructura de navegación. |
| **Retorno predecible** | Toda vista de detalle permite regresar al listado del que proviene, conservando los filtros aplicados. | Sección 4.2.4, persistencia de filtros. |
| **Consistencia** | La posición de la navegación principal y de las acciones es la misma en todas las vistas. | Sección 4.1.2, grilla y layout. |

---

#### Estructura de navegación por producto

| Producto | Tipo de navegación | Elementos | Niveles de profundidad |
|:---|:---|:---|:---|
| **Landing Page** | Navegación de una sola página con desplazamiento entre secciones | Encabezado fijo con menú de anclas y pie de página | 1 nivel |
| **Web Application** | Navegación jerárquica con barra lateral y rutas anidadas | Barra lateral, migas de pan y barra superior | 3 niveles |

---

#### Navegación de la Landing Page

La Landing Page es un sitio de una sola página con desplazamiento entre secciones, conforme a la estructura establecida en la sección 4.2.1. La navegación se resuelve mediante un encabezado fijo y anclas internas.

**Encabezado fijo**

| Elemento | Posición | Comportamiento |
|:---|:---|:---|
| Logotipo FleetSafe | Extremo izquierdo | Regresa al inicio de la página (`#inicio`) |
| Menú de anclas | Centro | Desplaza la vista hacia la sección seleccionada |
| Botón "Explorar demo" | Extremo derecho | Lleva al visitante a explorar la demostración de la plataforma |

**Menú de anclas**

| Etiqueta | Anclaje | User Story |
|:---|:---|:---|
| La plataforma | `#plataforma` | US02 |
| Cómo funciona | `#como-funciona` | US02 |
| Nuestro equipo | `#equipo` | US05 |

**Comportamiento del encabezado**

- El encabezado permanece fijo en la parte superior durante el desplazamiento, conforme a la sección 4.1.2.
- Al desplazarse hacia abajo, el encabezado reduce su altura para liberar espacio de contenido.
- En resoluciones móviles, el menú de anclas se reemplaza por un menú colapsable, conforme a US05.

**Pie de página**

| Elemento | Contenido |
|:---|:---|
| Logotipo | Logotipo de FleetSafe |
| Enlaces internos | Anclas a las secciones de la página |
| Aviso legal | Aviso de derechos reservados |

El pie de página se documenta conforme a US06.

---

#### Navegación de la Web Application

La Web Application emplea una navegación jerárquica de tres niveles, en correspondencia con la estructura establecida en la sección 4.2.1.

**Nivel 1 — Módulo**

El primer nivel corresponde a los módulos funcionales de la aplicación. El usuario accede a ellos mediante la barra lateral de navegación, cuya visibilidad depende del rol autenticado.

| Etiqueta | Ruta | Roles con acceso | User Stories relacionadas |
|:---|:---|:---|:---|
| Panel | `/app/dashboard` | Administrador, Supervisor | — |
| Usuarios | `/app/users` | Administrador | US07, US08, US11 |
| Vehículos | `/app/vehicles` | Administrador, Supervisor | US12–US16 |
| Inspecciones | `/app/inspections` | Supervisor, Conductor | US17–US22, US35 |
| Habilitación | `/app/authorizations` | Supervisor | US25, US26, US37 |
| Incidencias | `/app/incidents` | Supervisor, Conductor | US27–US31 |
| Documentación | `/app/documents` | Supervisor | US32–US34 |
| Reportes | `/app/reports` | Supervisor | US36 |
| Suscripción | `/subscriptions` | Administrador | US48, US49 |

**Nivel 2 — Listado**

El segundo nivel corresponde a la vista consolidada de los objetos del módulo. Se accede desde la barra lateral y presenta los mecanismos de búsqueda y ordenamiento definidos en la sección 4.2.4.

| Vista | Ruta | Filtros disponibles | User Story |
|:---|:---|:---|:---|
| Listado de usuarios | `/app/users` | Rol, estado de la cuenta | US11 |
| Listado de vehículos | `/app/vehicles` | Estado, flota, marca, año, placa | US13 |
| Listado de inspecciones | `/app/inspections` | Vehículo, conductor, estado, rango de fechas | US22, US35 |
| Listado de incidencias | `/app/incidents` | Estado, vehículo, tipo, severidad, rango de fechas | US28 |
| Listado de documentos | `/app/documents` | Tipo, estado de vigencia, rango de fechas | US33 |
| Reporte de estado de flota | `/app/reports/fleet-status` | Rango de fechas, flota, estado | US36 |

**Nivel 3 — Detalle**

El tercer nivel corresponde a la vista específica de un objeto. Se accede desde el listado y permite consultar su información completa, su historial y las acciones disponibles.

| Vista | Ruta | Contenido | User Story |
|:---|:---|:---|:---|
| Detalle de vehículo | `/app/vehicles/{id}` | Información, estado actual, historial de inspecciones, incidencias y documentos | US14 |
| Detalle de inspección | `/app/inspections/{id}` | Resultados por elemento, observaciones y evidencias | US22 |
| Detalle de incidencia | `/app/incidents/{id}` | Descripción, acciones correctivas, reparaciones y seguimiento | US29, US30, US31 |
| Detalle de documento | `/app/documents/{id}` | Información del documento y estado de vigencia | US34 |
| Historial de estados | `/app/vehicles/{id}/status-history` | Evolución del estado del vehículo | US37 |
| Planes | `/subscriptions/plans` | Comparación de planes, vehículos a cubrir y confirmación de la suscripción | US48 |
| Ejecución de inspección | `/app/inspections/{id}/execute` | Registro de resultados, observaciones y evidencias | US17–US21 |

---

#### Componentes de navegación

**Barra lateral de navegación**

| Aspecto | Definición |
|:---|:---|
| Ancho | 240 px en resoluciones de escritorio |
| Visibilidad | Permanente en escritorio; colapsable en móvil, conforme a la sección 4.1.2 |
| Contenido | Logotipo, módulos habilitados según el rol, datos del usuario autenticado |
| Indicador de ubicación | El módulo activo se resalta con `color-secondary-100` como fondo y `color-primary-900` como texto |
| Acceso en móvil | Se abre mediante un botón de menú en la barra superior |

**Barra superior**

| Elemento | Posición | Comportamiento |
|:---|:---|:---|
| Botón de menú | Extremo izquierdo, solo en móvil | Abre la barra lateral |
| Migas de pan | Centro-izquierda | Indica la ubicación actual dentro de la jerarquía |
| Acciones rápidas | Extremo derecho | Notificaciones y menú del usuario |

**Migas de pan**

Las migas de pan reflejan la ruta de navegación en los tres niveles y permiten regresar a cualquier nivel anterior mediante un clic.

Ejemplo para el detalle de una inspección:

```
Panel > Inspecciones > Inspección #INS-2026-0042
```

Ejemplo para el detalle de una incidencia:

```
Panel > Incidencias > Incidencia #INC-2026-0117
```

**Menú de usuario**

| Opción | Comportamiento | User Story |
|:---|:---|:---|
| Ver perfil | Muestra los datos del usuario autenticado | — |
| Cerrar sesión | Finaliza la sesión y redirige a la pantalla de inicio de sesión | US10 |

---

#### Navegación dentro del flujo de inspección

El flujo de inspección preoperacional se organiza de forma secuencial, conforme a la sección 4.2.1, y su navegación refleja esa secuencia. El conductor no navega libremente entre módulos durante la inspección; avanza paso a paso por el flujo y solo puede retroceder para corregir un elemento ya registrado.

**Flujo de navegación del conductor**

| Paso | Vista | Acciones disponibles | Restricción de avance |
|:---|:---|:---|:---|
| 1 | Selección de vehículo asignado | Iniciar inspección | Debe existir un vehículo asignado y no debe haber otra inspección en progreso |
| 2 | Registro de elementos de inspección | Registrar resultado, agregar observación, adjuntar evidencia, retroceder | Ninguna, hasta completar el paso 5 |
| 3 | Revisión previa | Revisar resultados registrados, corregir un elemento, cancelar | Ninguna |
| 4 | Confirmación de finalización | Finalizar inspección, volver a la revisión | Todos los elementos deben estar completos |
| 5 | Resultado de la evaluación | Consultar el estado determinado, regresar al panel | Ninguna |

**Reglas de navegación en el flujo**

- El conductor no puede acceder directamente a los módulos de supervisión durante la inspección.
- El conductor puede abandonar la inspección en cualquier momento; en ese caso, la inspección permanece en estado *en progreso* y puede retomarse.
- Al finalizar la inspección, el sistema determina el estado del vehículo y presenta el resultado al conductor antes de devolverlo al panel.

---

#### Navegación desde el panel

El panel es la vista inicial de la Web Application tras la autenticación. Su función es orientar al usuario hacia la tarea que debe ejecutar, y no reemplazar la navegación principal.

| Elemento del panel | Comportamiento | Rol |
|:---|:---|:---|
| Indicadores de estado de flota | Enlaza al listado de vehículos filtrado por estado | Supervisor |
| Inspecciones recientes | Enlaza al detalle de la inspección seleccionada | Supervisor |
| Incidencias abiertas | Enlaza al listado de incidencias filtrado por estado | Supervisor |
| Documentos próximos a vencer | Enlaza al listado de documentos filtrado por estado | Supervisor |
| Vehículo asignado | Enlaza al inicio de la inspección | Conductor |

---

#### Estados de la navegación

| Estado | Comportamiento |
|:---|:---|
| Módulo activo | Se resalta en la barra lateral con `color-secondary-100` como fondo y `color-primary-900` como texto |
| Nivel actual | Se refleja en las migas de pan |
| Ruta protegida | Si el usuario no está autenticado, el sistema redirige a la pantalla de inicio de sesión, conforme a US09 |
| Ruta no autorizada | Si el usuario autenticado no tiene el rol requerido, el sistema redirige al panel y muestra un mensaje informativo |
| Ruta no encontrada | El sistema muestra una vista de error con un enlace de regreso al panel |

---

#### Correspondencia con las User Stories

| Elemento de navegación | User Stories relacionadas |
|:---|:---|
| Encabezado fijo de la Landing Page | US05 |
| Menú de anclas | US05 |
| Pie de página | US06 |
| Barra lateral | US07–US37 |
| Migas de pan | US14, US22, US29, US35, US37 |
| Menú de usuario y cierre de sesión | US09, US10 |
| Flujo de inspección | US17–US21 |
| Redirección por falta de autenticación | US09 |
| Redirección por falta de autorización | US07, US08 |

---


<a id="43-landing-page-ui-design"></a>
## 4.3. Landing Page UI Design.

La Landing Page es un sitio estático de una sola página, con desplazamiento vertical entre secciones, cuyo propósito es presentar FleetSafe a sus tres audiencias —empresas de transporte, supervisores de flota y conductores— y llevarlas a explorar la plataforma. El diseño traduce las decisiones de arquitectura de información de la sección 4.2: el contenido sigue el recorrido de un visitante que primero reconoce su problema, luego conoce la solución, comprende cómo funciona, identifica su rol y, por último, decide actuar. Esa secuencia se refleja en diez secciones ordenadas de arriba hacia abajo, con una jerarquía visual clara: un titular de gran tamaño por sección, un texto de apoyo breve y un único elemento dominante (cifras, pasos, ejemplo de la plataforma o llamada a la acción).

El diseño se elaboró en dos etapas: primero los wireframes de baja fidelidad (4.3.1), que fijan la estructura y la jerarquía sin recurrir a color ni fotografía, y luego los mock-ups (4.3.2), que incorporan la identidad visual del producto.

<a id="431-landing-page-wireframe"></a>
### 4.3.1. Landing Page Wireframe.

Los wireframes de la versión Desktop (ancho de 1440 px) muestran la estructura de cada sección en escala de grises. Las fotografías e ilustraciones se representan con recuadros rotulados («Ilustración del vehículo + estado de inspección», «Fotografía / transporte de carga», «Foto» de cada integrante), de modo que la validación se concentra en la disposición, el orden y la jerarquía del contenido, y no en el estilo visual.

| Sección | Contenido y decisión de diseño |
|:---|:---|
| 1. Navegación | Barra superior con el logotipo, tres enlaces de anclaje —«La plataforma», «Cómo funciona» y «Nuestro equipo»— y un botón de llamada a la acción, «Explorar demo». Pocas opciones, para que el visitante no se pierda en una página corta. |
| 2. Hero | Titular «La seguridad empieza antes de arrancar», texto de apoyo, botón principal «Explorar la plataforma», enlace secundario «Así funciona» y una ilustración a la derecha. Debajo, tres ventajas en una franja: «Inspecciones sin papel», «Evaluación con tus reglas» y «Trazabilidad por vehículo». |
| 3. Problema | Tres columnas numeradas —información dispersa, riesgos sin detectar y decisiones en espera—, cada una con una frase de cierre que anticipa la solución, y una fotografía de transporte de carga con un mensaje de tranquilidad que da una pausa visual. Se presenta antes que el producto para que el visitante se reconozca en el problema. |
| 4. Plataforma | Vista de ejemplo del panel «Tu flota, a la vista», con vehículos en estado habilitado, observado y no habilitado, rotulada como demostración ilustrativa, y tres capacidades: inspeccionar desde el dispositivo, evaluar con criterios claros y dar seguimiento hasta el cierre. |
| 5. Proceso | Tres pasos secuenciales: inspecciona (conductor), evalúa (plataforma) y decide con información (supervisor). Es una organización secuencial, apropiada para explicar un flujo de trabajo. |
| 6. Perfiles | Tres perfiles —conductores, supervisores de flota y administradores—, cada uno con una descripción de lo que hace en la plataforma. Es una organización por audiencia, que permite que cada visitante encuentre su rol. |
| 7. Equipo | Cinco integrantes de BitMeisters, con espacio para fotografía, nombre y carrera. |
| 8. Preguntas frecuentes | Cuatro preguntas desplegables sobre el tipo de operación, el criterio de habilitación, el uso del celular por parte de los conductores y el tratamiento de los datos de la demostración. |
| 9. Llamada a la acción | Mensaje de cierre y botón «Conoce FleetSafe», que concentra la última acción de la página. |
| 10. Pie de página | Logotipo, enlaces de anclaje y aviso de derechos reservados. |

**Principios aplicados.** La jerarquía visual se logra con el tamaño y el peso del titular de cada sección y con abundante espacio en blanco; la alineación a una grilla de columnas mantiene un ritmo constante entre secciones; la proximidad agrupa los tres elementos de cada bloque (problema, pasos, perfiles). En cuanto a diseño inclusivo, el contenido se apoya en texto y no solo en imágenes, los estados de los vehículos se rotulan con palabras además de con color, las preguntas frecuentes reducen la carga cognitiva y los botones principales son grandes y se distinguen de los enlaces secundarios.

<img src="assets/wireframe/01-navegacion.png" width="1000">
<img src="assets/wireframe/02-hero.png" width="1000">
<img src="assets/wireframe/03-problema.png" width="1000">
<img src="assets/wireframe/04-plataforma.png" width="1000">
<img src="assets/wireframe/05-proceso.png" width="1000">
<img src="assets/wireframe/06-perfiles.png" width="1000">
<img src="assets/wireframe/07-equipo.png" width="1000">
<img src="assets/wireframe/08-preguntas.png" width="1000">
<img src="assets/wireframe/09-llamada-accion.png" width="1000">
<img src="assets/wireframe/10-footer.png" width="1000">

<a id="432-landing-page-mock-up"></a>
### 4.3.2. Landing Page Mock-up.

Los mock-ups de la versión Desktop (1440 px) conservan la estructura y el orden de los wireframes de la sección 4.3.1 y añaden la identidad visual: color, tipografía, fotografía e ilustración. Se alternan fondos claros y oscuros para marcar el cambio de tema entre secciones —por ejemplo, la sección de proceso se presenta sobre fondo oscuro para destacar los tres pasos— y el color de acento se reserva para las llamadas a la acción y para las palabras clave de los titulares, como «antes de arrancar», de modo que la mirada del visitante recorra primero el mensaje y luego la acción.

Cambios principales respecto de los wireframes:

- **Hero.** La ilustración del vehículo sobre un panel oscuro muestra el mensaje «Cada salida. Una decisión informada.» junto con un ejemplo de inspección aprobada y vehículo habilitado, que adelanta el resultado que ofrece el producto.
- **Plataforma.** El panel de ejemplo incorpora los indicadores de estado con su color y su texto —«Habilitado», «Observado» y «No habilitado»—, de manera que el estado nunca depende solo del color.
- **Fotografías.** Las imágenes de transporte de carga y del conductor con su tableta reemplazan a los recuadros del wireframe; la segunda lleva una leyenda que aclara que es una escena ilustrativa generada con IA.
- **Equipo.** Cada integrante se identifica con sus iniciales, su nombre completo y su carrera.
- **Llamada a la acción y pie de página.** Un bloque de color claro contrasta con el pie de página oscuro y concentra la última acción de la página.

El diseño inclusivo se refleja en la jerarquía tipográfica, en el contraste entre el texto y el fondo de cada sección, en el uso de texto junto con el color para comunicar el estado y en la estructura predecible de las secciones, que facilita la lectura con lector de pantalla.

<img src="assets/mockup/01-navegacion.png" width="1000">
<img src="assets/mockup/02-hero.png" width="1000">
<img src="assets/mockup/03-problema.png" width="1000">
<img src="assets/mockup/04-plataforma.png" width="1000">
<img src="assets/mockup/05-proceso.png" width="1000">
<img src="assets/mockup/06-perfiles.png" width="1000">
<img src="assets/mockup/07-equipo.png" width="1000">
<img src="assets/mockup/08-preguntas.png" width="1000">
<img src="assets/mockup/09-llamada-accion.png" width="1000">
<img src="assets/mockup/10-footer.png" width="1000">

<a id="44-web-applications-uxui-design"></a>
## 4.4. Web Applications UX/UI Design.

En esta sección se presenta el diseño de la Frontend Web Application de FleetSafe. El punto de partida son las decisiones establecidas en las secciones 4.1 y 4.2: el design system, la retícula de 4 px, la paleta de estado operativo y los sistemas de organización y navegación definidos para cada rol.

**Criterio de diseño: cada producto se diseña primero en el dispositivo desde el que se usa.** La Web Application tiene dos audiencias con contextos de uso opuestos. El **conductor** la utiliza de pie junto al vehículo, de madrugada, con una sola mano libre y con prisa; sus vistas se diseñan primero para **Mobile 390 px**. El **supervisor de flota** trabaja sentado ante un monitor revisando una flota completa; sus vistas se diseñan primero para **Desktop 1280 px**. Cada una se adapta después al otro extremo, conforme a los patrones establecidos en la sección 4.1.2.

Se han diseñado **catorce vistas** que cubren los recorridos completos de ambos roles, además de la administración de documentos e incidencias.

<a id="441-web-applications-wireframes"></a>
### 4.4.1. Web Applications Wireframes.

Se presentan las **catorce vistas** en baja fidelidad. Los wireframes establecen la estructura, la jerarquía visual y la disposición de los elementos de cada vista **sin recurrir al color de marca ni al color semántico**. Trabajar primero en baja fidelidad permite verificar que la información se ordena correctamente por sí sola: si una vista se entiende en escala de grises, se entenderá también con color.

Esta comprobación tiene además una función de **diseño inclusivo**. La condición operativa del vehículo —`Enabled`, `Observed`, `Not Enabled`— es la información más importante del producto, y en los wireframes se lee únicamente por su etiqueta de texto. Eso confirma que un usuario con deficiencia en la percepción del color puede operar la plataforma sin pérdida de información, requisito que la sección 4.1.1 establece como decisión de diseño.

#### Flujo del conductor — Mobile 390 px

| | | |
|:---:|:---:|:---:|
| <img src="assets/webapp/wireframes/01-sign-in-mobile.png" alt="Wireframe de la vista de inicio de sesión en móvil" width="260"> | <img src="assets/webapp/wireframes/02-assigned-vehicle-mobile.png" alt="Wireframe de la vista del vehículo asignado en móvil" width="260"> | <img src="assets/webapp/wireframes/03-inspection-checklist-mobile.png" alt="Wireframe del checklist de inspección en móvil" width="260"> |
| **Sign in** | **My assigned vehicle** | **Inspection checklist** |
| <img src="assets/webapp/wireframes/04-observation-evidence-mobile.png" alt="Wireframe del registro de observación y evidencia en móvil" width="260"> | <img src="assets/webapp/wireframes/05-summary-mobile.png" alt="Wireframe del resumen de la inspección en móvil" width="260"> | <img src="assets/webapp/wireframes/06-result-mobile.png" alt="Wireframe del resultado de la inspección en móvil" width="260"> |
| **Observation and evidence** | **Summary** | **Result** |

Las seis vistas cubren el recorrido completo de la inspección preoperacional, de principio a fin.

#### Flujo del supervisor — Desktop 1280 px

<img src="assets/webapp/wireframes/07-fleet-dashboard-desktop.png" alt="Wireframe del tablero de flota en escritorio" width="1000">

**Fleet dashboard.** La jerarquía sitúa primero el resumen por condición operativa y después el detalle por vehículo, conforme al principio de *surfacing the summary before the detail* establecido en 4.1.1.

<img src="assets/webapp/wireframes/08-vehicle-detail-desktop.png" alt="Wireframe del detalle de vehículo en escritorio" width="1000">

**Vehicle detail.** Presenta la ficha del vehículo, su conductor asignado y el estado de sus documentos, con el historial de inspecciones organizado en pestañas.

<img src="assets/webapp/wireframes/09-inspection-detail-desktop.png" alt="Wireframe del detalle de una inspección en escritorio" width="1000">

**Inspection detail.** El bloque superior explica **por qué** el vehículo no está habilitado, citando la regla concreta que se aplicó.

<img src="assets/webapp/wireframes/10-lift-block-desktop.png" alt="Wireframe del diálogo de levantamiento de bloqueo" width="1000">

**Lift block.** Diálogo modal sobre velo, con la justificación como campo obligatorio.

<img src="assets/webapp/wireframes/11-inspection-history-desktop.png" alt="Wireframe del historial de inspecciones en escritorio" width="1000">

**Inspection history.** Vista de auditoría, con filtros acumulativos y el recuento de excepciones autorizadas.

<img src="assets/webapp/wireframes/13-documents-desktop.png" alt="Wireframe de la vista de documentos vehiculares en escritorio" width="1000">

**Documents.** Control de vigencia documental, ordenado por proximidad al vencimiento.

<img src="assets/webapp/wireframes/14-incidents-desktop.png" alt="Wireframe de la vista de incidencias en escritorio" width="1000">

**Incidents.** Seguimiento de las incidencias detectadas, con el detalle de la acción correctiva y la reparación programada bajo el listado.

#### Vista del supervisor adaptada a Mobile

<img src="assets/webapp/wireframes/12-fleet-mobile.png" alt="Wireframe del listado de flota adaptado a móvil" width="300">

**Fleet.** Muestra la adaptación declarada en la sección 4.1.2: el listado que en escritorio es una tabla con columnas ordenables se convierte en tarjetas apiladas, una por vehículo, porque una tabla de seis columnas no resulta operable a 390 px. La navegación lateral se sustituye por una barra inferior de cuatro destinos.

<a id="442-web-applications-wireflow-diagrams"></a>
### 4.4.2. Web Applications Wireflow Diagrams.

Los wireflows muestran el recorrido que sigue el usuario para alcanzar un User goal, representando **cada cambio de pantalla como un paso con el wireframe del nuevo estado**. La flecha entre dos pasos nombra la acción que provoca la transición.

Los wireframes empleados son exactamente los mismos de la sección 4.4.1, de modo que ambos artefactos no pueden divergir: una modificación en una vista se refleja en los dos.

#### Wireflow 1 — Driver: realizar la inspección preoperacional

**User goal.** Como conductor, deseo registrar el estado del vehículo asignado antes de iniciar la operación. Corresponde a las User Stories US17 a US21.

<img src="assets/webapp/wireflows/01-driver-inspection.png" alt="Wireflow del recorrido de inspección preoperacional del conductor, en seis pasos" width="1000">

El recorrido recoge el caso **más exigente**, no el más favorable: el conductor detecta una falla en el sistema de frenos, el sistema le exige observación y evidencia fotográfica antes de continuar, y la inspección termina con el vehículo no habilitado. El paso 4 regresa al checklist, lo que evidencia que el registro de una observación no interrumpe la secuencia.

#### Wireflow 2 — Fleet Supervisor: saber qué vehículos pueden operar

**User goal.** Como supervisor, deseo identificar qué unidades pueden operar y conocer el motivo cuando alguna no puede. Corresponde a US25 y US35.

<img src="assets/webapp/wireflows/02-supervisor-fleet-status.png" alt="Wireflow del recorrido de consulta de la condición de la flota, en tres pasos" width="1000">

Tres pasos bastan para pasar de la visión general de la flota a la regla concreta que bloqueó un vehículo. Esa brevedad es deliberada: es la consulta que el supervisor realiza a primera hora, todos los días.

#### Wireflow 3 — Fleet Supervisor: levantar el bloqueo de un vehículo

**User goal.** Como supervisor, deseo autorizar la salida de un vehículo no habilitado cuando la operación no puede esperar, dejando constancia. Sostiene la Estrategia 2 de la sección 2.1.2.

<img src="assets/webapp/wireflows/03-supervisor-lift-block.png" alt="Wireflow del recorrido de levantamiento de bloqueo, en tres pasos" width="1000">

El tercer paso no es decorativo: cierra el recorrido mostrando la excepción ya registrada en el historial de auditoría. Es la contrapartida que hace aceptable permitir la excepción, y el usuario la ve antes de autorizar.

<a id="443-web-applications-mock-ups"></a>
### 4.4.3. Web Applications Mock-ups.

Los mock-ups aplican sobre los wireframes anteriores el **design system** definido en la sección 4.1: la paleta de marca, los colores de estado operativo verificados contra WCAG 2.1 AA, la escala tipográfica de Roboto, la retícula de espaciado de 4 px y los componentes de Angular Material.

Se incorporan además dos elementos que los wireframes no representan: el **selector de idioma** `EN · ES` en la barra superior, conforme al sistema de navegación de la sección 4.2.5, y la **codificación cromática del estado operativo**, que acompaña siempre a la etiqueta de texto y nunca la sustituye.

#### Flujo del conductor — Mobile 390 px

| | | |
|:---:|:---:|:---:|
| <img src="assets/webapp/mockups/01-sign-in-mobile.png" alt="Mock-up de la vista de inicio de sesión en móvil" width="260"> | <img src="assets/webapp/mockups/02-assigned-vehicle-mobile.png" alt="Mock-up de la vista del vehículo asignado en móvil" width="260"> | <img src="assets/webapp/mockups/03-inspection-checklist-mobile.png" alt="Mock-up del checklist de inspección en móvil" width="260"> |
| **Sign in** | **My assigned vehicle** | **Inspection checklist** |
| <img src="assets/webapp/mockups/04-observation-evidence-mobile.png" alt="Mock-up del registro de observación y evidencia en móvil" width="260"> | <img src="assets/webapp/mockups/05-summary-mobile.png" alt="Mock-up del resumen de la inspección en móvil" width="260"> | <img src="assets/webapp/mockups/06-result-mobile.png" alt="Mock-up del resultado de la inspección en móvil" width="260"> |
| **Observation and evidence** | **Summary** | **Result** |

En el **checklist** el selector segmentado `OK · Obs. · Fail` mide 48 × 48 px, la medida mínima que establece la sección 4.1.2. No es un detalle menor: el conductor lo pulsa cuarenta y dos veces seguidas, con guantes y sin detenerse a mirar.

La vista **Result** emplea el tono definido en 4.1.1 —serio, respetuoso y sereno—: describe la condición del vehículo, no evalúa al conductor, y explica el paso siguiente en lugar de alarmar.

#### Flujo del supervisor — Desktop 1280 px

<img src="assets/webapp/mockups/07-fleet-dashboard-desktop.png" alt="Mock-up del tablero de flota en escritorio" width="1000">

<img src="assets/webapp/mockups/08-vehicle-detail-desktop.png" alt="Mock-up del detalle de vehículo en escritorio" width="1000">

<img src="assets/webapp/mockups/09-inspection-detail-desktop.png" alt="Mock-up del detalle de una inspección en escritorio" width="1000">

<img src="assets/webapp/mockups/10-lift-block-desktop.png" alt="Mock-up del diálogo de levantamiento de bloqueo" width="1000">

<img src="assets/webapp/mockups/11-inspection-history-desktop.png" alt="Mock-up del historial de inspecciones en escritorio" width="1000">

<img src="assets/webapp/mockups/13-documents-desktop.png" alt="Mock-up de la vista de documentos vehiculares en escritorio" width="1000">

<img src="assets/webapp/mockups/14-incidents-desktop.png" alt="Mock-up de la vista de incidencias en escritorio" width="1000">

#### Vistas del supervisor adaptadas a Mobile

<img src="assets/webapp/mockups/12-fleet-mobile.png" alt="Mock-up del listado de flota adaptado a móvil" width="300">

El botón **Authorize departure** del diálogo de levantamiento de bloqueo es el único elemento del producto que emplea el color destructivo. Esa excepción es deliberada: señala que la acción interrumpe el control preventivo y quedará registrada con el nombre de quien la autoriza.

<a id="444-web-applications-user-flow-diagrams"></a>
### 4.4.4. Web Applications User Flow Diagrams.

Los User Flow Diagrams describen, para cada User goal, el recorrido que sigue el usuario en la Web Application. Hay un diagrama por cada User goal y cada uno se plantea desde el User Persona que lo persigue (sección 2.3.1): el **administrador** José Ramirez, la **supervisora de flota** Alessandra Nova y el **conductor** Álvaro Torres. Los diagramas usan los mock-ups de la sección 4.4.3 y, cuando existe, derivan del wireflow de la sección 4.4.2 que recorre las mismas pantallas.

A diferencia de los wireflows, que muestran **qué ve** el usuario en cada paso, los user flows muestran **qué decide el sistema** y qué ocurre cuando una condición no se cumple. El **happy path**, en verde, lleva al usuario a cumplir su objetivo. Cada **unhappy path**, en rojo y con línea discontinua, muestra la causa del problema y cómo el usuario retoma el flujo o abandona el recorrido. Los rechazos del sistema que aparecen en los unhappy paths corresponden a los escenarios de las User Stories de la sección 3.1. Los nombres de botones y etiquetas se escriben entre « » tal como aparecen en los mock-ups, que están en inglés.

**Leyenda**

<p align="center"><a href="assets/webapp/user-flows/00-legend.png"><img src="assets/webapp/user-flows/00-legend.png" alt="Leyenda de los User Flow Diagrams" width="340"></a></p>

Cada tipo de nodo tiene su propio color y forma, tomados de los colores definidos en la sección 4.1.1. El color acompaña siempre al texto y nunca lo reemplaza, de modo que el diagrama se lee igual sin distinguir los colores.

| Elemento | Significado |
|:---|:---|
| Pantalla con borde azul | Mock-up de la vista en la que se encuentra el usuario |
| Recuadro gris | Acción que ejecuta el usuario |
| Recuadro azul claro | Paso que ejecuta el sistema |
| Rombo ámbar | Condición que decide el camino |
| Flecha verde continua | Happy path |
| Recuadro rojo con flecha discontinua | Unhappy path: mensaje o estado de error |
| Recuadro verde | Fin: objetivo cumplido |
| Recuadro rojo con borde grueso | Fin: el flujo termina con el vehículo no habilitado |
| Recuadro gris oscuro | Fin alternativo: el usuario abandona el flujo |

#### Administrador — José Ramirez (Desktop 1280 px)

**Goal 1: Consolidar el estado de la flota antes de despachar.**

**User Goal:** Como administrador de la empresa, deseo ver el estado de mi flota al empezar la jornada para decidir qué unidades salen a operar y cuáles no. Corresponde a las User Stories US13 y US25 y deriva del Wireflow 2.

<p align="center"><a href="assets/webapp/user-flows/01-admin-fleet-overview.png"><img src="assets/webapp/user-flows/01-admin-fleet-overview.png" alt="User flow: consolidar el estado de la flota antes de despachar" width="520"></a></p>

**Happy path.** En «Fleet», el administrador revisa los contadores por condición operativa. Si hay vehículos «Not Enabled», presiona «View detail» en uno de ellos y, en «Vehicle detail», identifica la unidad, su conductor y sus documentos, y la excluye del despacho. Si no hay ninguno y tampoco hay vehículos «Not inspected», confirma el despacho de la flota.

**Unhappy paths.**

- **Vehículos sin inspección:** si hay unidades «Not inspected», el administrador no puede confirmarlas. Solicita al supervisor que verifique su inspección antes de despachar.

**Goal 2: Auditar las inspecciones de un vehículo y exportar el historial.**

**User Goal:** Como administrador, deseo consultar el historial de inspecciones y de excepciones de un vehículo y exportarlo para responder a las auditorías de mis clientes. Corresponde a las User Stories US35 y US36.

<p align="center"><a href="assets/webapp/user-flows/02-admin-inspection-audit.png"><img src="assets/webapp/user-flows/02-admin-inspection-audit.png" alt="User flow: auditar las inspecciones de un vehículo y exportar el historial" width="420"></a></p>

**Happy path.** En «Inspection history», el administrador elige «Vehicle», «From», «To» y «Result» y presiona «Apply». Como el rango es válido y hay inspecciones, revisa los contadores y las filas con «Yes» en «Exception», presiona «Export PDF» y el sistema genera el PDF del historial filtrado, que le sirve de respaldo en una auditoría.

**Unhappy paths.**

- **Rango de fechas inválido:** el filtro marca el rango y no se aplica; el administrador corrige las fechas.
- **Sin resultados:** la tabla queda vacía; el administrador amplía el rango o cambia el filtro.

#### Supervisor de flota — Alessandra Nova (Desktop 1280 px y Mobile 390 px)

**Goal 1: Conocer por qué un vehículo no está habilitado.**

**User Goal:** Como supervisora de flota, deseo conocer la regla y los hallazgos que dejaron un vehículo sin habilitar para decidir qué hacer con él. Corresponde a las User Stories US24 y US35 y deriva del Wireflow 2.

<p align="center"><a href="assets/webapp/user-flows/03-supervisor-block-reason.png"><img src="assets/webapp/user-flows/03-supervisor-block-reason.png" alt="User flow: conocer por qué un vehículo no está habilitado" width="420"></a></p>

**Happy path.** En «Vehicle detail», la supervisora abre la inspección más reciente con «View». «Inspection detail» muestra, en «Why it is not enabled», la regla aplicada y los hallazgos con su evidencia. Con esa información decide: si la operación puede esperar, mantiene el bloqueo y gestiona la incidencia y la reparación; si no puede esperar, evalúa autorizar la salida con una excepción (Goal 2).

**Unhappy paths.**

- **Vehículo sin inspecciones:** la pestaña «Inspections» está vacía. El vehículo no está habilitado ni bloqueado, simplemente aún no ha sido evaluado.

**Goal 2: Levantar el bloqueo de un vehículo dejando constancia.**

**User Goal:** Como supervisora de flota, deseo autorizar la salida de un vehículo no habilitado cuando la operación no puede esperar, dejando registrado quién lo autorizó y por qué. Deriva del Wireflow 3 y sostiene la Estrategia 2 de la sección 2.1.2.

<p align="center"><a href="assets/webapp/user-flows/04-supervisor-lift-block.png"><img src="assets/webapp/user-flows/04-supervisor-lift-block.png" alt="User flow: levantar el bloqueo de un vehículo dejando constancia" width="400"></a></p>

**Happy path.** Desde «Vehicle detail» de un vehículo «Not Enabled», la supervisora presiona «Lift block». El diálogo muestra el motivo del bloqueo y advierte que la excepción quedará registrada con su nombre. Escribe el motivo en «Reason» y presiona «Authorize departure». El sistema registra la excepción con el motivo y el responsable, y el vehículo pasa a «Enabled». El recorrido termina en «Inspection history», donde la excepción aparece con «Yes» en «Exception» y el nombre en «Authorized by».

**Unhappy paths.**

- **Rol sin permiso:** la acción «Lift block» no está disponible; solo un supervisor o un administrador puede autorizar.
- **Motivo vacío:** «Reason» es obligatorio. El diálogo lo marca y no autoriza la salida hasta que se escriba.
- **Cancelar:** con «Cancel» el diálogo se cierra, el vehículo sigue «Not Enabled» y no se registra ninguna excepción.

**Goal 3: Mantener vigente la documentación de la flota.**

**User Goal:** Como supervisora de flota, deseo detectar los documentos próximos a vencer y actualizarlos para que ningún vehículo opere con documentos vencidos. Corresponde a las User Stories US32 a US34.

<p align="center"><a href="assets/webapp/user-flows/05-supervisor-documents.png"><img src="assets/webapp/user-flows/05-supervisor-documents.png" alt="User flow: mantener vigente la documentación de la flota" width="420"></a></p>

**Happy path.** En «Documents», la supervisora elige «Document type» y «Status» y presiona «Apply». Si hay documentos «Expiring» o «Expired», presiona «Update» en el documento y registra la nueva fecha de vencimiento. Como la fecha es posterior a la actual, el sistema la guarda, recalcula el estado de vigencia a «Valid» y el documento deja de aparecer entre los que vencen.

**Unhappy paths.**

- **Documentación vigente:** si no hay documentos «Expiring» ni «Expired», el recorrido termina sin acción.
- **Fecha anterior a la actual:** el sistema guarda el cambio y marca el documento como «Expired». El supervisor registra después la fecha del documento renovado.

**Goal 4: Dar seguimiento a las incidencias de la flota.**

**User Goal:** Como supervisora de flota, deseo revisar las incidencias abiertas y registrar la acción correctiva aplicada para resolverlas. Corresponde a las User Stories US28 a US30.

<p align="center"><a href="assets/webapp/user-flows/06-supervisor-incidents.png"><img src="assets/webapp/user-flows/06-supervisor-incidents.png" alt="User flow: dar seguimiento a las incidencias de la flota" width="420"></a></p>

**Happy path.** En «Incidents», la supervisora elige «Severity», «Status» y «Origin» y presiona «Apply». Abre una incidencia y registra la acción correctiva. Como la incidencia no estaba resuelta, el sistema guarda la acción y actualiza el estado, y el detalle muestra la acción correctiva y el nuevo estado.

**Unhappy paths.**

- **Sin resultados:** la lista queda vacía; la supervisora cambia el filtro.
- **Incidencia ya resuelta:** el sistema rechaza el cambio porque la incidencia se encuentra cerrada.

**Goal 5: Consultar la condición de la flota desde el teléfono.**

**User Goal:** Como supervisora de flota, deseo consultar la condición de una unidad desde mi teléfono para decidir sin volver a mi escritorio. Corresponde a las User Stories US13 y US25 y usa la vista adaptada a móvil de la sección 4.1.2.

<p align="center"><a href="assets/webapp/user-flows/07-supervisor-fleet-mobile.png"><img src="assets/webapp/user-flows/07-supervisor-fleet-mobile.png" alt="User flow: consultar la condición de la flota desde el teléfono" width="380"></a></p>

**Happy path.** En «Fleet», la supervisora escribe la placa, la marca o el modelo en «Search», o toca una de las condiciones. Si hay vehículos que coinciden, revisa la tarjeta de cada uno con su condición, su conductor y la hora de su inspección.

**Unhappy paths.**

- **Sin coincidencias:** no se muestra ninguna tarjeta; la supervisora cambia la búsqueda.

#### Conductor — Álvaro Torres (Mobile 390 px)

**Goal 1: Iniciar sesión y ver el vehículo asignado.**

**User Goal:** Como conductor, deseo acceder a la plataforma y ver el vehículo que tengo asignado para empezar mi inspección. Corresponde a las User Stories US09 y US17.

<p align="center"><a href="assets/webapp/user-flows/08-driver-sign-in.png"><img src="assets/webapp/user-flows/08-driver-sign-in.png" alt="User flow: iniciar sesión y ver el vehículo asignado" width="420"></a></p>

**Happy path.** El conductor ingresa su correo y su contraseña en «Sign in». Como las credenciales son correctas y tiene un vehículo asignado, llega a «My assigned vehicle», donde ve su vehículo, su condición y el botón «Start inspection».

**Unhappy paths.**

- **Credenciales incorrectas:** el sistema rechaza el acceso y muestra un mensaje de error; el conductor permanece en «Sign in».
- **Sin vehículo asignado:** el sistema informa que no tiene vehículo asignado y el conductor contacta a su supervisor.

**Goal 2: Registrar el estado de los elementos de la inspección.**

**User Goal:** Como conductor, deseo registrar el estado de cada elemento del vehículo para documentar las condiciones que encuentro antes de operar. Corresponde a las User Stories US17 y US18 y deriva del Wireflow 1.

<p align="center"><a href="assets/webapp/user-flows/09-driver-checklist.png"><img src="assets/webapp/user-flows/09-driver-checklist.png" alt="User flow: registrar el estado de los elementos de la inspección" width="460"></a></p>

**Happy path.** En «My assigned vehicle», el conductor presiona «Start inspection» y llega a «Inspection checklist». Marca «OK» en cada elemento conforme. Mientras falten elementos, repite el registro. Cuando los 42 tienen resultado, pasa al resumen.

**Unhappy paths.**

- **Elemento no conforme:** si marca «Obs.» o «Fail», el sistema solicita una observación y evidencia, y el recorrido continúa en el Goal 3.

**Goal 3: Registrar una observación con evidencia fotográfica.**

**User Goal:** Como conductor, deseo describir y fotografiar una condición insegura para respaldar lo que reporto. Corresponde a las User Stories US19 y US20 y deriva del Wireflow 1.

<p align="center"><a href="assets/webapp/user-flows/10-driver-observation-evidence.png"><img src="assets/webapp/user-flows/10-driver-observation-evidence.png" alt="User flow: registrar una observación con evidencia fotográfica" width="360"></a></p>

**Happy path.** Al marcar «Fail» en un elemento, la aplicación abre «Observation and evidence». El conductor describe la condición, adjunta las fotografías y presiona «Save and continue». Vuelve al checklist con el elemento registrado y las fotografías guardadas.

**Unhappy paths.**

- **Observación vacía o foto inválida:** el sistema rechaza el registro: la observación no puede estar vacía o la foto tiene un formato no permitido. El conductor completa los datos y vuelve a guardar.

**Goal 4: Finalizar la inspección y saber si el vehículo puede operar.**

**User Goal:** Como conductor, deseo enviar mi inspección y conocer de inmediato si el vehículo puede salir. Corresponde a las User Stories US21, US23 y US24 y deriva del Wireflow 1.

<p align="center"><a href="assets/webapp/user-flows/11-driver-submit-result.png"><img src="assets/webapp/user-flows/11-driver-submit-result.png" alt="User flow: finalizar la inspección y saber si el vehículo puede operar" width="480"></a></p>

**Happy path.** En «Summary», el conductor revisa los contadores y presiona «Submit inspection». Como todos los elementos tienen resultado, el sistema evalúa cada uno con las reglas de la empresa y toma el impacto más restrictivo. El diagrama sigue el caso más exigente, un impacto bloqueante: la pantalla «Result» muestra el vehículo «Not Enabled», se registra la incidencia y se notifica al supervisor. Si el impacto es «Observed» o no hay ninguno, el vehículo queda «Observed» o «Enabled» y el conductor puede operar.

**Unhappy paths.**

- **Inspección incompleta:** el sistema rechaza el envío e indica los elementos pendientes; el conductor regresa al checklist.
- **Vehículo no habilitado:** la inspección termina con el resultado «Not Enabled». No es un error del sistema, sino la información que el conductor necesita: no inicia la operación hasta recibir instrucciones.
  <a id="45-web-applications-prototyping"></a>
## 4.5. Web Applications Prototyping.

Los prototipos de FleetSafe se diseñaron alrededor de una pregunta central: «¿este vehículo cumple las condiciones para operar?». Las decisiones de interacción responden a ella y replican la arquitectura de información de las secciones 4.2 y 4.4. Para supervisión hay tres niveles: resumen de flota, listado y detalle. Para el conductor hay una secuencia guiada de inspección. Los recorridos coinciden con los paths de los User Flow Diagrams y se presentan en dos aplicaciones: Desktop (supervisión) y Mobile Web Browser (conductor y consulta de supervisión).

**Prototipo en Figma:** [Prototyping-Web-Application](https://www.figma.com/design/zJl09gpQ5zdqiWawl4wTRf/Prototyping-Web-Application?node-id=0-1&t=4UY72g6EkTEAMUG6-1)

**Cómo leer las figuras.** Cada pantalla es un *estado* de la aplicación. Las flechas indican la acción que lleva al siguiente estado; las flechas rojas discontinuas indican una variante de error o validación.

**Sistema de navegación y tipos de interacción.** Desktop usa navegación jerárquica por módulos con barra lateral y ruta de contexto. Mobile usa navegación lineal por pasos, con un botón de retorno en cada pantalla. Las interacciones empleadas son formularios, filtros, tarjetas, checklist, adjuntos simulados y diálogos de confirmación.

**Desktop · Supervisión de flota.**

Recorrido principal: Iniciar sesión → Resumen de flota → Flota no habilitada → Detalle del vehículo → Detalle de inspección → Incidencias → Acción correctiva registrada.


![Figura 1. Desktop · Supervisión de flota:](assets/webapp/web-app-prototyping/fig-1-desktop-supervision-flota.png)

*Figura 1. Desktop · Supervisión de flota: inicio de sesión, resumen de flota, flota no habilitada y módulos de consulta (Documentos e Historial).*

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| 1 | Iniciar sesión | Pulsa «Iniciar sesión» | Resumen de flota |
| 1b | Credenciales incorrectas (variante) | Ingresa datos erróneos y ve el mensaje de error | Iniciar sesión (reintentar) |
| 2 | Resumen de flota | Selecciona el filtro «No habilitados» | Flota no habilitada |
| 3 | Flota no habilitada | Pulsa «Ver detalle» en FS-032 | Detalle del vehículo |


![Figura 2-Desktop-Del bloqueo a la decisión: detalle del vehículo](assets/webapp/web-app-prototyping/fig-2-desktop-bloqueo-y-excepcion.png)

*Figura 2. Desktop · Del bloqueo a la decisión: detalle del vehículo, inspección, incidencia con acción correctiva y autorización de excepción con justificación.*

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| 4 | Detalle del vehículo (FS-032, no habilitado) | Pulsa «Ver inspección» | Detalle de inspección |
| 5 | Detalle de inspección (falla crítica en frenos) | Pulsa «Gestionar incidencia» | Incidencias |
| 6 | Incidencias (INC-032, abierta) | Pulsa «Registrar y resolver» | Acción correctiva registrada |

Resolver la incidencia **no habilita** el vehículo automáticamente.

Recorrido alternativo (autorizar una excepción): Detalle del vehículo → Levantar bloqueo → Justificar → Autorizar salida → Historial → Flota actualizada → Vehículo habilitado.

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| A | Detalle del vehículo | Pulsa «Levantar bloqueo» | Autorizar una excepción |
| B | Autorizar una excepción (sin motivo) | Intenta autorizar con el campo vacío | Validación: «Escribe una justificación antes de autorizar» |
| C | Autorizar una excepción (con motivo) | Escribe la justificación y pulsa «Autorizar salida» | Excepción registrada (Historial de inspecciones) |
| D | Excepción registrada | Pulsa «Volver a flota» | Flota tras autorización (0 no habilitadas) |
| E | Flota tras autorización | Pulsa «Ver vehículo» | Vehículo habilitado por excepción |

La excepción queda en el historial con el nombre de quien la autorizó y la inspección original se conserva para auditoría. Los módulos Documentos e Historial de inspecciones se consultan desde la barra lateral en cualquier momento.

**Mobile · Supervisión.**

Recorrido: Acceso por rol → Flota → Filtro → Motivo del bloqueo.

![Figura 3. Mobile  Supervisión](assets/webapp/web-app-prototyping/fig-3-mobile-supervision.png)

*Figura 3. Mobile · Supervisión: acceso, flota en tarjetas, filtro «No habilitados» y motivo del bloqueo.*

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| 1 | Iniciar sesión como supervisora | Pulsa «Iniciar sesión» | Mi flota (supervisión) |
| 2 | Mi flota: tres tarjetas con su estado | Pulsa el filtro «No habilitados» | Flota filtrada |
| 3 | Flota filtrada: una tarjeta (FS-032) | Pulsa «Ver motivo» | Detalle del bloqueo |
| 4 | Detalle del bloqueo: falla, regla aplicada y resumen de la inspección | Pulsa «Volver a mi flota» | Mi flota |

Desde cualquier pantalla se puede cambiar al recorrido del conductor.

**Mobile · Inspección del conductor.**

Recorrido: Acceso → Vehículo asignado → Checklist → Evidencia → Resumen → Resultado.

![Figura 4. Mobile · Inspección del conductor ](assets/webapp/web-app-prototyping/fig-4-mobile-conductor-checklist-evidencia.png)

*Figura 4. Mobile · Inspección del conductor (parte 1): acceso, vehículo asignado, checklist y registro de un hallazgo con observación y evidencia, con sus validaciones.*

| Paso | Estado (pantalla)                         | Acción del usuario                  | Siguiente estado                                      |
|------|-------------------------------------------|-------------------------------------|-------------------------------------------------------|
| 1    | Iniciar sesión                            | Pulsa «Entrar con datos de ejemplo» | Vehículo asignado                                     |
| 1b   | Validación de acceso (variante)           | Pulsa «Probar acceso incorrecto»    | Mensaje de error; reintentar                          |
| 2    | Vehículo asignado (FS-032)                | Pulsa «Iniciar inspección»          | Checklist                                             |
| 3    | Checklist: elemento crítico (frenos)      | Elige OK, Obs. o Falla              | Resumen (OK) u Observación y evidencia (Obs. o Falla) |
| 3b   | Validación de envío incompleto (variante) | Pulsa «Intentar                     |                                                       |

![Figura 5. Mobile · Inspección del conductor](assets/webapp/web-app-prototyping/fig-5-mobile-conductor-resultados.png))

*Figura 5. Mobile · Inspección del conductor (parte 2): resumen, envío y resultado de la inspección, con las variantes Habilitado y Observado.*

La inspección termina de dos formas según lo registrado en el checklist. La fila superior de la figura muestra el resultado conforme y la inferior, la observación no bloqueante.

**Variante 1: resultado conforme (fila superior).** Se llega desde el checklist cuando todos los elementos están en OK.

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| 1 | Revisa antes de enviar: 42 / 42 registrados, 0 no conformes | Pulsa «Enviar inspección» (o «Cambiar respuesta» para volver) | Inspección enviada |
| 2 | Inspección enviada: **Habilitado**, cumple las condiciones para operar | Pulsa «Volver a mi vehículo» | Mi vehículo |
| 3 | Mi vehículo: FS-032 habilitado | Pulsa «Consultar resultado» o «Cerrar sesión» | Resultado de la inspección o fin de sesión |

**Variante 2: observación no bloqueante (fila inferior).** Se llega desde el checklist cuando el conductor elige «Obs.» en un elemento.

| Paso | Estado (pantalla) | Acción del usuario | Siguiente estado |
|---|---|---|---|
| 1 | Observación y evidencia (sin adjunto) | Pulsa «Añadir datos de muestra» | Observación con evidencia adjunta |
| 2 | Observación con evidencia (frenos-032.jpg) | Pulsa «Guardar y continuar» | Checklist con hallazgo guardado |
| 3 | Checklist completo: 42 / 42 elementos registrados | Pulsa «Revisar resumen» | Revisa antes de enviar |
| 4 | Revisa antes de enviar: 41 conformes · 1 observado | Pulsa «Enviar inspección» | Inspección enviada |
| 5 | Inspección enviada: **Observado**, requiere seguimiento preventivo | Pulsa «Volver a mi vehículo» | Mi vehículo |
| 6 | Mi vehículo: FS-032 observado, con seguimiento preventivo | Pulsa «Consultar resultado» o «Cerrar sesión» | Resultado de la inspección o fin de sesión |

El resultado depende de lo registrado en el checklist. El sistema aplica la regla de mayor impacto y el conductor llega a uno de tres estados:

| Condición | Estado final | Mensaje al conductor |
|---|---|---|
| 42 elementos conformes | **Habilitado** | Cumple las condiciones para operar |
| Observación sin impacto bloqueante | **Observado** | Requiere seguimiento preventivo; puede operar |
| Falla en un elemento crítico | **No habilitado** | No inicies la operación; se registra la incidencia y se notifica al supervisor |


**Recorridos del prototipo ejecutado.**

A continuación, se presentan las capturas y grabaciones de los recorridos principales de FleetSafe, que permiten visualizar la navegación y las interacciones de las interfaces Desktop y Mobile Web Browser.

### Desktop · Supervisión de flota

![Figura 6. Desktop · Prototipo ejecutado](assets/webapp/web-app-prototyping/desktop-prototipo.png)

*Figura 6. Desktop · Captura del prototipo ejecutado de supervisión de flota.*

> **Grabación del recorrido**
>
> [Consultar demostración de navegación — Desktop](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318309_upc_edu_pe/IQAHC0cpxYoETbt_2EIK-t2KAfA8uKJfYcW7kDDxAe5Pigg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=eqK4zj)

### Mobile · Inspección del conductor

![Figura 7. Mobile · Prototipo ejecutado del conductor](assets/webapp/web-app-prototyping/mobile-conductor-prototipo.png)

*Figura 7. Mobile · Captura del prototipo ejecutado del recorrido del conductor.*

> **Grabación del recorrido**
>
> [Consultar demostración de navegación — Mobile · Conductor](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318309_upc_edu_pe/IQDFCAbKa4PyT4IguA1acKfhAe0EZoL35V-10JOGG83vWEY?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Qco49p)

### Mobile · Supervisión

![Figura 8. Mobile · Prototipo ejecutado del supervisor](assets/webapp/web-app-prototyping/mobile-supervisor-prototipo.png)

*Figura 8. Mobile · Captura del prototipo ejecutado del recorrido de supervisión.*

> **Grabación del recorrido**
>
> [Consultar demostración de navegación — Mobile · Supervisor](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202318309_upc_edu_pe/IQBwJm3UfpypQ4N__qWSFSo5AdeUMehRre8GF6glRtf3Lt4?nav=eyJyZWZlcnJhbEFwcCI6Ik9uZURyaXZlRm9yQnVzaW5lc3MiLCJyZWZlcnJhbEFwcFBsYXRmb3JtIjoiV2ViIiwicmVmZXJyYWxNb2RlIjoiVmlldyIsInJlZmVycmFsVmlldyI6Ik15RmlsZXNMaW5rQ29weSJ9&e=38Zfjf)


---

<a id="46-domain-driven-software-architecture"></a>
## 4.6. Domain-Driven Software Architecture.

Para el diseño de la arquitectura de software de FleetSafe se ha considerado un enfoque orientado al dominio (Domain-Driven Design), identificando los sub-dominios que conforman el negocio del control preventivo y la habilitación operativa de vehículos de transporte de carga.

A partir del Ubiquitous Language y del proceso de Big Picture EventStorming, se identificaron los siguientes sub-dominios:

| Sub-dominio | Tipo | Descripción |
|:---|:---|:---|
| **Inspección Preoperacional** | Core | Gestión del registro de inspecciones realizadas por los conductores sobre los vehículos asignados, incluyendo elementos de inspección, resultados, observaciones y evidencias. |
| **Evaluación y Habilitación** | Core | Procesamiento de los resultados de inspección mediante reglas de evaluación para determinar la condición operativa del vehículo (habilitado, observado o no habilitado). |
| **Gestión de Vehículos y Flota** | Soporte | Administración de la información de los vehículos que conforman la flota, incluyendo sus características y estado. |
| **Gestión de Incidencias** | Soporte | Registro, seguimiento y resolución de incidencias detectadas en los vehículos. |
| **Documentación Vehicular** | Soporte | Control de la vigencia de documentos asociados a los vehículos. |
| **Gestión de Usuarios y Roles** | Genérico | Administración de usuarios, roles y autenticación en la plataforma. |
| **Suscripciones** | Soporte | Catálogo de planes y suscripción de la empresa a la plataforma. |

<a id="461-design-level-event-storming"></a>
### 4.6.1. Design-level Event Storming.

Proceso del Design-Level event storming

Paso 1: Partimos del Big Picture Event Storming como base.

<br>**Unstructure Exploration**
<img src="assets/bigPictureEventStorming/open_bp_eventstorming.png" alt="Open EventStorming de FleetSafe" width="800">

Paso 2: Ordenamos los domain events

<img src="assets/designLevelEventStorming/designlevel-eventstorming2.png" alt="Paso 2 del Design-level Event Storming" width="800">

Paso 3: Se colocó dudas/posibles problemas a futuro sobre el dominio en algunas partes del flujo.
<img src="assets/designLevelEventStorming/designlevel-eventstorming3.png" alt=" paso 3 del designlevelES" width="800">

Paso 4: Exploramos que "pivotal events" pueden identificarse.

<img src="assets/designLevelEventStorming/designlevel-eventstorming4.png" alt=" paso 4 del designlevelES" width="800">

Paso 5: Se añadió comandos que desencadenen eventos y tambien agregamos sus actores

<img src="assets/designLevelEventStorming/designlevel-eventstorming5.1.png" alt=" paso 5 del designlevelES" width="800">
<img src="assets/designLevelEventStorming/designlevel-eventstorming5.2.png" alt=" paso 5 del designlevelES" width="800">

Paso 6: Se equipo añadió 'policies' o reglas de negocio que hacen que se ejecuten eventos de dominio

<img src="assets/designLevelEventStorming/designlevel-eventstorming6.1.png" alt=" paso 6 del designlevelES" width="800">
<img src="assets/designLevelEventStorming/designlevel-eventstorming6.2.png" alt=" paso 6 del designlevelES" width="800">

Paso 7: Se añadió read models, son la vista de datos o 'views' que ayudarán al usuario con la ejecución de comandos

<img src="assets/designLevelEventStorming/designlevel-eventstorming7.1.png" alt=" paso 7 del designlevelES" width="800">
<img src="assets/designLevelEventStorming/designlevel-eventstorming7.2.png" alt=" paso 7 del designlevelES" width="800">

Paso 8: Se identifico sistemas externos, tales como el servicio de guardado de imagenes en la nube, por ahora va como "Cloud Storage"

<img src="assets/designLevelEventStorming/designlevel-eventstorming8.0.png" alt=" paso 8 del designlevelES" width="800">

Paso 9: Se agregan los aggregates

<img src="assets/designLevelEventStorming/designlevel-eventstorming8.1.png" alt=" paso 9 del designlevelES" width="800">
<img src="assets/designLevelEventStorming/designlevel-eventstorming8.2.png" alt=" paso 9 del designlevelES" width="800">

Paso 10: Separamos por BOUNDED CONTEXT en los cuales algunos tienen un cierto tipo de relación medianto comando y domain.

<img src="assets/designLevelEventStorming/designlevel-eventstorming10.png" alt=" paso 10 del designlevelES" width="800">

---

#### Consolidación del modelo: Aggregates, Commands, Domain Events y Queries

Las capturas anteriores recogen el resultado de la sesión. A continuación se consolida por escrito lo identificado en ella, agrupado por bounded context, de modo que cada elemento del EventStorming pueda rastrearse hasta su clase en la sección 4.7.1 y hasta su tabla en la sección 4.8. Los seis primeros contextos provienen de la sesión; **Subscriptions** se incorporó en el Sprint 4.

**Notación.** El *aggregate* es la entidad que garantiza la consistencia de un grupo de objetos y es la única puerta de entrada a ellos. El *command* es la intención de un actor de cambiar el estado del sistema. El *domain event* es el hecho consumado, redactado en pasado, que se produce cuando un command se ejecuta con éxito. La *query* es una consulta que no modifica el estado.

##### Identity and Access

| | |
|:---|:---|
| **Aggregate** | `User` |
| **Commands** | `SignIn` · `RegisterUser` · `ChangeUserRole` · `DeactivateUser` |
| **Domain Events** | `UserSignedIn` · `UserRegistered` · `UserRoleChanged` · `UserDeactivated` |
| **Queries** | `GetUserById` · `GetUsersByCompany` · `GetAuthenticatedUserProfile` |

##### Fleet Management

| | |
|:---|:---|
| **Aggregates** | `Company` · `Fleet` · `Vehicle` · `Driver` |
| **Commands** | `RegisterVehicle` · `UpdateVehicle` · `RegisterDriver` · `AssignVehicleToDriver` · `CloseVehicleAssignment` · `ApplyAuthorizationResult` |
| **Domain Events** | `VehicleRegistered` · `VehicleUpdated` · `DriverRegistered` · `VehicleAssignedToDriver` · `VehicleAssignmentClosed` · `VehicleCurrentStatusChanged` |
| **Queries** | `GetVehicleById` · `GetVehiclesByFleet` · `GetVehiclesByStatus` · `GetVehicleAssignedToDriver` · `GetFleetSummary` |

El command `ApplyAuthorizationResult` no lo origina un actor humano: lo desencadena la *policy* descrita en el contexto Evaluation and Authorization, y es la única vía por la que `vehicles.current_status` puede modificarse.

##### Vehicle Documentation

| | |
|:---|:---|
| **Aggregates** | `DocumentType` · `VehicleDocument` |
| **Commands** | `RegisterVehicleDocument` · `UpdateVehicleDocument` · `RecalculateDocumentStatus` |
| **Domain Events** | `VehicleDocumentRegistered` · `VehicleDocumentUpdated` · `VehicleDocumentExpiringSoon` · `VehicleDocumentExpired` |
| **Queries** | `GetDocumentsByVehicle` · `GetExpiringDocuments` · `GetDocumentTypes` |

##### Pre-Operational Inspection

| | |
|:---|:---|
| **Aggregates** | `Inspection` · `InspectionItem` |
| **Commands** | `StartInspection` · `RegisterInspectionResult` · `AddObservation` · `AttachEvidence` · `CompleteInspection` |
| **Domain Events** | `InspectionStarted` · `InspectionResultRegistered` · `ObservationAdded` · `EvidenceAttached` · **`InspectionCompleted`** |
| **Queries** | `GetInspectionById` · `GetInspectionsByVehicle` · `GetInspectionsByDriver` · `GetActiveInspectionItems` |

`InspectionCompleted` es el **pivotal event** del dominio: es el hecho a partir del cual se dispara toda la cadena de evaluación y habilitación, y el que separa los dos contextos núcleo.

##### Evaluation and Authorization

| | |
|:---|:---|
| **Aggregates** | `Evaluation` · `OperationalAuthorization` · `EvaluationRule` |
| **Commands** | `EvaluateInspection` · `IssueOperationalAuthorization` · `LiftBlock` · `DefineEvaluationRule` · `DeactivateEvaluationRule` |
| **Domain Events** | `InspectionEvaluated` · `VehicleEnabled` · `VehicleObserved` · `VehicleNotEnabled` · `BlockLifted` · `EvaluationRuleDefined` |
| **Queries** | `GetCurrentAuthorization` · `GetAuthorizationHistoryByVehicle` · `GetEvaluationDetail` · `GetActiveEvaluationRules` · `GetOverridesByPeriod` |

##### Incident Management

| | |
|:---|:---|
| **Aggregates** | `Incident` · `IncidentType` |
| **Commands** | `ReportIncident` · `RegisterCorrectiveAction` · `ScheduleRepair` · `CompleteRepair` · `AddIncidentFollowUp` · `ResolveIncident` |
| **Domain Events** | `IncidentReported` · `CorrectiveActionRegistered` · `RepairScheduled` · `RepairCompleted` · `IncidentFollowUpAdded` · `IncidentResolved` |
| **Queries** | `GetIncidentById` · `GetOpenIncidentsByVehicle` · `GetIncidentsBySeverity` · `GetIncidentHistory` |

##### Subscriptions

| | |
|:---|:---|
| **Aggregate** | `Subscription` |
| **Commands** | `SubscribeCompany` · `CancelSubscription` · `CreateSubscriptionPayment` |
| **Domain Events** | En la versión actual este contexto no publica domain events. |
| **Queries** | `GetPlans` · `GetCurrentSubscriptionByCompanyId` |

Los planes no son un aggregate que se persista: forman un catálogo fijo (`PlanCatalog`). Free no tiene costo y cubre hasta 5 vehículos; Premium cuesta S/ 15 por vehículo al mes y cubre hasta 50; Enterprise se acuerda con ventas. Suscribirse a otro plan o a otra cantidad de vehículos cancela la suscripción activa y crea una nueva. Un plan de pago se cobra primero con Stripe, en modo de prueba: el backend inicia el pago, la Web Application lo confirma con el formulario de pago de Stripe, sin que los datos de la tarjeta lleguen al backend, y la suscripción solo se crea con un pago completado que corresponda al plan, a la cantidad de vehículos y a la empresa, y que no se haya usado antes.

##### Policies entre contextos

Las *policies* son las reglas que conectan un domain event de un contexto con un command de otro. Son las tres que cruzan fronteras y explican cómo se comunican los contextos sin acoplarse:

| Cuando ocurre | La política establece que | Y ejecuta el command |
|:---|:---|:---|
| `InspectionCompleted` | toda inspección completada debe evaluarse de forma automática | `EvaluateInspection` |
| `InspectionEvaluated` | el resultado de la evaluación determina la habilitación del vehículo | `IssueOperationalAuthorization` |
| `InspectionEvaluated` · `BlockLifted` | la condición operativa resultante debe reflejarse en el vehículo | `ApplyAuthorizationResult` |


<a id="462-software-architecture-context-diagram"></a>
### 4.6.2. Software Architecture Context Diagram.

El Context Diagram es el primer nivel del modelo C4 y muestra el sistema como un recuadro central, rodeado por sus usuarios y otros sistemas con los que interactúa. Para FleetSafe, este diagrama permite visualizar los actores externos y las relaciones principales con la plataforma.

El diagrama se ha elaborado con **Structurizr**, la herramienta indicada para el modelo C4. El modelo completo se mantiene como código en el archivo [`workspace.dsl`](../workspace.dsl) de este repositorio, de modo que los tres niveles del modelo se generan a partir de una única fuente y no pueden quedar desincronizados entre sí. A continuación se presenta el diagrama de contexto de FleetSafe:

<img src="assets/DDSoftwareArchitecture/c4/01-context.png" alt="Diagrama de contexto de FleetSafe" width="900">

**Explicación del diagrama:**

El diagrama de contexto de FleetSafe muestra los actores que interactúan con la plataforma:

- **Administrator:** responsable de la gestión de usuarios y roles, del catálogo de elementos de inspección, de las reglas de evaluación y de la suscripción de su empresa.
- **Fleet Supervisor:** responsable de supervisar la condición de los vehículos, gestionar las incidencias y autorizar las excepciones sobre vehículos bloqueados.
- **Driver:** responsable de realizar la inspección preoperacional del vehículo asignado antes de iniciar una operación.
- **Visitor:** cliente potencial que evalúa la propuesta de valor de FleetSafe en el Website antes de crear una cuenta. Se incorpora como actor porque es el rol base de las User Stories del Website descritas en la sección 3.1.

El sistema FleetSafe se representa como el recuadro central, y se identifican tres sistemas externos con los que interactúa: un servicio de correo electrónico (Resend), que avisa a una persona que se abrió su cuenta; un servicio de almacenamiento de objetos (Azure Blob Storage), que guarda las fotografías de las inspecciones, las evidencias de las acciones correctivas y los archivos de los documentos vehiculares; y una pasarela de pago (Stripe, en modo de prueba), que cobra los planes de pago antes de suscribir a la empresa.

---

<a id="463-software-architecture-container-diagrams"></a>
### 4.6.3. Software Architecture Container Diagrams.

El Container Diagram es el segundo nivel del modelo C4 y muestra los elementos de alto nivel de la arquitectura de software, cómo se distribuyen las responsabilidades entre ellos y cómo se comunican. Cada container representa algo que se despliega o se ejecuta de forma independiente: un sitio estático, una aplicación en el navegador, un servicio o un almacén de datos.

Para FleetSafe se han identificado cinco containers, nombrados y representados según la notación del modelo C4:

| Container | Notación C4 | Tecnología y despliegue | Responsabilidad |
|:---|:---|:---|:---|
| **Website** | Static Content (carpeta) | HTML5, CSS3, JavaScript — GitHub Pages | Sitio web estático que presenta la propuesta de valor y dirige a cada segmento objetivo a la Web Application. Es el producto que en el resto del informe se denomina *Landing Page*; se nombra *Website* porque Landing Page es un tipo de página y lo que se publica es un sitio web. |
| **Web Application Static Content** | Static Content (carpeta) | Build de Angular — GitHub Pages | Archivos HTML, CSS y JavaScript que resultan de construir la aplicación y que el flujo de GitHub Actions publica en GitHub Pages. |
| **Single-Page Application** | Web Browser (navegador) | Angular, Angular Material, TypeScript | Aplicación de una sola página que se ejecuta en el navegador del usuario y le permite operar la plataforma según el rol concedido a su cuenta. |
| **Web Services** | Web Service (terminal) | Spring Boot, Spring Data JPA, Java — Azure Container Apps | API RESTful que expone la lógica de negocio de FleetSafe, organizada por bounded context y documentada con OpenAPI. Es el producto que en el resto del informe se denomina *Backend RESTful API*. |
| **FleetSafe Database** | Database (cilindro) | PostgreSQL — Azure Database for PostgreSQL | Base de datos relacional única del producto; cada bounded context utiliza su propio conjunto de tablas (sección 4.8). |

**La Web Application se representa con dos containers.** En GitHub Pages el despliegue consiste en copiar a la plataforma los archivos que genera la construcción de la aplicación, de modo que lo que se despliega es contenido estático (**Web Application Static Content**, con el símbolo de carpeta). Lo que se ejecuta es otra cosa: la aplicación Angular, que corre dentro del navegador del usuario (**Single-Page Application**, con el símbolo de navegador). La relación *Delivers* entre ambos expresa que el contenido estático entrega la aplicación al navegador. El Website sigue el mismo criterio que el contenido estático de la aplicación: es una carpeta que se publica tal cual en GitHub Pages, sin proceso de construcción.

**La base de datos lleva el nombre del producto.** Una única base de datos atiende a todos los bounded contexts de FleetSafe, por lo que el container se denomina **FleetSafe Database** y no un genérico *Database*; el motor se indica como tecnología.

**El Storage Service y el Email System no son containers**, sino sistemas externos. Un container es una unidad que el equipo construye y despliega; ambos servicios son contratados a terceros y la plataforma únicamente los consume, por lo que se representan fuera de la frontera del sistema.

A continuación se presenta el diagrama de contenedores de FleetSafe, generado a partir del mismo modelo de Structurizr:

<img src="assets/DDSoftwareArchitecture/c4/containers-diagram.png" alt="Diagrama de contenedores de FleetSafe" width="1000">

**Explicación del diagrama:**

El diagrama de contenedores de FleetSafe sigue este recorrido:

- **Visitor → Website:** el visitante llega al Website para conocer la propuesta de valor. El *call to action* del Website dirige a cada segmento objetivo a la Web Application.
- **Administrator, Fleet Supervisor y Driver → Web Application Static Content:** cada rol abre la dirección de la Web Application, que se sirve desde GitHub Pages.
- **Web Application Static Content → Single-Page Application:** el contenido estático entrega la aplicación Angular al navegador del usuario, donde se ejecuta. Los tres roles interactúan con la plataforma a través de la Single-Page Application.
- **Single-Page Application → Web Services:** la aplicación realiza llamadas a la API por JSON/HTTPS. Es el único container que se comunica con el Web Services.
- **Web Services → FleetSafe Database:** el servicio lee y escribe en la base de datos PostgreSQL mediante JDBC.
- **Web Services → Storage Service y Email System:** el servicio guarda las fotografías y los archivos en el servicio externo de almacenamiento, y envía a través del servicio de correo el aviso de apertura de una cuenta.

Las relaciones entre los containers muestran que los usuarios acceden al Website para conocer la propuesta de valor y a la Web Application para interactuar con las funcionalidades. La Web Application consume los servicios del Backend RESTful API, que a su vez lee y escribe en la Database, guarda archivos en el Storage Service y envía el aviso de apertura de cuenta a través del Email System.

---

<a id="464-software-architecture-components-diagrams"></a>
### 4.6.4. Software Architecture Components Diagrams.

Los Component Diagrams son el tercer nivel del modelo C4 y descomponen cada container en los componentes que lo forman, indicando su responsabilidad, la tecnología con la que se implementa y las relaciones entre ellos. Se presenta **un diagrama por cada container de software**: Website, Single-Page Application y Web Services.

El container **Database** no cuenta con un diagrama de componentes propio porque no es una unidad de software descomponible en componentes, sino un almacén de datos; su estructura interna se documenta en la sección [4.8. Database Design](#48-database-design).

**Criterio de descomposición.** Los componentes de los Web Services se agrupan **por bounded context y no por capa técnica**. Agruparlos por capa —todos los controllers juntos, todos los services juntos— produciría un diagrama que no refleja el diseño orientado al dominio descrito en la sección 4.6 y que contradiría la organización por contextos del modelo de datos de la sección 4.8. Cada grupo del diagrama corresponde a uno de los siete bounded contexts, o al módulo compartido, y se traduce directamente en un paquete del proyecto Spring Boot, con sus propias capas en el interior.

---

#### Component Diagram: Website

<img src="assets/DDSoftwareArchitecture/c4/component-website.png" alt="Diagrama de componentes del Website" width="900">

| Componente | Tecnología | Responsabilidad |
|:---|:---|:---|
| **Navigation Bar** | HTML, CSS | Da acceso a las secciones de contenido y a los puntos de entrada de inicio de sesión y registro. |
| **Content Sections** | HTML, CSS | Presenta la problemática, la plataforma, el proceso, los perfiles y las preguntas frecuentes. |
| **Segment Call to Action** | HTML, JavaScript | Dirige a cada segmento objetivo a la vista de la Web Application que corresponde a su rol. |
| **Legal Pages** | HTML, CSS | Presenta los términos y condiciones y la política de privacidad, enlazados desde el pie de página. |
| **Language Switcher** | JavaScript | Alterna el contenido entre `en_US` y `es_419` y establece el atributo de idioma correspondiente. |
| **Sales Contact Form** | HTML, JavaScript | Recoge y valida la solicitud de contacto del plan Enterprise. El destino que recibirá las solicitudes aún no está configurado, por lo que todavía no se envían. |

**Explicación del diagrama.** El Website es un sitio estático, por lo que sus componentes son secciones de contenido y no unidades de lógica de negocio. El componente con responsabilidad arquitectónica propia es **Segment Call to Action**: es el que materializa la relación entre el Website y la Web Application Static Content, dirigiendo a cada segmento objetivo a la vista que le corresponde según su rol. **Language Switcher** y **Legal Pages** se representan de forma explícita porque implementan dos requisitos transversales del producto —la internacionalización en `en_US` y `es_419`, y el enlace a los documentos legales desde el pie de página— cuya ausencia afectaría al cumplimiento del producto con independencia del contenido presentado.

---

#### Component Diagram: Single-Page Application

<img src="assets/DDSoftwareArchitecture/c4/components-WebApp.png" alt="Diagrama de componentes de la Single-Page Application" width="1000">

| Componente | Tecnología | Responsabilidad | Bounded context |
|:---|:---|:---|:---|
| **Authentication Feature** | Angular Feature Module | Presenta la vista de inicio de sesión y mantiene la sesión del usuario autenticado. | Identity and Access |
| **Inspection Feature** | Angular Feature Module | Presenta la inspección preoperacional al conductor y registra el resultado de cada elemento, sus observaciones y sus evidencias. | Pre-Operational Inspection |
| **Fleet Feature** | Angular Feature Module | Presenta la flota, los vehículos, los conductores y las asignaciones entre ellos. | Fleet Management |
| **Documentation Feature** | Angular Feature Module | Presenta los documentos de cada vehículo y su condición de vigencia. | Vehicle Documentation |
| **Authorization Feature** | Angular Feature Module | Presenta la condición operativa de cada vehículo y permite al supervisor registrar el levantamiento de un bloqueo. | Evaluation and Authorization |
| **Incident Feature** | Angular Feature Module | Presenta las incidencias de la flota, sus acciones correctivas, sus reparaciones y sus seguimientos. | Incident Management |
| **Subscriptions Feature** | Angular Feature Module | Presenta al administrador los planes y la suscripción actual de su empresa, y permite suscribirse, pagar el plan Premium con el formulario de pago de Stripe y cancelar. | Subscriptions |
| **API Client** | Angular HttpClient | Centraliza las peticiones a los Web Services. | transversal |
| **Authentication Interceptor** | Angular HTTP Interceptor | Adjunta el token de autenticación a cada petición saliente y gestiona las sesiones vencidas. | transversal |
| **Role Guard** | Angular Route Guard | Restringe el acceso a cada ruta según el rol del usuario autenticado. | transversal |
| **Translation Service** | ngx-translate | Resuelve los textos de la interfaz para `en_US` y `es_419`. | transversal |
| **Shared UI Components** | Angular Material | Provee los componentes del design system, con los atributos ARIA necesarios para la accesibilidad. | transversal |

**Explicación del diagrama.** La Single-Page Application se descompone en siete módulos de funcionalidad, uno por cada bounded context, de forma que la estructura del frontend refleja la misma división del dominio que el backend y el modelo de datos. Cada módulo presenta sus vistas y delega toda comunicación en **API Client**, que concentra las peticiones a los Web Services en un único punto.

Los cinco componentes transversales resuelven preocupaciones que no pertenecen a ningún contexto concreto. **Authentication Interceptor** y **Role Guard** implementan el control de acceso en el lado del cliente: el primero adjunta el token a cada petición, y el segundo impide que un usuario alcance una ruta que su rol no admite. Conviene señalar que **esta restricción es de experiencia de usuario, no de seguridad**: la autorización efectiva se resuelve en el Security Filter de los Web Services, porque un control implementado únicamente en el navegador puede ser eludido. **Translation Service** y **Shared UI Components** concentran respectivamente la internacionalización y los componentes del design system con sus atributos ARIA, de modo que ambos requisitos se cumplen de forma homogénea en todas las vistas en lugar de resolverse módulo a módulo.

---

#### Component Diagram: Web Services

<img src="assets/DDSoftwareArchitecture/c4/components-Api.png" alt="Diagrama de componentes de los Web Services" width="1000">

| Bounded context | Componente | Tecnología | Responsabilidad |
|:---|:---|:---|:---|
| **Identity and Access** | Identity Controller | Spring REST Controller | Expone los endpoints de inicio de sesión, registro y administración de usuarios. |
| | Authentication Service | Spring Service | Valida las credenciales, emite y verifica el token de autenticación y resuelve el rol del usuario. |
| | User Repository | Spring Data JPA | Persiste y recupera los usuarios de la plataforma. |
| **Fleet Management** | Fleet Controller | Spring REST Controller | Expone los endpoints de empresas, flotas, vehículos, conductores y asignaciones. |
| | Fleet Service | Spring Service | Gestiona los activos de la flota y actualiza la condición de cada vehículo cuando Evaluation and Authorization publica un cambio. |
| | Fleet Repository | Spring Data JPA | Persiste y recupera empresas, flotas, vehículos, conductores y asignaciones. |
| **Vehicle Documentation** | Document Controller | Spring REST Controller | Expone los endpoints de tipos de documento y de documentos de cada vehículo. |
| | Document Service | Spring Service | Gestiona los documentos de cada vehículo y deriva su condición a partir de la fecha de vencimiento. |
| | Document Expiration Scheduler | Spring Scheduled Task | Recalcula de forma programada la condición de los documentos y solicita la notificación de los próximos a vencer. |
| | Document Repository | Spring Data JPA | Persiste y recupera tipos de documento y documentos vehiculares. |
| **Pre-Operational Inspection** | Inspection Controller | Spring REST Controller | Expone los endpoints del catálogo de elementos de inspección y de las inspecciones realizadas. |
| | Inspection Service | Spring Service | Registra la inspección, el resultado de cada elemento, sus observaciones y las evidencias que las respaldan, y copia el nombre y la categoría del elemento en el momento de la inspección. |
| | Evidence Service | Spring Service | Carga los archivos de evidencia y resuelve la referencia que se almacena junto a la observación. |
| | Inspection Repository | Spring Data JPA | Persiste y recupera elementos de inspección, inspecciones, resultados, observaciones y evidencias. |
| **Evaluation and Authorization** | Evaluation Controller | Spring REST Controller | Expone los endpoints de reglas de evaluación, evaluaciones realizadas y habilitaciones operativas. |
| | Evaluation Engine | Spring Service | Aplica las reglas activas a los resultados de una inspección completada y determina la condición resultante a partir del impacto más restrictivo obtenido. |
| | Authorization Service | Spring Service | Registra la habilitación operativa producida por una evaluación y el levantamiento de un bloqueo, exigiendo su justificación y el usuario responsable, y publica el estado resultante. |
| | Evaluation Repository | Spring Data JPA | Persiste y recupera reglas, evaluaciones, detalles de evaluación y habilitaciones operativas. |
| **Incident Management** | Incident Controller | Spring REST Controller | Expone los endpoints de incidencias, acciones correctivas, reparaciones y seguimientos. |
| | Incident Service | Spring Service | Registra y da seguimiento a las incidencias detectadas durante una inspección o durante la operación del vehículo. |
| | Incident Repository | Spring Data JPA | Persiste y recupera tipos de incidencia, incidencias, acciones correctivas, reparaciones y seguimientos. |
| **Subscriptions** | Subscription Controller | Spring REST Controller | Expone los endpoints de planes y de la suscripción de la empresa. |
| | Subscription Service | Spring Service | Inicia el pago de un plan de pago, suscribe a la empresa a un plan de autoservicio una vez que su pago se completó, reemplaza o cancela su suscripción y responde la vigente. |
| | Plan Catalog | Java | Define los planes Free, Premium y Enterprise, con su precio por vehículo, su límite y sus funcionalidades. |
| | Subscription Repository | Spring Data JPA | Persiste y recupera las suscripciones. |
| | Payment Client | HTTP Client (Stripe) | Inicia y consulta los pagos de los planes de pago en la pasarela externa, en modo de prueba. |
| **Shared** | Security Filter | Spring Security Filter | Verifica el token de autenticación de cada petición y resuelve los permisos del rol. |
| | Localization Service | Spring MessageSource | Resuelve los mensajes que devuelve la API para `en_US` y `es_419`. |
| | Storage Client | Azure Blob Storage SDK | Se comunica con el servicio externo de almacenamiento de objetos. |
| | Email Client | HTTP Client (Resend) | Envía el aviso de apertura de cuenta. En el código pertenece a Identity and Access. |

**Explicación del diagrama.** Toda petición entra por **Security Filter**, que verifica el token y resuelve los permisos del rol antes de que la petición alcance cualquier controller. A partir de ahí, cada bounded context expone su propio controller, que delega en los servicios de aplicación de su contexto y estos en sus repositorios.

Entre contextos la comunicación se realiza con **fachadas** (interfaces que un contexto ofrece a los demás) y con **eventos de integración**, en lugar de acceder al repositorio ajeno. En la versión actual, Evaluation and Authorization consulta la fachada de Pre-Operational Inspection, y Fleet Management e Incident Management consultan la de Identity and Access. **Subscriptions** no consulta la información de otro contexto: toma la empresa y el usuario de la sesión autenticada, y recibe del administrador la cantidad de vehículos a cubrir, sin compararla con los vehículos registrados en Fleet Management.

Los componentes de **Shared** concentran las preocupaciones transversales. **Localization Service** permite que los mensajes devueltos por los Web Services cumplan el requisito de internacionalización en `en_US` y `es_419`. **Storage Client** y **Email Client** aíslan la comunicación con los dos sistemas externos.

<a id="47-software-object-oriented-design"></a>
## 4.7. Software Object-Oriented Design.

En esta sección se presenta el diseño orientado a objetos de FleetSafe, que detalla cómo se implementan los componentes identificados en la sección 4.6.4. Si el diagrama de componentes responde a *qué bloques forman cada container*, el diseño orientado a objetos responde a *qué clases forman cada bloque y cómo se relacionan entre sí*.

Las características principales que se consideran en los diagramas son cuatro:

- **La organización es por bounded context**, la misma de las secciones 4.6 y 4.8, de modo que los tres niveles del diseño —componentes, clases y tablas— describen la misma división del dominio.
- **La nomenclatura procede del Ubiquitous Language** de la sección 2.5. Ninguna clase introduce un sinónimo de un término ya definido allí.
- **Las fronteras entre contextos se representan de forma explícita**: una referencia que cruza un bounded context se modela como un atributo identificador y nunca como una asociación entre clases.
- **El nivel de detalle incluye el scope de cada miembro** —`private` y `public`— y la multiplicidad y el nombre de cada relación, conforme a UML.

<a id="471-class-diagrams"></a>
### 4.7.1. Class Diagrams.

El Class Diagram representa la estructura estática del software: las clases que lo componen, sus atributos y métodos con el scope correspondiente, las interfaces y enumeraciones que utilizan, y las relaciones entre ellas con su nombre y multiplicidad.

---

#### Class Diagrams: Identity and Access

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-identity-access.png" alt="Diagrama de clases del frontend de Identity and Access" width="800">

`User` es la única entidad del contexto y su rol es la enumeración `Role` (`ADMINISTRATOR`, `FLEET_SUPERVISOR`, `DRIVER`). Su atributo `companyId` es un identificador: la clase `Company` pertenece a Fleet Management. Los comandos `SignInCommand` y `RegisterUserCommand` encapsulan los datos de las dos operaciones de entrada, y `UsersQuery` agrupa el filtro por rol y estado junto con la paginación del listado.

`IamStore` conserva la sesión en una señal y en el almacenamiento local del navegador; al arrancar la restaura solo si el token no ha expirado (`restoreSession`). Delega todas las llamadas en la fachada `IamApi`, que compone dos endpoints (`SignInApiEndpoint` y `UsersApiEndpoint`), cada uno con su assembler. Tres funciones de infraestructura protegen la aplicación: `iamGuard` exige una sesión iniciada, `administratorGuard` restringe las rutas al rol administrador e `iamInterceptor` añade el token a cada petición al backend y, ante un 401, cierra la sesión.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-identity-access.png" alt="Diagrama de clases del backend de Identity and Access" width="800">

Este contexto contiene una única entidad de dominio, `User`, junto con la enumeración `UserRole` que define los tres roles del producto descritos en la sección 1.1.1. El atributo `companyId` es de tipo `UUID` y no una asociación a la clase `Company`, porque `Company` pertenece al contexto **Fleet Management**; es la aplicación de la regla de referencias entre contextos.

`AuthenticationService` es el servicio de aplicación que valida las credenciales y emite el token, y `UserRepository` la interfaz de persistencia. La contraseña nunca se almacena ni se expone en claro: la clase conserva únicamente `passwordHash` y el método `changePassword` recibe ya el valor cifrado.

---

#### Class Diagrams: Fleet Management

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-fleet-management.png" alt="Diagrama de clases del frontend de Fleet Management" width="800">

El modelo sigue la jerarquía `Company` → `Fleet` → `Vehicle`, que en el código se mantiene mediante identificadores (`fleetIds`, `vehicleIds`). `Vehicle` tiene un estado (`VehicleStatus`: `ENABLED`, `OBSERVED`, `NOT_ENABLED`) y un tipo (`VehicleType`), y sus datos descriptivos se agrupan en el value object `VehicleDetails`, que valida el formato de la placa y el rango del año. Las operaciones que modifican un vehículo (`register`, `withDetails`) devuelven una instancia nueva en lugar de alterar la existente.

`VehicleAssignment` representa la asignación de un conductor a un vehículo (`start`, `close`). Quién puede recibir un vehículo lo decide el servicio de dominio `VehicleAssignmentPolicy`, que devuelve la causa del rechazo como un valor de `AssignmentViolation` (vehículo no habilitado, licencia vencida, vehículo o conductor ya asignado, entre otras); `FleetStore` lo consulta antes de ejecutar `assignVehicle`. `VehicleInspectionSummary` es una proyección mínima de las inspecciones de un vehículo, que el contexto lee sin depender de Pre-Operational Inspection, y `FleetOverview` resume por flota la cantidad de vehículos en cada estado. La fachada `FleetApi` compone seis endpoints con sus assemblers. El store notifica al usuario mediante `Notifier`, del módulo Shared.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-fleet-management.png" alt="Diagrama de clases del backend de Fleet Management" width="800">

Este contexto agrupa los activos sobre los que opera la plataforma. `Company`, `Fleet`, `Vehicle`, `Driver` y `VehicleAssignment` son aggregates que se relacionan mediante identificadores, representados con líneas discontinuas.

`VehicleAssignment` resuelve la relación entre `Vehicle` y `Driver`, que tiene atributos propios —el periodo de vigencia— e historial. Se inicia con `start` y termina con `close`.

El método `reflectOperationalStatus` de `Vehicle` actualiza `currentStatus` con la condición que publica **Evaluation and Authorization**. Lo invoca `VehicleOperationalStatusChangedIntegrationEventHandler` al recibir el evento de integración, también después de que un supervisor levanta un bloqueo. `currentStatus` es un valor derivado y no la fuente de verdad, conforme a la decisión de diseño de la sección 4.8.

`Driver.userId` referencia al usuario del contexto **Identity and Access** por identificador, ya que la identidad de la persona y sus datos como conductor pertenecen a contextos distintos.

---

#### Class Diagrams: Vehicle Documentation

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-vehicle-documentation.png" alt="Diagrama de clases del frontend de Vehicle Documentation" width="800">

`VehicleDocument` es la entidad central: referencia su tipo mediante `DocumentType` y el vehículo mediante `DocumentedVehicle`, una proyección local con solo el identificador y la placa, de modo que el contexto no depende de la clase `Vehicle` de Fleet Management. El estado del documento (`DocumentStatus`: `VALID`, `EXPIRING`, `EXPIRED`) **no se almacena**: se calcula con `recalculateStatus` a partir de la fecha de vencimiento y de un umbral de alerta de 30 días (`DOCUMENT_ALERT_DAYS`).

Las funciones de validación y la constante del umbral se agrupan en `VehicleDocumentRules`, que `VehicleDocumentationStore` usa antes de guardar un documento descrito por `VehicleDocumentInput`. La fachada `VehicleDocumentationApi` compone tres endpoints con sus assemblers.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-vehicle-documentation.png" alt="Diagrama de clases del backend de Vehicle Documentation" width="800">

`DocumentType` actúa como catálogo y `VehicleDocument` como el documento concreto asociado a un vehículo. El atributo `vehicleId` es de nuevo una referencia por identificador al contexto **Fleet Management**.

El método `recalculateStatus` concentra la derivación del estado a partir de `expirationDate`, de modo que la regla que distingue `VALID`, `EXPIRING` y `EXPIRED` reside en un único lugar. `DocumentService.recalculateAll` es el método que invoca la tarea programada descrita en el diagrama de componentes de la sección 4.6.4.

---

#### Class Diagrams: Pre-Operational Inspection

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-pre-operational-inspection.png" alt="Diagrama de clases del frontend de Pre-Operational Inspection" width="800">

`Inspection` agrupa por composición sus resultados (`InspectionResultEntry`), cada resultado puede tener observaciones (`Observation`) y cada observación sus evidencias fotográficas (`Evidence`, en formato JPEG o PNG). Cada resultado responde a un ítem del catálogo (`InspectionItem`), clasificado por categoría (`ItemCategory`) y por sistema del vehículo (`ItemSystem`), y toma un valor de `ResultValue` (`OK`, `OBSERVED`, `FAIL`). `Inspection.withResult` devuelve una inspección nueva con la respuesta registrada, sin modificar la original. `AssignedVehicle` es la proyección del vehículo asignado al conductor que inicia la inspección.

`InspectionStore` carga el catálogo y el vehículo asignado, inicia la inspección y registra la respuesta a cada ítem con `answerItem`, marcando `savingItemId` mientras se guarda; notifica al usuario mediante `Notifier`, del módulo Shared. En infraestructura, `AssignedVehicleApiEndpoint` es un endpoint de acción (`<<Action Endpoint>>`): extiende `ErrorHandlingEnabledBaseType` y no `BaseApiEndpoint`, porque consulta un único recurso y no ofrece operaciones CRUD.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-pre-operational-inspection.png" alt="Diagrama de clases del backend de Pre-Operational Inspection" width="800">

Este es el contexto núcleo del producto. `Inspection` es la raíz del agregado y mantiene una composición con `InspectionResultEntry`: los resultados no existen fuera de la inspección que los contiene. La cadena continúa con `Observation` y `Evidence`, ambas también en composición, reflejando la decisión de diseño de la sección 4.8 según la cual una evidencia siempre respalda una observación concreta y no la inspección en su conjunto.

La clase se denomina `InspectionResultEntry` y no `InspectionResult` para evitar la colisión con la enumeración de valores posibles, que se denomina `ResultValue`. Ambos nombres corresponden a los términos *Inspection Result* del Ubiquitous Language de la sección 2.5.

Los atributos `itemName` e `itemCategory` de `InspectionResultEntry` no son redundantes respecto de `InspectionItem`: conservan el nombre y la categoría que el elemento del catálogo tenía **en el momento de realizarse la inspección**, de modo que el historial no pueda alterarse de forma retroactiva si el administrador modifica o desactiva ese elemento posteriormente.

`InspectionItem.demandsEvidence` expone el atributo `requiresEvidence`, que permite exigir fotografía en los elementos críticos y constituye la mitigación parcial de la debilidad declarada en el SWOT de la sección 2.1.1: la inspección es autorreportada.

---

#### Class Diagrams: Evaluation and Authorization

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-evaluation-authorization.png" alt="Diagrama de clases del frontend de Evaluation and Authorization" width="800">

El módulo presenta el tablero de estado de los vehículos. `VehicleCondition` combina cada vehículo (`EvaluatedVehicle`) con su habilitación vigente (`OperationalAuthorization`); un vehículo sin habilitación se muestra como `NOT_INSPECTED`.

`EvaluationStore` expone las condiciones en señales, las filtra por estado y calcula el total de cada uno. Su operación de escritura es `liftBlock`, que envía un `LiftBlockCommand` con el vehículo y la justificación mediante `BlockLiftsApiEndpoint`. El usuario responsable no viaja en la petición: el Backend RESTful API lo toma de la sesión.

En `VehicleStatusBoard`, el botón para levantar el bloqueo aparece solo en los vehículos no habilitados y solo para el supervisor de flota y el administrador, y abre `LiftBlockDialog` para pedir la justificación. La Web Application todavía no ofrece la administración de reglas de evaluación.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-evaluation-authorization.png" alt="Diagrama de clases del backend de Evaluation and Authorization" width="800">

Este es el segundo contexto núcleo. `EvaluationRule` expresa una regla de la forma *"si el elemento X presenta el resultado Y, el impacto sobre el vehículo es Z"*, y su método `appliesTo` determina si corresponde a un resultado. La condición es estructurada y no texto libre, para poder evaluarse de forma determinista y auditarse después.

`EvaluationCommandService` evalúa una inspección completada: crea la `Evaluation`, cuyo método `resolveMostRestrictiveImpact` aplica la regla según la cual un solo impacto `BLOCKING` produce el estado `NOT_ENABLED`, y registra la `OperationalAuthorization` resultante. `evaluatedBy` admite valor nulo porque la evaluación puede ser automática.

`OperationalAuthorization` es la **fuente de verdad de la condición operativa del vehículo**. Al levantar un bloqueo, `OperationalAuthorizationCommandService` crea una **nueva** habilitación a partir de la bloqueada, con `override` en verdadero, la justificación y el responsable; por eso una misma evaluación puede tener más de una habilitación. Esta estructura sostiene la Estrategia 2 planteada en la sección 2.1.2.

Las habilitaciones registran los eventos `InspectionEvaluatedEvent` y `BlockLiftedEvent`. `OperationalStatusChangedEventHandler` los convierte en `VehicleOperationalStatusChangedIntegrationEvent`, que consume Fleet Management.

El levantamiento de un bloqueo es la vía de excepción. La reevaluación después de una acción correctiva (US26) todavía no está implementada.

---

#### Class Diagrams: Incident Management

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-incident-management.png" alt="Diagrama de clases del frontend de Incident Management" width="800">

`Incident` es la raíz del contexto y compone sus acciones correctivas (`CorrectiveAction`), reparaciones (`Repair`) y seguimientos (`IncidentFollowUp`). Tiene un origen (`IncidentOrigin`), una severidad (`IncidentSeverity`) y un estado (`IncidentStatus`), y `Repair` tiene el suyo (`RepairStatus`). Los métodos `isCritical`, `comesFromInspection` y `resolve` expresan las reglas del incidente. Su atributo `inspectionId` es un identificador nulo: solo se completa cuando el incidente nace de una inspección.

Cada operación sobre el incidente se modela con un comando: `RegisterCorrectiveActionCommand`, `ScheduleRepairCommand`, `CompleteRepairCommand`, `AddIncidentFollowUpCommand` y `ResolveIncidentCommand`. Como no son operaciones CRUD, cada una tiene su propio endpoint de acción (`<<Action Endpoint>>`) y su assembler, mientras que `IncidentsApiEndpoint` e `IncidentTypesApiEndpoint` sí son endpoints CRUD. `ReportIncidentCommand` está declarado en el dominio, pero el formulario de registro construye hoy la entidad `Incident` directamente.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-incident-management.png" alt="Diagrama de clases del backend de Incident Management" width="800">

`Incident` es la raíz del agregado y mantiene composiciones con `CorrectiveAction`, `Repair` e `IncidentFollowUp`, ya que ninguna de las tres tiene sentido fuera de la incidencia que las origina.

El atributo `inspectionId` admite valor nulo y se acompaña de la enumeración `IncidentOrigin`, porque el Ubiquitous Language define la incidencia como un problema detectado en un vehículo durante una inspección **o durante su operación**. El método `comesFromInspection` expone esa distinción. Si la referencia a la inspección fuera obligatoria, las incidencias surgidas durante la operación no podrían registrarse.

---

#### Class Diagrams: Subscriptions

**Frontend.**

<img src="assets/Software-Object-Oriented-Design/frontend-class-subscriptions.png" alt="Diagrama de clases del frontend de Subscriptions" width="800">

`Plan` y `Subscription` son las entidades del contexto, con las enumeraciones `PlanCode` y `SubscriptionStatus`. `Plan` sabe cuántos vehículos cubre (`covers`) y calcula el total mensual (`monthlyTotalFor`). `SubscriptionsStore` carga a la vez el catálogo y la suscripción vigente, y permite suscribirse o cancelar mediante la fachada `SubscriptionsApi`, que compone dos endpoints con sus assemblers. Cuando el backend responde 404 porque no hay una suscripción activa, la aplicación lo interpreta como ausencia de suscripción y no como un error.

**Backend.**

<img src="assets/Software-Object-Oriented-Design/backend-class-subscriptions.png" alt="Diagrama de clases del backend de Subscriptions" width="800">

`Subscription` es la raíz del agregado. Registra el plan, la cantidad de vehículos cubiertos, el estado, las fechas y el usuario que suscribió a la empresa; `cancel` cambia el estado y elimina la fecha de renovación. El plan Free no tiene fecha de renovación y los planes de pago se renuevan un mes después del inicio. La suscripción a un plan de pago guarda el identificador del pago con el que se cobró. En esta versión no hay un proceso que ejecute la renovación.

`PlanCatalog` define los tres planes como objetos de valor (`Plan`), de modo que no requieren una tabla. `SubscriptionCommandService` rechaza el plan Enterprise, que se acuerda con ventas, una cantidad de vehículos mayor que la que cubre el plan y la suscripción repetida al mismo plan con la misma cantidad. Para un plan de pago también rechaza la suscripción sin pago, con un pago que no se completó o que no corresponde a lo elegido, y con un pago ya usado. `PaymentService` es la interfaz de salida hacia la pasarela de pago, implementada con el API de Stripe; `PaymentOrder` y `Payment` son los objetos de valor del cobro y del pago iniciado.

---

#### Resumen de referencias entre bounded contexts

Las referencias que cruzan la frontera de un contexto se implementan como atributos identificadores y no como asociaciones entre clases. El cuadro siguiente recoge las del **backend**:

| Clase | Atributo | Contexto referenciado |
|:---|:---|:---|
| `User` | `companyId` | Fleet Management |
| `Driver` | `userId` | Identity and Access |
| `VehicleDocument` | `vehicleId` | Fleet Management |
| `Inspection` | `vehicleId`, `driverId` | Fleet Management · Identity and Access |
| `Observation` | `createdBy` | Identity and Access |
| `EvaluationRule` | `inspectionItemId` | Pre-Operational Inspection |
| `Evaluation` | `inspectionId`, `evaluatedBy` | Pre-Operational Inspection · Identity and Access |
| `EvaluationDetail` | `inspectionResultId` | Pre-Operational Inspection |
| `OperationalAuthorization` | `vehicleId`, `authorizedBy` | Fleet Management · Identity and Access |
| `Incident` | `vehicleId`, `inspectionId`, `reportedBy` | Fleet Management · Pre-Operational Inspection · Identity and Access |
| `CorrectiveAction` | `performedBy` | Identity and Access |
| `IncidentFollowUp` | `createdBy` | Identity and Access |
| `Subscription` | `companyId`, `subscribedBy` | Fleet Management · Identity and Access |

---

<a id="48-database-design"></a>
## 4.8. Database Design.

En esta sección se presenta el diseño de la base de datos que permitirá la persistencia de la información de FleetSafe. El diseño se elabora **por cada bounded context** identificado en la sección 4.6, de modo que cada contexto define y es responsable de sus propias tablas.

La base de datos seleccionada es **PostgreSQL**, por su soporte nativo del tipo `UUID`, de las restricciones de integridad referencial y de los tipos temporales utilizados en el modelo. El acceso a datos se realiza mediante **Spring Data JPA**, conforme a la tecnología establecida para los Web Services.

**Convenciones aplicadas al modelo**

| Convención | Descripción |
|:---|:---|
| Nomenclatura | Nombres de tablas y columnas en inglés, en minúsculas y con guion bajo. Los nombres de las tablas provienen del Ubiquitous Language definido en la sección 2.5. |
| Identificadores | Todas las tablas utilizan `UUID` como clave primaria, generado por la aplicación. |
| Auditoría | Las tablas que representan entidades con ciclo de vida incluyen `created_at` y `updated_at`. |
| Enumeraciones | Los valores de estado se almacenan como `VARCHAR` y se documentan como enumeraciones, en correspondencia con los `enum` del diagrama de clases de la sección 4.7. |
| Referencias internas | Las relaciones entre tablas de un mismo bounded context se representan con línea continua. En la versión actual, la base de datos crea **clave foránea (FK)** solo entre un agregado y sus entidades hijas: de `inspections` a sus resultados, observaciones y evidencias, y de `evaluations` a sus detalles. Las demás se guardan como columna de identificador (`ref. interna`). |
| Referencias entre contextos | Las relaciones que cruzan la frontera de un bounded context se implementan como **columna de identificador, sin clave foránea**, y se identifican en los diagramas con la anotación `id-ref`. |

**Sobre las referencias entre bounded contexts**

En Domain-Driven Design, cada bounded context es responsable de la consistencia de su propio modelo. Establecer claves foráneas entre contextos acoplaría sus esquemas e impediría que evolucionen de forma independiente. Por ello, cuando una tabla necesita referirse a un objeto que pertenece a otro contexto —por ejemplo, cuando una inspección se refiere a un vehículo— se almacena únicamente su identificador, y la validación de su existencia es responsabilidad de la capa de aplicación.

<a id="481-database-diagrams"></a>
### 4.8.1. Database Diagrams.

A continuación se presentan dos vistas complementarias del diseño de la base de datos. En primer lugar, el **modelo consolidado**, que muestra la totalidad del esquema tal como se persiste en la instancia de PostgreSQL. A continuación, un **diagrama por cada uno de los siete bounded contexts** identificados en la sección 4.6, con la explicación de las tablas que lo componen y de las decisiones de diseño adoptadas.

| Bounded Context | Tipo | Tablas |
|:---|:---|:---|
| Identity and Access | Genérico | `users` |
| Fleet Management | Soporte | `companies`, `fleets`, `vehicles`, `drivers`, `vehicle_assignments` |
| Vehicle Documentation | Soporte | `document_types`, `vehicle_documents` |
| Pre-Operational Inspection | Core | `inspection_items`, `inspections`, `inspection_results`, `inspection_observations`, `inspection_evidences` |
| Evaluation and Authorization | Core | `evaluation_rules`, `evaluations`, `evaluation_details`, `operational_authorizations` |
| Incident Management | Soporte | `incident_types`, `incidents`, `corrective_actions`, `repairs`, `incident_follow_ups` |
| Subscriptions | Soporte | `subscriptions` |

---

#### Database Diagram: modelo consolidado

La solución se despliega como una aplicación única que persiste sobre una **sola instancia de PostgreSQL**. Por ello, además de los diagramas por bounded context, se presenta el modelo consolidado con la totalidad de las tablas y de las relaciones que existen efectivamente en el esquema.

Ambas vistas son complementarias y responden a preguntas distintas: el modelo consolidado muestra **cómo se persiste la información**; los diagramas por bounded context muestran **qué contexto es responsable de cada tabla** y dónde se encuentran las fronteras del modelo de dominio.

En el diagrama, la **línea continua** representa una relación dentro de un mismo bounded context (la marca `FK` señala las que tienen clave foránea), y la **línea discontinua**, una referencia por identificador que cruza la frontera de un contexto.

<img src="assets/database-design/consolidated-model.png" alt="Diagrama de base de datos consolidado de FleetSafe" width="800">

El diagrama consolidado presenta las **veintitrés tablas** del esquema, indicando para cada una su clave primaria y las columnas que participan en relaciones. El detalle completo de columnas, tipos y restricciones se presenta en los diagramas por bounded context de las secciones siguientes.

Todas las columnas con el sufijo `_by` —`created_by`, `reported_by`, `performed_by`, `evaluated_by`, `authorized_by` y `subscribed_by`— referencian la tabla `users` del contexto Identity and Access, y registran la trazabilidad de quién realiza cada acción.

---

#### Database Diagram: Identity and Access

<img src="assets/database-design/identity-and-access.png" alt="Diagrama de base de datos de Identity and Access" width="800">

Este contexto es responsable de la identidad de las personas que acceden a la plataforma y del rol con el que lo hacen.

- **users:** almacena las credenciales y los datos de identificación de cada usuario, junto con el rol asignado. El rol se modela como enumeración con tres valores —`ADMINISTRATOR`, `FLEET_SUPERVISOR` y `DRIVER`— en correspondencia con los tres roles descritos en la sección 1.1.1. La contraseña se almacena cifrada en la columna `password_hash`.

La columna `company_id` referencia a la empresa a la que pertenece el usuario, que es un objeto del contexto **Fleet Management**, por lo que se implementa como referencia por identificador.

---

#### Database Diagram: Fleet Management

<img src="assets/database-design/fleet-management.png" alt="Diagrama de base de datos de Fleet Management" width="800">

Este contexto es responsable de los activos sobre los que opera la plataforma: las empresas, sus flotas, los vehículos que las componen y los conductores que los operan.

- **companies:** almacena la información de las empresas de transporte de carga. La columna `tax_id` registra el identificador tributario de la empresa y es única.
- **fleets:** almacena las flotas en las que cada empresa organiza sus vehículos.
- **vehicles:** almacena los vehículos que conforman cada flota, con sus características y su condición operativa actual.
- **drivers:** almacena los datos propios del conductor que no corresponden a su identidad como usuario, en particular la empresa a la que pertenece y el número y la fecha de vencimiento de su licencia de conducir.
- **vehicle_assignments:** registra qué vehículo ha sido asignado a qué conductor y durante qué periodo. Esta tabla es la que permite determinar cuál es el vehículo asignado a un conductor en el momento de iniciar una inspección preoperacional.

**Decisión de diseño: `current_status` es un valor derivado.** La columna `vehicles.current_status` refleja la condición operativa vigente del vehículo y existe para permitir consultar el estado de una flota completa sin recorrer su historial. Sin embargo, **no constituye la fuente de verdad**: esta es la última habilitación registrada en la tabla `operational_authorizations` del contexto Evaluation and Authorization. El valor se actualiza como consecuencia de una evaluación o del levantamiento de un bloqueo, ya que de lo contrario el control preventivo perdería su validez.

---

#### Database Diagram: Vehicle Documentation

<img src="assets/database-design/vehicle-documentation.png" alt="Diagrama de base de datos de Vehicle Documentation" width="800">

Este contexto es responsable de controlar la vigencia de los documentos asociados a cada vehículo.

- **document_types:** catálogo de los tipos de documento que un vehículo puede requerir. La columna `is_required` indica si el documento es obligatorio para que el vehículo pueda operar.
- **vehicle_documents:** almacena cada documento asociado a un vehículo, con su número, sus fechas de emisión y de vencimiento, y el archivo digitalizado correspondiente.

**Decisión de diseño: el estado del documento se deriva de su fecha de vencimiento.** La columna `status` toma el valor `VALID`, `EXPIRING` o `EXPIRED` a partir de la comparación entre `expiration_date` y la fecha actual, y se recalcula de forma programada. Se almacena en lugar de calcularse en cada consulta porque el listado de documentos próximos a vencer es una de las consultas más frecuentes del supervisor de flota, descrita en la sección 1.2.1.

---

#### Database Diagram: Pre-Operational Inspection

<img src="assets/database-design/pre-operational-inspection.png" alt="Diagrama de base de datos de Pre-Operational Inspection" width="800">

Este es el contexto núcleo de la solución: registra la inspección preoperacional que el conductor realiza sobre el vehículo asignado antes de iniciar una operación.

- **inspection_items:** catálogo de los elementos que deben ser revisados durante una inspección. Corresponde al término *Inspection Item* del Ubiquitous Language. La columna `category` distingue si el elemento es un componente del vehículo, un elemento de seguridad o un aspecto de documentación, y `display_order` determina el orden en que se presentan al conductor.
- **inspections:** almacena cada inspección realizada, indicando el vehículo inspeccionado, el conductor que la realizó (`driver_id` guarda el identificador de su usuario), el odómetro registrado y las marcas de tiempo de inicio y término.
- **inspection_results:** almacena el resultado obtenido para cada elemento revisado durante una inspección. Corresponde al término *Inspection Result* del Ubiquitous Language.
- **inspection_observations:** almacena las descripciones que se registran sobre una condición detectada. Corresponde al término *Observation*.
- **inspection_evidences:** almacena los registros que respaldan una condición detectada, como una fotografía. Corresponde al término *Evidence*.

**Decisión de diseño: la evidencia depende de la observación.** Una evidencia siempre respalda una condición concreta detectada durante la inspección. Por ello la cadena de dependencia es `inspection_result → observation → evidence`, y no una relación directa entre la inspección y sus archivos. Esta estructura permite además registrar varias observaciones sobre un mismo elemento y varias evidencias sobre una misma observación.

**Decisión de diseño: el resultado conserva una copia del elemento inspeccionado.** Las columnas `item_name` e `item_category` de `inspection_results` almacenan el nombre y la categoría que el elemento del catálogo tenía **en el momento de realizarse la inspección**. Si posteriormente el administrador modifica o desactiva ese elemento, las inspecciones anteriores continúan reflejando fielmente lo que se revisó. Dado que el valor de FleetSafe reside en disponer de un historial verificable de la condición de los vehículos, ese historial no debe poder alterarse de forma retroactiva.

---

#### Database Diagram: Evaluation and Authorization

<img src="assets/database-design/evaluation-and-authorization.png" alt="Diagrama de base de datos de Evaluation and Authorization" width="800">

Este es el segundo contexto núcleo: aplica las reglas establecidas por la empresa sobre los resultados de una inspección y determina si el vehículo se encuentra habilitado para operar.

- **evaluation_rules:** almacena las reglas que la empresa establece para determinar cómo una condición detectada afecta al estado del vehículo. Corresponde al término *Evaluation Rule* del Ubiquitous Language.
- **evaluations:** registra la evaluación realizada sobre una inspección. La columna `evaluated_by` admite valor nulo, porque la evaluación se ejecuta de forma automática al completarse la inspección y solo se registra un usuario cuando media una revisión manual del supervisor.
- **evaluation_details:** registra qué regla se aplicó a qué resultado de inspección y con qué impacto, dejando constancia del razonamiento seguido por el sistema.
- **operational_authorizations:** registra la habilitación operativa resultante de la evaluación. Corresponde al término *Operational Authorization* del Ubiquitous Language, y es la fuente de verdad de la condición operativa del vehículo. Registra además si la habilitación corresponde al levantamiento de un bloqueo previo, con su justificación y su responsable.

**Decisión de diseño: la regla se define sobre un elemento del catálogo.** Cada fila de `evaluation_rules` expresa una regla legible de la forma *"si el elemento X presenta el resultado Y, el impacto sobre el vehículo es Z"*. La columna `inspection_item_id` es la que permite al sistema determinar qué reglas aplicar a cada resultado de una inspección. Se ha optado por esta estructura, y no por almacenar la condición como texto libre, porque una condición estructurada puede evaluarse de forma determinista y auditarse posteriormente.

**Decisión de diseño: la excepción se permite, pero deja rastro.** En la operación real siempre se presentan situaciones en las que un vehículo debe salir pese a encontrarse observado o no habilitado. Si el sistema no admitiera esa excepción, los usuarios lo evitarían y regresarían al procedimiento en papel; si la admitiera sin dejar constancia, el historial perdería valor como evidencia. Por ello, el levantamiento de un bloqueo se registra como una nueva habilitación con `is_override` en verdadero, y en ese caso la aplicación registra la justificación en `override_reason` y al responsable en `authorized_by`. La nueva fila conserva el `evaluation_id` de la habilitación bloqueada. Esta decisión sustenta la Estrategia 2 planteada en la sección 2.1.2 y permite además reportar el número de excepciones autorizadas por periodo y por responsable.

**Decisión de diseño: la evaluación y la habilitación son entidades distintas.** La evaluación es el proceso de aplicar las reglas; la habilitación es la decisión resultante, con su vigencia. Separarlas permite conservar el detalle del razonamiento en `evaluation_details` y, a la vez, consultar de forma directa cuál es la condición vigente de un vehículo. El estado final se determina por el impacto más restrictivo entre los detalles de la evaluación: un solo impacto `BLOCKING` produce el estado `NOT_ENABLED`.

---

#### Database Diagram: Incident Management

<img src="assets/database-design/incident-management.png" alt="Diagrama de base de datos de Incident Management" width="800">

Este contexto es responsable del registro, seguimiento y resolución de las incidencias detectadas en los vehículos.

- **incident_types:** catálogo de clasificación de las incidencias, correspondiente al término *Incident Type*.
- **incidents:** almacena cada incidencia detectada, su severidad, su estado y la forma en que fue resuelta.
- **corrective_actions:** almacena las acciones realizadas para solucionar o reducir el efecto de la condición detectada. Corresponde al término *Corrective Action*.
- **repairs:** almacena el trabajo realizado sobre el vehículo para corregir la condición, con el taller responsable, el costo y las fechas de ejecución. Corresponde al término *Repair*.
- **incident_follow_ups:** almacena el registro cronológico de las revisiones que el supervisor realiza sobre una incidencia. Corresponde al término *Incident Follow-up*.

**Decisión de diseño: una incidencia no depende necesariamente de una inspección.** El Ubiquitous Language define la incidencia como un problema detectado en un vehículo "durante una inspección **o durante su operación**". Por ello la columna `inspection_id` admite valor nulo y se acompaña de la columna `origin`, que distingue explícitamente ambos casos. Si la referencia a la inspección fuera obligatoria, las incidencias surgidas durante la operación no podrían registrarse.

---

#### Database Diagram: Subscriptions

<img src="assets/database-design/subscriptions.png" alt="Diagrama de base de datos de Subscriptions" width="500">

Este contexto es responsable de la suscripción de cada empresa a la plataforma.

- **subscriptions:** almacena cada suscripción, con la empresa, el plan, la cantidad de vehículos cubiertos, el estado, las fechas de inicio, renovación y cancelación, el usuario que la registró y, en los planes de pago, el identificador del pago con el que se cobró (`payment_id`); el servicio impide usar un mismo pago dos veces. Un índice sobre `company_id` y `status` acompaña la consulta de la suscripción vigente.

**Decisión de diseño: el catálogo de planes no es una tabla.** Los tres planes, sus precios, límites y funcionalidades se definen en el código (`PlanCatalog`). La tabla guarda únicamente el código del plan.

**Decisión de diseño: una suscripción no se sobrescribe.** Al cambiar de plan o de cantidad de vehículos, la suscripción vigente pasa a `CANCELLED` y se crea otra, de modo que se conserva el historial. La regla de una sola suscripción activa por empresa la aplica el servicio, no una restricción de la base de datos.

---

#### Resumen de referencias entre bounded contexts

El siguiente cuadro concentra las referencias que cruzan la frontera de un bounded context. Todas se implementan como columna de identificador, sin clave foránea, según la convención establecida al inicio de esta sección.

| Tabla origen | Columna | Bounded context destino | Objeto referenciado |
|:---|:---|:---|:---|
| `users` | `company_id` | Fleet Management | `companies` |
| `drivers` | `user_id` | Identity and Access | `users` |
| `vehicle_documents` | `vehicle_id` | Fleet Management | `vehicles` |
| `inspections` | `vehicle_id` | Fleet Management | `vehicles` |
| `inspections` | `driver_id` | Identity and Access | `users` |
| `inspection_observations` | `created_by` | Identity and Access | `users` |
| `evaluation_rules` | `inspection_item_id` | Pre-Operational Inspection | `inspection_items` |
| `evaluations` | `inspection_id` | Pre-Operational Inspection | `inspections` |
| `evaluations` | `evaluated_by` | Identity and Access | `users` |
| `evaluation_details` | `inspection_result_id` | Pre-Operational Inspection | `inspection_results` |
| `operational_authorizations` | `vehicle_id` | Fleet Management | `vehicles` |
| `incidents` | `vehicle_id` | Fleet Management | `vehicles` |
| `incidents` | `inspection_id` | Pre-Operational Inspection | `inspections` |
| `incidents` | `reported_by` | Identity and Access | `users` |
| `corrective_actions` | `performed_by` | Identity and Access | `users` |
| `incident_follow_ups` | `created_by` | Identity and Access | `users` |
| `subscriptions` | `company_id` | Fleet Management | `companies` |
| `subscriptions` | `subscribed_by` | Identity and Access | `users` |

#### Recorrido del flujo principal sobre el modelo

El flujo núcleo de FleetSafe —inspección, validación, evaluación, identificación de riesgos, habilitación y seguimiento— se recorre sobre el modelo de la siguiente manera:

1. El conductor inicia una inspección sobre el vehículo que tiene asignado, determinado por `vehicle_assignments`. Se crea una fila en `inspections`.
2. Por cada elemento del catálogo `inspection_items` se registra una fila en `inspection_results`, con el resultado obtenido y una copia del nombre y la categoría del elemento.
3. Cuando el resultado no es `OK`, el conductor registra una fila en `inspection_observations` y, si corresponde, una o más filas en `inspection_evidences`.
4. Al completarse la inspección, el sistema crea una fila en `evaluations` y aplica las reglas de `evaluation_rules` correspondientes a cada elemento, dejando constancia en `evaluation_details`.
5. El impacto más restrictivo determina el estado, que se registra en `operational_authorizations` y se refleja en `vehicles.current_status`.
6. Las condiciones que requieren atención generan una fila en `incidents`, con `origin` igual a `INSPECTION`, que el supervisor atiende mediante `corrective_actions`, `repairs` e `incident_follow_ups` hasta su resolución.
7. Si la operación exige que un vehículo no habilitado salga igualmente, el supervisor registra una nueva fila en `operational_authorizations` con `is_override` en verdadero, indicando la justificación y quedando registrado como responsable de la decisión.

---

<hr>

---

[← Capítulo III](30-chapter-3-requirements-specification.md) · [Contenido](../README.md#contenido) · [Capítulo V →](50-chapter-5-product-implementation-validation-and-deployment.md)
