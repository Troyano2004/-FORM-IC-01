# FORM-IC-01: Investigación individual sobre arquitecturas distribuidas en la industria

**Asignatura:** Aplicaciones Distribuidas, 7.º nivel, paralelo B (UTEQ)
**Docente:** Guerrero Ulloa Gleiston Cicerón
**Estudiante:** Bueno Troya Erwin Daniel
**Semana:** 5 (23 al 29 de noviembre de 2026)

**Caso analizado:** Mercado Libre, arquitectura de microservicios sobre su plataforma interna Fury.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `main.tex` | Documento principal: carátula, análisis de 1 página, referencias y anexos de evidencias |
| `referencias.bib` | Referencias en formato biblatex (estilo IEEE) |
| `main.pdf` | PDF compilado del análisis |
| `capturas/` | Capturas de la fuente principal con mis anotaciones |
| `entrega-sga/entrega-sga.tex` y `.pdf` | Hoja de una página que se sube al SGA con mis datos y la URL del repositorio |

## Cómo compilar

**Compilador:** `pdflatex`, con `biber` como motor de bibliografía.
**Archivo principal:** `main.tex`

Comandos, en este orden:

```bash
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

La hoja del SGA no usa bibliografía y se compila con un solo comando:

```bash
cd entrega-sga
pdflatex entrega-sga.tex
```

## Dependencias

Funciona con TeX Live 2022 o posterior, o con MiKTeX. Necesita estos paquetes:

- `biblatex`, `biblatex-ieee` y el programa `biber`
- `babel` con `babel-spanish`
- `csquotes`, `geometry`, `hyperref`, `graphicx`, `xcolor`, `lmodern`

En Debian o Ubuntu se instalan así:

```bash
sudo apt install texlive-latex-extra texlive-bibtex-extra texlive-lang-spanish biber
```

## Verificación de referencias

Abrí los DOI de las dos referencias académicas y los comparé con Crossref. Coinciden en autores, año, título, revista, volumen y páginas:

- Velepucha y Flores (2023), *IEEE Access*, vol. 11, pp. 88339–88358. DOI: [10.1109/ACCESS.2023.3305687](https://doi.org/10.1109/ACCESS.2023.3305687)
- Waseem et al. (2021), *Journal of Systems and Software*, vol. 182, art. 111061. DOI: [10.1016/j.jss.2021.111061](https://doi.org/10.1016/j.jss.2021.111061)
