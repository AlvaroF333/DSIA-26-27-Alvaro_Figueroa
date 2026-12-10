# Preparación del examen: diagramas

Material corto para llegar al examen con una plantilla fija. Se lee en GitHub (los diagramas Mermaid se ven dibujados).

| Archivo | Para qué | Tiempo |
| --- | --- | --- |
| [00_chuleta.md](00_chuleta.md) | Plantilla de **pipeline detallado** (8 bloques, qué hace cada caja, qué pasa por cada flecha), checklist, tabla de componentes, párrafo por flujo y modelo de datos sencillo | 25 min, **lo más importante** |
| [01_inventario.md](01_inventario.md) | Caso RetailPlus resuelto con la plantilla | 10 min |
| [02_fraude.md](02_fraude.md) | Caso FinBank (híbrido, streaming manda) | 10 min |
| [03_hospital.md](03_hospital.md) | Caso HospitalCare (privacidad, 4 centros) | 10 min |
| [04_tus_proyectos.md](04_tus_proyectos.md) | El pipeline de ventas de clase (job CLI, gate, exit codes, cron, API) y tu Airbnb | 10 min, **el examen se centra en lo de clase** |

## Cómo estudiarlo

1. Lee la chuleta y **dibuja de memoria** la plantilla del pipeline en papel. Repite hasta que salgan las 12 cajas sin mirar.
2. Para cada caso: lee solo el enunciado, dibuja tú los dos diagramas en 15 minutos y compara con el archivo.
3. El día antes: solo la checklist de la chuleta y la tabla "qué sobra".

## En el examen, en este orden

1. Subraya en el enunciado las **fuentes** y la lista "Debe incluir" de la pregunta 6: es tu checklist.
2. Decide qué va en **streaming** (lo que necesita reaccionar en minutos) y qué en **batch**.
3. Dibuja el **pipeline** con la plantilla de 8 bloques: en cada caja, título y qué hace; en cada flecha, qué dato pasa. Flechas discontinuas para orquestador, monitorización y cuarentena. Es el centro del examen: dedícale la mayor parte del tiempo.
4. Debajo, la tabla de componentes y un párrafo por flujo (datos, negocio, control).
5. Al final, el modelo de datos: hechos, dimensiones, `PREDICCION` y `ALERTA`. De cuatro a seis tablas.

Las soluciones modelo completas del profesor (notebooks y diagramas extensos) no se copian aquí a propósito: son de nivel producción. Cada archivo de caso dice qué partes de ellas sobran para el examen.
