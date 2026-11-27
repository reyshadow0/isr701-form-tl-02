# FORM-TL-02: diseño de la arquitectura de microservicios del PFC

Taller formativo de Aplicaciones Distribuidas (ISR-701) · Universidad Técnica Estatal de Quevedo ·
Séptimo nivel, paralelo B · SPA 2026–2027 · Docente: Gleiston Cicerón Guerrero Ulloa, PhD

Diseñamos el C4 de nivel 3 (componentes) del **Sistema de gestión de pre-sustentaciones**, uno de los cuatro
PFC del equipo. El docente nos pidió escoger uno de ellos; escogimos el de Mario, cuya entrega 1 está en
[reyshadow0/isr701-pfc](https://github.com/reyshadow0/isr701-pfc) (equipo BCCP). De ese repositorio copiamos,
sin cambios, los diagramas C4 de nivel 1 y 2 y los ADR-001 y ADR-002, que son el punto de partida.

## Equipo CLQR

| Integrante | GitHub |
|---|---|
| Castro Coello Mario Sebastián | [@reyshadow0](https://github.com/reyshadow0) |
| Loor Suárez Steffanny del Rocío | [@SteffannyLoorSuarez1](https://github.com/SteffannyLoorSuarez1) |
| Quintero Rico Luis David | [@Kinetro](https://github.com/Kinetro) |
| Rivas Piloso Dayver Yahir | [@drivasp](https://github.com/drivasp) |

## Qué hay en el repositorio

| Ruta | Contenido |
|---|---|
| `docs/diagramas/c4-nivel3-componentes.drawio` | C4 de nivel 3, editable en draw.io |
| `docs/diagramas/c4-nivel3-componentes.pdf` y `.png` | Exportaciones del C4 de nivel 3 |
| `docs/diagramas/c4-nivel1-*` y `c4-nivel2-*` | C4 de nivel 1 y 2 de la entrega 1 del PFC (copiados sin cambios) |
| `docs/adr/` | ADR-001 y ADR-002 de la entrega 1, y los ADR nuevos de este taller |
| `docs/main.tex` | Archivo principal del documento |
| `docs/secciones/` | Una sección del documento por archivo |
| `docs/referencias.bib` | Referencias (BibLaTeX, estilo IEEE) |
| `docs/main.pdf` | Documento compilado, con la tabla de servicios y la tabla de retroalimentación |
| `evidencias/bosquejo/` | Foto del bosquejo hecho a mano, con la fecha visible |

## Cómo compilar el documento

- **Compilador:** `pdflatex`, con `biber` para la bibliografía (`biblatex`, estilo `ieee`).
- **Archivo principal:** `docs/main.tex`.
- **Orden de los comandos**, desde la carpeta `docs`:

```
cd docs
pdflatex main
biber main
pdflatex main
pdflatex main
```

- **Distribución probada:** MiKTeX en Windows 11. Con TeX Live funciona igual.
- **Paquetes que usa:** `fontenc`, `inputenc`, `babel` (español), `lmodern`, `microtype`, `geometry`,
  `graphicx`, `booktabs`, `array`, `tabularx`, `xltabular`, `float`, `pdflscape`, `xcolor`, `csquotes`,
  `biblatex` (con `biber`), `hyperref` y `xurl`. MiKTeX los instala solo la primera vez que compilas.
- El PDF sale en `docs/main.pdf`. Las figuras se toman de `docs/diagramas/` y de `evidencias/bosquejo/`.
