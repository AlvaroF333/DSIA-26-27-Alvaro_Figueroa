# Caso resuelto de principio a fin: detección de operaciones sospechosas (FinBank)

Así respondería yo al examen completo. El nivel de detalle es el esperado: completo, pero sin las tecnologías de la solución modelo. Los recuadros 💡 son explicaciones para ti; en el examen no se escriben.

---

## 1. Análisis de negocio (1 punto)

**a) Problema.** FinBank pierde dinero por fraude porque sus reglas son fijas: no detectan patrones nuevos, avisan tarde y dan muchas falsas alarmas. Los analistas además buscan la información a mano en varios sistemas. Hace falta un sistema que detecte el fraude en segundos sin molestar a los clientes honrados.

**b) Tres KPIs.**
1. **Pérdidas por fraude (€ al mes).** Es el objetivo principal: tiene que bajar.
2. **Tasa de falsos positivos:** alertas que resultan no ser fraude / total de alertas. Tiene que bajar.
3. **Tiempo hasta la alerta:** segundos desde la operación hasta que se genera la alerta. Tiene que bajar.

**c) Coste de los errores.**
- **Falso negativo** (fraude que no se detecta): el banco pierde el dinero de la operación y la confianza del cliente.
- **Falso positivo** (se bloquea una operación honrada): el cliente se enfada, puede irse a otro banco, y el analista pierde tiempo revisando.

Por eso el sistema no bloquea por una simple sospecha. Según el riesgo, aprueba, pide un segundo factor o retiene la operación y avisa a un analista.

> 💡 En la pregunta 1 siempre se pide: el problema con su causa y su consecuencia, KPIs que sean números, y qué se gana.

---

## 2. Procesamiento de datos (1 punto)

**a) Arquitectura híbrida.**
- **Streaming** para las operaciones, los logins y los datos de dispositivo, porque hay que decidir **antes** de que la operación se complete, en menos de 1 segundo.
- **Batch** diario para los datos del cliente (CRM) y los casos de fraude confirmados, porque cambian poco. Con ellos se calcula cada noche el perfil de cada cliente y se reentrena el modelo cada semana.

**b) Enriquecer una operación.** Cuando llega una operación, se busca el **perfil del cliente** que se calculó por la noche en Gold: su gasto medio, sus países habituales y sus móviles habituales. Se añade a la operación, así el modelo puede ver si es rara *para ese cliente*: 3.000 € desde un móvil nuevo en otro país.

**c) Duplicados y eventos fuera de orden.**
- **Duplicados:** cada operación tiene un `operacion_id` único. Si llega dos veces, la segunda se descarta.
- **Fuera de orden:** se ordena por la hora en que ocurrió la operación, no por la hora en que llegó al sistema.

---

## 3. Modelo de datos (1 punto)


```mermaid
erDiagram
    CLIENTE     ||--o{ OPERACION : realiza
    DISPOSITIVO ||--o{ OPERACION : "se hace desde"
    OPERACION   ||--o| ALERTA : genera
    ALERTA      ||--o| CASO_FRAUDE : "se confirma como"

    CLIENTE {
        string cliente_id PK "pseudonimizado"
        string segmento
        string pais
    }
    DISPOSITIVO {
        string dispositivo_id PK
        string tipo
    }
    OPERACION {
        string operacion_id PK
        string cliente_id FK
        string dispositivo_id FK
        timestamp fecha_hora
        decimal importe
        float probabilidad_fraude
        string version_modelo
    }
    ALERTA {
        string alerta_id PK
        string operacion_id FK
        int prioridad
        string decision_analista
    }
    CASO_FRAUDE {
        string caso_id PK
        string alerta_id FK
        decimal importe_perdido
    }
```

- **OPERACION** es el hecho central. Lleva el id del cliente y del dispositivo para poder cruzarla con ellos.
- **ALERTA → CASO_FRAUDE** guarda lo que decidió el analista. Es la **etiqueta** con la que se reentrena el modelo y se miden los falsos positivos.
- **Cuánto tiempo se guarda:** las operaciones, las alertas y los casos, el plazo que marque la ley (varios años), para poder auditar cada decisión. Los datos personales se guardan pseudonimizados y con acceso restringido.

> 💡 Cinco tablas bastan. Lo que da puntos es que se vea el cruce y que exista la tabla que guarda la decisión.

---

## 4. Modelo de predicción (1 punto)

1. **Target:** ¿es fraude esta operación? (sí o no). Sale de los casos confirmados por los analistas.
2. **Features:** importe, hora, tipo de operación, país, si el dispositivo es nuevo, y cuánto se aparta del perfil del cliente (importe frente a su gasto medio, país habitual o no, nº de operaciones en la última hora).
3. **Modelo:** clasificación con Gradient Boosting, porque funciona bien con datos de tabla y da una probabilidad, no solo un sí o un no. Como hay muy pocos fraudes, se mide con precisión y recall, no con accuracy.
4. **Integración:** se ejecuta **en streaming**, justo después del enriquecimiento. Se reentrena cada semana en batch con los casos nuevos. Cada resultado se guarda con la probabilidad, la decisión y la versión del modelo.
5. **Acción:** probabilidad baja, se aprueba; media, se pide un segundo factor (SMS o app); alta, se retiene y va a la cola de alertas, ordenada por riesgo × importe, para que el analista revise primero lo más grave.

---

## 5. Automatización y fiabilidad (1 punto)

- **Procesamiento continuo:** el bus de eventos recibe las operaciones sin parar. Si el procesador se cae, los eventos esperan en el bus y no se pierden.
- **Recuperación ante fallos:** el orquestador relanza los jobs batch con 3 reintentos. Si un día falla, se reprocesa desde Bronze, y como el proceso es idempotente no duplica nada.
- **Control de duplicados:** `operacion_id` único, como se explica en la pregunta 2.
- **Monitorización de latencia:** se mide cuánto tarda cada decisión. Si pasa de 1 segundo, salta una alerta técnica. También se vigila si el modelo empieza a fallar más (drift).
- **Seguridad y trazabilidad:** datos pseudonimizados, acceso por roles, y cada decisión guardada con su versión de modelo y de reglas para poder explicarla.

---

## 6. Arquitectura y pipeline (3 puntos)


```mermaid
flowchart LR
    CORE["<b>1. Core y tarjetas</b><br/>transferencias, pagos,<br/>retiradas"]
    AUTH["<b>1. Autenticación</b><br/>logins"]
    DISP["<b>1. Dispositivos y geo</b><br/>móvil usado, ubicación"]
    CRM["<b>1. CRM</b><br/>datos del cliente"]
    HIST["<b>1. Histórico antifraude</b><br/>casos confirmados"]

    IS["<b>2. Ingesta streaming</b><br/>bus de eventos: trae cada<br/>operación al momento"]
    IB["<b>2. Ingesta batch</b><br/>cada noche: clientes<br/>y casos nuevos"]
    BR[("<b>3. Bronze</b><br/>todo tal cual llega,<br/>para auditoría")]

    VAL{"<b>4. Validación</b><br/>¿campos correctos?<br/>¿operación repetida?"}
    QU[("<b>4. Cuarentena</b><br/>eventos malos + motivo")]

    SI[("<b>5. Silver</b><br/>operaciones limpias")]
    GO[("<b>5. Gold</b><br/>perfil de cada cliente:<br/>gasto medio, países y<br/>móviles habituales")]
    ENR["<b>5. Enriquecimiento</b><br/>junta la operación con<br/>el perfil del cliente"]

    ML["<b>6. Modelo de fraude</b><br/>da la probabilidad de<br/>que sea fraude"]
    RU["<b>6. Reglas</b><br/>baja → aprobar<br/>media → pedir 2º factor<br/>alta → retener y alertar"]
    RE[("<b>6. Resultados</b><br/>probabilidad, decisión,<br/>versión del modelo")]
    TR["<b>6. Reentreno</b><br/>cada semana con<br/>los casos confirmados"]

    RESP["<b>7. Respuesta al banco</b><br/>aprueba o pide 2º factor"]
    COLA["<b>7. Cola de alertas</b><br/>ordenada por riesgo × importe"]
    AN["<b>7. Analista de fraude</b><br/>revisa y decide:<br/>¿fraude sí o no?"]
    DASH["<b>7. Dashboard</b><br/>fraude detectado,<br/>falsos positivos, tiempos"]

    OR["<b>8. Orquestador</b><br/>lanza la parte batch:<br/>cada noche y cada semana"]
    MO["<b>8. Monitorización</b><br/>vigila que se responda<br/>en menos de 1 segundo"]

    CORE -- operaciones --> IS
    AUTH -- logins --> IS
    DISP -- móvil y ubicación --> IS
    CRM -- clientes --> IB
    HIST -- casos --> IB
    IS -- eventos --> BR
    IB -- ficheros --> BR
    IS -- cada operación --> VAL
    VAL -- OK --> ENR
    BR -- histórico --> SI
    SI -- datos limpios --> GO
    GO -- perfil del cliente --> ENR
    GO -- casos con etiqueta --> TR

    ENR -- operación + perfil --> ML
    ML -- "probabilidad 0,92" --> RU
    RU -- decisión --> RE
    RE -- "en menos de 1 s" --> RESP
    RE -- alerta --> COLA
    COLA --> AN
    AN -. "fraude sí / no" .-> GO
    GO -- KPIs --> DASH

    VAL -. malas .-> QU
    QU -. reproceso .-> VAL
    TR -. nuevo modelo .-> ML
    OR -. lanza .-> IB
    OR -. lanza .-> SI
    OR -. lanza .-> TR
    MO -. vigila .-> IS
    MO -. vigila .-> ML

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11,12 stroke:#2563eb,stroke-width:2px
    linkStyle 13,14,15,16,17,18,19,20 stroke:#16a34a,stroke-width:3px
    linkStyle 21,22,23,24,25,26,27,28 stroke:#9ca3af,stroke-width:2px
    classDef almacen fill:#dbeafe,stroke:#1e40af
    classDef calidad fill:#fef3c7,stroke:#b45309
    classDef decision fill:#dcfce7,stroke:#166534
    classDef control fill:#e5e7eb,stroke:#374151
    class BR,QU,SI,GO,RE almacen
    class VAL calidad
    class ML,RU,TR,RESP,COLA,AN,DASH decision
    class OR,MO control
```

**Los tres flujos.**
- 🔵 **Datos:** las operaciones entran por streaming y los datos de cliente por batch. Todo se guarda en Bronze. La parte batch lo limpia (Silver) y calcula el perfil de cada cliente (Gold).
- 🟢 **Negocio:** cada operación se valida y se le junta el perfil del cliente. El modelo da una probabilidad y las reglas deciden aprobar, pedir un segundo factor o retener y alertar. La alerta llega al analista, y su decisión (fraude sí o no) vuelve a Gold para reentrenar.
- ⚪ **Control:** el orquestador lanza los jobs nocturnos y el reentreno semanal y los reintenta si fallan. La monitorización vigila que cada decisión tarde menos de 1 segundo. Lo que no pasa la validación va a cuarentena.

**Tabla de componentes.**

| Componente | Qué hace | Batch / Streaming | Rol |
| --- | --- | --- | --- |
| Ingesta streaming | Trae cada operación al momento | Streaming | Ingiere |
| Ingesta batch | Trae clientes y casos cada noche | Batch | Ingiere |
| Bronze | Guarda todo sin tocar, para auditar | — | Almacena |
| Validación + cuarentena | Quita repetidos y aparta lo malo | Streaming | Controla |
| Silver / Gold | Limpia y calcula el perfil de cada cliente | Batch | Transforma y almacena |
| Enriquecimiento | Junta la operación con el perfil | Streaming | Transforma |
| Modelo + reglas | Da la probabilidad y decide la acción | Streaming | Lógica de negocio |
| Reentreno | Mejora el modelo con los casos nuevos | Batch semanal | Lógica de negocio |
| Resultados | Guarda probabilidad, decisión y versión | — | Almacena |
| Respuesta, cola, analista, dashboard | Reciben la decisión y actúan | — | Consumen |
| Orquestador | Lanza y reintenta la parte batch | — | Controla |
| Monitorización | Vigila tiempos y fallos | — | Controla |

> 💡 Fíjate en que aquí **lo importante va en streaming**, al revés que en el caso de las tiendas. La razón está en el negocio: un fraude hay que pararlo antes de que el dinero salga.

---

## 7. Impacto empresarial (2 puntos)

**Cómo lo demuestro: comparando antes y después con los KPIs de la pregunta 1.**

1. **Medir el punto de partida.** Antes de activar el sistema, se toman 3 meses de datos: pérdidas por fraude, % de falsos positivos y tiempo hasta la alerta con las reglas antiguas.
2. **Prueba controlada (A/B).** Durante unas semanas, una parte de las operaciones pasa por el sistema nuevo y otra por el antiguo. Así la diferencia se debe al sistema y no a otra cosa, como una campaña de Navidad.
3. **Comparar los KPIs.** Por ejemplo: pérdidas −30 %, falsos positivos −40 %, alerta en segundos en vez de horas. Más el ahorro de horas de analista.

**Relación con la arquitectura (esto es lo que pide la pregunta):**
- La tabla de **Resultados** guarda cada decisión con su versión de modelo, y **CASO_FRAUDE** guarda lo que pasó de verdad. Cruzándolas se calculan los aciertos, los falsos positivos y los fraudes no detectados.
- La **monitorización** mide el tiempo de cada decisión, que es el KPI 3.
- El **dashboard** muestra estos KPIs cada día a la dirección, sin informes manuales.
- El **feedback del analista** hace que el modelo mejore cada semana. El impacto no es de una sola vez: va creciendo.

> 💡 La pregunta 7 vale 2 puntos y casi todos la hacen mal porque se quedan en "el sistema mejora". La clave es decir **qué número se mide, contra qué se compara y de qué tabla del pipeline sale**.
