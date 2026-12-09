# Cronodo — Mapeo de elementos y colores del dashboard (spec vinculante, 09-dic-2026)

Autoridad visual: `aprobados-colores.jpeg` (PALETA aprobada por Simón) +
`panel-editorial-brisa-sport.png` (ESTRUCTURA desktop) + `panel-cliente-brisa-sport.png`
(estructura móvil/portal cliente). Todos en este mismo repo. Colores medidos por píxel del
archivo aprobado — no aproximar de memoria.

## RESTRICCIÓN DURA
**El header actual de Cronodo y el menú lateral NO SE TOCAN.** Esta spec aplica SOLO a los
elementos del área de contenido del dashboard.

## Paleta: LA DEL DISEÑO ACTUAL DE CRONODO (decisión final de Simón, 09-dic)

**Se usa la paleta orgánica que YA está en el diseño de Cronodo** (esquema "Horizonte" del
landing y los paneles Brisa Sport): fondos crema, tarjetas claras con borde fino, acento
verde-petrol de los botones existentes, y los tonos de marca del logo board — Orb Blue-Gray
#6F8287, Sage #C7CEBE, Sand #E6D9C6. **Fuente de verdad: los tokens de diseño que ya existen
en el código de Cronodo (theme/tailwind del landing y dashboard) — reutilízalos, no inventes
valores nuevos.** El archivo aprobados-colores.jpeg queda SOLO como referencia de armonía
general, NO como tratamiento de componentes.

**Corrección explícita sobre la versión anterior de esta spec: la fila de KPIs NO va con
fondos sólidos de color. Los 4 KPIs son tarjetas CLARAS con sparkline, exactamente como en
panel-editorial-brisa-sport.png.** Los colores de acento (sage para positivo, terracota/sand
para alertas suaves, petrol/navy para acciones y elementos activos) se aplican solo en:
deltas, sparklines, barras de progreso, segmentos del donut, pills de estado y botones.

## Elementos del dashboard (estructura = panel editorial Brisa Sport) y su CABLEADO

1. **Fila de 4 KPI** (tarjetas con cifra grande + delta + sparkline):
   Formato: 4 tarjetas CLARAS (fondo card, borde fino) con cifra grande en tinta, delta
   con flecha (positivo sage, negativo terracota) y sparkline en el acento de marca —
   idéntico a panel-editorial-brisa-sport.png.
   Cableado: Alcance total, Interacciones, Crecimiento de audiencia, Engagement — desde las
   observaciones reales de la ingesta (source_observations agregadas por organización y
   período). MIENTRAS NO HAYA DATOS: estado vacío honesto ("Conecta una cuenta para ver tus
   métricas" + CTA al wizard), NUNCA cifras ficticias.
2. **Campañas y proyectos** (lista: thumbnail, nombre+subtítulo, barra de progreso, pill de
   estado, chevron): barra en navy; pills: En curso=sage claro, En producción=terra claro,
   Completado=sage con check. Cableado: commitments/posting plans por cliente.
3. **Contenido** (donut con total al centro + leyenda con conteos): segmentos
   publicados=navy, programados=azul claro derivado, en revisión=sage, pendientes=terra.
   Cableado: estados reales de las tarjetas del posting plan + publicaciones de
   social_publications; cero datos → donut vacío con CTA, no datos inventados.
4. **Calendario de publicaciones** (semana con miniatura por día + badge de plataforma):
   Cableado: posting_plans + calendario existente (026). Día activo marcado en navy.
5. **Aprobaciones** (lista con thumbnail + ✗/✓): ✓ en sage, ✗ en terra.
   Cableado: social_publications en estado draft/queued pendientes de aprobación (el flujo de
   aprobación humana de social publishing YA existe; esto es su bandeja).
6. **Último reporte** (card con cover + fecha + botón "Ver reporte" borde navy).
   Cableado: report-export (Excel/PDF/PPTX ya encargados).
7. **Propuesta** (card con cover + estado "Aprobada" en sage + botón "Ver propuesta").
   Cableado: commitment_proposals.

## Reglas de aplicación
- Tarjetas: fondo `--cr-card`, borde 1px `--cr-border`, radio generoso, sombra mínima o nula.
- Una sola familia serif para títulos de sección (la del landing) y sans para datos.
- TODAS las tarjetas claras; color solo en acentos (deltas, barras, donut, pills, botones).
- Deltas: positivo sage, negativo terra. Nada de verdes/rojos saturados genéricos.
- Cada módulo se cablea a su endpoint real; si el dato no existe aún, estado vacío honesto
  con CTA — prohibido el contenido placeholder que simule datos (regla del auditor externo).
- Responsive: en móvil la referencia es panel-cliente-brisa-sport.png (KPIs en fila compacta
  2x2, módulos apilados, bottom-nav NO se implementa aún — solo el orden de apilado).
