# Sistema de recomendación de películas

Autor: Cesar X. Diaz

## ¿Qué hace?

El notebook [`recomendador_peliculas.ipynb`](./recomendador_peliculas.ipynb) construye tres recomendadores con "The Movies Dataset" (45,466 películas):

| Sección | Recomendador | Cómo funciona |
|---|---|---|
| A | Simple | Ordena las películas con la media ponderada de IMDB, que combina la calificación con el número de votos. Es el mismo para todos. |
| B | Basado en contenido (sinopsis) | Convierte las sinopsis a números con TF-IDF y busca las más parecidas con la similitud del coseno. |
| C | Mejorado (metadatos) | Arma una "sopa" de palabras con palabras clave y géneros (y reparto y director si está `credits.csv`) y compara con `CountVectorizer` y similitud del coseno. |

La similitud se calcula solo para la película consultada, no para todas contra todas: la matriz completa de 45,466 × 45,466 ocuparía unos 16 GB de memoria.

El notebook ya está guardado con sus resultados, así que se puede leer directo en GitHub.

## Instalación y ejecución

Se necesita Python 3.10 o más reciente.

```bash
git clone https://github.com/cdiaznomina-bot/sistema_recomendaciones.git
cd sistema_recomendaciones

# Crear y activar el entorno virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Mac / Linux

# Instalar las dependencias
pip install -r requirements.txt

# Abrir el notebook
jupyter lab
```

Abre `recomendador_peliculas.ipynb` y ejecuta las celdas en orden. También se puede correr completo desde la terminal:

```bash
jupyter nbconvert --to notebook --execute --inplace recomendador_peliculas.ipynb
```

### Sobre `credits.csv`

El reparto y el director vienen en el archivo `credits.csv` de [The Movies Dataset](https://www.kaggle.com/datasets/rounakbanik/the-movies-dataset) en Kaggle. **No está en este repositorio** porque pesa cerca de 190 MB y para descargarlo se necesita una cuenta de Kaggle.

- **Con el archivo** (así se corrió el notebook que está aquí): descárgalo de Kaggle y guárdalo como `data/credits.csv`. La sección C usa director (que cuenta doble), 3 actores principales, géneros y 3 palabras clave. El archivo está en `.gitignore` para que no se suba.
- **Sin el archivo**, el notebook también corre: la sección C usa solo palabras clave y géneros, y las recomendaciones salen distintas a las de abajo.

## Ejemplos de recomendaciones

### A. Top 5 por media ponderada

`C` (promedio general) = 5.62 y `m` (mínimo de votos, percentil 90) = 160. Pasan el filtro 4,555 películas.

| # | Película | Año | Votos | Promedio | Media ponderada |
|---|---|---|---|---|---|
| 1 | The Shawshank Redemption | 1994 | 8,358 | 8.5 | 8.45 |
| 2 | The Godfather | 1972 | 6,024 | 8.5 | 8.43 |
| 3 | Dilwale Dulhania Le Jayenge | 1995 | 661 | 9.1 | 8.42 |
| 4 | The Dark Knight | 2008 | 12,269 | 8.3 | 8.27 |
| 5 | Fight Club | 1999 | 9,678 | 8.3 | 8.26 |

### B y C. Recomendaciones para "The Dark Knight Rises"

| # | B. Sinopsis (TF-IDF) | C. Metadatos (director, reparto, géneros y palabras clave) |
|---|---|---|
| 1 | The Dark Knight | The Dark Knight |
| 2 | Batman Forever | Batman Begins |
| 3 | Batman Returns | The Prestige |
| 4 | Batman: Under the Red Hood | Following |
| 5 | Batman | Dunkirk |
| 6 | Batman Unmasked: The Psychology of the Dark Knight | Interstellar |
| 7 | Batman Beyond: Return of the Joker | Insomnia |
| 8 | Batman: Year One | Inception |
| 9 | Batman: The Dark Knight Returns, Part 1 | Doodlebug |
| 10 | Batman: Mask of the Phantasm | Shiner |

### B y C. Recomendaciones para "The Godfather"

- **B. Sinopsis:** The Godfather: Part II, The Godfather Trilogy: 1972-1990, The Godfather: Part III, Blood Ties, Household Saints…
- **C. Metadatos:** The Godfather: Part III, The Rain People, The Godfather: Part II, Tucker: The Man and His Dream, Apocalypse Now…

## Conclusiones

- La media ponderada evita que una película con 2 votos de 10 le gane a una con miles de votos.
- La sinopsis encuentra bien las secuelas y los personajes (Batman), pero no sabe nada de género, director ni actores.
- Los metadatos recomiendan por quién hizo la película: para *The Dark Knight Rises* sale la trilogía completa y el resto del cine de Christopher Nolan; para *The Godfather*, sus secuelas y otras películas de Coppola. A cambio, el director pesa tanto que se pierden películas parecidas de otros directores.
- Los recomendadores por contenido encierran al usuario en una burbuja y tienen problemas con películas nuevas (arranque en frío). El siguiente paso sería agregar filtrado colaborativo.

## Otros archivos del repositorio

El repositorio original de la lección incluye además los notebooks `01_fundamentos.ipynb`, `02_content_based.ipynb` y `03_nlp_tecnicas.ipynb`, el módulo `utils.py` y la carpeta `output/` con sus gráficas. Se dejaron sin cambios.

## Licencia

MIT
