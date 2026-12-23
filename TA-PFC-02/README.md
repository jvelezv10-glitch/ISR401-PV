# TA-PFC-02 · NEXORA

Entrega 2 del Proyecto Fin de Curso (PFC) de Ingeniería de Requerimientos (ISR-401), paralelo B: elicitación con evidencias, análisis, priorización y casos de uso.

## Contenido actual

| Archivo / carpeta | Descripción |
|---|---|
| `main.tex` | Documento principal de la entrega 2 (secciones A a G) |
| `referencias.bib` | Referencias bibliográficas en formato BibTeX, estilo IEEE (`ieeetr`) |
| `evidencias/` | Notas anonimizadas de las diez entrevistas (`Nexora-01` y `Nexora-04` a `Nexora-12`, un archivo `.md` por entrevista), resultados de la encuesta a usuarios (`2026-12-21_encuesta_resumen.md` y `2026-12-22_encuesta_respuestas.csv`, 30 respuestas anónimas) y `MANIFIESTO.md` con las huellas SHA-256 de los audios y consentimientos privados |
| `figuras/` | Imagen exportada del diagrama general de casos de uso (`diagrama-casos-uso.png`) |
| `modelos/` | Fuente editable del diagrama general de casos de uso (`diagrama-casos-uso.drawio`) |

## Cómo compilar `main.tex`

| Elemento | Valor |
|---|---|
| Compilador | `pdflatex` + `bibtex` (TeX Live 2024 o posterior, o MiKTeX) |
| Archivo principal | `TA-PFC-02/main.tex` |
| Bibliografía | `TA-PFC-02/referencias.bib`, estilo `ieeetr` (IEEE) |
| Paquetes | `inputenc`, `fontenc`, `babel` (spanish), `mathptmx`, `geometry`, `array`, `tabularx`, `longtable`, `booktabs`, `xcolor`, `colortbl`, `enumitem`, `float`, `fancyhdr`, `caption`, `graphicx`, `tikz`, `hyperref`; todos vienen en TeX Live completo y en Overleaf |

Desde la carpeta del repositorio clonado:

```bash
cd TA-PFC-02
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

Mientras el documento no tenga citas, `bibtex main` avisa que no encontró citas; el PDF se genera igual con `pdflatex`.

En Overleaf: subir `main.tex`, `referencias.bib` y la carpeta `figuras/`, elegir *Compiler* = **pdfLaTeX** y *Main document* = **main.tex**, y pulsar **Recompilar**.
