La pregunta es si la red social de un hogar ayuda a predecir su decisión, además de sus propias características. El caso es la adopción del microcrédito de Bharatha Swamukti Samsthe (BSS) en 43 aldeas de Karnataka, India, con los datos de Banerjee, Chandrasekhar, Duflo y Jackson (2013). Se comparan dos familias de modelos:

- Modelos de elección discreta: logit y modelos de clases latentes (LCCM), estimados en R en un archivo `lccm_pertenencia_Q.Rmd`.
- Redes neuronales sobre el grafo: el Skip-GNN, una red densa sin grafo y un GNN genérico en el archivo `skip_gnn_india.ipynb`.

## Contenido

| Archivo | Qué es |
|---|---|
| `skip_gnn_india.ipynb` | Notebook con logit, red densa (MLP), Skip-GNN y GNN genérico, partición 70/15/15 por aldea, búsqueda de hiperparámetros, evaluación y diagnósticos |
| `lccm_pertenencia_Q.Rmd` | Logit M1, M2 y M3 y modelos de clases latentes (LCCM-Z, M1, M2 y Q) con selección del número de clases |
| `resultados/` | Tablas en CSV que escriben el notebook y el Rmd (del Rmd también en LaTeX) |
| `figuras/` | Gráficas del notebook |

El notebook no importa código de otros archivos: arma la base, el grafo y los modelos dentro de él.

## Datos

Los datos no están en el repositorio. Se descargan de Harvard Dataverse:

> Banerjee, A., Chandrasekhar, A. G., Duflo, E. y Jackson, M. O. (2013). *The Diffusion of Microfinance*. Harvard Dataverse. https://doi.org/10.7910/DVN/U3BIHX
o
> 
https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/U3BIHX
> 
Después de descomprimir, el código usa estos archivos dentro de `datav4.0`:

- `Data/2. Demographics and Outcomes/household_characteristics.dta` (censo de hogares)
- `Matlab Replication/India Networks/MF{v}.csv` (adopción por hogar, una por aldea)
- `Data/1. Network Data/Adjacency Matrices/adj_allVillageRelationships_HH_vilno_{v}.csv` (red de cada aldea)
- `Stata Replication/data/cross_sectional.dta` (lista de las 43 aldeas con BSS)

Por defecto el código busca los datos en `../Harvard_database/datav4.0`, es decir, en una carpeta vecina del repositorio:

```
carpeta/
├── Harvard_database/datav4.0/
└── este-repositorio/
```

Si están en otro lugar, hay que cambiar `RUTA_DATOS` en la celda de configuración del notebook y en el chunk `paquetes` del Rmd. En el notebook también sirve definir la variable de entorno `RUTA_DATOS`.

## Cómo correrlo

**Notebook.** Python 3.10 o superior con `numpy`, `pandas`, `scipy`, `statsmodels`, `scikit-learn`, `torch` y `matplotlib`:

```
pip install numpy pandas scipy statsmodels scikit-learn torch matplotlib jupyter
jupyter notebook skip_gnn_india.ipynb
```

Corre en CPU y tarda unos 25 minutos, casi todo en la búsqueda de hiperparámetros. Para una prueba rápida, baje `N_PRUEBAS` (40 por defecto) en la celda de configuración. La semilla está fija (`SEMILLA = 2026`).

**Rmd.** R 4.1 o superior con `apollo`, `haven`, `igraph`, `matrixStats`, `knitr` y `rmarkdown`:

```r
install.packages(c("apollo", "haven", "igraph", "matrixStats", "knitr", "rmarkdown"))
rmarkdown::render("lccm_pertenencia_Q.Rmd")
```

Con `salidas_lccm/` en su lugar compila en un par de minutos. Sin esa carpeta reestima todo y tarda un par de horas, sobre todo por LCCM-M1 y LCCM-M2 con 3 y 4 clases.

## Resultados principales

Muestra: 8,441 hogares que no son líderes, con 17.5 % de adopción. La log-verosimilitud (LL) por hogar se mide fuera de muestra; entre más cerca de cero, mejor.

Logit, con validación cruzada por aldea:

| Modelo | LL | Parámetros | LL por hogar fuera de muestra | AUC |
|---|---|---|---|---|
| M1: socioeconómicas | −3768.6 | 16 | −0.4558 | 0.608 |
| M2: M1 + variables de red | −3737.6 | 20 | −0.4531 | 0.620 |

La prueba de razón de verosimilitud entre M1 y M2 da 62, frente a un valor crítico de 9.49 (χ² con 4 grados de libertad al 5 %): las variables de red sí aportan, aunque la señal es débil (pseudo-R² de 0.05).

Clases latentes: con 3 o más clases aparecen clases pequeñas con coeficientes que divergen, y la predicción empeora. Con 2 clases, LCCM-Z y LCCM-Q encuentran una segmentación parecida: un tipo de hogar que agrupa entre 34 % y 41 % de la muestra y adopta cerca de 36 %, y otro que adopta entre 4 y 8 %. Ninguno supera a M2 fuera de muestra (LCCM-Q: −0.4539).

Redes neuronales, en las 7 aldeas de prueba:

| Modelo | LL por hogar | AUC |
|---|---|---|
| Skip-GNN | −0.4519 | 0.612 |
| Red densa (MLP) | −0.4533 | 0.619 |
| Logit | −0.4557 | 0.617 |
| GNN genérico | −0.4725 | 0.568 |

