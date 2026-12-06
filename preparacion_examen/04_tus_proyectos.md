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

### Pipeline

```mermaid
flowchart LR
    CSV[ventas.csv] --> LOAD[loader<br/>lee el fichero]
    LOAD --> VAL{validator<br/>columnas, tipos,<br/>unidades y precio > 0}
    VAL -. excepción de dominio .-> ERR[(Filas rechazadas / log)]
    VAL -- OK --> MET[metrics<br/>importe por región y producto]
    MET --> OUT[(Informe / salida CLI)]
    OUT --> USR[Usuario]
    CLI[CLI python -m] -.-> LOAD
    CI[GitHub Actions<br/>pytest + cobertura] -.-> LOAD
```

Correspondencia con la plantilla: loader = ingesta batch; validator = calidad; metrics = Gold/KPIs; CLI = orquestación manual; CI controla el **código**, no los datos. Falta Bronze, cuarentena real y orquestador automático.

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
```

Cómo explicarlo con el vocabulario del examen:

- **Batch**: todo. Inside Airbnb publica *snapshots*; streaming no aporta nada aquí (y decirlo es una buena justificación).
- **Capas**: `data/raw` ≈ Bronze; `listings_clean.csv` ≈ Silver; features + `predictions.csv` ≈ Gold.
- **Calidad**: `validator` con contrato de entrada; `--max-error-rate` corta el job (exit 2) si se rechazan demasiadas filas.
- **Lógica de negocio**: modelo de precio + desviación (anunciado − estimado) para señalar alojamientos caros o baratos.
- **Fiabilidad**: degradación controlada de la IA (si el proveedor falla, el pipeline termina igual con todas las predicciones).
- **Control**: cron en vez de orquestador; CI en GitHub Actions; `/health` en la API.
- **Lo que le falta para ser "de examen"** (dilo si te preguntan): cuarentena guardada (hoy solo se cuentan las rechazadas), orquestador con reintentos y dependencias, y medir el feedback del usuario.
