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

Aquí manda el **streaming**: la operación se puntúa antes de completarse. El batch mantiene perfiles y reentrena.

```mermaid
flowchart LR
    subgraph FUENTES[Fuentes]
        CORE[Core bancario]
        CARD[Tarjetas]
        AUTH[Autenticación logins]
        DEV[Dispositivos y geo]
        CRM[CRM clientes]
        HIST[Histórico antifraude]
    end

    CORE --> BUS[Bus de eventos Kafka<br/>particionado por cliente]
    CARD --> BUS
    AUTH --> BUS
    DEV --> BUS
    CRM --> BATCH[Ingesta batch diaria / CDC]
    HIST --> BATCH

    BUS --> BRONZE[(Bronze<br/>eventos inmutables)]
    BATCH --> BRONZE
    BUS --> SP{Validación streaming<br/>esquema, dedup por id,<br/>orden por event_time}
    SP -. KO .-> DLQ[(Cuarentena / dead-letter)]
    DLQ -. reproceso .-> SP
    SP -- OK --> ENR[Enriquecimiento<br/>perfil cliente y dispositivo]
    GOLD -- perfiles --> ENR
    ENR --> MOT[Motor de detección<br/>reglas + modelo de fraude]
    MOT --> RES[(Resultados<br/>score, reglas, versión)]
    RES --> ACT[Respuesta a la operación<br/>aprobar / pedir 2º factor / retener]
    RES --> ALQ[Cola de alertas priorizadas]
    ALQ --> CASE[Analistas antifraude]
    CASE -- fraude sí / no --> GOLD

    BRONZE --> DQ{Calidad batch}
    DQ -. KO .-> DLQ
    DQ -- OK --> SILVER[(Silver<br/>operaciones limpias y enriquecidas)]
    SILVER --> GOLD[(Gold<br/>perfiles, KPIs,<br/>dataset entrenamiento)]
    GOLD --> TRAIN[Reentrenamiento semanal]
    TRAIN -- nueva versión --> MOT
    GOLD --> DASH[Dashboard fraude y falsos positivos]

    ORQ[Orquestador Airflow] -.-> BATCH
    ORQ -.-> DQ
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> TRAIN
    MON[Monitorización<br/>latencia, lag, drift, accesos] -.-> BUS
    MON -.-> SP
    MON -.-> MOT
```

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
