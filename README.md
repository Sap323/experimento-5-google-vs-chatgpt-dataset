# Experimento 5 de CreceRank: ¿estar en el top 10 de Google te mete en ChatGPT? (dataset)

[![Licencia: CC0](https://img.shields.io/badge/licencia-CC0-brightgreen.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

Datos completos del Experimento 5 de CreceRank: 60 preguntas comerciales en español, hechas a ChatGPT y buscadas en
Google España en tres oleadas en días consecutivos (28, 29 y 30 de julio de 2026).

- Artículo: **[crecerank.com/top-10-google-chatgpt-experimento-5](https://crecerank.com/top-10-google-chatgpt-experimento-5/)**
- English version: [crecerank.com/does-being-in-the-top-10-of-google-get-you-into-chatgpt-experiment-5](https://crecerank.com/does-being-in-the-top-10-of-google-get-you-into-chatgpt-experiment-5/)

## Archivos

| Archivo | Filas | Qué tiene |
|---|---:|---|
| `capturas.csv` | 360 | Una fila por corrida: 180 de ChatGPT y 180 SERP de Google. Incluye el texto completo de cada respuesta de ChatGPT, la versión del modelo, si hubo AI Overview y cuántas citas trajo. |
| `chatgpt_citas.csv` | 2.127 | Cada fuente citada por ChatGPT, con su posición en la respuesta. |
| `chatgpt_recomendaciones.csv` | 1.063 | Cada marca recomendada por ChatGPT, con su orden, la forma en que la escribió y la marca normalizada con el diccionario. |
| `google_top100.csv` | 18.058 | Los resultados orgánicos de Google (hasta el top 100) de cada pregunta y oleada: posición, dominio, URL, título, tipo de página y si la cita el AI Overview. |
| `diccionario_marcas.csv` | 345 | Alias → marca canónica → dominio oficial, usado para normalizar las recomendaciones. |
| `preguntas_congeladas.csv` | 60 | El set de preguntas, congelado antes de la primera corrida. sha256 `d2fc002c08f77e6e531140b723a90447aa830e5feddf76cc64e86389d00ee4f9`. |

Todos los archivos se unen por `run_id` y `pair_id`.

## Cómo se midió

- **ChatGPT:** a través de Cloro (`/monitor/chatgpt`), que usa el producto real con búsqueda web; localización España.
- **Google:** DataForSEO, España, idioma español, sin personalización, profundidad 100.
- **Oleadas:** tres, en días consecutivos, ChatGPT y Google el mismo día para que la comparación sea simultánea.
- **Normalización:** URLs sin parámetros de seguimiento; marcas normalizadas con `diccionario_marcas.csv`.

No incluimos el texto de las páginas de Google, que es contenido de terceros: solo URL, título y posición.

## Cómo citar

> CreceRank (2026). *Experimento 5: ¿estar en el top 10 de Google te mete en ChatGPT? 360 capturas, 2.127 citas y
> 1.063 recomendaciones de marca.* https://crecerank.com/top-10-google-chatgpt-experimento-5/

## Licencia

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): úsalo como quieras, sin pedir permiso. Si lo citas,
se agradece el enlace.

---

Otros datos abiertos: [¿La IA nombra a tu marca y además enlaza tu web?](https://github.com/Sap323) ·
[mejores herramientas GEO en español](https://github.com/Sap323/mejores-herramientas-geo-espanol)
