# Chuleta del examen: el pipeline de datos

Lo último que ha dicho el profesor, traducido a qué hacer:

- **El pipeline es el centro del examen.** Tiene que ser visual y lo más detallado posible: en cada caja debe verse **qué hace**, y en cada flecha **qué dato pasa**. "Dos cajas y dos líneas" no sirven.
- **Se centrará en lo visto en clase.** Por eso esta plantilla usa el vocabulario de las sesiones: job CLI, contrato de entrada, gate de calidad, exit codes 0/1/2, `metrics.json` + log, idempotencia, cron con wrapper, borde de IA con mock, API con `/health`.
- **Las soluciones modelo marcan el techo, no lo que se espera.** No hace falta su extensión, pero tampoco basta con ir al mínimo.
- **El modelo de datos pasa a segundo plano.** Con 4-6 tablas y sus cruces es suficiente (sección 3).

---

## 1. Plantilla del pipeline detallado (memorízala)

Son ocho bloques numerados. En el examen solo tienes que cambiar los textos de ejemplo por los del caso.

```mermaid
flowchart LR
    subgraph F["① FUENTES"]
        direction TB
        S1["<b>Sistema de eventos</b><br/>p. ej. TPV, tarjetas, HIS<br/>genera datos sin parar"]
        S2["<b>Sistemas maestros</b><br/>p. ej. ERP, CRM, RR. HH.<br/>cambian poco"]
        S3["<b>Externos</b><br/>calendario, festivos,<br/>históricos"]
    end

    subgraph I["② INGESTA"]
        direction TB
        IS["<b>Ingesta streaming</b><br/>cola de eventos (Kafka)<br/>recibe en segundos, no transforma"]
        IB["<b>Ingesta batch</b><br/>job CLI diario e incremental<br/>solo lo nuevo desde la última carga"]
    end

    subgraph R["③ RAW"]
        BR[("<b>Bronze / Raw</b><br/>copia exacta e inmutable<br/>partición por fecha de carga")]
    end

    subgraph Q["④ VALIDACIÓN Y CALIDAD"]
        direction TB
        CT{"<b>Contrato de entrada</b><br/>¿columnas y tipos?"}
        DQ{"<b>Reglas de calidad</b><br/>nulos, rangos,<br/>duplicados, frescura"}
        GT{"<b>Gate</b><br/>¿% de error ≤ umbral?"}
        QU[("<b>Cuarentena</b><br/>filas KO + motivo")]
    end

    subgraph T["⑤ TRANSFORMACIÓN"]
        direction TB
        SI[("<b>Silver</b><br/>limpio, deduplicado,<br/>formatos unificados")]
        GO[("<b>Gold</b><br/>modelo de datos:<br/>hechos + dimensiones,<br/>KPIs y features")]
    end

    subgraph D["⑥ DECISIÓN"]
        direction TB
        ML["<b>Modelo predictivo</b><br/>predice la variable crítica<br/>(demanda, riesgo, ocupación)"]
        RU["<b>Reglas de negocio</b><br/>predicción vs umbral<br/>→ acción concreta"]
        RE[("<b>Resultados</b><br/>predicciones y alertas<br/>+ versión del modelo")]
    end

    subgraph C["⑦ CONSUMO"]
        direction TB
        API["<b>API</b><br/>sirve resultados<br/>/health para su estado"]
        DA["<b>Dashboard</b><br/>KPIs y alertas abiertas"]
        NO["<b>Notificación</b><br/>email / app al responsable"]
        US["<b>Usuario o sistema</b><br/>actúa: pedido, revisión,<br/>reasignar recursos"]
    end

    subgraph K["⑧ CONTROL"]
        direction TB
        OR["<b>Orquestador</b><br/>Airflow, o cron + wrapper<br/>horario, dependencias, reintentos"]
        MO["<b>Monitorización</b><br/>logs, metrics.json, exit codes,<br/>retrasos, drift → alerta técnica"]
    end

    S1 -- eventos --> IS
    S2 -- extracción incremental --> IB
    S3 -- ficheros --> IB
    IS -- eventos tal cual --> BR
    IB -- ficheros tal cual --> BR
    BR -- partición nueva --> CT
    CT -- esquema OK --> DQ
    DQ -- filas válidas --> GT
    DQ -. filas inválidas .-> QU
    QU -. corregidas: reproceso .-> CT
    GT -- "OK (exit 0)" --> SI
    SI -- cruces y agregados --> GO
    GO -- features --> ML
    ML -- predicción --> RU
    IS -- estado actual --> RU
    GO -- umbrales y KPIs --> RU
    RU -- alertas y recomendaciones --> RE
    RE --> API
    RE --> DA
    RE --> NO
    API --> US
    DA --> US
    NO --> US
    US -. "feedback: aceptada / rechazada" .-> GO

    OR -. lanza .-> IB
    OR -. lanza .-> CT
    OR -. lanza .-> SI
    OR -. lanza .-> ML
    CT -. "KO (exit 2): para el job" .-> MO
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
    class API,DA,NO,US consumo
    class OR,MO control
```

**Leyenda** (escríbela en el examen): `[ ]` proceso · `[( )]` almacena datos · `{ }` punto de control de calidad · flecha continua = **flujo de datos** · flecha discontinua = **flujo de control o de error** · el camino Gold → modelo → reglas → alerta → usuario es el **flujo de negocio**. Colores: azul almacena, amarillo calidad, rosa lógica de negocio, verde consume, gris controla.

Si dibujas a mano, haz lo mismo: **título en negrita y una línea de "qué hace" en cada caja, y una palabra en cada flecha**.

### Checklist antes de entregar

1. [ ] Una caja por **cada fuente** del enunciado, cada una con qué datos da.
2. [ ] **Ingesta batch y streaming separadas**, explicando por qué cada fuente va por una o por otra (qué latencia necesita el negocio).
3. [ ] **Raw/Bronze** inmutable, para poder auditar y reprocesar.
4. [ ] **Validación en tres pasos**: contrato (esquema), reglas (filas), gate (umbral global). Las filas KO van a **cuarentena** y de ahí a **reproceso**.
5. [ ] **Silver** (limpio e integrado) y **Gold** (modelo de datos + KPIs + features), separados.
6. [ ] **Modelo predictivo + reglas**: el modelo predice y las reglas deciden la acción.
7. [ ] **Resultados guardados** con versión del modelo, para auditar y medir impacto.
8. [ ] **Consumidores con nombre** (jefe de compras, analista de fraude, jefe de guardia) y flecha de **feedback**.
9. [ ] **Orquestador** con flechas discontinuas a cada etapa batch.
10. [ ] **Monitorización** que recibe exit codes, métricas y logs.
11. [ ] **Etiquetas en las flechas** (qué dato pasa) y **"qué hace" en cada caja**.
12. [ ] Debajo del diagrama, la **tabla de componentes**.

### Tabla de componentes (la pide REQUISITOS OBLIGATORIOS)

| Componente | Qué hace en este caso | Batch / Streaming | Almacena | Transforma | Lógica de negocio | Controla | Consume |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Ingesta streaming | … | Streaming | | | | | |
| Ingesta batch | … | Batch | | | | | |
| Bronze | … | — | ✔ | | | | |
| Contrato + reglas + gate | … | Batch | | | | ✔ | |
| Cuarentena | … | — | ✔ | | | | |
| Silver | … | Batch | ✔ | ✔ | | | |
| Gold | … | Batch | ✔ | ✔ | | | |
| Modelo predictivo | … | Batch | | | ✔ | | |
| Reglas de negocio | … | Mixto | | | ✔ | | |
| Resultados | … | — | ✔ | | | | |
| API / Dashboard / Notificación | … | — | | | | | ✔ |
| Orquestador | … | — | | | | ✔ | |
| Monitorización | … | — | | | | ✔ | |

---

## 2. Cómo explicarlo: un párrafo por flujo (el PDF lo pide)

Copia la estructura y cambia los nombres del caso:

> **Flujo de datos.** Las [fuentes de eventos] entran por streaming porque [el negocio necesita reaccionar en minutos]; [los maestros] entran en un job batch diario e incremental. Todo se guarda sin tocar en Bronze, que permite auditar y reprocesar. La validación comprueba el contrato de entrada (si falla, el job sale con exit 2 y no sigue), aplica reglas fila a fila (las filas malas van a cuarentena con su motivo) y un gate global (si el % de error supera el umbral, exit 1 y no se publica). Silver deja los datos limpios e integrados y Gold construye el modelo de datos con KPIs y features.
>
> **Flujo de negocio.** El modelo predice [la variable crítica] a partir de Gold; las reglas comparan esa predicción con [el umbral] y generan [la alerta o recomendación], que se guarda con la versión del modelo y llega a [el responsable] por dashboard, API y notificación. Su respuesta (aceptada o rechazada) vuelve a Gold para medir el impacto y reentrenar.
>
> **Flujo de control.** El orquestador lanza cada etapa en orden y solo si la anterior terminó con exit 0, reintenta con espera creciente y permite relanzar una fecha concreta desde Bronze. Cada etapa escribe un log y un `metrics.json` (filas leídas, rechazadas, % de error, duración). La monitorización los lee y avisa si un job falla, llega tarde o el modelo pierde precisión.

### Frases que dan puntos (una por criterio del PDF)

- **ETL frente a ELT**: "Cargo en bruto en Bronze y transformo después dentro de la plataforma (ELT). Así conservo el original y puedo reprocesar si cambia una regla."
- **Batch frente a streaming**: "Streaming solo donde el negocio necesita reaccionar en minutos; el resto en batch diario porque es más barato y más simple." No pongas todo en streaming.
- **Separación de capas**: Bronze = como llega; Silver = limpio e integrado; Gold = listo para decidir.
- **Calidad**: contrato (exit 2), reglas (cuarentena), gate (exit 1). Lo que falla **no se borra**, se aparta con su motivo.
- **Idempotencia**: "Cada ejecución escribe en la partición de su fecha y la sobrescribe (o hace *merge* por clave única). Relanzar no duplica."
- **Recuperación**: reintentos con espera creciente; si se agotan, alerta y relanzar solo la fecha fallida (*backfill*) desde Bronze.
- **Duplicados y eventos tardíos**: deduplicar por id del evento; ordenar por la hora del evento, no la de llegada.
- **Automatización**: el orquestador (o cron con wrapper) lo lanza todo, encadenado con dependencias. Nadie ejecuta nada a mano. Se penaliza un sistema que "solo genera informes manuales".
- **Observabilidad**: exit codes 0/1/2, `metrics.json`, logs con id de ejecución, `/health` en la API.
- **IA generativa, si sale**: va en un borde aislado detrás de una interfaz con mock por defecto. Si falla, el pipeline sigue sin ella (degradación controlada).
- **Escalabilidad**: particionar por fecha y por entidad (tienda, cliente, hospital) y procesar solo lo nuevo.

---

## 3. Modelo de datos (sencillo, en segundo plano)

Receta en cuatro pasos y cinco minutos:

1. **Hechos** = lo que pasa con fecha (venta, operación, episodio). Uno o dos como mucho.
2. **Dimensiones** = el contexto del hecho (producto, tienda, cliente, hospital).
3. **Tablas de decisión** = `PREDICCION` y `ALERTA`, con `version_modelo`. Sirven para medir el impacto.
4. **Cruces**: cada hecho lleva la clave de sus dimensiones (relación 1 a N). En los atributos, solo las claves y dos o tres medidas.

```mermaid
erDiagram
    DIM_A ||--o{ FACT_EVENTO : ""
    DIM_B ||--o{ FACT_EVENTO : ""
    DIM_A ||--o{ PREDICCION : ""
    PREDICCION ||--o{ ALERTA : origina

    FACT_EVENTO {
        string evento_id PK
        int a_id FK
        int b_id FK
        date fecha
        decimal medida
    }
    PREDICCION {
        string prediccion_id PK
        int a_id FK
        date fecha_objetivo
        float valor_predicho
        string version_modelo
    }
    ALERTA {
        string alerta_id PK
        string prediccion_id FK
        string estado
    }
```

`||--o{` = 1 a N (una tienda tiene muchas ventas) · `||--o|` = 1 a 0 o 1 (una alerta acaba como mucho en un caso).

---

## 4. Qué sobra de las soluciones modelo

Se puede quitar sin perder puntos: *feature store* online y offline, MLflow, Flink como caja propia, HL7/FHIR, SCD2, tablas N:M y cuantiles p50/p90.

No se puede quitar nada de la checklist de la sección 1. Hay que ser sencillo en las tecnologías, pero completo en los componentes y en las explicaciones.
