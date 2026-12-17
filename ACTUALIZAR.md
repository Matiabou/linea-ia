# Actualización diaria de Línea IA

Objetivo: que la página refleje las novedades de IA del día sin romper el diseño.

1. Buscá en la web (modo extended) las noticias de IA de las últimas 24 h. Leé al menos dos fuentes de resumen diario y verificá versiones y fechas en una segunda fuente cuando puedas.
2. Editá solo el `<script>` de `index.html`:
   - `EDITION`: la fecha de hoy (YYYY-MM-DD, hora de Argentina).
   - `NEWS`: agregá arriba entre 3 y 8 noticias del día. Formato: `{d,g,h,t,y,x,s}`. `g` es una de Modelo, Herramienta, Agentes, Negocio, Regulación o Seguridad. `h:1` solo para lo realmente importante. `t` es el título corto, `y` una línea de "qué significa para vos" y `x` el detalle. `s` son claves de `S`; agregá a `S` las fuentes nuevas. Borrá las noticias de más de 14 días.
   - `CHANGES`: lo que cambió en las recomendaciones en los últimos 7 días. Sacá lo que tenga más de 7 días.
   - `CATS`: cambiá una recomendación solo si un lanzamiento o retiro claro lo justifica. Marcá `nw:'D mmm'` en lo nuevo y sacá las marcas de más de 7 días.
   - En el HTML: actualizá solo la hora de "Última actualización" (`<b id="upd">`). El rango de noticias, el "Actualizado hoy", el cartel de llegadas, los contadores y el gráfico por tema se calculan solos a partir de los datos.
   - Mapa del hero: los nombres de las estaciones están en el array `MAP` (`t`). Cambiá uno solo si cambió la recomendación de esa línea. No toques `MAPL` ni las coordenadas.
   - No cambies el diseño, el CSS ni las funciones: la tarea diaria solo edita datos.
3. Español rioplatense y frases cortas. Nada inventado: si un dato no está confirmado, no va.
4. Verificá con `node --check` sobre el script extraído y comprobá que todos los íconos de lucide usados existan en la versión 0.460.0.
5. Publicá: commit y push al repo público, y republicá el artifact (slug d6739bbe-cbb5-4369-8ba9-75dc1ceceaca).
6. Si un día no hay novedades relevantes, igual actualizá `EDITION` y la hora, y decilo en el resumen.
