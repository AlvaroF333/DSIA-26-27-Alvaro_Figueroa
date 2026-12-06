# Chuleta del examen: los dos diagramas

Lo que dijo el profesor, traducido a qué hacer:

| Diagrama | Nivel | Qué buscan |
| --- | --- | --- |
| **Modelo de datos** | Sencillo | Tablas y cómo se cruzan (claves y cardinalidad). Nada más. |
| **Pipeline de datos** | Riguroso | Todos los elementos obligatorios del PDF, cada uno explicado, y los tres flujos (datos, control, negocio) visibles. |

No hay respuesta única: se puntúa **coherencia y justificación**. Un diseño simple bien explicado gana a uno enorme sin explicar.

---

## 1. Plantilla del pipeline (memorízala, sirve para los tres casos)

Es el esquema de `REQUISITOS_OBLIGATORIOS.pdf` con los huecos que siempre hay que rellenar. En el examen solo cambias el texto de las cajas.

```mermaid
flowchart LR
    subgraph F[1. Fuentes]
        S1[Fuente eventos]
        S2[Fuente maestros / históricos]
    end

    S1 --> ST[2a. Ingesta streaming<br/>Kafka]
    S2 --> BA[2b. Ingesta batch incremental<br/>diaria / CDC]

    ST --> BR[(3. Bronze / Raw<br/>copia inmutable)]
    BA --> BR
    BR --> DQ{4. Validación y calidad}
    DQ -- OK --> SI[(5. Silver<br/>limpio, deduplicado, integrado)]
    DQ -. KO .-> QU[(Cuarentena)]
    QU -. corregido .-> RP[Reprocesamiento]
    RP -.-> DQ
    SI --> GO[(6. Gold<br/>modelo de datos + KPIs + features)]
    GO --> ML[7a. Modelo predictivo]
    ML --> MO[7b. Motor de decisión<br/>predicción + reglas de negocio]
    ST -- dato reciente --> MO
    MO --> RE[(8. Resultados<br/>predicciones y alertas)]
    RE --> SV[9. Serving: API / Dashboard / Alertas]
    SV --> US[10. Usuario o sistema de negocio]
    US -- feedback --> GO

    OR[11. Orquestador<br/>Airflow] -.-> BA
    OR -.-> DQ
    OR -.-> SI
    OR -.-> GO
    OR -.-> ML
    MN[12. Monitorización<br/>logs, métricas, alertas técnicas] -.-> ST
    MN -.-> DQ
    MN -.-> ML
    MN -.-> MO
```

**Convenciones** (dilas en una línea en el examen): `[ ]` proceso, `[( )]` almacenamiento, `{ }` control de calidad, flecha continua = flujo de datos, flecha discontinua = flujo de control o de error.

### Checklist antes de entregar (los 12 huecos)

Marca cada uno. Si falta alguno, pierdes puntos seguro.

1. [ ] **Fuentes**: una caja por cada fuente del enunciado (cópialas de la tabla).
2. [ ] **Ingesta separada en batch y streaming**, y la razón (latencia que necesita el negocio).
3. [ ] **Bronze / Raw** inmutable: trazabilidad y poder reprocesar.
4. [ ] **Validación y calidad** con salida KO a **cuarentena** y **reprocesamiento**.
5. [ ] **Silver**: limpio, deduplicado, tipos y formatos unificados.
6. [ ] **Gold**: el modelo de datos (tu otro diagrama), KPIs y features.
7. [ ] **Motor**: modelo predictivo **más** reglas de negocio (el modelo predice, las reglas deciden).
8. [ ] **Almacén de resultados**: predicciones y alertas con `version_modelo` (para auditar y medir impacto).
9. [ ] **Serving**: API, dashboard, notificaciones.
10. [ ] **Consumidor** con nombre (jefe de compras, analista de fraude, jefe de guardia) y **feedback** que vuelve a Gold.
11. [ ] **Orquestador** con flechas discontinuas a las etapas batch.
12. [ ] **Monitorización** con flechas discontinuas a ingesta, calidad y modelo.

### Tabla que acompaña al diagrama (el PDF la exige)

El PDF pide identificar qué hace cada componente. Hazlo con esta tabla, una fila por caja:

| Componente | Qué hace en este caso | Batch / Streaming | Rol |
| --- | --- | --- | --- |
| Ingesta … | … | … | Ingiere |
| Bronze | … | — | **Almacena** |
| Silver / Gold | … | Batch | **Transforma** y almacena |
| Motor de decisión | … | … | **Lógica de negocio** |
| Orquestador, monitorización | … | — | **Controla** |
| Dashboard, API, ERP… | … | — | **Consume** |

### Las frases que dan puntos (una por criterio del PDF)

- **ETL frente a ELT**: "Cargo en bruto en Bronze y transformo después dentro de la plataforma (**ELT**), así conservo el original y puedo reprocesar si cambia una regla."
- **Batch frente a streaming**: "Uso streaming solo donde el negocio necesita reaccionar en minutos; el resto va en batch diario porque es más barato y simple." No pongas todo en streaming.
- **Separación de capas**: Bronze = como llega; Silver = limpio e integrado; Gold = listo para decidir.
- **Calidad**: reglas de esquema, nulos, rangos, duplicados, frescura. Lo que falla va a cuarentena, **no se borra**.
- **Idempotencia**: "Cada carga se escribe por partición de fecha con *overwrite* (o *merge* por clave única), así relanzar el job no duplica datos."
- **Recuperación**: reintentos con espera creciente en el orquestador, *backfill* de las fechas fallidas desde Bronze, alerta si se agota el número de reintentos.
- **Duplicados y eventos tardíos**: deduplicar por id de evento; usar la hora del evento (no la de llegada) y una ventana de espera (*watermark*).
- **Automatización**: el orquestador lanza todo por calendario o por evento, con dependencias entre tareas. Nadie ejecuta nada a mano. (Penaliza: "genera informes manuales".)
- **Escalabilidad**: particionar por fecha y por entidad (tienda, cliente, hospital), procesar solo lo nuevo.
- **Decisión de negocio**: termina siempre en una acción concreta: pedido, alerta priorizada, aviso al jefe de guardia.

### Los tres flujos (el PDF pide diferenciarlos)

- **Datos**: fuentes → ingesta → Bronze → Silver → Gold → serving (flechas continuas).
- **Control**: orquestador, dependencias, reintentos, monitorización, cuarentena (flechas discontinuas).
- **Negocio**: predicción → regla → alerta o recomendación → persona o sistema que actúa → feedback.

Dilo literalmente en el examen: "Las flechas continuas son el flujo de datos, las discontinuas el de control, y el camino Gold → motor → alerta → usuario es el flujo de negocio".

---

## 2. Plantilla del modelo de datos (sencilla)

Receta en cuatro pasos, cinco minutos:

1. **Hechos** = lo que pasa con fecha (venta, operación, episodio). Uno o dos como mucho.
2. **Dimensiones** = el contexto que describe el hecho (producto, tienda, cliente, hospital, fecha).
3. **Tablas de decisión** = `PREDICCION` y `ALERTA`, con `version_modelo`. Son las que permiten medir el impacto (pregunta 7), por eso no se pueden omitir.
4. **Cruces**: cada hecho lleva la clave de sus dimensiones (1 a N). Atributos: solo clave, claves foráneas y dos o tres medidas.

```mermaid
erDiagram
    DIM_A ||--o{ FACT_EVENTO : ""
    DIM_B ||--o{ FACT_EVENTO : ""
    DIM_FECHA ||--o{ FACT_EVENTO : ""
    DIM_A ||--o{ PREDICCION : ""
    PREDICCION ||--o{ ALERTA : origina

    FACT_EVENTO {
        string evento_id PK
        int a_id FK
        int b_id FK
        date fecha FK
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
        string accion_tomada
    }
```

Cardinalidad que necesitas (y nada más):

| Símbolo Mermaid | Significa | Ejemplo |
| --- | --- | --- |
| `\|\|--o{` | 1 a N | una tienda tiene muchas ventas |
| `\|\|--o\|` | 1 a 0 o 1 | una alerta acaba como mucho en un caso |
| `}o--o{` | N a M (tabla intermedia) | evítalo en el examen si puedes |

**Debajo del diagrama**, dos líneas: qué guarda cada capa (Bronze = original, Silver = tablas limpias, Gold = este modelo) y cuánto tiempo se conserva cada cosa si el enunciado lo pide (fraude: plazo legal; hospital: datos pseudonimizados).

---

## 3. Qué sobra de las soluciones modelo (para un examen "mucho más sencillo")

Las soluciones del profesor son correctas pero de nivel producción. Para el examen puedes quitar sin perder puntos:

- **Modelo de datos**: SCD2, `DIM_CANAL`, `DIM_PROVEEDOR` como dimensión aparte, tablas N:M (`CLIENTE_DISPOSITIVO`), `CUENTA`/`TARJETA` separadas, `EVENTO_LOGIN`, `UNIDAD`/`CAMA`/`MOVIMIENTO` a la vez, cuantiles p50/p90, y la mitad de los atributos.
- **Pipeline**: *feature store* online y offline, MLflow, Flink con *watermark* como caja propia, pseudonimización como caja separada (puede ir dentro de la validación), HL7/FHIR.

Lo que **no** se puede quitar: las capas Bronze/Silver/Gold, la cuarentena con reproceso, el orquestador, la monitorización, el motor con reglas, la tabla de alertas con su feedback y la tabla de componentes.

Sé crítico contigo: quitar cajas solo es bueno si **explicas** las que quedan. Un diagrama corto sin explicación puntúa peor que el largo.
