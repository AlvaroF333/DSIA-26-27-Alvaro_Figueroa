# Preparación del examen: diagramas

Material corto para llegar al examen con una plantilla fija. Se lee en GitHub (los diagramas Mermaid se ven dibujados).

| Archivo | Para qué | Tiempo |
| --- | --- | --- |
| [00_chuleta.md](00_chuleta.md) | Plantilla de pipeline con los 12 elementos obligatorios, plantilla de modelo de datos y frases que dan puntos | 20 min, **lo más importante** |
| [01_inventario.md](01_inventario.md) | Caso RetailPlus resuelto con la plantilla | 10 min |
| [02_fraude.md](02_fraude.md) | Caso FinBank (híbrido, streaming manda) | 10 min |
| [03_hospital.md](03_hospital.md) | Caso HospitalCare (privacidad, 4 centros) | 10 min |
| [04_tus_proyectos.md](04_tus_proyectos.md) | Tus proyectos I (ventas) y II/III (Airbnb) con la misma plantilla | 10 min |

## Cómo estudiarlo

1. Lee la chuleta y **dibuja de memoria** la plantilla del pipeline en papel. Repite hasta que salgan las 12 cajas sin mirar.
2. Para cada caso: lee solo el enunciado, dibuja tú los dos diagramas en 15 minutos y compara con el archivo.
3. El día antes: solo la checklist de la chuleta y la tabla "qué sobra".

## En el examen, en este orden

1. Subraya en el enunciado las **fuentes** y la lista "Debe incluir" de la pregunta 6: es tu checklist.
2. Decide qué va en **streaming** (lo que necesita reaccionar en minutos) y qué en **batch**.
3. Dibuja el modelo de datos: hechos, dimensiones, `PREDICCION` y `ALERTA`. Cinco o seis tablas.
4. Dibuja el pipeline con la plantilla. Flechas discontinuas para orquestador, monitorización y cuarentena.
5. Debajo, la tabla de componentes (qué hace, batch o streaming, rol). Sin ella el diagrama vale menos.

Las soluciones modelo completas del profesor (notebooks y diagramas extensos) no se copian aquí a propósito: son de nivel producción. Cada archivo de caso dice qué partes de ellas sobran para el examen.
