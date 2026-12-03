# Los ojos de la NASA sobre los hábitats de mosquitos

*Nota: Esta traducción fue generada automáticamente y puede contener errores o imprecisiones. Consulta la [versión original en inglés](https://geo-di-lab.github.io/emerge-lessons/docs/ch5/lesson1.html).*

En los capítulos anteriores, mapeamos las observaciones de mosquitos de GLOBE y analizamos los datos satelitales una capa a la vez. En este capítulo, los combinamos para construir un **modelo**: un conjunto de reglas, aprendidas a partir de datos, que estima qué tan probable es que un lugar tenga larvas de mosquito.

Al final del capítulo, habrás:
1. Limpiado las observaciones de GLOBE Mosquito Habitat Mapper para que estén listas para el modelado
2. Emparejado cada observación con datos de observación de la Tierra de la NASA de las semanas anteriores
3. Explorado qué condiciones son diferentes en los sitios con larvas y sin larvas
4. Entrenado y evaluado un modelo de forma justa
5. Usado el modelo para hacer un mapa del hábitat de mosquitos en toda Florida

## ¿Qué necesitan las larvas de mosquito?

Los mosquitos ponen sus huevos en agua quieta o cerca de ella. De los huevos nacen las larvas, que viven en el agua durante una o dos semanas antes de convertirse en adultos. Por eso, un buen hábitat de mosquitos necesita agua que dure lo suficiente y condiciones que ayuden a las larvas a crecer.

Los satélites no pueden ver las larvas de mosquito. Pero sí pueden medir las condiciones que las larvas necesitan. Así se relaciona cada condición con los datos de la NASA:

| Condición | Por qué es importante | Qué medimos | Datos de la NASA |
|---|---|---|---|
| Lluvia reciente | La lluvia llena recipientes, charcos y zanjas | Lluvia total durante los 7 y 30 días antes de una visita | GPM IMERG |
| Suelo húmedo | El agua se drena lentamente de un suelo húmedo, así que los charcos duran más | Humedad del suelo promedio durante los 7 días anteriores | SMAP |
| Calor | Las larvas crecen más rápido en agua cálida, y los lugares muy calurosos y soleados se secan rápido | Temperatura de la superficie terrestre de día y de noche durante los 16 días anteriores | MODIS (satélite Terra) |
| Aire húmedo | Los mosquitos adultos se deshidratan y mueren antes en aire seco | Punto de rocío promedio durante los 7 días anteriores (un punto de rocío más alto significa aire más húmedo) | MERRA-2 |
| Plantas cercanas | Las hojas dan sombra, mantienen fresca el agua y dejan caer alimento en ella | Vegetación (NDVI) y agua (NDWI) en un radio de 100 m, durante los 30 días anteriores | HLS (Landsat y Sentinel-2) |
| Terreno bajo | El agua se acumula en lugares más bajos que sus alrededores | Elevación, y elevación comparada con el área en un radio de 1 km | NASADEM |
| Personas cercanas | Muchos mosquitos que pican a las personas se reproducen en recipientes alrededor de las casas | Luces nocturnas en un radio de 500 m, durante el año anterior | VIIRS |

También usamos un dato que aporta la persona voluntaria: **el tipo de agua**. Una cubeta en un patio y un estanque en un parque son hábitats muy diferentes. En los datos de GLOBE, las larvas se encuentran mucho más a menudo en recipientes que en estanques y lagos.

```{note}
MERRA-2 es un *reanálisis* de la NASA: un modelo informático que combina muchas mediciones de satélites y estaciones meteorológicas para crear un mapa completo del clima cada hora. Lo usamos aquí porque se actualiza cada mes, mientras que Daymet (que usamos en el Capítulo 4) solo se actualiza una vez al año.
```

## Mira hacia atrás en el tiempo, mira alrededor del punto

Dos ideas del [Capítulo 4, Lección 2](../ch4/lesson2.ipynb) son la base de este capítulo:

- **Mira hacia atrás en el tiempo.** Las larvas que se encuentran hoy vienen de huevos puestos hace una o dos semanas, en agua de lluvia que cayó antes de eso. Por eso siempre usamos datos de los días y semanas *anteriores* a una visita de GLOBE, nunca posteriores.
- **Mira alrededor del punto.** El GPS de un teléfono puede tener un error de decenas de metros, y un píxel satelital puede ser más grande que un patio. Por eso, para algunas variables, calculamos el promedio en un área pequeña alrededor de cada observación.

Las distintas variables también necesitan distintas cantidades de tiempo y espacio. La lluvia de una sola tormenta puede llenar una cubeta, así que revisamos tanto la semana pasada como el mes pasado. La elevación no cambia, así que solo la necesitamos una vez.

## ¿Por qué entrenar con datos del sureste de EE. UU.?

EMERGE se enfoca en Florida, y nuestro mapa final es de Florida. Entonces, ¿por qué no usar solo observaciones de Florida para construir el modelo?

Porque un modelo solo puede aprender de los ejemplos que ve. Florida tiene menos de 250 visitas a sitios de GLOBE con un conteo de larvas. Eso no es suficiente para aprender patrones confiables: unas pocas observaciones inusuales podrían cambiar todo el modelo.

Por eso también usaremos observaciones de estados cercanos con un clima cálido y húmedo similar: la parte de Estados Unidos **al sur de los 36° N de latitud y al este de los 100° O de longitud**. Esta área incluye Florida, Georgia, Alabama, Misisipi, Luisiana, Carolina del Sur y gran parte de Texas, Oklahoma, Arkansas, Tennessee y Carolina del Norte. Nos da más de 1,200 visitas a sitios de casi 300 personas voluntarias.

Luego, para asegurarnos de que el modelo realmente funcione en Florida, lo evaluaremos con observaciones de Florida que nunca vio durante el entrenamiento.

## ¿Qué significa "exacto"?

Es tentador juzgar un modelo por un solo número, como "90% de exactitud". Pero un solo número puede ser engañoso:

- **Depende de con qué lo compares.** Si solo el 10% de los sitios tuviera larvas, un "modelo" que siempre adivine "sin larvas" tendría un 90% de exactitud, y sería completamente inútil. Siempre compararemos nuestro modelo con un **modelo de referencia (línea base)** sencillo.
- **Depende de cómo lo evalúes.** Un modelo evaluado con observaciones muy cercanas (en lugar y tiempo) a las que usó para aprender parecerá mejor de lo que realmente es. Las observaciones cercanas son parecidas, así que la prueba es demasiado fácil. Lo evaluaremos con lugares y años que el modelo no ha visto.

Los datos de las personas voluntarias también tienen limitaciones. Las personas voluntarias buscan mosquitos cerca de casas, escuelas y parques, no en todas partes. Algunas podrían no ver larvas que sí están ahí. Un modelo entrenado con estos datos aprende sobre los lugares donde la gente buscó.

Así que nuestra meta no es la puntuación más alta posible. Nuestra meta es una puntuación en la que podamos **confiar**, y un modelo que podamos **explicar**.

## Lecciones de este capítulo

1. **Los ojos de la NASA sobre los hábitats de mosquitos** (esta lección)
2. **Preparación de los datos de GLOBE para el modelado:** elegir una región, eliminar errores y duplicados, y apartar datos para la evaluación
3. **Construcción de la tabla de variables ambientales:** emparejar datos de la NASA con cada observación de GLOBE en Google Earth Engine
4. **Exploración de relaciones:** ¿qué condiciones son diferentes entre los sitios con larvas y sin larvas?
5. **Un modelo de hábitat interpretable:** regresión logística y un bosque aleatorio, evaluados de forma justa
6. **Mapeo y validación de las predicciones:** evaluar con datos de Florida y de 2025 a 2026, y hacer un mapa de Florida

```{tip}
Este capítulo se enfoca en modelos cuidadosos y explicables. Para aprender métodos más avanzados de aprendizaje automático para hábitats de mosquitos, como los modelos de distribución de especies y la IA explicable, consulta el [libro de texto EMERGE GeoAI](https://geo-di-lab.github.io/emerge-geoai-es/).
```
