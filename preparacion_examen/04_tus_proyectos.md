# Tus proyectos de clase con la misma plantilla

El profesor propuso dibujar los diagramas de los proyectos I, II y III. Aquí están los tuyos pasados a la plantilla del examen. Sirven para practicar: si sabes explicar tu propio sistema caja a caja, sabes explicar cualquier caso.

Ojo, crítica honesta: tus proyectos son **batch y pequeños**. En el examen los casos piden streaming, cuarentena y orquestador; aquí los marco como "mejora" donde tu código no los tiene, en vez de fingir que existen.

---

## Proyecto I. Pipeline de ventas (`ventas.csv`)

### Modelo de datos

El CSV es una tabla plana (`fecha, region, producto, unidades, precio_unitario, cliente_id`). Normalizada queda así:

```mermaid
erDiagram
    PRODUCTO ||--o{ VENTA : ""
    CLIENTE  ||--o{ VENTA : ""
    REGION   ||--o{ VENTA : ""

    VENTA {
        string venta_id PK
        date fecha
        string producto FK
        string cliente_id FK
        string region FK
        int unidades
        decimal precio_unitario
    }
    PRODUCTO {
        string producto PK
    }
    CLIENTE {
        string cliente_id PK
    }
    REGION {
        string region PK
    }
```

Importe = `unidades × precio_unitario`; las métricas por región o producto son agregaciones de `VENTA` cruzada con su dimensión.

### Pipeline (el de clase: sesión 5 oct + plantilla E2E del 26 oct)

Este es **el pipeline que más se ha trabajado en clase**, así que conviene saber dibujarlo de memoria con todos sus detalles.

```mermaid
flowchart LR
    subgraph F["① FUENTE"]
        CSV["<b>ventas.csv</b><br/>fecha, region, producto,<br/>unidades, precio_unitario, cliente_id"]
    end

    subgraph J["②-④ JOB CLI: pipeline_ventas.py"]
        direction TB
        LD["<b>load</b><br/>lee el CSV<br/>(única pieza que toca disco)"]
        CT{"<b>Contrato</b><br/>REQUIRED_COLUMNS<br/>¿están todas?"}
        TF["<b>transform</b> (función pura)<br/>quita nulos, unidades y precio ≤ 0;<br/>calcula importe; devuelve report"]
        GT{"<b>Gate</b><br/>error_rate ≤ --max-error-rate?"}
        SV["<b>save</b><br/>escribe en --output-dir<br/>sobrescribe: idempotente"]
    end

    subgraph S["⑤ SALIDAS"]
        direction TB
        CL[("<b>ventas_limpias.csv</b>")]
        MT[("<b>metrics.json</b><br/>rows_in, rows_out, error_rate")]
        LG[("<b>run.log</b><br/>qué pasó en cada etapa")]
    end

    subgraph C["⑥ CADENA (bash con &&)"]
        direction TB
        CM{"<b>check_metrics.py</b><br/>¿error_rate y rows_out OK?"}
        NT["<b>notify_ok.sh</b><br/>publica y deja LAST_OK.txt"]
    end

    subgraph E["⑦ SERVICIO (plantilla E2E)"]
        direction TB
        API["<b>API</b><br/>/health: ok o degraded<br/>/analyze: contrato de salida"]
        IA["<b>Cliente IA</b><br/>interfaz + mock por defecto<br/>real solo con AI_PROVIDER"]
        US["<b>Usuario / demo</b>"]
    end

    subgraph K["⑧ CONTROL"]
        direction TB
        CR["<b>cron 02:15</b> + wrapper .sh<br/>fija repo, venv y log;<br/>set -euo pipefail"]
        CI["<b>GitHub Actions</b><br/>pytest en cada push<br/>(controla el código)"]
    end

    CSV -- "--input" --> LD
    LD -- DataFrame --> CT
    CT -- columnas OK --> TF
    CT -. "falta columna: exit 2" .-> LG
    TF -- datos limpios + report --> GT
    GT -- "OK: exit 0" --> SV
    GT -. "KO: exit 1, no publica" .-> LG
    SV --> CL
    SV --> MT
    SV --> LG
    MT -- lee el JSON --> CM
    CM -- "exit 0" --> NT
    CL -- clean.csv --> API
    API -- texto --> IA
    IA -- resumen --> API
    API -- respuesta JSON --> US

    CR -. lanza cada noche .-> LD
    CR -. "solo si exit 0" .-> CM
    CI -. tests de transform y API .-> TF

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef consumo fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class CL,MT,LG almacen
    class CT,GT,CM calidad
    class API,US consumo
    class CR,CI control
```

Las tres ideas de la sesión 5 que el profesor buscará: **se puede lanzar** (CLI con flags), **se puede diagnosticar** (exit 0/1/2, `metrics.json`, `run.log`) y **se puede relanzar sin miedo** (idempotencia + gate). Si en el examen el caso es "pequeño", este diseño escalado con Bronze/Silver/Gold y un orquestador es una respuesta muy defendible.

Correspondencia con la plantilla grande: `load` = ingesta batch; contrato + `transform` + gate = calidad; `ventas_limpias.csv` = Silver; las métricas por región y producto = Gold; cron = orquestador; CI controla el **código**, no los datos. Falta Bronze (no se guarda el original) y una cuarentena con las filas rechazadas (solo se cuentan).

---

## Proyectos II y III. Estimador de precio Airbnb Madrid

El II construye el núcleo (pipeline, modelo, IA) y el III le añade API, web, CI y despliegue. Es el mismo sistema, así que va en un solo diagrama, con lo del III marcado.

### Modelo de datos

```mermaid
erDiagram
    BARRIO     ||--o{ ALOJAMIENTO : "está en"
    ALOJAMIENTO ||--o{ RESENA : recibe
    ALOJAMIENTO ||--o{ PREDICCION : ""

    BARRIO {
        string barrio PK
        string distrito
        float precio_mediano
    }
    ALOJAMIENTO {
        string id PK
        string barrio FK
        bool host_superhost
        string tipo
        int capacidad
        float latitud
        float longitud
        decimal precio
    }
    RESENA {
        string listing_id FK
        date fecha
        string comentario
    }
    PREDICCION {
        string id FK "id del alojamiento"
        date generado_en
        decimal precio_estimado
        decimal desviacion
        float sentimiento
        string explicacion
        string modelo_version
    }
```

`PREDICCION` es tu `predictions.csv`: guarda `modelo_version`, que es justo lo que el examen pide en las tablas de decisión.

### Pipeline

```mermaid
flowchart LR
    subgraph F[Fuentes]
        L[Inside Airbnb<br/>listings.csv.gz]
        R[Inside Airbnb<br/>reviews.csv.gz]
    end

    L --> ING[Ingesta batch<br/>download_data.py, snapshot]
    R --> ING
    ING --> RAW[(data/raw<br/>CSV original)]
    RAW --> VAL{validator<br/>30 columnas obligatorias,<br/>precio 10-1000 €, ids únicos,<br/>coordenadas en Madrid}
    VAL -. rechazadas por regla .-> MET[(ingest_metrics.json)]
    VAL -- OK --> CLEAN[(data/processed<br/>listings_clean.csv)]
    CLEAN --> FEAT[features<br/>27 variables, función pura]
    FEAT --> TRAIN[train<br/>HistGradientBoosting]
    TRAIN --> MOD[(models/model.joblib<br/>+ métricas)]
    FEAT --> PRED[predict<br/>precio estimado y desviación]
    MOD --> PRED
    PRED --> IA[IA generativa top-N<br/>sentimiento y explicación<br/>mock / Ollama / HF]
    IA --> OUT[(reports<br/>predictions.csv, report.md)]
    OUT --> API[API FastAPI · III]
    API --> WEB[Web / dashboard · III]
    WEB --> USR[Usuario]

    CRON[cron 06:00<br/>run_pipeline.sh] -.-> ING
    CRON -.-> PRED
    CIGH[GitHub Actions CI · III] -.-> TRAIN
    MON[Endpoint health y métricas · III] -.-> API
    IA -. 3 fallos seguidos: sigue sin IA .-> OUT

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#fce7f3,stroke:#9d174d
    classDef consumo fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class RAW,MET,CLEAN,MOD,OUT almacen
    class VAL calidad
    class TRAIN,PRED,IA decision
    class API,WEB,USR consumo
    class CRON,CIGH,MON control
```

Cómo explicarlo con el vocabulario del examen:

- **Batch**: todo. Inside Airbnb publica *snapshots*; streaming no aporta nada aquí (y decirlo es una buena justificación).
- **Capas**: `data/raw` ≈ Bronze; `listings_clean.csv` ≈ Silver; features + `predictions.csv` ≈ Gold.
- **Calidad**: `validator` con contrato de entrada; `--max-error-rate` corta el job (exit 2) si se rechazan demasiadas filas.
- **Lógica de negocio**: modelo de precio + desviación (anunciado − estimado) para señalar alojamientos caros o baratos.
- **Fiabilidad**: degradación controlada de la IA (si el proveedor falla, el pipeline termina igual con todas las predicciones).
- **Control**: cron en vez de orquestador; CI en GitHub Actions; `/health` en la API.
- **Lo que le falta para ser "de examen"** (dilo si te preguntan): cuarentena guardada (hoy solo se cuentan las rechazadas), orquestador con reintentos y dependencias, y medir el feedback del usuario.
