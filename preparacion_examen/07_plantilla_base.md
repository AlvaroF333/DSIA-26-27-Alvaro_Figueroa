# Plantilla base de pipeline (para cualquier caso)

Lo que lleva ✎ se cambia según el caso; el resto se copia tal cual. Colores: azul = datos, verde = negocio, gris discontinuo = control.

```mermaid
flowchart LR
    FE["<b>1. Fuente de eventos</b><br/>✎ lo que pasa a cada momento<br/>(ventas, operaciones, llegadas)"]
    FM["<b>1. Fuentes maestras</b><br/>✎ datos que cambian poco<br/>(productos, clientes, calendario)"]

    IS["<b>2. Ingesta streaming</b><br/>trae cada evento al momento<br/>✎ solo si hay que reaccionar ya"]
    IB["<b>2. Ingesta batch</b><br/>cada noche trae lo nuevo<br/>(incremental)"]

    BR[("<b>3. Bronze</b><br/>guarda todo tal cual llega<br/>para auditar y reprocesar")]
    DQ{"<b>4. Calidad</b><br/>¿columnas OK?<br/>✎ regla del caso (ej. importe > 0)<br/>¿errores ≤ 5 %?"}
    QU[("<b>4. Cuarentena</b><br/>filas malas + motivo")]

    SI[("<b>5. Silver</b><br/>limpio, sin duplicados,<br/>formatos unificados")]
    GO[("<b>5. Gold</b><br/>✎ hechos cruzados con dimensiones<br/>(ej. ventas por producto y tienda)<br/>+ KPIs")]

    ML["<b>6. Modelo</b><br/>✎ predice la variable clave<br/>(demanda, riesgo, ocupación)"]
    RU["<b>6. Reglas</b><br/>✎ si predicción supera umbral<br/>→ acción (pedir, alertar, retener)"]
    RE[("<b>6. Resultados</b><br/>predicción + decisión<br/>+ versión del modelo")]

    DA["<b>7. Dashboard</b><br/>KPIs y alertas"]
    AL["<b>7. Alerta / API</b><br/>avisa o actúa sola"]
    US["<b>7. Usuario</b><br/>✎ quién decide<br/>(encargado, analista, jefe)"]

    OR["<b>8. Orquestador</b><br/>lanza los pasos en orden,<br/>solo si el anterior sale con exit 0;<br/>3 reintentos"]
    MO["<b>8. Monitorización</b><br/>logs, metrics.json,<br/>avisa si falla o llega tarde"]

    FE -- "✎ eventos" --> IS
    FM -- "✎ maestros" --> IB
    IS -- eventos --> BR
    IB -- ficheros --> BR
    BR -- datos nuevos --> DQ
    DQ -- filas OK --> SI
    SI -- tablas limpias --> GO

    GO -- histórico + features --> ML
    ML -- predicción --> RU
    IS -- dato actual --> RU
    RU -- decisión --> RE
    RE --> DA
    RE --> AL
    DA --> US
    AL --> US
    US -. "feedback: aceptado / rechazado" .-> GO

    DQ -. filas malas .-> QU
    QU -. corregidas: reproceso .-> DQ
    OR -. lanza .-> IB
    OR -. lanza .-> DQ
    OR -. lanza .-> SI
    OR -. lanza .-> ML
    MO -. vigila .-> IS
    MO -. vigila .-> DQ
    MO -. vigila .-> ML

    linkStyle 0,1,2,3,4,5,6 stroke:#2563eb,stroke-width:2px
    linkStyle 7,8,9,10,11,12,13,14,15 stroke:#16a34a,stroke-width:3px
    linkStyle 16,17,18,19,20,21,22,23,24 stroke:#9ca3af,stroke-width:2px
    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class DQ calidad
    class ML,RU,DA,AL,US decision
    class OR,MO control
```

## Cómo adaptarla en 5 preguntas (2 minutos)

1. **¿Qué pasa a cada momento y qué cambia poco?** → caja de *eventos* y caja de *maestros* (copia las fuentes de la tabla del enunciado).
2. **¿Hay que reaccionar en minutos?** Sí → deja el streaming y la flecha "dato actual" a las reglas. No → bórralos y queda todo en batch.
3. **¿Qué regla de calidad es típica del caso?** → una en la caja 4 (importe > 0, alta posterior al ingreso, producto existe…).
4. **¿Qué se predice y qué acción provoca?** → cajas 6 (modelo y reglas).
5. **¿Quién recibe la decisión?** → caja 7 (usuario) con su nombre.

| Hueco ✎ | Tiendas | Banco (fraude) | Hospital |
| --- | --- | --- | --- |
| Eventos | ventas y stock | operaciones, logins | ingresos, altas, urgencias |
| Maestros | productos, proveedores | clientes, casos | turnos, calendario |
| ¿Streaming? | sí, el stock | sí, todo lo importante | sí, la ocupación |
| Regla de calidad | unidades > 0 | operación no repetida | alta posterior al ingreso |
| Gold | ventas por producto-tienda-día | perfil de cada cliente | ocupación por hora y unidad |
| Modelo predice | demanda | probabilidad de fraude | llegadas y ocupación |
| Regla → acción | stock < demanda → pedir | alta → retener y alertar | ocupación > 90 % → avisar |
| Usuario | encargado de tienda | analista de fraude | jefe de guardia |
