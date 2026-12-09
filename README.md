# Claro — Control de gastos

App de finanzas personales en MXN. Funciona en el navegador y se puede instalar en el celular.

**Abrir la app:** https://roabit.github.io/Control-de-gastos/

- **Android (Chrome):** menú ⋮ → «Instalar app» o «Agregar a pantalla de inicio».
- **iPhone (Safari):** botón Compartir → «Agregar a inicio».

Tus datos se guardan solo en tu dispositivo. Descarga un respaldo de vez en cuando desde Configuración.

## Incluye

- Registro manual de ingresos, gastos e inversiones.
- Panel con saldo, categorías, flujo mensual y movimientos recientes.
- Gráfica real de ingresos, gastos y neto; excluye aportaciones para no confundir capital con gasto.
- Planes semanales, quincenales, mensuales o anuales y estimaciones separadas de movimientos reales.
- Tarjetas de crédito con día de corte, días para pagar después del corte (la fecha límite puede caer en el mes siguiente) y límite de crédito: avisos configurables (días de anticipación), aviso en el Resumen, en Recordatorios y como notificación, y marcas en la gráfica del mes.
- Presupuestos por categoría, metas de ahorro y recordatorios (pueden repetirse cada día, semana, quincena, mes o año). La gráfica de Límites resta del dinero disponible tus gastos recurrentes (renta, suscripciones) y tus límites; si un límite y un gasto recurrente tienen el mismo nombre, solo cuenta el límite.
- Sección «Cuentas» aparte para débito y crédito: saldo total, ingresos y gastos del mes, y una gráfica del saldo estimado de cada cuenta a 1, 3, 6 o 12 meses con tus planes recurrentes (los planes sin cuenta se cuentan en la cuenta que recibe tu ingreso). Las deudas se muestran con signo negativo.
- Traspasos entre cuentas y pago real de la tarjeta («Pagar tarjeta o pasar entre cuentas»): no cuentan como gasto ni ingreso.
- Si un movimiento es del mismo día (o antes) que el saldo registrado de la cuenta, la app pregunta si ya estaba incluido o si debe restarse, y recuerda la respuesta para esa cuenta.
- En todas las gráficas de líneas puedes tocar un nombre de la leyenda para ocultar o mostrar esa línea; la explicación de cada gráfica está en su «?».
- Gastos por categoría de hoy, esta semana, esta quincena, este mes o este año.
- «Comparar» en Movimientos: elige semana, quincena, mes, año o fechas libres y compara dos periodos (por ejemplo, esta semana contra la anterior o este diciembre contra el pasado). Muestra ingresos, gastos, ahorro y aportaciones lado a lado, la diferencia por categoría y una frase con el cambio principal. Si un periodo aún no termina, compara los mismos días de cada uno. En el Resumen, la tarjeta «Este mes vs. el anterior».
- Plan recurrente para pagar el total de la tarjeta: el monto es lo que debes al corte y el pago queda entre el corte y la fecha límite.
- Portafolio por banco/producto y distribución que se actualiza al seleccionar un punto de la proyección.
- Gráfica de proyección de inversiones (solo inversiones, sin cuentas de débito ni crédito) en días, meses o años, con una línea por producto, una línea total y una tabla con el valor de cada inversión.
- Tope opcional a las aportaciones de capital; el excedente de aportaciones planeadas puede redirigirse a otra inversión.
- Metas con origen y destino: el ahorro sale de una cuenta (por ejemplo, la nómina) y se guarda en una cuenta de débito o en una inversión; su saldo cuenta como avance. También se pueden vincular a una inversión, a sus intereses estimados o al portafolio completo; el vínculo solo muestra progreso, no aparta dinero.
- Tasas fijas o variables, capitalización, impuestos, comisiones y registro de aportaciones/retiros.
- Exportación e importación de respaldo en JSON, con un aviso en el inicio si llevas más de 14 días sin descargar uno.
- Gráfica principal con el saldo diario de cada banco (o cuenta/inversión) y el total. Periodo a elegir: este mes, mes pasado, mes pasado y este, últimos 3 meses o fechas libres (hasta 1 año); se pueden combinar libremente cuentas, inversiones, total, ingresos, gastos, neto y el estimado, y ajustar y la escala del eje vertical. El saldo de una cuenta es su punto de partida, no un ingreso.
- Movimientos, planes recurrentes (por ejemplo, la nómina) e inversiones conectables a una cuenta de banco. Después de hoy, la gráfica principal muestra con línea punteada un estimado del saldo con esos planes, tus límites por categoría y tus gastos típicos; ingresos, gastos y neto también siguen después de hoy. «¿De dónde sale el estimado?» desglosa por cuenta lo que entra y sale, y avisa si a una cuenta no se le resta ningún gasto.
- Aportaciones futuras de una inversión en una sola opción: ninguna, monto fijo mensual o apartar de un ingreso recurrente.
- Gastos típicos según tu historial (desde la primera semana de datos): las proyecciones restan lo que sueles gastar por cuenta y categoría, sin contar tus planes recurrentes ni las categorías con límite, y descuentan lo que ya gastaste este mes. Una franja muestra el rango entre un mes pesado y uno tranquilo. Se puede apagar desde «Ajustar gráfica» o en cada gráfica.
- Inversiones que se pagan con un ingreso recurrente y proyección a 1 año por defecto.
- ISR estimado con la retención de México 2026 (0.9% anual sobre el saldo) como valor recomendado.
- Plan para reponer cuando un gasto supera su límite, apartando dinero de un ingreso recurrente.
- Explicaciones "?" en lenguaje sencillo en cada sección y campo; en el celular se abren debajo del campo, una a la vez.
- Una frase corta bajo el título de cada sección dice para qué sirve (se puede ocultar en Configuración), y las secciones vacías explican qué ganas al llenarlas con un botón para empezar.
- Tutorial breve de 6 pasos la primera vez que abres la app: no tiene botón para cerrar, se termina con «Siguiente» hasta «Empezar» (se puede volver a ver en Configuración).
- Gráficas que se actualizan con tus propios registros y el mes actual.
- Funcionamiento local sin conexión una vez servida desde un hosting HTTPS.

## Contador de visitas

La app usa GoatCounter (sin cookies) para contar cuántas personas la abren. El conteo solo se ve en el panel privado https://claro.goatcounter.com; en la app pública no aparece nada. Nunca se envían movimientos, cuentas ni montos.

## Estado de datos

En esta versión, los datos se guardan únicamente en el navegador de cada dispositivo. No hay cuenta ni sincronización todavía. Los avisos de recordatorios aparecen cuando abres la app en la fecha del recordatorio (o después); no pueden llegar mientras la app está cerrada.

La app inicia sin movimientos ni datos de muestra. Usa "Descargar respaldo" para guardar una copia de tus datos y "Cargar respaldo" (en Configuración) para recuperarla en este u otro dispositivo; cargar un respaldo reemplaza los datos actuales. La app pide al navegador que no borre sus datos automáticamente y avisa cuando hay una nueva versión disponible. El balance real del mes se calcula como ingresos menos gastos. Las inversiones y los planes recurrentes se muestran aparte; el primero no representa el saldo bancario total.

Las proyecciones son orientativas: tratan la tasa anual como nominal y la dividen según la frecuencia de capitalización (semanal incluida), suponen que la tasa actual permanece estable, calculan impuestos sobre rendimientos y descuentan la comisión anual de forma proporcional. Las sugerencias de tasa son ejemplos, no ofertas vigentes. Los planes recurrentes se administran desde Presupuestos y nunca se suman a movimientos reales. Los topes de aportación se configuran manualmente por producto; al alcanzarlos se detienen las aportaciones, mientras los intereses siguen el método compuesto o simple que se elija. El capital inicial total suma saldos iniciales de cuentas e inversiones; evita registrar dos veces el mismo dinero. Las aportaciones y retiros pueden reflejarse también en movimientos, pero la gráfica principal de ingreso/gasto los excluye.

La app incluye una página de privacidad, términos y aviso financiero en `legal.html`. Si se agregan cuentas, sincronización, analítica, publicidad, pagos o servicios de terceros, hay que actualizarla antes de activarlos.

## Publicación

La app se publica con GitHub Pages desde la rama `main`. Cada cambio en `main` se publica solo en uno o dos minutos. Al cambiar archivos, sube el número de versión en `service-worker.js` (`claro-vNN`). La app busca siempre primero la versión más nueva en internet, usa la copia guardada solo sin conexión y se actualiza sola al abrirla.

## Contacto

Responsable: Fernando Roa Castillo (RoaBit) · claros.help@gmail.com

## Licencia

© 2026 Fernando Roa Castillo. Todos los derechos reservados. El código es visible, pero no se permite copiarlo, modificarlo ni redistribuirlo sin permiso.

## Actualizaciones

La app no descarga versiones nuevas por su cuenta. Al abrirla revisa `version.json` (~2 KB), calcula cuánto pesan
solo los archivos que cambiaron y pregunta «¿Descargarla?». Si aceptas, baja esos archivos, comprueba que llegaron
completos y recarga. También se puede revisar en Configuración → Actualizaciones.

Antes de cada publicación hay que regenerar la lista de archivos: `python3 tools/make-version.py`.
