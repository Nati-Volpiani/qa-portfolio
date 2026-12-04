# Caso de soporte: tiempo de permanencia inflado en un dashboard de producción

**Rol:** QA (testing manual), con asistencia de IA (Claude Code)

**Producto:** plataforma SaaS de analítica para tiendas físicas. Uno de los widgets del dashboard muestra, para cada zona de la tienda, cuánto tiempo permanece en promedio cada visitante.

> **Datos ficticios.** Las cifras, los horarios y los volúmenes de este caso son ilustrativos y no corresponden a los reales. El método descrito es el que se aplicó. Se omitieron los nombres de la empresa, del cliente y de las personas.

## Resumen

Un dashboard de producción mostraba tiempos promedio que cambiaban mucho a lo largo del día. En una zona donde la permanencia real rondaba los 30 segundos, el widget llegó a mostrar varios minutos.

Con los datos crudos de la base se reprodujeron exactamente los tres valores reportados. Así se encontró la causa: un error de lógica en el cálculo del día en curso. El bug se reportó al equipo de desarrollo y, una vez arreglado, se verificó el arreglo en desarrollo y en producción.

## Quién ejecutó cada paso

- **[Manual]**: ejecución manual de QA.
- **[IA]**: ejecución de la IA (Claude Code), con supervisión y revisión manual.

La IA no ejecutó nada en producción. Todas las acciones sobre producción fueron manuales.

## 1. El reporte

El equipo de producto envió tres capturas del mismo widget. Las tres eran del mismo día, tomadas a media mañana, al mediodía y a media tarde, y pedían el mismo período: el día completo. En una de las zonas, el promedio pasó de 8 minutos a 3 minutos y después a poco más de 1 minuto.

La consulta era: ¿esos valores salen realmente de los datos o son un error de pantalla?

## 2. Investigación

### Paso 1: acotar el problema [Manual]

En la interfaz se comparó un día ya terminado con el día en curso. El día terminado mostraba siempre el mismo valor; el día en curso cambiaba de una consulta a otra. El problema aparecía solo al mirar el día en curso.

### Paso 2: leer el código [IA]

La IA leyó el código de la aplicación, sin modificarlo, y propuso una hipótesis: al calcular el día en curso, el cálculo no se cortaba en la hora actual, sino que llegaba hasta el final del día. Es decir, contaba como presentes a personas durante horas que todavía no habían ocurrido.

### Paso 3: definir los casos de prueba [Manual]

Se escribieron los casos de prueba de la investigación, cada uno con su resultado esperado:
- un control, para comprobar que el cálculo hecho fuera de la aplicación dé lo mismo que el widget;
- uno por cada captura, para reconstruir el valor que mostraba la pantalla en ese momento;
- un caso negativo, para ver qué da el mismo cálculo sin estirar la última lectura.

### Paso 4: obtener los datos de producción sin saturar el servidor [IA] + [Manual]

Como era la base de producción, la que usa la aplicación en vivo, cada consulta se planificó para no sobrecargar el servidor.
- [IA] Preparación de las consultas, con tres reglas:
  - el día se dividió en tramos cortos, para que cada consulta trajera pocas filas;
  - antes de descargar cada tramo se contaron sus filas, para saber de antemano cuántas iba a devolver;
  - cada consulta tenía un tiempo máximo de ejecución, para que se cortara sola si tardaba más.
- [Manual] Ejecución de las consultas: se ejecutaron de a una, con un usuario de solo lectura. Los resultados se exportaron a archivos, para hacer los cálculos en una computadora local y no en el servidor. Al terminar, se comprobó que no hubiera quedado ninguna consulta en ejecución.
- Resultado: se obtuvieron todas las lecturas del día con consultas cortas, sin ninguna demora en el servidor.

### Paso 5: repetir el cálculo fuera del servidor [IA]

La IA escribió un script local que aplica sobre las lecturas exportadas la misma receta de cálculo que usa la aplicación. Para cada captura simuló lo que veía la pantalla en ese momento: usó solo los datos que existían hasta esa hora y probó varios momentos de corte posibles.

### Paso 6: resultado

- Las tres capturas se reprodujeron **exactamente**.
- En las tres, el valor inflado aparecía cuando la última lectura de la zona tenía 1 o más personas.
- Ejemplo: en la captura de media mañana, la última lectura de una zona tenía 2 personas. El cálculo las contó como presentes hasta el final del día, más de 12 horas que todavía no habían pasado. Con eso, el promedio pasó de unos 30 segundos a 8 minutos.
- Caso negativo: con los mismos datos, pero cortando el cálculo en la hora real, los tres momentos dieron valores normales, de entre 25 y 35 segundos.

## 3. Cómo se validó el trabajo de la IA

Antes de dar por buenos los resultados del script, se comprobó que calculaba lo mismo que la aplicación:

- **Contra la API [Manual] + [IA]:** para un tramo corto, se consultó manualmente el valor del widget en la API y el script dio el mismo resultado.
- **Contra la interfaz [Manual]:** para el día completo y para dos horas sueltas, el script dio lo mismo que había mostrado la interfaz en verificaciones manuales anteriores.
- **Cálculo a mano [Manual]:** se recalculó a mano un tramo de lecturas, y el resultado coincidió con el del script.
- **La fórmula, verificada antes [Manual]:** días antes, la fórmula del widget se había calculado a mano en 8 escenarios de prueba controlados, como visitas simultáneas, lecturas duplicadas o visitas que cruzan la medianoche. Los 8 coincidieron con el widget.
- **Caso negativo [IA]:** el mismo cálculo, sin estirar la última lectura, dio valores normales. Eso confirma que el estiramiento explica la diferencia, y no otro factor.

## 4. Causa

Un error de lógica en el cálculo del día en curso: no se cortaba en la hora actual. La última cantidad de personas registrada se mantenía hasta el final del día y sumaba tiempo de permanencia que todavía no había pasado.

- El efecto era mayor a la mañana, porque quedaban más horas por delante y había menos visitas entre las cuales repartir ese tiempo. A lo largo del día se iba achicando.
- Con un día ya terminado no ocurría, porque la última lectura del día es 0 personas.
- Se descartaron otras causas, como un error de pantalla o datos dañados.

## 5. Reporte y verificación del arreglo

- **Reporte:** se envió un informe técnico al equipo de desarrollo y se cargó el reporte del bug en inglés. Desarrollo confirmó el bug y lo corrigió: ahora el cálculo se corta en la última lectura disponible.
- **Verificación en desarrollo [Manual] + [IA]:** los casos de prueba se escribieron manualmente. La IA calculó los valores esperados a partir de las lecturas crudas. En la interfaz se verificaron manualmente 5 casos y una regresión de los 8 escenarios de prueba. Todos dieron PASS.
- **Verificación en producción [Manual]:** los casos de prueba se escribieron y ejecutaron manualmente. Se hicieron 3 observaciones en distintos momentos del día, comparando el día en curso en la interfaz con la API cortada en la hora actual. Los valores fueron estables, sin saltos. Un segundo control, unos días después, también dio PASS.

## Qué aportó la automatización

Reconstruir a mano miles de lecturas para 3 momentos distintos, probando varios cortes en cada uno, no era viable. Con el script, cada reconstrucción pasó a ser una ejecución.

El trabajo manual se concentró en tres cosas:
- definir qué había que comprobar y escribir los casos de prueba;
- ejecutar las consultas en producción de forma segura;
- validar, con controles y cálculos a mano, que el script calculaba lo mismo que la aplicación.

---

[← Volver al portfolio](../README.md)
