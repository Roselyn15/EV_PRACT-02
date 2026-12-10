# EV-PRAC-02 - SUM

Evaluación parcial de las unidades I y II - Ingeniería de Requerimientos (ISR-401), UTEQ.

Autora: Roselyn Andreina Sánchez Centeno - 4to B

## Contenido

- main.tex: transcripción fiel de las hojas escritas en clase (archivo principal).
- main.pdf: PDF compilado a partir de main.tex.
- evidencias/: fotografías de las hojas originales (hoja-01.jpg a hoja-05.jpg).

## Requisitos

- Distribución de LaTeX con el compilador pdflatex (MiKTeX en Windows o TeX Live en Linux/Mac).
- Paquetes usados: inputenc, fontenc, geometry, longtable, array, ulem, hyperref.
- No se necesita bibliografía ni otras herramientas (sin BibTeX ni Biber).

## Compilación

Desde la carpeta EV-PRAC-02, ejecutar dos veces el mismo comando:

    pdflatex main.tex
    pdflatex main.tex

La segunda pasada es necesaria para que hyperref actualice los marcadores del PDF (archivo main.out). El resultado es main.pdf (4 páginas). Los avisos Underfull hbox son solo de espaciado en las tablas y no afectan el resultado.

Los archivos auxiliares (.aux, .log, .out) se generan al compilar. No deben subirse al repositorio.

## Autoría

El contenido de main.tex es la transcripción exacta de lo escrito a mano en clase, sin agregar, completar ni corregir nada. Al final de main.tex está la declaración de uso de inteligencia artificial.
