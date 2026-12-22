<p align="center">
  <img src="docs/assets/banner.svg" alt="Tour Virtual UTEQ: recorrido 360° del campus con misiones y códigos QR" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/estado-en_desarrollo-f2b705" alt="Estado: en desarrollo">
  <img src="https://img.shields.io/badge/período-nov_2026_a_ene_2027-0f5c3c" alt="Período: noviembre de 2026 a enero de 2027">
  <a href="https://github.com/eduaardok/ppp-tour-virtual-uteq/issues"><img src="https://img.shields.io/github/issues/eduaardok/ppp-tour-virtual-uteq?label=tareas%20abiertas&color=1f6feb" alt="Tareas abiertas"></a>
  <a href="https://github.com/eduaardok/ppp-tour-virtual-uteq/commits/main"><img src="https://img.shields.io/github/last-commit/eduaardok/ppp-tour-virtual-uteq?label=último%20commit&color=6e7781" alt="Último commit"></a>
</p>

# Tour Virtual UTEQ

Propuesta de tour virtual del campus universitario, desarrollada como prácticas preprofesionales en el Departamento de Relaciones Públicas de la UTEQ.

## Qué incluye

- **Recorrido 360°:** escenas del campus conectadas entre sí, con mapa y puntos informativos.
- **Misiones:** trivias, rutas y exploración con puntaje. El progreso se guarda en el dispositivo del visitante, sin registro.
- **Códigos QR:** cada código abre directamente la escena del lugar donde está ubicado.
- **Estadísticas de visitas:** opcionales, mínimas y anónimas.

## Estado

Diseño y desarrollo con imágenes de prueba. Las imágenes 360° finales las entrega otro grupo.
No incluye despliegue: se entrega una guía de integración.

**Período:** 23/11/2026 al 29/01/2027. El avance de cada tarea está en los [issues](https://github.com/eduaardok/ppp-tour-virtual-uteq/issues).

## Cómo se conecta

```mermaid
flowchart LR
    BD[("Base de datos")] -->|exporta| D["datos/*.json"]
    D --> T["Tour 360°"]
    D --> M[Misiones]
    QR["Código QR"] -->|"?escena=ID"| T
    T <--> M
    M --> P["Progreso en el dispositivo"]
```

## Estructura

| Carpeta | Contenido | Responsable principal |
|---|---|---|
| `docs/propuesta/` | Documento de propuesta del tour | Ambos |
| `docs/actas-reuniones/` | Notas de las reuniones | Ambos |
| `docs/assets/` | Imágenes del README | Ambos |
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

**Commits:** empiezan con el ID del issue. Ej.: `A2: marcadores del mapa enlazados a escenas`.
Para cerrar el issue al unir el PR, escribir en la descripción del PR: `Closes #<número>`.

**Usuarios:** cada uno hace commits con su propia cuenta de GitHub (`eduaardok`, `dgiraldoc`).

## Notas

- Las imágenes 360° no se guardan en este repositorio.
- No se incluyen documentos con datos personales.

## Equipo

| Integrante | Parte principal |
|---|---|
| [@eduaardok](https://github.com/eduaardok) | Tour, misiones y QR |
| [@dgiraldoc](https://github.com/dgiraldoc) | Diagramas, modelo de datos y documentación |
