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
    subgraph H[Sistemas de los 4 hospitales]
        HIS[HIS ingresos y altas]
        URG[Urgencias llegadas y triaje]
        CAMAS[Gestión de camas]
        RRHH[RR. HH. turnos]
        LAB[Laboratorio]
        HISTO[Histórico y calendario]
    end

    HIS --> EVT[Ingesta de eventos<br/>Kafka]
    URG --> EVT
    CAMAS --> EVT
    RRHH --> BATCH[Ingesta batch diaria]
    LAB --> BATCH
    HISTO --> BATCH

    EVT --> BRONZE[(Bronze<br/>formato original de cada centro,<br/>acceso restringido)]
    BATCH --> BRONZE
    BRONZE --> DQ{Calidad + pseudonimización<br/>esquema, completitud, frescura}
    DQ -. KO .-> QUAR[(Cuarentena)]
    QUAR -. mapeo corregido .-> REPRO[Reprocesamiento]
    REPRO -.-> DQ
    DQ -- OK --> SILVER[(Silver<br/>modelo común de los 4 centros)]
    SILVER --> GOLD[(Gold<br/>ocupación horaria, urgencias,<br/>recursos, KPIs)]
    EVT --> RT[Procesador tiempo real<br/>ocupación y espera actuales]
    RT --> GOLD
    GOLD --> PRED[Modelo de previsión<br/>demanda urgencias y ocupación 24-72 h]
    PRED --> GOLD
    GOLD --> RULES[Motor de alertas<br/>umbrales + previsión]
    RT --> RULES
    RULES --> AL[(Alertas de planificación)]
    AL --> NOTIF[Aviso a jefe de guardia,<br/>gestión de camas, RR. HH.]
    GOLD --> DASH[Dashboards por centro y red]
    AL --> DASH
    NOTIF -- acción tomada --> GOLD

    ORQ[Orquestador Airflow] -.-> BATCH
    ORQ -.-> DQ
    ORQ -.-> SILVER
    ORQ -.-> GOLD
    ORQ -.-> PRED
    MON[Monitorización 24/7<br/>frescura, lag, errores, accesos] -.-> EVT
    MON -.-> DQ
    MON -.-> RT
    MON -.-> PRED
```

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
