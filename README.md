# CLAB - TA-PFC-E2

Esqueleto de organización de la entrega 2. No contiene una prueba de concepto ejecutable ni una entrega académica terminada.

## Estructura

- src/servicio-laboratorios/: espacio para código y Dockerfile de Laboratorios.
- src/servicio-reservas/: espacio para código y Dockerfile de Reservas.
- gateway/: espacio para el API Gateway.
- api/openapi.yaml: documento OpenAPI inicial sin endpoints.
- docs/main.tex: documento acumulativo.
- docs/secciones/: secciones de E1 y E2.
- docs/referencias.bib: bibliografía.
- docs/adr/: estructura de ADR-003, ADR-004 y ADR-005.
- docs/diagramas/: diagramas editables.
- docs/figuras/: figuras del documento.
- evidencias/fotografias/ y evidencias/capturas/: evidencias reales.
- docker-compose.yml: estructura inicial sin servicios.
- .env.example: archivo vacío, sin credenciales.
- BITACORA.md: registro todavía sin sesiones.

Los directorios de Laboratorios y Reservas reservan los nombres de la base local de CLAB; la descomposición final se confirma con E1 y FORM-TL-02.

## Estado

Faltan la E1 final de CLAB, los datos del equipo, la confirmación de FORM-TL-02, las decisiones de arquitectura, código, Dockerfiles, contrato completo, evidencias, fuentes y declaraciones personales de IA. Las secciones del documento y los ADR solo tienen encabezados.

La guía pide continuar en el mismo repositorio público de E1. El uso de este repositorio debe confirmarse antes de la entrega.

## Compilación del documento

Desde docs/, con pdfLaTeX y Biber:

```powershell
pdflatex -interaction=nonstopmode -halt-on-error main.tex
biber main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Dependencias LaTeX: fontenc, inputenc, babel (español), geometry, graphicx, tabularx, longtable, array, csquotes, biblatex con estilo IEEE e hyperref. Fuente: Cabin Condensed si cabin.sty está instalado; en caso contrario, sans serif disponible.

Compilar esta estructura no acredita el mínimo de páginas ni el contenido requerido. La bibliografía todavía está vacía.

## Ejecución

Compose todavía no define servicios; docker compose up no levanta la prueba. Las instrucciones de ejecución, variables, obtención del token y llamadas se incorporan junto con la implementación verificada.

## Presentación

El video de 5 a 7 minutos y su enlace todavía no están disponibles. El PDF del SGA de una página se prepara cuando estén confirmados los integrantes y el repositorio.


## Repositorios

Repositorio acumulativo del PFC:
https://github.com/Danxxx777/clab-pfc-7a

Repositorio adicional de E2:
https://github.com/Danxxx777/TA-PFC-E2-PFC-Entrega-2

El repositorio acumulativo conserva E1 y añade E2, conforme a la guía.
El repositorio adicional contiene la preparación separada de E2 y no sustituye
la entrega acumulativa. Las secciones nuevas y los ADR se mantienen iguales;
la matriz de trazabilidad es preliminar y sus endpoints/eventos siguen sin definir.
