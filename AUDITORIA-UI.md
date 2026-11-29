# Auditoría de UI de Cuéntame, pantalla por pantalla

Recorrido completo de la app con sesión iniciada y datos sembrados, tomado contra el build web servido en local con emuladores de Auth y Firestore (390x844, como un teléfono). Las capturas están en `assets/auditoria-ui/capturas/`, referenciadas con ruta relativa.

Cada pantalla aparece una sola vez: al limpiar el manual se detectó que buena parte de las capturas era la misma pantalla repetida (la navegación web recargaba Inicio y devolvía la misma vista con otro nombre de archivo). Se conservó una imagen por estado real y se corrigió el pie de cada una.

Los hallazgos marcados "Expo Go" hay que confirmarlos en el dispositivo nativo: la web es solo una de las tres metas (nativo, Android, web).

## Hallazgos (resumen)

1. **Montos ocultos inconsistente.** Al activar "Ocultar montos", algunas cifras siguen visibles en pantalla. Comparar `pantalla010-inicio.png` (visibles) con `pantalla071-inicio-montos-ocultos.png` (ocultos). Expo Go.
2. **Tres formatos para el mismo saldo negativo.** El saldo -$4471.78 de Tarjeta se muestra como "$ -4471.78" en rojo en Inicio, como "-$4471.78" en gris en Mis carteras y como "-$ 4471.78" en gris en el selector de cartera. Evidencia: `pantalla010-inicio.png`, `pantalla031-carteras.png`, `pantalla077-transacciones-selector-cartera.png`. Expo Go.
3. **Agente sin respuesta útil.** La pregunta del agente queda enviada sin respuesta visible. Evidencia: `pantalla078-agente-respuesta.png` (pregunta enviada, conversación vacía). Expo Go.
4. **Porcentaje pegado al monto en el desglose por categoría.** Se lee "$ 211.7933%", "$ 164.4926%", etc.: falta separación entre monto y porcentaje. Evidencia: `pantalla0111-inicio-desglose.png`.
5. **Color del monto en el editor de transacción.** Un gasto se muestra con monto verde en el editor (`pantalla041-editar-transaccion.png`) y en rojo en la lista de Inicio (`pantalla010-inicio.png`). Criterio a unificar: gasto rojo, ingreso verde.
6. **En web, tocar los accesos desde Inicio recarga y vuelve a Inicio.** "Transacciones", "Ver informes" y "Ver detalles" no se aprecian como navegación en el build web: varias capturas pensadas como pantallas nuevas resultaron ser Inicio otra vez. Confirmar en Expo Go si es nativo o solo de la exportación web.
7. **El calendario solo muestra la semana corriente.** El día 22 (con movimientos) no se alcanza tocando; habría que avanzar semanas. Evidencia: `pantalla075-transacciones-calendario.png`, `pantalla0108-calendario-dia23.png`.

## 1. Entrada y onboarding

Splash y seis pasos de onboarding. Textos legibles, ritmo correcto, nada cortado. Controles: botón SALTAR en todos los pasos, y "INICIAR SESIÓN". El salto funciona y lleva directo a login.

![splash](assets/auditoria-ui/capturas/pantalla001-entrada-splash.png)
![Presentación](assets/auditoria-ui/capturas/pantalla004-onboarding.png)
![Gastos por mes](assets/auditoria-ui/capturas/pantalla005-onboarding.png)
![Balance de todo](assets/auditoria-ui/capturas/pantalla001-onboarding.png)
![Metas de ahorro](assets/auditoria-ui/capturas/pantalla006-onboarding.png)
![Agente](assets/auditoria-ui/capturas/pantalla002-onboarding.png)
![Privacidad](assets/auditoria-ui/capturas/pantalla003-onboarding.png)

## 2. Login y bienvenida

Botón "Continuar con Google" claro y centrado. Tras el popup de Auth, la app aterriza en la pantalla de bienvenida, que ofrece empezar con datos vacíos o con datos de ejemplo.

![login](assets/auditoria-ui/capturas/pantalla007-login.png)
![bienvenida](assets/auditoria-ui/capturas/pantalla008-bienvenida.png)

Observación: entre el cierre del popup y el primer contenido hay una espera sin indicador de carga (web). Verificar en Expo Go si aparece el spinner nativo.

## 3. Inicio

Resumen del mes, totales, desglose por categoría, transacciones recientes y accesos rápidos.

![inicio](assets/auditoria-ui/capturas/pantalla010-inicio.png)

### 3.1 Montos ocultos

El toggle "Ocultar montos" funciona, pero deja cifras visibles en algunos bloques (hallazgo 1).

![montos ocultos](assets/auditoria-ui/capturas/pantalla071-inicio-montos-ocultos.png)

### 3.2 Toggle Mes / Semana

Ambos estados se pintan bien y los totales cambian de ventana.

![toggle mes](assets/auditoria-ui/capturas/pantalla053-inicio-toggle-mes.png)

### 3.3 Desglose por categoría

El desglose con barras es correcto salvo el porcentaje pegado al monto (hallazgo 4). La lista de transacciones recientes usa rojo para gastos y verde para ingresos, que contrasta con el verde del editor (hallazgo 5).

![desglose](assets/auditoria-ui/capturas/pantalla0111-inicio-desglose.png)

## 4. Transacciones

Lista del día con filtros, calendario semanal y selector de cartera.

![transacciones](assets/auditoria-ui/capturas/pantalla072-transacciones-base.png)

Sin captura válida: la ayuda "?" y el avance de día con "»»". En el recorrido, esos toques recargaban Inicio (hallazgo 6), así que las capturas correspondientes eran repeticiones y se quitaron. Pendiente en Expo Go.

### 4.1 Calendario y día seleccionado

El calendario marca con puntos los días con movimientos. Ver hallazgo 7.

![calendario](assets/auditoria-ui/capturas/pantalla075-transacciones-calendario.png)
![calendario dia 23](assets/auditoria-ui/capturas/pantalla0108-calendario-dia23.png)

### 4.2 Selector de cartera

Modal con el total y las carteras incluidas. Aquí también se ve el saldo negativo de Tarjeta en su tercer formato (hallazgo 2).

![selector cartera](assets/auditoria-ui/capturas/pantalla077-transacciones-selector-cartera.png)

## 5. Editor y formulario de transacción

El modal de edición carga categoría, cartera, nota y fecha de la transacción. En el formulario nuevo, los campos obligatorios quedan claros. El botón "Guardar" es grande y alcanzable con el pulgar.

![editar transaccion](assets/auditoria-ui/capturas/pantalla041-editar-transaccion.png)
![detalle](assets/auditoria-ui/capturas/pantalla097-transaccion-detalle.png)
![nueva transaccion](assets/auditoria-ui/capturas/pantalla063-nueva-transaccion-form.png)

Observación: color del monto inconsistente con la lista de Inicio (hallazgo 5).

## 6. Carteras y categorías

Formulario de nueva cartera y pantalla de categorías (pestaña GASTO con sus categorías sembradas).

![cartera nueva](assets/auditoria-ui/capturas/pantalla043-cartera-nueva.png)
![categorias](assets/auditoria-ui/capturas/pantalla0104-cuenta-categorias.png)

Sin captura válida: el formulario de nueva categoría y la lista de carteras fuera de Cuenta (la lista de carteras vive en Cuenta > Mis carteras, sección 10).

## 7. Informes

Sin captura válida en el build web: los accesos "Ver informes" y "Ver detalles" recargan Inicio (hallazgo 6), así que las capturas tomadas como pantallas de informes eran repeticiones de Inicio y de su desglose, y se quitaron. Pendiente de capturar en Expo Go.

## 8. Agente

El chip del agente abre la conversación con preguntas de ejemplo. Al enviar una, queda sin respuesta visible (hallazgo 3).

![agente](assets/auditoria-ui/capturas/pantalla024-agente.png)
![agente pregunta enviada](assets/auditoria-ui/capturas/pantalla078-agente-respuesta.png)

## 9. Deudas y préstamos

Pantalla vacía con el texto guía "Anotalos desde el + con «Deuda/Préstamo»".

![deudas y prestamos](assets/auditoria-ui/capturas/pantalla0103-cuenta-deudasyprestamos.png)

## 10. Cuenta

Perfil de la sesión y los seis acordeones: Mis carteras, Deudas y préstamos, Categorías, Soporte, Configuraciones y Acerca. Todos abren y cierran bien; el contenido coincide con lo esperado.

![cuenta](assets/auditoria-ui/capturas/pantalla-nav-cuenta.png)
![mis carteras](assets/auditoria-ui/capturas/pantalla031-carteras.png)
![soporte](assets/auditoria-ui/capturas/pantalla0105-cuenta-soporte.png)
![configuraciones](assets/auditoria-ui/capturas/pantalla0106-cuenta-configuraciones.png)
![acerca](assets/auditoria-ui/capturas/pantalla0107-cuenta-acerca.png)

## 11. Navegación inferior

Los cuatro destinos del tab bar (Inicio, Transacciones, Agente, Cuenta) más el botón central "+", que abre el formulario de transacción. El tab bar es visible en todas las capturas anteriores; las capturas dedicadas a Inicio, Transacciones y Agente eran copias de esas pantallas y se quitaron.

## Pendiente de verificar en Expo Go

- Hallazgos 1, 2, 3, 6 y 7 (pueden ser particulares del build web).
- Capturas que faltan: informes y su detalle, la ayuda de transacciones, el formulario de nueva categoría y el color de los íconos de carteras entre pantallas.
- Hápticos, transiciones y navbar en dedo, que la web no muestra.
