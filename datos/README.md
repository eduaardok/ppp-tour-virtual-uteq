# Contrato de datos (v0.1)

El tour (`tour/`) y el módulo de misiones (`misiones/`) **solo leen** estos archivos.
La base de datos (`datos/bd/`) es la fuente y un script exporta estos JSON (paquete A7).
El boceto de entidades está en [`diagramas/boceto-entidades.md`](../diagramas/boceto-entidades.md).
Si un campo cambia, se actualiza este documento en el mismo PR.

## `escenas.json`

| Campo | Tipo | Descripción |
|---|---|---|
| `escena_inicial` | texto | ID de la escena con la que abre el tour si no llega `?escena=` en el enlace |
| `zonas[].id` / `nombre` | texto | Zona del campus; el `id` es el prefijo del ID de escena |
| `escenas[].id` | texto | `zona-lugar-nn`; igual al nombre de la imagen y al parámetro del QR |
| `escenas[].imagen` | texto | Archivo de la imagen 360° (equirectangular) |
| `escenas[].vista_inicial` | objeto | `pan` (giro horizontal, grados), `tilt` (vertical, grados), `fov` (campo de visión) |
| `escenas[].mapa` | objeto | Posición del marcador en el plano, `x` e `y` de 0 a 1 |
| `escenas[].enlaces[]` | lista | Flechas de navegación: `destino` (ID de escena), `pan`, `tilt`, `etiqueta` |
| `escenas[].puntos_info[]` | lista | Puntos informativos (ver abajo) |

**Punto informativo:** `id`, `tipo`, `pan`, `tilt`, `titulo` y, según el tipo:
- `ficha`: `ficha.texto`, `ficha.imagen`, `ficha.fuente`
- `video`: `video.url`, `video.fuente` (solo videos ya existentes)

## `misiones.json`

| Campo | Tipo | Descripción |
|---|---|---|
| `rutas[]` | lista | `id`, `nombre`, `interes` (laboratorios, facultades, deportes, servicios), `escenas` (en orden) |
| `misiones[].tipo` | texto | `trivia`, `ruta` o `exploracion` |
| `misiones[].puntos` | número | Puntos fijos al completar la misión |
| `misiones[].recompensa_ficha` | texto o null | ID del punto informativo que se desbloquea |
| `escena` | texto | Para `trivia` y `exploracion`: escena donde ocurre |
| `ruta` | texto | Para `ruta`: ID de la ruta a recorrer |
| `objetivo_punto` | texto | Para `exploracion`: punto que hay que encontrar |
| `preguntas[]` | lista | Para `trivia`: `enunciado`, `opciones`, `correcta` (índice desde 0), `fuente` |

El **progreso** del visitante no está aquí: se guarda en su dispositivo, sin registro.

## `config.json`

`codigo_regalo`: `activo`, `texto`, `enlace`, `fecha_inicio`, `fecha_fin`.
Solo muestra lo que la UTEQ configure; el proyecto no gestiona premios.
