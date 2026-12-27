# Biblioteca de conocimiento — JARVIS

Esta carpeta contiene el catálogo y la organización lógica de las fuentes educativas del proyecto.

## Archivos

- [SOURCE_CATALOG.md](SOURCE_CATALOG.md): inventario de siete PDF, clasificación preliminar, metadatos Git, procedencia y tareas de verificación.

## Ubicación actual de los documentos

Los siete PDF están temporalmente en `docs/`.

### Normativa
- `docs/Ley_115_de_1994.pdf`
- `docs/Ley_181_de_1995.pdf`
- `docs/Ley_934_de_2004.pdf`

### Referentes y orientaciones
- `docs/articles-339975_recurso_15.pdf` — Lineamientos Curriculares de Educación Física (identificación preliminar).
- `docs/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf` — Documento 15 (identificación por nombre de archivo).
- `docs/articles-411706_recurso_3.pdf` — obra SED Bogotá de 2014 sobre currículo para la excelencia académica y formación integral (identificación reportada por el usuario y corroborada bibliográficamente; binario pendiente de cotejo).
- `docs/articles-379705_recurso_10.pdf` — orientación MEN/OEI 2018 para educación inicial de comunidades de grupos étnicos; fuente transversal sobre diversidad cultural e interculturalidad.

## Referencia territorial SED Bogotá

El catálogo del Centro de Documentación SED registra la obra *Orientaciones para el área de Educación Física, Recreación y Deporte: currículo para la excelencia académica y la formación integral*, publicada por la Secretaría de Educación del Distrito y la Universidad de los Andes en 2014, con 57 páginas e ISBN 9789588878218:
- [Registro bibliográfico SED](https://cendoc.educacionbogota.edu.co/cgi-bin/koha/opac-detail.pl?biblionumber=147)
- [PDF en el repositorio SED](https://repositoriosed.educacionbogota.edu.co/bitstream/001/961/1/EDUCACION_FISICA.pdf)

## Próxima reorganización física

Después de cotejar los binarios y calcular SHA-256, se propone:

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

No se han movido los PDF. Los SHA de GitHub son identificadores de blobs Git y no hashes SHA-256 de los archivos.
