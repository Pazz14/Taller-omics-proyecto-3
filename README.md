Reproducción filogenómica de la familia GRAS en angiospermas

Proyecto del Taller de Ómicas, Universidad de Talca (Ingeniería Civil en Bioinformática). Autora: Paz Echeverría · Diciembre 2026

Reproduce la validación filogenética del artículo:

Cenci, A., & Rouard, M. (2017). Evolutionary analyses of GRAS transcription factors in angiosperms. Frontiers in Plant Science, 8, 273. https://doi.org/10.3389/fpls.2017.00273

A partir de las 397 proteínas GRAS de ocho angiospermas, se alinean, se recortan, se infiere un árbol de máxima verosimilitud y se comprueba si los grupos del artículo (29 ortogrupos más OG-NSP2-Amb, y 17 subfamilias) aparecen como clados.

#Estructura del repositorio 
data/        Secuencias originales (DataSheet1.FASTA, material suplementario del artículo)
alignment/   Alineamiento de MAFFT y alineamiento recortado con Gblocks (132 sitios)
tree/        Árbol de IQ-TREE (.treefile, .contree), reporte (.iqtree) y log (.log)
scripts/     analizar_arbol.py (soportes y monofilia) y script de R (figura)
results/     TablaS1_monofilia_soportes.tsv
figures/     Figura 1: cladograma circular (PNG, PDF y SVG)
