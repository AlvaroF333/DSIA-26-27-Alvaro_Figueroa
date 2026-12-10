# Caso 3. Monitorización hospitalaria (HospitalCare)

**Problema en una frase**: saturación de urgencias y camas en cuatro hospitales porque la demanda no se anticipa y los datos están dispersos.
**Decisión que automatiza el sistema**: avisar al responsable de planificación antes de que una unidad se sature. **Nunca** decisiones clínicas sobre pacientes, y siempre con datos pseudonimizados.

## Modelo de datos (sencillo)

Jerarquía física hospital → cama; el hecho es el episodio; la ocupación horaria es la tabla que alimenta dashboards y modelo.

```mermaid
erDiagram
    HOSPITAL ||--o{ CAMA : tiene
    HOSPITAL ||--o{ EPISODIO : atiende
    PACIENTE_PSEUDO ||--o{ EPISODIO : ""
    CAMA     ||--o{ EPISODIO : ocupa
    HOSPITAL ||--o{ OCUPACION_HORARIA : ""
    HOSPITAL ||--o{ RECURSO_TURNO : ""
    HOSPITAL ||--o{ PREVISION : ""
    PREVISION ||--o{ ALERTA : origina

    HOSPITAL {
        int hospital_id PK
        string nombre
        int camas_totales
    }
    CAMA {
        int cama_id PK
        int hospital_id FK
        string unidad
    }
    PACIENTE_PSEUDO {
        string paciente_token PK
        string grupo_edad
    }
    EPISODIO {
        string episodio_id PK
        string paciente_token FK
        int hospital_id FK
        int cama_id FK
        string origen "urgencias o programado"
        timestamp ingreso
        timestamp alta
    }
    OCUPACION_HORARIA {
        int hospital_id FK
        timestamp hora
        int camas_ocupadas
        int pacientes_espera_urgencias
    }
    RECURSO_TURNO {
        int hospital_id FK
        date fecha
        string turno
        int personal_disponible
    }
    PREVISION {
        string prevision_id PK
        int hospital_id FK
        timestamp hora_objetivo
        float ocupacion_prevista
        string version_modelo
    }
    ALERTA {
        string alerta_id PK
        string prevision_id FK
        int severidad
        string accion_tomada
    }
```

- **Cruce clave**: `EPISODIO` con `CAMA` y `HOSPITAL` → ocupación; `OCUPACION_HORARIA` con `RECURSO_TURNO` → camas o pacientes por enfermera.
- **Privacidad (la pregunta 3 la pide)**: el paciente solo existe como token (`PACIENTE_PSEUDO`), sin nombre ni DNI; grupo de edad en vez de fecha de nacimiento; la tabla que une token y paciente real se queda en el hospital, fuera de la plataforma; acceso por roles y registro de accesos.
- **Simplificaciones respecto a la solución modelo**: unidad como columna de `CAMA`; ingreso y alta como columnas del episodio en vez de tabla `MOVIMIENTO`; urgencias como `origen` del episodio en vez de tabla propia.

## Pipeline (riguroso)

```mermaid
flowchart LR
    subgraph F["① FUENTES (4 hospitales)"]
        direction TB
        HIS["<b>HIS</b><br/>ingresos, altas, episodios"]
        URG["<b>Urgencias</b><br/>llegadas, triaje, esperas"]
        CAM["<b>Gestión de camas</b><br/>cama libre / ocupada"]
        RRHH["<b>RR. HH.</b><br/>turnos y personal disponible"]
        LAB["<b>Laboratorio</b><br/>tiempos de procesamiento"]
        HC["<b>Histórico y calendario</b><br/>demanda pasada, festivos"]
    end

    subgraph I["② INGESTA"]
        direction TB
        IS["<b>Ingesta de eventos</b><br/>Kafka, al momento<br/>ingresos, altas, llegadas, camas"]
        IB["<b>Ingesta batch</b><br/>job diario incremental<br/>turnos, laboratorio, histórico"]
    end

    subgraph R["③ RAW"]
        BR[("<b>Bronze</b><br/>formato original de cada centro<br/>acceso muy restringido")]
    end

    subgraph Q["④ VALIDACIÓN, CALIDAD Y PRIVACIDAD"]
        direction TB
        CT{"<b>Contrato por centro</b><br/>¿campos y formato<br/>esperados?"}
        PS["<b>Pseudonimización</b><br/>nombre y DNI → token,<br/>edad → grupo de edad"]
        DQ{"<b>Reglas</b><br/>alta posterior al ingreso,<br/>cama existe, sin huecos de datos"}
        GT{"<b>Gate</b><br/>¿datos completos<br/>de los 4 centros?"}
        QU[("<b>Cuarentena</b><br/>registros KO + motivo")]
    end

    subgraph T["⑤ TRANSFORMACIÓN"]
        direction TB
        SI[("<b>Silver</b><br/>modelo común de los 4 centros:<br/>mismos códigos y horas")]
        GO[("<b>Gold</b><br/>ocupación por hora y unidad,<br/>esperas en urgencias,<br/>personal por turno, KPIs")]
        RTP["<b>Cálculo en tiempo real</b><br/>ocupación y espera actuales"]
    end

    subgraph D["⑥ DECISIÓN"]
        direction TB
        ML["<b>Previsión</b><br/>llegadas a urgencias y<br/>ocupación a 24-72 h"]
        RU["<b>Motor de alertas</b><br/>ocupación prevista > 90 %<br/>o espera > umbral → alerta"]
        RE[("<b>Alertas de planificación</b><br/>severidad, acción sugerida,<br/>versión del modelo")]
    end

    subgraph C["⑦ CONSUMO"]
        direction TB
        NO["<b>Aviso</b><br/>jefe de guardia, gestión de camas,<br/>RR. HH."]
        DA["<b>Dashboard operativo</b><br/>por centro y de toda la red"]
        US["<b>Responsable de planificación</b><br/>abre camas, refuerza turno.<br/>Nunca decide sobre el paciente"]
    end

    subgraph K["⑧ CONTROL"]
        direction TB
        OR["<b>Orquestador</b><br/>Airflow cada hora: calidad → Silver<br/>→ Gold → previsión, reintentos"]
        MO["<b>Monitorización 24/7</b><br/>centro que deja de enviar datos,<br/>exit codes, drift, accesos"]
    end

    HIS -- ingresos y altas --> IS
    URG -- llegadas --> IS
    CAM -- estado de cama --> IS
    RRHH -- turnos --> IB
    LAB -- tiempos --> IB
    HC -- histórico y festivos --> IB
    IS -- eventos tal cual --> BR
    IB -- ficheros tal cual --> BR
    BR -- partición nueva --> CT
    CT -- formato OK --> PS
    PS -- datos sin identidad --> DQ
    DQ -- filas válidas --> GT
    DQ -. filas KO .-> QU
    QU -. mapeo corregido: reproceso .-> CT
    GT -- "OK (exit 0)" --> SI
    SI -- cruce episodio-cama-hospital --> GO
    IS -- eventos al momento --> RTP
    RTP -- ocupación actual --> RU
    GO -- histórico + festivos --> ML
    ML -- demanda prevista --> RU
    RU -- alerta --> RE
    RE --> NO
    RE --> DA
    GO -- KPIs --> DA
    NO --> US
    DA --> US
    US -. acción tomada .-> GO

    OR -. lanza .-> IB
    OR -. lanza .-> CT
    OR -. lanza .-> SI
    OR -. lanza .-> ML
    CT -. "KO (exit 2)" .-> MO
    GT -. "KO (exit 1): falta un centro" .-> MO
    MO -. vigila .-> IS
    MO -. vigila .-> ML

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#fce7f3,stroke:#9d174d
    classDef consumo fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class CT,PS,DQ,GT calidad
    class ML,RU decision
    class NO,DA,US consumo
    class OR,MO control
```

**Cómo lo cuento.** Los ingresos, las altas, las llegadas a urgencias y los cambios de cama entran como eventos, porque la saturación hay que verla al momento. Los turnos, el laboratorio y el histórico entran en batch diario. Bronze guarda cada formato original con acceso restringido. Lo primero tras validar el contrato es **pseudonimizar**: a partir de ahí nadie ve nombres. Las reglas apartan los registros incoherentes a cuarentena, y el gate comprueba que han llegado datos de los cuatro centros. Silver traduce los cuatro formatos a uno común y Gold calcula la ocupación por hora. El modelo prevé la demanda a 24-72 horas. El motor de alertas la cruza con la ocupación en tiempo real y avisa al responsable de planificación, que decide abrir camas o reforzar turnos. El sistema no toma decisiones clínicas.

| Componente | Qué hace | Batch / Streaming | Rol |
| --- | --- | --- | --- |
| Ingesta de eventos | Ingresos, altas, llegadas a urgencias y cambios de cama al momento | Streaming | Ingiere |
| Ingesta batch | Turnos, laboratorio, histórico y festivos | Batch diario | Ingiere |
| Bronze | Datos originales de cada centro, solo para auditoría | — | Almacena |
| Calidad + pseudonimización | Valida campos y fechas, sustituye identidad por token | Batch y streaming | Controla y transforma |
| Silver | Traduce los 4 formatos a un modelo común (mismos códigos de servicio, misma hora) | Batch | Transforma |
| Gold | Modelo de datos de arriba + KPIs de ocupación y espera | Batch | Transforma y almacena |
| Procesador tiempo real | Calcula ocupación y espera actuales | Streaming | Transforma |
| Modelo de previsión | Predice llegadas a urgencias y ocupación (series temporales con festivos) | Batch cada hora | Lógica de negocio |
| Motor de alertas | Ocupación prevista > 90 % o espera > umbral → alerta | Mixto | Lógica de negocio |
| Notificaciones y dashboards | Jefe de guardia, supervisión, RR. HH. | — | Consume |
| Orquestador / Monitorización | Lanza y reintenta; vigila datos que no llegan de un centro | — | Controla |

**Integrar hospitales con formatos distintos (pregunta 2c)**: Bronze guarda cada formato tal cual; un mapeo por centro traduce a un esquema común en Silver; un registro que no encaja en el mapeo va a cuarentena y se reprocesa al corregir el mapeo.

**Qué sobra de la solución modelo**: HL7/FHIR por nombre (basta "mensajes del HIS"), pseudonimización como caja aparte, tablas `UNIDAD`, `MOVIMIENTO` y `URGENCIA`, cuantiles p50/p90.
