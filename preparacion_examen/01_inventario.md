# Caso 1. Optimización de inventario (RetailPlus)

**Problema en una frase**: roturas de stock en unas tiendas y exceso en otras, porque los pedidos son manuales y ventas e inventario no están integrados.
**Decisión que automatiza el sistema**: cuánto reponer de cada producto en cada tienda, y cuándo avisar.

## Modelo de datos (sencillo)

Dos hechos (ventas y stock diario) sobre tres dimensiones, más previsión y recomendación para medir impacto.

```mermaid
erDiagram
    PRODUCTO ||--o{ VENTA : ""
    TIENDA   ||--o{ VENTA : ""
    PRODUCTO ||--o{ STOCK_DIARIO : ""
    TIENDA   ||--o{ STOCK_DIARIO : ""
    PRODUCTO ||--o{ PREVISION : ""
    TIENDA   ||--o{ PREVISION : ""
    PREVISION ||--o{ RECOMENDACION : origina

    VENTA {
        string venta_id PK
        int producto_id FK
        int tienda_id FK
        date fecha
        string canal "tienda o ecommerce"
        int unidades_netas
        decimal importe
    }
    STOCK_DIARIO {
        int producto_id FK
        int tienda_id FK
        date fecha
        int stock_cierre
        int diferencia_teorico
    }
    PRODUCTO {
        int producto_id PK
        string categoria
        int proveedor_id
        int lead_time_dias
    }
    TIENDA {
        int tienda_id PK
        string region
    }
    PREVISION {
        string prevision_id PK
        int producto_id FK
        int tienda_id FK
        date fecha_objetivo
        float demanda_prevista
        string version_modelo
    }
    RECOMENDACION {
        string recomendacion_id PK
        string prevision_id FK
        int cantidad
        string estado "aceptada o rechazada"
    }
```

- **Cruce clave**: `VENTA` y `STOCK_DIARIO` por (producto, tienda, fecha) → detecta inconsistencias (stock teórico menos real).
- **Capas**: Bronze guarda tickets TPV, pedidos web y movimientos tal cual llegan; Silver los limpia (anulaciones restadas, duplicados fuera); Gold es este modelo.
- **Simplificaciones respecto a la solución modelo**: canal como columna en vez de `DIM_CANAL`; proveedor y *lead time* dentro de `PRODUCTO`; sin SCD2 ni cuantiles.

## Pipeline (riguroso)

```mermaid
flowchart LR
    subgraph FUENTES[Fuentes]
        TPV[TPV 120 tiendas]
        ERP[ERP productos y costes]
        CAL[Calendario comercial]
        PROV[Proveedores lead time]
        ECOM[E-commerce pedidos]
        INV[Inventario movimientos]
    end

    TPV --> BATCH[Ingesta batch diaria<br/>incremental por fecha]
    ERP --> BATCH
    CAL --> BATCH
    PROV --> BATCH
    ECOM --> STREAM[Ingesta streaming<br/>Kafka]
    INV --> STREAM

    BATCH --> BRONZE[(Bronze<br/>datos tal cual, por fecha)]
    STREAM --> BRONZE
    BRONZE --> DQ{Calidad<br/>esquema, nulos, duplicados,<br/>ventas vs stock}
    DQ -. KO .-> QUAR[(Cuarentena)]
    QUAR -. corregido .-> REPRO[Reprocesamiento]
    REPRO -.-> DQ
    DQ -- OK --> SILVER[(Silver<br/>dedup, anulaciones restadas,<br/>tiendas + web unificadas)]
    SILVER --> GOLD[(Gold<br/>ventas y stock por<br/>producto-tienda-día, KPIs)]
    GOLD --> FC[Modelo previsión demanda<br/>batch diario]
    FC --> GOLD
    GOLD --> ENG[Motor de reposición<br/>stock + demanda en lead time<br/>vs punto de pedido]
    STREAM -- stock intradía --> ENG
    ENG --> REC[(Recomendaciones y alertas)]
    REC --> API[API / publicación]
    API --> ERPC[ERP compras<br/>pedido automático]
    API --> DASH[Dashboard compras y tienda]
    API --> AL[Alerta stock bajo umbral]
    DASH -- aceptada / rechazada --> GOLD

    ORQ[Orquestador Airflow<br/>diario 03:00, reintentos] -.-> BATCH
    ORQ -.-> DQ
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> FC
    ORQ -.-> ENG
    MON[Monitorización<br/>retrasos, filas KO, error previsión] -.-> STREAM
    MON -.-> DQ
    MON -.-> FC
    MON -.-> ENG
```

| Componente | Qué hace | Batch / Streaming | Rol |
| --- | --- | --- | --- |
| Ingesta batch | Carga ventas del día anterior, maestros y calendario | Batch diario | Ingiere |
| Ingesta streaming | Movimientos de stock y pedidos web en minutos | Streaming | Ingiere |
| Bronze | Copia inmutable para auditar y reprocesar | — | Almacena |
| Calidad + cuarentena | Rechaza duplicados, nulos, stock negativo, ventas sin stock | Batch | Controla y almacena KO |
| Silver | Deduplica por `ticket_id`, resta anulaciones, unifica tiendas y web | Batch | Transforma |
| Gold | Modelo de datos de arriba + KPIs (rotación, días de cobertura) | Batch | Transforma y almacena |
| Previsión | Predice demanda por producto-tienda para el *lead time* | Batch diario | Lógica de negocio |
| Motor de reposición | Si stock − demanda prevista < punto de pedido → recomendar cantidad | Mixto | Lógica de negocio |
| ERP, dashboard, alertas | Lanzan el pedido o avisan al responsable | — | Consume |
| Orquestador | Ordena dependencias y reintenta | — | Controla |
| Monitorización | Vigila retrasos, rechazos y error de previsión | — | Controla |

**Duplicados y anulaciones (pregunta 2c)**: clave única `ticket_id + línea`; *merge* en Silver para que relanzar no duplique; una anulación es un evento negativo que se resta de su venta original, no se borra.

**Qué sobra de la solución modelo**: `DIM_CANAL`, SCD2, `p50/p90`, el feedback como caja aparte (basta una flecha). Lo demás se mantiene.
