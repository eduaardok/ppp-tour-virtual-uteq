# Boceto de entidades (F0)

Punto de partida (paquete F0) para el modelo entidad-relación de B3. Diego lo formaliza (atributos completos, tipos, claves).
El motor de base de datos se define en la reunión con el encargado.

```mermaid
erDiagram
    ZONA ||--o{ ESCENA : agrupa
    ESCENA ||--o{ ENLACE_ESCENA : "sale de"
    ESCENA ||--o{ PUNTO_INFO : contiene
    PUNTO_INFO ||--o| FICHA : "muestra (tipo ficha)"
    RUTA ||--o{ RUTA_ESCENA : incluye
    ESCENA ||--o{ RUTA_ESCENA : "aparece en"
    ESCENA |o--o{ MISION : "ocurre en"
    RUTA |o--o{ MISION : "se recorre en"
    MISION ||--o{ PREGUNTA : tiene
    PUNTO_INFO |o--o{ MISION : "es recompensa de"
    ESCENA ||--|| QR : "se abre con"

    ZONA {
        string id PK
        string nombre
    }
    ESCENA {
        string id PK
        string zona_id FK
        string nombre
        string imagen
        float pan_inicial
        float tilt_inicial
        float mapa_x
        float mapa_y
    }
    ENLACE_ESCENA {
        int id PK
        string origen_id FK
        string destino_id FK
        float pan
        float tilt
        string etiqueta
    }
    PUNTO_INFO {
        string id PK
        string escena_id FK
        string tipo
        string titulo
        float pan
        float tilt
        string video_url
    }
    FICHA {
        int id PK
        string punto_id FK
        string texto
        string imagen
        string fuente
    }
    RUTA {
        string id PK
        string nombre
        string interes
    }
    RUTA_ESCENA {
        string ruta_id FK
        string escena_id FK
        int orden
    }
    MISION {
        string id PK
        string tipo
        string titulo
        int puntos
        string escena_id FK
        string ruta_id FK
        string objetivo_punto_id FK
        string recompensa_punto_id FK
    }
    PREGUNTA {
        string id PK
        string mision_id FK
        string enunciado
        string opciones
        int correcta
        string fuente
    }
    QR {
        string escena_id PK
        string enlace
    }
```

## Notas para B3

- **Pendiente de completar en el modelo:**
  - Relación de `MISION.objetivo_punto_id` con `PUNTO_INFO` (opcional, solo para misiones de exploración).
  - Campo de visión inicial en `ESCENA` (`vista_inicial.fov` en `escenas.json`).
  - Fuente del video en `PUNTO_INFO` (`video.fuente` en `escenas.json`).
- `PREGUNTA.opciones` está como texto para el boceto; puede ir a una tabla `OPCION` aparte.
- `QR` se puede derivar del ID de la escena; mantenerla como tabla solo si se guardan datos extra (ubicación física del cartel, fecha de impresión).
- **Fuera del modelo:** el progreso del visitante (queda en su dispositivo) y el código de regalo (va en `config.json`).
- **Estadísticas:** opcionales; si se incluyen, tablas mínimas y anónimas en un paquete aparte.
