<!-- ============================================================ -->
<!-- CARÁTULA                                                     -->
<!-- ============================================================ -->
<div align="center" style="page-break-after: always;">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kodigo-grupo-12/.github/main/Assets/kodigo_logo_dark.png">
  <img src="https://raw.githubusercontent.com/kodigo-grupo-12/.github/main/Assets/kodigo_logo.png" width="240" alt="Kodigo"/>
</picture>

<h6>FORMAMOS TALENTO TECH EN EL SALVADOR Y LATINOAMÉRICA</h6>

&nbsp;

<p>
  <img src="https://raw.githubusercontent.com/kodigo-grupo-12/.github/main/Assets/cuentame-web-512.png" width="110" alt="Ícono de Cuéntame"/>
</p>

<h1>Cuéntame app</h1>
<h3>Aplicación de finanzas personales con agente de IA</h3>
<p><strong>Informe de entrega: demostración de la aplicación y su flujo de uso</strong></p>

&nbsp;

<p><strong>VER LA APP EN VIVO · DEMO INTERACTIVA EN EL NAVEGADOR</strong></p>
<p>
  <a href="https://kodigo-grupo-12.github.io/monorepo/"><img src="assets/auditoria-ui/capturas/boton-app-en-vivo.png" width="480" alt="Abrir la app Cuéntame en vivo"/></a>
</p>

&nbsp;

<p><strong>INSTRUCTOR</strong><br/>Ing. Ronald Mejía</p>
<p><strong>GRUPO 12</strong><br/>Roberto Carlos Flores Quintanilla<br/>Raúl Alfredo Hernández Miranda<br/>Katherine Noemy Vega Arriaza<br/>Kevin Geovani Hernandez Garcia</p>
<p><strong>FECHA DE ENTREGA</strong><br/>Domingo, 29 de noviembre de 2026 — 23:59</p>

<img src="https://raw.githubusercontent.com/kodigo-grupo-12/.github/main/Assets/macchiato.png" width="400" alt=""/>

</div>

<!-- ============================================================ -->
<!-- ÍNDICE                                                       -->
<!-- ============================================================ -->
## Índice

1. **La aplicación y sus enlaces** — qué es Cuéntame, cómo está construida y dónde verla en vivo
2. **Resumen ejecutivo** — introducción, descripción del problema, justificación e importancia, objetivos y alcances y límites
3. **Demostración de la aplicación** — el flujo completo en pantalla, de la entrada y onboarding a la navegación inferior
4. **Apéndice: las skills que usamos durante el desarrollo** — qué skills construimos y cómo dirigieron al agente
5. **Conclusiones y agradecimiento** — cierre de la demo y agradecimiento al instructor

<div align="center">

&nbsp;

<strong>DEMO EN VIDEO: LA APP EN 30 SEGUNDOS</strong>

&nbsp;

[![Video promocional de Cuéntame (30 segundos)](https://raw.githubusercontent.com/kodigo-grupo-12/.github/main/Assets/video-promo/portada.png)](https://kodigo-grupo-12.github.io/documentacion/video-promo/)

[Ver el video](https://kodigo-grupo-12.github.io/documentacion/video-promo/)

&nbsp;

</div>

<div style="page-break-after: always;"></div>

<!-- ============================================================ -->
<!-- 1. LA APLICACIÓN Y SUS ENLACES                               -->
<!-- ============================================================ -->
## 1. La aplicación y sus enlaces

**Cuéntame** es una app de finanzas personales para llevar el control del dinero propio: registra ingresos, gastos, préstamos y deudas, guarda cada movimiento en Firebase y mantiene el saldo al día con sincronización en tiempo real entre dispositivos. Está construida con **Expo** (React Native y TypeScript) sobre una sola base de código que corre en Android y en la web; el ingreso es con cuenta de Google y el libro vive en **Cloud Firestore**, con persistencia y datos que se reflejan al instante en cada dispositivo. Un **agente conversacional**, alimentado por Gemini a través de Firebase AI Logic, consulta el libro en tiempo real y responde preguntas sobre las transacciones.

Sus cuatro pestañas y, abierta desde el botón central +, la pantalla de nueva transacción:

| Pantalla | Qué hace |
| :--- | :--- |
| **Inicio** | Resumen rápido del estado financiero: saldo con gráfico, desglose por categoría y cambio entre Mes y Semana. |
| **Transacciones** | Detalle de los movimientos agrupados por fecha, con calendario para elegir el día y filtro por cartera. |
| **Nueva transacción** | Formulario en modal a pantalla completa, que abre el botón central +, para anotar en segundos un gasto, un ingreso, un préstamo o una deuda. |
| **Agente** | Conversación en tiempo real sobre las transacciones: el agente lee el libro y responde. |
| **Cuenta** | Administración de carteras y categorías, configuración y sesión. |

### Enlaces en vivo

<div align="center">

&nbsp;

[![ORGANIZACIÓN](https://img.shields.io/badge/ORGANIZACI%C3%93N-GITHUB-cba6f7?style=for-the-badge&logo=github&logoColor=cdd6f4&labelColor=1e1e2e)](https://github.com/kodigo-grupo-12)

&nbsp;

[![CUÉNTAME](https://img.shields.io/badge/CU%C3%89NTAME-APP%20EN%20VIVO-89b4fa?style=for-the-badge&logo=expo&logoColor=cdd6f4&labelColor=1e1e2e)](https://kodigo-grupo-12.github.io/monorepo/) &nbsp; [![MONOREPO](https://img.shields.io/badge/MONOREPO-C%C3%93DIGO%20FUENTE-a6e3a1?style=for-the-badge&logo=github&logoColor=cdd6f4&labelColor=1e1e2e)](https://github.com/kodigo-grupo-12/monorepo)

&nbsp;

[![DOCUMENTACIÓN](https://img.shields.io/badge/DOCUMENTACI%C3%93N-EN%20VIVO-cba6f7?style=for-the-badge&logo=gitbook&logoColor=cdd6f4&labelColor=1e1e2e)](https://kodigo-grupo-12.github.io/documentacion/) &nbsp; [![REPOSITORIO](https://img.shields.io/badge/DOCUMENTACI%C3%93N-REPOSITORIO-94e2d5?style=for-the-badge&logo=github&logoColor=cdd6f4&labelColor=1e1e2e)](https://github.com/kodigo-grupo-12/documentacion)

&nbsp;

</div>

| Recurso | Enlace |
| :--- | :--- |
| Organización del Grupo 12 | https://github.com/kodigo-grupo-12 |
| App Cuéntame en vivo (Expo web) | https://kodigo-grupo-12.github.io/monorepo/ |
| Monorepo, código fuente | https://github.com/kodigo-grupo-12/monorepo |
| Documentación en vivo | https://kodigo-grupo-12.github.io/documentacion/ |
| Repositorio de la documentación | https://github.com/kodigo-grupo-12/documentacion |

<div style="page-break-after: always;"></div>

## 2. Resumen ejecutivo

### 2.1 Introducción

**Enfoque del proyecto:** sobre la aplicación descrita en la sección 1 (Expo para Android y web, ingreso con cuenta de Google, datos en Cloud Firestore con persistencia y sincronización en tiempo real), la demo añade su rasgo distintivo: un agente conversacional con **Gemini** (vía Firebase AI Logic) de solo lectura, que consulta, suma y compara movimientos; no crea ni modifica movimientos ni registra gastos por chat.

En esta etapa la aplicación se llama Cuéntame. El nombre puede cambiar.

#### 2.1.1 Qué es el proyecto

Una persona lleva sus ingresos y sus gastos en un libro de movimientos. Cada movimiento tiene un monto en dólares (USD), una categoría y una fecha; el saldo es la suma de los ingresos menos la suma de los gastos y se calcula al mostrarlo. La necesidad que cubre la demo es mantener ese control sin apuntar en notas sueltas: saber qué entra, qué sale y en qué categoría se concentra el dinero.

La entrega es una demo con una sola aplicación Expo, con cuatro pestañas y un botón central para anotar un movimiento:

- **Inicio.** Resumen del mes, totales, desglose por categoría y transacciones recientes.
- **Transacciones.** Lista del día con filtros, calendario y selector de cartera.
- **Agente.** Un chat donde la persona pregunta por su libro y recibe una respuesta en lenguaje natural.
- **Cuenta.** Perfil de la sesión, Mis carteras, Deudas y préstamos, Categorías y configuraciones.

Android y la web muestran el mismo libro.

#### 2.1.2 Qué aporta el agente de solo lectura

El agente consulta el libro en lugar de escribirlo: lee movimientos, los suma y los compara, y responde con cifras del libro. Si le piden anotar, editar o borrar algo, indica que eso se hace en el área de ingresos o en la de gastos, y no lo hace. El límite es deliberado: la persona escribe el libro y el agente ayuda a leerlo.

Combinar la aplicación con el agente aporta preguntas en lenguaje natural sobre datos reales del libro, sin que la persona tenga que buscar las cifras a mano.

### 2.2 Descripción del problema

#### 2.2.1 Actividad principal y contexto de aplicación

El dominio de esta entrega son las finanzas personales cotidianas. Una persona registra sus ingresos y sus gastos en un libro de movimientos: cada movimiento lleva un monto en dólares (USD) siempre mayor que cero, una categoría y una fecha. Las categorías separan los movimientos de ingreso de los de gasto y permiten ver en qué se concentra el dinero. Con ese registro, la persona consulta su saldo, que se calcula al mostrarse como la suma de los ingresos menos la suma de los gastos y no se guarda en ninguna parte. Esa cifra al día es la base para tomar decisiones diarias: saber qué entra, qué sale y dónde ajustar antes de que el mes se le pase.

La entrega es una demo con una sola aplicación Expo para Android y web, sobre una cuenta de demostración, sin integración con bancos ni soporte para varias personas.

#### 2.2.2 ¿Cuál es el problema por solucionar?

Mantener un control constante cuesta porque el hábito compite con la rutina: los movimientos ocurren a cualquier hora, se acumulan durante días y la persona solo los recuerda cuando revisa la cuenta. Sin un lugar único y rápido donde anotarlos, la intención de llevar el control se pierde entre otras tareas.

Las aplicaciones tradicionales de finanzas personales agregan fricción a ese esfuerzo. Registrar un movimiento suele obligar a navegar pantallas, elegir menús y llenar campos uno por uno; los resúmenes muestran listas y tablas que exigen que la persona arme por su cuenta la relación entre sus categorías y su saldo; y ninguna responde una pregunta concreta, como "¿cuánto llevaba en café este mes?". El registro se vuelve una tarea más, y la persona abandona el control a los pocos días.

El agente conversacional aporta justo lo que falta: la persona escribe su pregunta en lenguaje natural y el agente responde con las cifras del libro, sumando y comparando movimientos reales. El límite es deliberado y mantiene la aplicación clara: el agente solo lee, no registra ni modifica movimientos por el chat, y no guarda historial persistente entre sesiones, así que cada conversación parte del libro, que sí permanece. Consultar no reemplaza registrar; son dos áreas complementarias de la misma aplicación.

El alcance de la demo es acotado: una sola cuenta en Expo para Android y web, sin integración bancaria y sin multiusuario.

#### 2.2.3 Situación actual

Hoy el control de gastos e ingresos se lleva de forma manual e irregular. La persona confía en su memoria para recordar cuánto gastó, guarda recibos y boletas sueltos en el bolsillo o en el teléfono, anota cifras en notas rápidas y, cuando se organiza, arma hojas de cálculo donde debe escribir cada movimiento a mano y mantener las fórmulas al día. Ninguno de esos métodos ofrece una vista confiable del saldo en el momento en que se necesita.

Las aplicaciones sin asistente mejoran el registro, pero presentan limitaciones concretas. Exigen un proceso lento y repetitivo para anotar cada movimiento; los resúmenes se limitan a listas o gráficos que no explican de dónde sale cada cifra; y la persona queda sola para interpretar sus datos, sin poder preguntar en lenguaje natural. Cuando la duda aparece, vuelve a la memoria, a los recibos sueltos o a la hoja de cálculo, y el control se interrumpe otra vez.

### 2.3 Justificación e importancia

#### 2.3.1 Relevancia práctica

Llevar un control cotidiano del dinero falla cuando el registro es lento o las cifras quedan dispersas entre notas, boletas sueltas y hojas de cálculo. Una aplicación de control financiero personal (llamada provisionalmente Cuéntame en esta etapa) centraliza los ingresos y gastos en un libro de movimientos en dólares (USD) con montos mayores que cero, categoría y fecha, calculando el saldo al mostrarlo como ingresos menos gastos. Al reunir la gestión directa de ingresos, gastos y categorías con un chat en lenguaje natural, la persona puede revisar sus movimientos, sumar cifras y comparar categorías sin armar resúmenes a mano. El chat se mantiene de solo lectura y sin historial persistente entre sesiones para no alterar el libro desde la conversación ni mezclar consultas pasadas con el estado actual.

#### 2.3.2 Relevancia técnica

Desde el punto de vista técnico, la entrega integra una única aplicación con **Expo** para **Android** y **web** con datos de ejemplo opcionales, conectada con un agente conversacional con **Gemini** (vía Firebase AI Logic) con límites claros de responsabilidad. Separar la escritura del libro (en las áreas de ingresos y gastos) de la consulta conversacional evita acciones no deseadas desde el chat y facilita validar el comportamiento de la demo. Construir esta solución dentro de un flujo documentado con propuesta, PRD y decisiones de arquitectura (ADRs) permite mantener coherencia entre el alcance acordado y la implementación, sin añadir complejidad innecesaria como conexión bancaria directa o soporte multiusuario en esta versión.

#### 2.3.3 Impacto esperado

El resultado esperado es reducir la fricción del control financiero diario y dar mayor visibilidad sobre en qué entra y en qué sale el dinero. Al poder consultar el libro con preguntas directas y ver el saldo actualizado al instante, la persona gana claridad para detectar concentraciones de gasto y ajustar decisiones cotidianas a tiempo.

### 2.4 Objetivos

#### 2.4.1 Objetivo general

Desarrollar una aplicación de demostración para el control de finanzas personales cotidianas (llamada provisionalmente Cuéntame en esta etapa) en Expo para Android y web, que permita registrar y consultar movimientos en USD y categorías, calcular el saldo al vuelo a partir de ingresos y gastos e integrar un agente conversacional (Gemini, vía Firebase AI Logic) de solo lectura y sin historial persistente entre sesiones.

#### 2.4.2 Objetivos específicos

1. Implementar la gestión de ingresos, gastos y categorías en una única aplicación Expo para Android y web sobre una cuenta de demostración, exigiendo montos en USD mayores que cero y fecha en cada movimiento.
2. Calcular el saldo al mostrarse como la suma de los ingresos menos la suma de los gastos sin persistirlo como dato guardado, manteniendo el alcance acotado sin integración bancaria ni soporte multiusuario.
3. Integrar un agente conversacional (Gemini, vía Firebase AI Logic) para responder consultas sobre los movimientos y categorías del libro en lenguaje natural, restringido a operación de solo lectura y sin historial persistente entre sesiones.
4. Documentar la arquitectura, las decisiones técnicas clave (ADRs) y la validación funcional de la demo para mantener coherencia entre el alcance definido y el comportamiento implementado.

### 2.5 Alcances y límites

#### 2.5.1 Alcances del proyecto

- **Aplicación demo (Expo para Android y web):** registro y consulta de ingresos, gastos y categorías, con montos en USD mayores que cero y fecha obligatoria por movimiento, calculando el saldo al mostrarlo (`ingresos - gastos`) sin guardarlo persistido.
- **Agente conversacional (Gemini, vía Firebase AI Logic):** chat en lenguaje natural para consultar movimientos y categorías del libro en modo de **solo lectura** y **sin historial persistente entre sesiones**.
- **Documentación y arquitectura:** decisiones técnicas registradas en ADRs, guías de uso e instalación y documentación de validación funcional alineada con el alcance definido.

#### 2.5.2 Límites del proyecto

- Integración directa con APIs bancarias reales, cuentas bancarias en producción o pasarelas de pago.
- Soporte multiusuario, roles/permisos o gestión de múltiples cuentas de usuario.
- Almacenamiento persistido del saldo calculado o persistencia del historial de conversación del agente entre sesiones, así como creación, edición o eliminación de movimientos desde el chat.
- Asesoría financiera, legal o fiscal certificada, o contabilidad formal.
## 3. Demostración de la aplicación

Once pantallas recorren el flujo real de la aplicación, desde la primera apertura hasta el uso cotidiano; cada escena lleva su captura y una explicación breve de qué hace y por qué está construida así.

### 3.1 Entrada y onboarding

La aplicación abre con un splash y un carrusel de seis pasos de onboarding: Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad. Cada paso entra completo en la pantalla, con textos legibles y un ritmo que acompaña la lectura; el botón SALTAR está siempre a mano y con un toque lleva directo al login.

![Carrusel de onboarding: splash, Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad](assets/auditoria-ui/capturas/onboarding-collage.png)

### 3.2 Login y bienvenida

El ingreso es con el botón "Continuar con Google", claro y centrado. Tras el popup de autenticación, la app aterriza en la pantalla de bienvenida, que ofrece dos caminos: empezar con datos vacíos o cargar datos de ejemplo para recorrer la aplicación completa.

![login y bienvenida](assets/auditoria-ui/capturas/login-bienvenida-collage.png)

### 3.3 Inicio

El corazón de la app: en una sola pantalla, el resumen del mes, los totales, el desglose por categoría, las transacciones recientes y los accesos rápidos.

En el collage, de izquierda a derecha: la pantalla base, el toggle "Ocultar montos" activo y el cambio Mes / Semana:

![inicio](assets/auditoria-ui/capturas/inicio-collage.png)

#### 3.3.1 Montos ocultos

El toggle "Ocultar montos" responde a un uso real del dinero: enseñar la app sin revelar cifras. Un toque y desaparecen el saldo, las carteras y la delta de la pantalla (segunda pantalla del collage, verificado el 29 de noviembre en el build corregido).

#### 3.3.2 Toggle Mes / Semana

El cambio Mes / Semana rehace los totales al instante: cada ventana se pinta con sus propios números (tercera pantalla del collage).

#### 3.3.3 Desglose por categoría

El desglose por categoría usa barras que dejan leer de un vistazo en qué se concentra el dinero. El collage muestra el refinamiento del detalle (PR #169): del porcentaje pegado al monto del estado original a una separación limpia en el build actual:

![desglose antes y despues](assets/auditoria-ui/capturas/desglose-antes-despues-collage.png)

El código de color acompaña toda la app: rojo para gastos y verde para ingresos en la lista de recientes, y el editor ya comparte el mismo criterio (unificado en el PR #169).

### 3.4 Transacciones

La lista del día, con filtros, calendario semanal y selector de cartera: el libro se consulta por día y por cartera sin perder de vista el saldo.

En el collage: a la izquierda la lista del día con su saldo y el filtro de cartera; a la derecha el modal "Seleccionar cartera" con el total y las carteras incluidas:

![transacciones](assets/auditoria-ui/capturas/transacciones-collage.png)

#### 3.4.1 Calendario y día seleccionado

El calendario marca con puntos los días que tienen movimientos: la semana corriente se lee de un vistazo, qué días hubo actividad sin abrir nada.

![calendario y dia 23](assets/auditoria-ui/capturas/calendario-collage.png)

#### 3.4.2 Selector de cartera

El modal muestra el total y las carteras incluidas, de modo que filtrar es elegir de una lista, no escribir. El formato del saldo negativo quedó unificado y fusionado (PR #169).

### 3.5 Editor y formulario de transacción

Anotar un movimiento no cuesta más que unos segundos. El modal de edición carga la categoría, la cartera, la nota y la fecha de la transacción; en el formulario nuevo, los campos obligatorios se ven de inmediato y el botón "Guardar" es grande y alcanzable con el pulgar.

![editor de transaccion](assets/auditoria-ui/capturas/editor-transaccion-collage.png)

El color del monto sigue el código de la app: rojo para gasto y azul para ingreso, en línea con la lista de Inicio (unificado en el PR #169).

### 3.6 Carteras y categorías

La administración del libro vive aquí: el formulario de nueva cartera y la pantalla de categorías, con la pestaña GASTO mostrando sus categorías sembradas y listas para usar.

![cartera nueva y categorias](assets/auditoria-ui/capturas/carteras-categorias-collage.png)

La lista completa de carteras se administra desde Cuenta > Mis carteras (sección 3.10).

### 3.7 Informes

Los accesos "Ver informes" y "Ver detalles" están reservados para la siguiente fase del producto: la demo los señala con el toast "En desarrollo", mientras que los accesos a Transacciones desde Inicio navegan a su pantalla. Captura del toast:

![toast ver informes](assets/auditoria-ui/capturas/pantalla0120-informes-toast.png)

### 3.8 Agente

La pieza distintiva de la app. El chip del agente abre la conversación con preguntas de ejemplo, y al enviar una, el agente responde con datos reales del libro: a la pregunta "¿En qué día gasté más en Comida y bebida?" contesta con el día exacto (15 de agosto de 2026), el rango consultado, las 174 transacciones consideradas y las tres más grandes de ese día. Consultar el libro en lenguaje natural, sobre datos vivos de Firestore, es lo que separa a Cuéntame de una app de finanzas tradicional.

![agente con respuesta](assets/auditoria-ui/capturas/agente-respuesta-ejemplo.png)

### 3.9 Deudas y préstamos

Con el historial de ejemplo cargado, la pantalla muestra los totales "Me deben $ 60.00" y "Debo $ 515.00" y tres compromisos: el préstamo a Diego (cuota 3 de 4, vence 5 dic), el préstamo de Brenda (vence 17 dic) y la compra a cuotas de Tienda El Roble (cuota 2 de 12, vence 15 dic). El detalle de Diego abre con monto, abonado y pendiente, el calendario de cuotas (dos pagadas de cuatro), la próxima cuota y los abonos ya registrados: el seguimiento completo de cada compromiso en una pantalla. Empezando de cero, la pantalla guía con "Anotalos desde el + con «Deuda/Préstamo»".

En el collage: a la izquierda la lista de compromisos con los totales "Me deben $ 60.00" y "Debo $ 515.00"; a la derecha el detalle de Diego:

![deudas y prestamos con datos de ejemplo](assets/auditoria-ui/capturas/deudas-ejemplo-collage.png)

### 3.10 Cuenta

El centro de administración de la app: el perfil de la sesión y seis acordeones (Mis carteras, Deudas y préstamos, Categorías, Soporte, Configuraciones y Acerca) que ordenan toda la gestión en una sola pantalla; cada uno despliega su contenido y responde al toque.

![cuenta](assets/auditoria-ui/capturas/cuenta-collage.png)

### 3.11 Navegación inferior

El tab bar reúne los cuatro destinos (Inicio, Transacciones, Agente, Cuenta) y el botón central "+", que abre el formulario de transacción. Está presente en todas las pantallas de la sesión, así que el registro rápido queda siempre a un toque de distancia.

## 4. Apéndice: las skills que usamos durante el desarrollo

Toda la app se construyó con un flujo basado en skills. Viven en nuestro fork [robert-flo/skills](https://github.com/robert-flo/skills), que parte de [mattpocock/skills](https://github.com/mattpocock/skills), y se instalan en `~/.agents/skills/`. Desde ahí las descubre cualquier agente: Cursor, Antigravity o Claude Code.

Cuatro las hicimos nosotros y llevan el prefijo `ro-`: `ro-lanzar-trio`, `ro-show-me`, `ro-restate-goals` y `ro-post-session-review`. También modificamos una de upstream: en `setup-matt-pocock-skills` cambiamos la etiqueta del rol `ready-for-human` por `ready-to-merge`. El fork, además, no es una simple copia. Tiene una convención de nombres documentada en FORK.md y se sincroniza solo con upstream mediante systemd.

Cada `SKILL.md` sigue el estándar Agent Skills. Lleva un front matter con el nombre y una descripción que explica cuándo usar la skill y cuándo no, instrucciones paso a paso y recursos extra como plantillas, scripts y checklists.

Para desarrollar Cuéntame usamos `grill-with-docs` (junto con `grilling` y `domain-modeling`), `to-spec`, `to-tickets` y `setup-ts-deep-modules`. Para la UI móvil, `cwb-mobile-ui` y `theming` de Code With Beto.

No están de adorno: cambian la forma en que trabaja el agente. Con `grill-with-docs`, el agente no implementa nada hasta cerrar las decisiones con el dueño del producto. Así quedaron definidos, por ejemplo, el modal a pantalla completa del botón + (T006) y la lista congelada de 14 categorías (T007). Con `to-spec` y `to-tickets`, cada sesión de grill termina en issues con su criterio de listo, y la implementación avanza ticket por ticket, con revisión humana antes del merge.

Todo el rastro quedó en el repositorio: los 19 ADRs de `docs/adr/`, los specs e issues de cada tarea y los prompts reales en `docs/evidencia-ia/prompts/` del monorepo.

## 5. Conclusiones y agradecimiento

Cuéntame app demuestra que una idea puede llegar hasta una aplicación real y funcionando en Android y en la web, con un agente conversacional que consulta datos vivos y un flujo de desarrollo documentado de principio a fin. El recorrido de once pantallas de este documento deja constancia del resultado; las skills, los ADRs y los prompts dejan constancia del camino.

Agradecemos al Ing. Ronald Mejía, nuestro instructor, por los conocimientos compartidos a lo largo del programa. Este trabajo es muestra del progreso alcanzado y de la puesta en práctica de lo aprendido en AI For Devs.
