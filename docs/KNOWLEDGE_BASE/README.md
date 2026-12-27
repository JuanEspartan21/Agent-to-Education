# Biblioteca de conocimiento — JARVIS

Esta carpeta contiene el catálogo y la organización lógica de las fuentes educativas del proyecto.

## Archivos

- [SOURCE_CATALOG.md](SOURCE_CATALOG.md): inventario de los siete PDF identificados, clasificación preliminar, metadatos Git y tareas de verificación.

## Ubicación actual de los documentos

Los siete PDF están temporalmente en `docs/`.

### Normativa
- `docs/Ley_115_de_1994.pdf`
- `docs/Ley_181_de_1995.pdf`
- `docs/Ley_934_de_2004.pdf`

### Referentes y orientaciones pendientes de verificación
- `docs/articles-339975_recurso_15.pdf`
- `docs/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf`
- `docs/articles-411706_recurso_3.pdf`
- `docs/articles-379705_recurso_10.pdf` — último archivo agregado; identidad documental pendiente de confirmar.

## Referencia territorial SED Bogotá

El catálogo del Centro de Documentación SED registra la obra *Orientaciones para el área de Educación Física, Recreación y Deporte: currículo para la excelencia académica y la formación integral* (Secretaría de Educación del Distrito y Universidad de los Andes, 2014, 57 páginas, ISBN 9789588878218). Aún no se ha confirmado que el último PDF agregado corresponda a esa obra.

## Próxima reorganización física

Después de inspeccionar los binarios y confirmar su identidad, se propone:

```text
docs/
  KNOWLEDGE_BASE/
    README.md
    SOURCE_CATALOG.md
    sources/
      legal/
      curricular/
      pedagogical/
      territorial/
```

No se han movido los PDF. Los SHA de GitHub no son hashes SHA-256 de los archivos.
