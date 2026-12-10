# Caso 2. Detección de operaciones sospechosas (FinBank)

**Problema en una frase**: el fraude crece y las reglas estáticas llegan tarde y con muchos falsos positivos.
**Decisión que automatiza el sistema**: puntuar cada operación en segundos y priorizar alertas para el analista. **No bloquea solo** por una anomalía: el humano decide en lo de alto impacto.

## Modelo de datos (sencillo)

Hecho central `OPERACION`; el resto son quién (cliente), desde dónde (dispositivo) y qué pasó después (alerta, caso).

```mermaid
erDiagram
    CLIENTE     ||--o{ OPERACION : realiza
    DISPOSITIVO ||--o{ OPERACION : "desde"
    OPERACION   ||--o| ALERTA : genera
    ALERTA      ||--o| CASO_FRAUDE : "confirmada como"

    CLIENTE {
        string cliente_id PK "pseudonimizado"
        string segmento
        string pais
    }
    DISPOSITIVO {
        string device_id PK
        string tipo
        date primera_vez
    }
    OPERACION {
        string operacion_id PK
        string cliente_id FK
        string device_id FK
        timestamp event_time
        string tipo "transferencia, tarjeta, retirada"
        decimal importe
        string pais
        float score
        string version_modelo
    }
    ALERTA {
        string alerta_id PK
        string operacion_id FK
        int prioridad
        string estado
        string decision_analista
    }
    CASO_FRAUDE {
        string caso_id PK
        string alerta_id FK
        decimal importe_perdido
    }
```

- **Cruce clave**: `OPERACION` con `CLIENTE` y `DISPOSITIVO` = enriquecimiento ("¿es su dispositivo habitual? ¿su país?").
- **`ALERTA → CASO_FRAUDE`** es la **etiqueta** para reentrenar y medir falsos positivos y negativos.
- **Conservación**: operaciones y casos durante el plazo legal (normativa de blanqueo, años); scores y versiones lo mismo, para auditar cada decisión; datos personales pseudonimizados y con acceso restringido.
- **Simplificaciones respecto a la solución modelo**: el score va como columna en `OPERACION` en vez de tabla `SCORE`; sin `CUENTA`, `TARJETA`, `EVENTO_LOGIN` ni la tabla N:M cliente-dispositivo. Si te sobra tiempo, menciona en una línea que un dispositivo puede compartirse (N:M).

## Pipeline (riguroso, arquitectura híbrida)

Aquí manda el **streaming**: cada operación se puntúa antes de que se complete. La parte batch mantiene los perfiles de cliente y reentrena el modelo.

```mermaid
flowchart LR
    subgraph F["① FUENTES"]
        direction TB
        CORE["<b>Core bancario</b><br/>transferencias y movimientos"]
        CARD["<b>Tarjetas</b><br/>pagos y retiradas"]
        AUTH["<b>Autenticación</b><br/>logins y cambios de clave"]
        DEV["<b>Dispositivos y geo</b><br/>id de dispositivo, IP, ubicación"]
        CRM["<b>CRM</b><br/>datos del cliente"]
        HIST["<b>Histórico antifraude</b><br/>casos confirmados"]
    end

    subgraph I["② INGESTA"]
        direction TB
        IS["<b>Bus de eventos</b><br/>Kafka, partición por cliente<br/>cada operación en milisegundos"]
        IB["<b>Ingesta batch</b><br/>job diario incremental (CDC)<br/>clientes y casos nuevos"]
    end

    subgraph R["③ RAW"]
        BR[("<b>Bronze</b><br/>todos los eventos tal cual<br/>inmutable, para auditoría")]
    end

    subgraph Q["④ VALIDACIÓN Y CALIDAD"]
        direction TB
        CT{"<b>Contrato</b><br/>¿campos obligatorios<br/>y tipos?"}
        DQ{"<b>Reglas</b><br/>importe > 0, moneda válida,<br/>operacion_id no repetido,<br/>orden por hora del evento"}
        QU[("<b>Cuarentena</b><br/>eventos KO + motivo")]
    end

    subgraph RT["⑤a TIEMPO REAL"]
        direction TB
        ENR["<b>Enriquecimiento</b><br/>añade a la operación el perfil<br/>del cliente y su dispositivo"]
    end

    subgraph T["⑤b BATCH"]
        direction TB
        SI[("<b>Silver</b><br/>operaciones limpias y enriquecidas")]
        GO[("<b>Gold</b><br/>perfil de cada cliente: gasto medio,<br/>países, dispositivos habituales;<br/>KPIs; dataset con etiquetas")]
        TR["<b>Reentrenamiento</b><br/>semanal con los casos confirmados"]
    end

    subgraph D["⑥ DECISIÓN"]
        direction TB
        ML["<b>Modelo de fraude</b><br/>probabilidad de fraude<br/>de la operación"]
        RU["<b>Reglas de riesgo</b><br/>score + reglas fijas<br/>→ aprobar / 2º factor / retener"]
        RE[("<b>Resultados</b><br/>score, reglas disparadas,<br/>decisión, versión del modelo")]
    end

    subgraph C["⑦ CONSUMO"]
        direction TB
        ACT["<b>Respuesta al core</b><br/>aprueba o pide 2º factor"]
        ALQ["<b>Cola de alertas</b><br/>ordenada por score × importe"]
        AN["<b>Analistas antifraude</b><br/>revisan y deciden: fraude sí / no"]
        DA["<b>Dashboard</b><br/>fraude, falsos positivos, latencia"]
    end

    subgraph K["⑧ CONTROL"]
        direction TB
        OR["<b>Orquestador</b><br/>Airflow: perfiles diarios,<br/>reentreno semanal, reintentos"]
        MO["<b>Monitorización</b><br/>latencia por operación, retraso del bus,<br/>drift del modelo, accesos"]
    end

    CORE -- transferencias --> IS
    CARD -- pagos --> IS
    AUTH -- logins --> IS
    DEV -- dispositivo e IP --> IS
    CRM -- clientes --> IB
    HIST -- casos --> IB
    IS -- eventos tal cual --> BR
    IB -- ficheros tal cual --> BR
    IS -- operación --> CT
    CT -- esquema OK --> DQ
    DQ -. eventos KO .-> QU
    QU -. reproceso .-> CT
    DQ -- operación válida --> ENR
    GO -- perfil del cliente --> ENR
    ENR -- operación enriquecida --> ML
    ENR -- operación enriquecida --> RU
    ML -- score --> RU
    RU -- decisión --> RE
    RE -- respuesta en ms --> ACT
    RE -- alerta priorizada --> ALQ
    ALQ --> AN
    AN -. "etiqueta: fraude sí / no" .-> GO
    BR -- histórico diario --> SI
    SI -- agregados por cliente --> GO
    GO -- dataset etiquetado --> TR
    TR -- nueva versión --> ML
    GO --> DA

    OR -. lanza .-> IB
    OR -. lanza .-> SI
    OR -. lanza .-> TR
    CT -. KO .-> MO
    MO -. vigila .-> IS
    MO -. vigila .-> ML
    MO -. vigila .-> RU

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#fce7f3,stroke:#9d174d
    classDef consumo fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class CT,DQ calidad
    class ML,RU,TR decision
    class ACT,ALQ,AN,DA consumo
    class OR,MO control
```

**Cómo lo cuento.** Las operaciones entran por un bus de eventos porque hay que decidir antes de que se completen. Cada evento se guarda sin tocar en Bronze, se valida (lo malo va a cuarentena y los duplicados se descartan por `operacion_id`) y se enriquece con el perfil del cliente que calcula Gold cada noche. El modelo da una probabilidad de fraude y las reglas deciden: aprobar, pedir un segundo factor o retener y abrir una alerta. **Nunca bloquea solo por una anomalía.** Las alertas se ordenan por score × importe para el analista, y su decisión (fraude sí o no) es la etiqueta con la que el modelo se reentrena cada semana. La monitorización vigila la latencia, porque un sistema lento perjudica al cliente.

| Componente | Qué hace | Batch / Streaming | Rol |
| --- | --- | --- | --- |
| Bus de eventos | Recibe cada operación en tiempo real, ordenada por cliente | Streaming | Ingiere |
| Ingesta batch | CRM y casos históricos una vez al día | Batch | Ingiere |
| Bronze | Guarda todo sin tocar: trazabilidad y auditoría | — | Almacena |
| Validación streaming + cuarentena | Quita duplicados por `operacion_id`, ordena por hora del evento | Streaming | Controla |
| Enriquecimiento | Une la operación con el perfil del cliente y su dispositivo | Streaming | Transforma |
| Motor de detección | Reglas versionadas + modelo supervisado → score | Streaming | Lógica de negocio |
| Resultados | Score, reglas disparadas y versión del modelo | — | Almacena |
| Cola de alertas y analistas | Priorizan por score × importe; deciden fraude sí o no | — | Consume y genera etiqueta |
| Silver / Gold | Histórico limpio, perfiles, KPIs, dataset de entrenamiento | Batch | Transforma y almacena |
| Reentrenamiento | Nuevo modelo con las etiquetas de los analistas | Batch | Lógica de negocio |
| Orquestador / Monitorización | Lanza el batch; vigila latencia (p. ej. < 200 ms) y deriva del modelo | — | Controla |

**Duplicados y eventos fuera de orden (pregunta 2c)**: deduplicar por `operacion_id` en el procesador; usar `event_time` y una ventana de espera corta para los que llegan tarde.

**Qué sobra de la solución modelo**: *feature store* online y offline (dilo como "perfiles en Gold servidos con caché"), MLflow, Flink como caja propia, el combinador separado del motor.
