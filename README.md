# Análisis de sentimiento de noticias económico-financieras en español

Proyecto de la microcredencial en PLN y LLMs de la Universidad Pablo de Olavide.

## Objetivo

Evaluar qué resultados obtiene un modelo Transformer especializado en sentimiento financiero al clasificar noticias económico-financieras en español, e identificar las dificultades lingüísticas y semánticas que aparecen.

## Metodología

1. **Depuración del corpus.** Eliminación de duplicados exactos y revisión manual de las URL repetidas.
2. **Selección de noticias financieras.** Clasificación temática con [Wowool](https://www.wowool.com) y selección de las noticias con temas inequívocamente financieros.
3. **Análisis de sentimiento.** Clasificación en positivo, neutral y negativo con [`bardsai/finance-sentiment-es-base`](https://huggingface.co/bardsai/finance-sentiment-es-base) (Hugging Face Transformers y PyTorch). Las noticias de más de 512 tokens se dividen en fragmentos y se pondera la puntuación por longitud.
4. **Revisión cualitativa** de los resultados.

## Resultados

| Fase | Artículos |
|---|---|
| Corpus original | 7.095 |
| Tras eliminar duplicados exactos (2.853) | 4.242 |
| Tras la revisión de URL repetidas (32 descartados) | 4.210 |
| Corpus financiero seleccionado | 1.448 |

Distribución del sentimiento en las 1.448 noticias financieras: 583 positivas (40,3 %), 568 neutrales (39,2 %) y 297 negativas (20,5 %).

![Distribución del sentimiento](resultados/distribucion_sentimiento.png)

## Conclusiones principales

- Las noticias con expresiones tanto positivas como negativas se clasifican con frecuencia de forma errónea, por lo que estos resultados no bastan para usarlos en la traducción automática de lenguaje figurativo financiero.
- Una noticia puede ser neutral en su formulación y tener consecuencias negativas que el modelo no infiere del contexto.
- El modelo es sensible a variaciones léxicas mínimas: sustituir *compañía* por *empresa* en una misma frase cambió su clasificación.
- Algunas noticias seleccionadas eran de política económica y no estrictamente financieras, un dominio para el que el modelo no está garantizado.

## Limitaciones

No se dispone de etiquetas de referencia, así que no se calcularon métricas como la exactitud o la F1. La evaluación es cualitativa. Un siguiente paso sería anotar manualmente una muestra para medir el rendimiento del modelo.

## Datos

El corpus fue compilado por la profesora de la microcredencial en PLN y LLMs (Universidad Pablo de Olavide) mediante extracción automática de texto de páginas web de Cinco Días, y se facilitó con fines docentes. No se incluye en este repositorio por derechos de autor. Para reproducir el análisis, coloca en la carpeta del cuaderno un archivo con el mismo formato (columnas url, fuente, fecha, idioma, titulo, cuerpo, fichero).

## Uso

```bash
pip install -r requirements.txt
jupyter notebook proyecto_sentimiento_financiero.ipynb
```

## Herramientas

Python, pandas, Hugging Face Transformers, PyTorch, Wowool, matplotlib.
