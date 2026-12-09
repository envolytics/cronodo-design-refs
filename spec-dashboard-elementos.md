# Cronodo — Mapeo de elementos y colores del dashboard (spec vinculante, 09-dic-2026)

Autoridad visual: `aprobados-colores.jpeg` (PALETA aprobada por Simón) +
`panel-editorial-brisa-sport.png` (ESTRUCTURA desktop) + `panel-cliente-brisa-sport.png`
(estructura móvil/portal cliente). Todos en este mismo repo. Colores medidos por píxel del
archivo aprobado — no aproximar de memoria.

## RESTRICCIÓN DURA
**El header actual de Cronodo y el menú lateral NO SE TOCAN.** Esta spec aplica SOLO a los
elementos del área de contenido del dashboard.

## Paleta aprobada (medida)
- `--cr-navy:    #385062` → KPI primario (fondo sólido, texto crema), botones primarios,
  barras de pipeline "cierre", pill de filtro activa, texto de títulos sobre claro.
- `--cr-sage:    #89998A` → segundo KPI (fondo sólido), estados positivos/completado,
  segmento "aprobado" del donut.
- `--cr-terra:   #CC9D77` → tercer KPI (fondo sólido), acentos de ingresos/alertas suaves,
  segmento "pendiente".
- `--cr-sand:    #E7CFB7` → cuarto KPI (fondo sólido con texto navy), fondos de énfasis suave.
- `--cr-card:    #FDF7EF` → fondo de tarjetas blancas/crema.
- `--cr-bg:      #FAF2E6` → fondo del área de contenido.
- `--cr-border:  #E4E2D9` → bordes de tarjeta de 1px, divisores.
- Tinta de texto: navy #385062 para títulos (serif, la misma familia del landing);
  gris-tinta #555550 para cuerpo (sans).
- Ya canónicos de marca (logo board): Orb Blue-Gray #6F8287 (anillo), Sage #C7CEBE,
  Sand #E6D9C6 — conviven; el anillo del logo NO cambia de color.

## Elementos del dashboard (estructura = panel editorial Brisa Sport) y su CABLEADO

1. **Fila de 4 KPI** (tarjetas con cifra grande + delta + sparkline):
   Formato: las 4 tarjetas usan los 4 fondos sólidos aprobados EN ESTE ORDEN:
   navy / sage / terra / sand, cifra en crema (o navy sobre sand), delta con flecha.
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
- Los 4 fondos sólidos SOLO en la fila KPI; el resto de tarjetas siempre claras.
- Deltas: positivo sage, negativo terra. Nada de verdes/rojos saturados genéricos.
- Cada módulo se cablea a su endpoint real; si el dato no existe aún, estado vacío honesto
  con CTA — prohibido el contenido placeholder que simule datos (regla del auditor externo).
- Responsive: en móvil la referencia es panel-cliente-brisa-sport.png (KPIs en fila compacta
  2x2, módulos apilados, bottom-nav NO se implementa aún — solo el orden de apilado).
