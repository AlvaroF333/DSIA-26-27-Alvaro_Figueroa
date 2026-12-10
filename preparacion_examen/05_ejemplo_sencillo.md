# Ejemplo sencillo de examen: pipeline de las tiendas con los 3 flujos

Azul = flujo de datos · verde grueso = flujo de negocio · gris discontinuo = flujo de control y errores.

```mermaid
flowchart LR
    TPV["<b>1. Cajas de las tiendas</b><br/>ventas del día"]
    ERP["<b>1. ERP</b><br/>productos y precios"]
    INV["<b>1. Almacén</b><br/>stock de cada tienda"]

    IB["<b>2. Ingesta batch</b><br/>una vez al día recoge<br/>las ventas de ayer"]
    IS["<b>2. Ingesta streaming</b><br/>trae cada cambio de stock<br/>en cuanto ocurre"]

    BR[("<b>3. Bronze</b><br/>guarda todo tal cual llega")]
    DQ{"<b>4. Calidad</b><br/>¿columnas OK?<br/>¿unidades y precio > 0?<br/>¿errores ≤ 5 %?"}
    QU[("<b>4. Cuarentena</b><br/>filas malas + motivo")]

    SI[("<b>5. Silver</b><br/>sin duplicados,<br/>devoluciones restadas")]
    GO[("<b>5. Gold</b><br/>ventas y stock por<br/>producto, tienda y día")]

    ML["<b>6. Modelo</b><br/>predice cuánto se<br/>venderá esta semana"]
    RU["<b>6. Regla</b><br/>si el stock no llega<br/>a lo previsto → pedir"]
    RE[("<b>6. Resultados</b><br/>pedidos sugeridos<br/>+ versión del modelo")]

    DA["<b>7. Dashboard</b><br/>stock y alertas"]
    AL["<b>7. Alerta</b><br/>al móvil del encargado"]
    US["<b>7. Encargado de tienda</b><br/>acepta o rechaza el pedido"]

    OR["<b>8. Orquestador</b><br/>cada noche lanza los pasos<br/>en orden y reintenta si fallan"]
    MO["<b>8. Monitorización</b><br/>avisa al técnico si algo<br/>falla o llega tarde"]

    TPV -- ventas de ayer --> IB
    ERP -- productos --> IB
    INV -- cambios de stock --> IS
    IB -- ficheros --> BR
    IS -- eventos --> BR
    BR -- datos nuevos --> DQ
    DQ -- filas OK --> SI
    SI -- tablas limpias --> GO

    GO -- histórico de ventas --> ML
    ML -- "venderá 80 uds" --> RU
    IS -- "stock actual: 30" --> RU
    RU -- "pedir 50 uds" --> RE
    RE --> DA
    RE --> AL
    AL --> US
    DA --> US
    US -. "aceptado / rechazado" .-> GO

    DQ -. filas malas .-> QU
    QU -. "corregidas: se reprocesan" .-> DQ
    OR -. "1º lanza" .-> IB
    OR -. "2º" .-> DQ
    OR -. "3º" .-> SI
    OR -. "4º" .-> ML
    MO -. vigila .-> IS
    MO -. vigila .-> DQ
    MO -. vigila .-> ML

    linkStyle 0,1,2,3,4,5,6,7 stroke:#2563eb,stroke-width:2px
    linkStyle 8,9,10,11,12,13,14,15,16 stroke:#16a34a,stroke-width:3px
    linkStyle 17,18,19,20,21,22,23,24,25 stroke:#9ca3af,stroke-width:2px

    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class DQ calidad
    class ML,RU,DA,AL,US decision
    class OR,MO control
```
