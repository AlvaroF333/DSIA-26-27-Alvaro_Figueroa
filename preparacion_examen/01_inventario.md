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

Los colores y las formas siguen la leyenda de la chuleta. Cada caja dice qué hace y cada flecha qué dato pasa.

```mermaid
flowchart LR
    subgraph F["① FUENTES"]
        direction TB
        TPV["<b>TPV 120 tiendas</b><br/>tickets: producto, tienda,<br/>unidades, importe"]
        ECOM["<b>E-commerce</b><br/>pedidos y devoluciones"]
        INV["<b>Inventario</b><br/>stock y movimientos<br/>entradas / salidas"]
        ERP["<b>ERP</b><br/>productos, costes, compras"]
        PROV["<b>Proveedores</b><br/>plazo de entrega, disponibilidad"]
        CAL["<b>Calendario comercial</b><br/>festivos, campañas, promociones"]
    end

    subgraph I["② INGESTA"]
        direction TB
        IS["<b>Ingesta streaming</b><br/>Kafka, cada pocos minutos<br/>stock y pedidos web al momento"]
        IB["<b>Ingesta batch</b><br/>job CLI diario 02:00, incremental<br/>solo los tickets y cambios del día"]
    end

    subgraph R["③ RAW"]
        BR[("<b>Bronze</b><br/>tickets, movimientos y maestros<br/>tal cual, partición por día")]
    end

    subgraph Q["④ VALIDACIÓN Y CALIDAD"]
        direction TB
        CT{"<b>Contrato</b><br/>¿columnas y tipos<br/>de cada fuente?"}
        DQ{"<b>Reglas</b><br/>unidades > 0, precio > 0,<br/>ticket_id único,<br/>producto y tienda existen"}
        GT{"<b>Gate</b><br/>¿errores ≤ 5 %?"}
        QU[("<b>Cuarentena</b><br/>tickets y movimientos KO<br/>+ motivo")]
    end

    subgraph T["⑤ TRANSFORMACIÓN"]
        direction TB
        SI[("<b>Silver</b><br/>sin duplicados, anulaciones restadas,<br/>tiendas + web en una tabla")]
        GO[("<b>Gold</b><br/>ventas y stock por<br/>producto-tienda-día,<br/>cobertura, rotación, features")]
    end

    subgraph D["⑥ DECISIÓN"]
        direction TB
        ML["<b>Previsión de demanda</b><br/>unidades por producto-tienda<br/>para los próximos días"]
        RU["<b>Motor de reposición</b><br/>si stock − demanda en plazo de entrega<br/>por debajo del stock de seguridad → pedir"]
        RE[("<b>Recomendaciones y alertas</b><br/>cantidad, motivo, versión modelo")]
    end

    subgraph C["⑦ CONSUMO"]
        direction TB
        API["<b>API</b><br/>publica pedidos sugeridos"]
        ERPC["<b>ERP compras</b><br/>crea el pedido al proveedor"]
        DA["<b>Dashboard</b><br/>roturas, exceso, alertas"]
        NO["<b>Alerta</b><br/>app del responsable de tienda"]
    end

    subgraph K["⑧ CONTROL"]
        direction TB
        OR["<b>Orquestador</b><br/>Airflow: ingesta → calidad → Silver<br/>→ Gold → previsión → reposición<br/>3 reintentos"]
        MO["<b>Monitorización</b><br/>exit codes, metrics.json, logs,<br/>retraso de Kafka, error de previsión"]
    end

    TPV -- tickets del día --> IB
    ERP -- maestros --> IB
    PROV -- plazos --> IB
    CAL -- campañas --> IB
    ECOM -- pedidos web --> IS
    INV -- movimientos de stock --> IS
    IS -- eventos tal cual --> BR
    IB -- ficheros tal cual --> BR
    BR -- partición del día --> CT
    CT -- esquema OK --> DQ
    DQ -- filas válidas --> GT
    DQ -. filas KO .-> QU
    QU -. corregidas: reproceso .-> CT
    GT -- "OK (exit 0)" --> SI
    SI -- cruce ventas-stock-producto --> GO
    GO -- histórico + calendario --> ML
    ML -- demanda prevista --> RU
    IS -- stock en tiempo real --> RU
    GO -- plazo y stock de seguridad --> RU
    RU -- pedidos sugeridos --> RE
    RE --> API
    API -- pedido automático --> ERPC
    RE --> DA
    RE -- stock bajo umbral --> NO
    DA -. "aceptada / rechazada" .-> GO

    OR -. lanza .-> IB
    OR -. lanza .-> CT
    OR -. lanza .-> SI
    OR -. lanza .-> ML
    OR -. lanza .-> RU
    CT -. "KO (exit 2)" .-> MO
    GT -. "KO (exit 1): no publica" .-> MO
    MO -. vigila .-> IS
    MO -. vigila .-> ML

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#fce7f3,stroke:#9d174d
    classDef consumo fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class CT,DQ,GT calidad
    class ML,RU decision
    class API,ERPC,DA,NO consumo
    class OR,MO control
```

**Cómo lo cuento.** Las ventas de tienda se procesan una vez al día en un job batch incremental, porque la previsión es diaria. Los movimientos de stock y los pedidos web entran por streaming, porque una rotura hay que verla en el día. Todo se guarda sin tocar en Bronze. La validación pasa por contrato, reglas y gate; los tickets malos van a cuarentena. En Silver se eliminan los duplicados y se restan las anulaciones, y en Gold se cruzan ventas y stock por producto, tienda y día. Cada noche se prevé la demanda. El motor de reposición la compara con el stock actual y el plazo del proveedor, y crea el pedido en el ERP o avisa al responsable de tienda. Que el pedido se acepte o se rechace vuelve a Gold para medir el impacto.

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
