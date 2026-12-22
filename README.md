# ppp-tour-virtual-uteq

Repositorio de las prácticas preprofesionales (Departamento de Relaciones Públicas, UTEQ).

## Proyecto

Propuesta de tour virtual del campus universitario: recorrido por escenas 360°, misiones por escena, acceso mediante códigos QR y estadísticas de visitas.

## Estado

Diseño y desarrollo con imágenes de prueba. Las imágenes 360° finales las entrega otro grupo.
No incluye despliegue: se entrega una guía de integración.

## Período

23/11/2026 al 29/01/2027.

## Estructura

| Carpeta | Contenido | Responsable principal |
|---|---|---|
| `docs/propuesta/` | Documento de propuesta del tour | Ambos |
| `docs/actas-reuniones/` | Notas de las reuniones | Ambos |
| `docs/guia-integracion/` | Guía para integrar el tour en la UTEQ (entrega final) | Diego |
| `diagramas/` | Diagramas de diseño (casos de uso, arquitectura, entidades, flujos) | Diego |
| `maqueta/` | Maqueta visual de la interfaz | Eduardo |
| `datos/` | Contrato de datos: `escenas.json`, `misiones.json`, `config.json` | Ambos |
| `datos/bd/` | Scripts de la base de datos: creación, datos de prueba y exportación | Ambos |
| `tour/` | Visor 360°, navegación entre escenas y mapa | Eduardo |
| `misiones/` | Módulo de misiones y puntajes (progreso en el dispositivo) | Eduardo |
| `qr/` | Generador de QR y borrador de la señalética | Eduardo |
| `recursos-prueba/` | Imágenes 360° de prueba (local, no se sube a GitHub) | — |
| `informes-practicas/` | Informes de la práctica (local, no se sube a GitHub) | — |

## Contrato de datos

El tour y el módulo de misiones solo leen los archivos de `datos/`. Cada uno puede trabajar con datos de ejemplo
mientras respete los campos descritos en [`datos/README.md`](datos/README.md).

## Convenciones

**ID de escena:** `zona-lugar-nn` en minúsculas, sin tildes ni espacios (ej.: `fci-lab-01`).
El mismo ID se usa en el nombre de la imagen (`fci-lab-01.jpg`) y en el enlace del QR (`...?escena=fci-lab-01`).

**Nombres:** campos, tablas y archivos en español, en `snake_case`.

**Ramas:**
- `pista-a/<tema>`: trabajo de Eduardo (ej.: `pista-a/a2-mapa`)
- `pista-b/<tema>`: trabajo de Diego (ej.: `pista-b/b3-modelo-bd`)
- `conjunto/<tema>`: trabajo de los dos (ej.: `conjunto/f0-contrato`)

Nada se sube directo a `main`: todo entra por *pull request* revisado por el otro.

**Commits:** empiezan con el ID del issue. Ej.: `A2: marcadores del mapa enlazados a escenas`.
Para cerrar el issue al unir el PR, escribir en la descripción del PR: `Closes #<número>`.

**Usuarios:** cada uno hace commits con su propia cuenta de GitHub (`eduaardok`, `dgiraldoc`).

## Notas

- Las imágenes 360° no se guardan en este repositorio.
- No se incluyen documentos con datos personales.
