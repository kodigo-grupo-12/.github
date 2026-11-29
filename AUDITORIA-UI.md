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
<p><strong>Informe de entrega: auditoría de UI y recorrido de la aplicación</strong></p>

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

1. **La aplicación y sus enlaces** — qué es, cómo está construida y dónde verla en vivo
2. **Recorrido pantalla por pantalla** — entrada y onboarding, login y bienvenida, Inicio, Transacciones, editor de transacción, carteras y categorías, informes, Agente, deudas y préstamos, Cuenta y navegación inferior
3. **Apéndice: las skills detrás de este recorrido** — qué skills construimos y cómo dirigieron al agente
4. **La propuesta: introducción** — el enfoque del proyecto tal como quedó, ya al día con el monorepo

**Demo en video:** la app en 30 segundos — [ver el video](https://kodigo-grupo-12.github.io/documentacion/video-promo/)

<div style="page-break-after: always;"></div>

<!-- ============================================================ -->
<!-- 1. LA APLICACIÓN Y SUS ENLACES                               -->
<!-- ============================================================ -->
## La aplicación y sus enlaces

**Cuéntame** es una app de finanzas personales para llevar el control del dinero propio: registra ingresos, gastos, préstamos y deudas, guarda cada movimiento en Firebase y mantiene el saldo al día con sincronización en tiempo real entre dispositivos. Está construida con **Expo** (React Native y TypeScript) sobre una sola base de código que corre en Android y en la web; el ingreso es con cuenta de Google y el libro vive en **Cloud Firestore**, con persistencia y datos que se reflejan al instante en cada dispositivo. Un **agente conversacional**, alimentado por Gemini a través de Firebase AI Logic, consulta el libro en tiempo real y responde preguntas sobre las transacciones.

Sus cinco pantallas principales:

| Pantalla | Qué hace |
| :--- | :--- |
| **Inicio** | Resumen rápido del estado financiero: saldo con gráfico, desglose por categoría y cambio entre Mes y Semana. |
| **Transacciones** | Detalle de los movimientos agrupados por fecha, con calendario para elegir el día y filtro por cartera. |
| **Nueva transacción** | Formulario para anotar en segundos un gasto, un ingreso, un préstamo o una deuda. |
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

# Auditoría de UI de Cuéntame, pantalla por pantalla

Recorrido completo de la app con sesión iniciada y datos sembrados, tomado contra el build web servido en local con emuladores de Auth y Firestore (390x844, como un teléfono). Las capturas están en `assets/auditoria-ui/capturas/`, referenciadas con ruta relativa.

Cada pantalla aparece una sola vez: al limpiar el manual se detectó que buena parte de las capturas era la misma pantalla repetida (la navegación web recargaba Inicio y devolvía la misma vista con otro nombre de archivo). Se conservó una imagen por estado real y se corrigió el pie de cada una.

Las observaciones marcadas "Expo Go" hay que confirmarlas en el dispositivo nativo: la web es solo una de las tres metas (nativo, Android, web).

## 1. Entrada y onboarding

Splash y seis pasos de onboarding, en el orden del carrusel: Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad. Textos legibles, ritmo correcto, nada cortado. Controles: botón SALTAR en todos los pasos, y "INICIAR SESIÓN". El salto funciona y lleva directo a login.

![Carrusel de onboarding: splash, Presentación, Gastos por mes, Balance de todo, Metas de ahorro, Agente y Privacidad](assets/auditoria-ui/capturas/onboarding-collage.png)

## 2. Login y bienvenida

Botón "Continuar con Google" claro y centrado. Tras el popup de Auth, la app aterriza en la pantalla de bienvenida, que ofrece empezar con datos vacíos o con datos de ejemplo.

![login y bienvenida](assets/auditoria-ui/capturas/login-bienvenida-collage.png)

Observación: entre el cierre del popup y el primer contenido hay una espera sin indicador de carga (web). Verificar en Expo Go si aparece el spinner nativo.

## 3. Inicio

Resumen del mes, totales, desglose por categoría, transacciones recientes y accesos rápidos.

En el collage, de izquierda a derecha: la pantalla base, el toggle "Ocultar montos" activo y el cambio Mes / Semana:

![inicio](assets/auditoria-ui/capturas/inicio-collage.png)

### 3.1 Montos ocultos

El toggle "Ocultar montos" oculta seguro, carteras y delta, pero deja el Balance total visible (segunda pantalla del collage), re-verificado el 29 nov en el build corregido. Expo Go.

### 3.2 Toggle Mes / Semana

Ambos estados se pintan bien y los totales cambian de ventana (tercera pantalla del collage).

### 3.3 Desglose por categoría

El desglose con barras es correcto; la separación entre monto y porcentaje quedó corregida y fusionada (PR #169):

En el collage, a la izquierda el estado original con el porcentaje pegado al monto y a la derecha el corregido:

![desglose antes y despues](assets/auditoria-ui/capturas/desglose-antes-despues-collage.png)

La lista de transacciones recientes usa rojo para gastos y verde para ingresos; el editor ahora coincide en el gasto (corregido y fusionado en el PR #169).


## 4. Transacciones

Lista del día con filtros, calendario semanal y selector de cartera.

En el collage: a la izquierda la lista del día con su saldo y el filtro de cartera; a la derecha el modal "Seleccionar cartera" con el total y las carteras incluidas:

![transacciones](assets/auditoria-ui/capturas/transacciones-collage.png)

Sin captura válida: la ayuda "?" y el avance de día con "»»". En el recorrido, esos toques lanzaban el toast "En desarrollo" y devolvían la misma vista, así que las capturas correspondientes eran repeticiones y se quitaron. Pendiente en Expo Go.

### 4.1 Calendario y día seleccionado

El calendario marca con puntos los días con movimientos, pero solo muestra la semana corriente: los días con movimientos de semanas anteriores no se alcanzan tocando.

![calendario y dia 23](assets/auditoria-ui/capturas/calendario-collage.png)

### 4.2 Selector de cartera

Modal con el total y las carteras incluidas (a la derecha del collage de arriba). El formato unificado del saldo negativo quedó corregido y fusionado (PR #169); la captura es anterior a esa corrección.

## 5. Editor y formulario de transacción

El modal de edición carga categoría, cartera, nota y fecha de la transacción. En el formulario nuevo, los campos obligatorios quedan claros. El botón "Guardar" es grande y alcanzable con el pulgar.

![editor de transaccion](assets/auditoria-ui/capturas/editor-transaccion-collage.png)

El color del monto quedó corregido: rojo para gasto y azul para ingreso, igual que en la lista de Inicio (PR #169); la captura es anterior a la corrección.

## 6. Carteras y categorías

Formulario de nueva cartera y pantalla de categorías (pestaña GASTO con sus categorías sembradas).

![cartera nueva y categorias](assets/auditoria-ui/capturas/carteras-categorias-collage.png)

Sin captura válida: el formulario de nueva categoría y la lista de carteras fuera de Cuenta (la lista de carteras vive en Cuenta > Mis carteras, sección 10).

## 7. Informes

Tocar "Ver informes" o "Ver detalles" lanza el toast "En desarrollo" y no navega a ninguna pantalla. Los accesos a Transacciones desde Inicio sí navegan. Captura del toast:

![toast ver informes](assets/auditoria-ui/capturas/pantalla0120-informes-toast.png)

## 8. Agente

El chip del agente abre la conversación con preguntas de ejemplo. Al enviar una, el agente responde con datos del libro: a la pregunta "¿En qué día gasté más en Comida y bebida?" contesta con el día (15 de agosto de 2026), el rango consultado, las 174 transacciones consideradas y las tres más grandes de ese día.

![agente con respuesta](assets/auditoria-ui/capturas/agente-respuesta-ejemplo.png)

Observación: la respuesta llega como texto plano y el Markdown no se renderiza: las negritas se muestran con sus asteriscos ("**512.90**") y la lista numerada sale como líneas sueltas. Falta el paso de renderizado en la burbuja de respuesta.

## 9. Deudas y préstamos

Con el historial de ejemplo cargado, la pantalla muestra los totales "Me deben $ 60.00" y "Debo $ 515.00" y tres compromisos: el préstamo a Diego (cuota 3 de 4, vence 5 dic), el préstamo de Brenda (vence 17 dic) y la compra a cuotas de Tienda El Roble (cuota 2 de 12, vence 15 dic). El detalle de Diego abre con monto, abonado y pendiente, el calendario de cuotas (dos pagadas de cuatro), la próxima cuota y los abonos ya registrados. Sin datos de ejemplo ("Empezar de cero"), la pantalla vuelve al texto guía "Anotalos desde el + con «Deuda/Préstamo»".

En el collage: a la izquierda la lista de compromisos con los totales "Me deben $ 60.00" y "Debo $ 515.00"; a la derecha el detalle de Diego:

![deudas y prestamos con datos de ejemplo](assets/auditoria-ui/capturas/deudas-ejemplo-collage.png)

## 10. Cuenta

Perfil de la sesión y los seis acordeones: Mis carteras, Deudas y préstamos, Categorías, Soporte, Configuraciones y Acerca. Todos abren y cierran bien; el contenido coincide con lo esperado.

![cuenta](assets/auditoria-ui/capturas/cuenta-collage.png)

## 11. Navegación inferior

Los cuatro destinos del tab bar (Inicio, Transacciones, Agente, Cuenta) más el botón central "+", que abre el formulario de transacción. El tab bar es visible en todas las capturas anteriores; las capturas dedicadas a Inicio, Transacciones y Agente eran copias de esas pantallas y se quitaron.

## Apéndice: las skills detrás de este recorrido

Este recorrido salió del mismo flujo con skills con el que se construyó toda la app. Las skills viven en nuestro fork [robert-flo/skills](https://github.com/robert-flo/skills) (fork de [mattpocock/skills](https://github.com/mattpocock/skills)) y se instalan en `~/.agents/skills/`, de donde las descubre cualquier agente (Cursor, Antigravity, Claude Code).

Cuatro son de fabricación propia, con el prefijo `ro-`: `ro-lanzar-trio`, `ro-show-me`, `ro-restate-goals` y `ro-post-session-review`. Sobre una de upstream también metimos mano: en `setup-matt-pocock-skills` corregimos la etiqueta del rol `ready-for-human` a `ready-to-merge`. Y el fork no es solo copiar: tiene convención de nombres documentada en FORK.md y sincronización automática contra upstream con systemd. Cada `SKILL.md` sigue el estándar Agent Skills: front matter con nombre y descripción semántica (cuándo usar la skill y cuándo no), instrucciones por pasos y recursos adicionales (plantillas, scripts, checklists).

Las que dirigieron Cuéntame fueron `grill-with-docs` (con `grilling` y `domain-modeling`), `to-spec`, `to-tickets` y `setup-ts-deep-modules`; para la parte de UI móvil, `cwb-mobile-ui` y `theming` de Code With Beto. No son decoración: cambian cómo trabaja el agente. Con `grill-with-docs` no implementa nada hasta cerrar las decisiones con el dueño; así se fijaron, por ejemplo, el modal a pantalla completa del botón + (T006) y la lista congelada de 14 categorías (T007). Con `to-spec` y `to-tickets` cada grill termina en issues con criterio de listo y la implementación va ticket por ticket, con revisión humana antes del merge. El rastro completo quedó en el repositorio: los 19 ADRs de `docs/adr/`, los specs e issues de cada tarea y los prompts reales en `docs/evidencia-ia/prompts/` del monorepo.

## La propuesta: introducción

**Enfoque del proyecto:** aplicación con **Expo** para **Android** y **web** de control financiero personal (demo), integrada con un agente conversacional con **Gemini** (vía Firebase AI Logic) de solo lectura: consulta, suma y compara movimientos; no crea ni modifica movimientos ni registra gastos por chat.

En esta etapa la aplicación se llama Cuéntame. El nombre puede cambiar.

### Qué es el proyecto

Una persona lleva sus ingresos y sus gastos en un libro de movimientos. Cada movimiento tiene un monto en dólares (USD), una categoría y una fecha; el saldo es la suma de los ingresos menos la suma de los gastos y se calcula al mostrarlo. La necesidad que cubre la demo es mantener ese control sin apuntar en notas sueltas: saber qué entra, qué sale y en qué categoría se concentra el dinero.

La entrega es una demo con una sola aplicación Expo, con cuatro pestañas y un botón central para anotar un movimiento:

- **Inicio.** Resumen del mes, totales, desglose por categoría y transacciones recientes.
- **Transacciones.** Lista del día con filtros, calendario y selector de cartera.
- **Agente.** Un chat donde la persona pregunta por su libro y recibe una respuesta en lenguaje natural.
- **Cuenta.** Perfil de la sesión, Mis carteras, Deudas y préstamos, Categorías y configuraciones.

Android y la web muestran el mismo libro.

### Qué aporta el agente de solo lectura

El agente consulta el libro en lugar de escribirlo: lee movimientos, los suma y los compara, y responde con cifras del libro. Si le piden anotar, editar o borrar algo, indica que eso se hace en el área de ingresos o en la de gastos, y no lo hace. El límite es deliberado: la persona escribe el libro y el agente ayuda a leerlo.

Combinar la aplicación con el agente aporta preguntas en lenguaje natural sobre datos reales del libro, sin que la persona tenga que buscar las cifras a mano.
