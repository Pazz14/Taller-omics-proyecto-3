# Reproducción filogenómica de la familia GRAS en angiospermas

Proyecto 3 Taller Omics Universidad de Talca (Ingeniería Civil en Bioinformática).
Paz Echeverría · Diciembre 2026

Reproduce la validación filogenética del artículo:

> Cenci, A., & Rouard, M. (2017). Evolutionary analyses of GRAS transcription factors in angiosperms. *Frontiers in Plant Science, 8*, 273. https://doi.org/10.3389/fpls.2017.00273

A partir de las 397 proteínas GRAS de ocho angiospermas, se alinean, se recortan, se infiere un árbol de máxima verosimilitud y se comprueba si los grupos del artículo (29 ortogrupos más OG-NSP2-Amb, y 17 subfamilias) aparecen como clados.

## Estructura del repositorio

```
data/        Secuencias originales (DataSheet1.FASTA, material suplementario del artículo)
alignment/   Alineamiento de MAFFT y alineamiento recortado con Gblocks (132 sitios)
tree/        Árbol de IQ-TREE (.treefile, .contree), reporte (.iqtree) y log (.log)
scripts/     analizar_arbol.py (soportes y monofilia) y script de R (figura)
results/     TablaS1_monofilia_soportes.tsv
figures/     Figura 1: cladograma circular (PNG, PDF y SVG)
```

## Requisitos

- MAFFT v7.505
- Gblocks [indicar versión]
- IQ-TREE [indicar versión de la corrida reportada]
- Python 3 (sin librerías adicionales)
- R con los paquetes `ape`, `ggtree`, `ggplot2`, `dplyr` y `stringr`

## Pasos para reproducir

**1. Alineamiento múltiple** (parámetros por defecto, estrategia FFT-NS-2)

```bash
mafft data/DataSheet1.FASTA > alignment/secuencias_alineadas.faa
```

**2. Recorte de regiones poco conservadas**

```bash
Gblocks alignment/secuencias_alineadas.faa -t=p -b1=199 -b2=199 -b3=8 -b4=5 -b5=h -e=-gb2
```

Resultado: 132 sitios (el artículo retuvo 151).

**3. Árbol de máxima verosimilitud** (modelo LG+G4, 1000 SH-aLRT y 1000 UFBoot)

```bash
iqtree3 -s alignment/secuencias_alineadas.faa-gb2.fa -m LG+G4 -alrt 1000 -B 1000 -T AUTO --prefix gras_analysis
```

**4. Soportes y monofilia de cada grupo**

```bash
python3 scripts/analizar_arbol.py tree/gras_analysis.treefile
```

Genera `resumen_soportes.tsv` (es la Tabla S1) y archivos de anotación para iTOL.




