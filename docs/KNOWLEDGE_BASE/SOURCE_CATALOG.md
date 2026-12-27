# Catálogo de fuentes educativas

**Proyecto:** JARVIS / Agent-to-Education  
**Corte de inventario:** 27 de diciembre de 2026  
**Alcance:** archivos visibles en la rama `main` y clasificación preliminar.  
**Limitación:** los PDF se identifican por nombre, metadatos Git y referencias institucionales; no se ha completado la inspección local de portada/contenido ni el cálculo SHA-256 de sus bytes.

## Criterios

- **Norma jurídica:** disposición obligatoria expedida por autoridad competente.
- **Referente curricular:** documento técnico que orienta el currículo.
- **Orientación pedagógica:** documento metodológico o de apoyo; no equivale a una ley.
- **SHA Git:** identificador del blob de GitHub, no es SHA-256 del archivo.
- **Archivo presente** no significa que su contenido, edición o vigencia estén validados.

## Inventario en `main`

| ID | Identificación preliminar | Clasificación | Archivo | Tamaño | Blob SHA Git | Estado |
|---|---|---|---|---:|---|---|
| SRC-001 | Ley 115 de 1994 — Ley General de Educación | Norma jurídica | `docs/Ley_115_de_1994.pdf` | 365,056 B | `bfe7f05d88289ff2425e46557740edcd16f55ec8` | Presente; falta verificar edición, contenido y modificaciones. |
| SRC-002 | Ley 181 de 1995 — Sistema Nacional del Deporte | Norma jurídica | `docs/Ley_181_de_1995.pdf` | 134,184 B | `76697e69e756dd3e167022396af5b8deb3baf75f` | Presente; falta verificar edición, contenido y modificaciones. |
| SRC-003 | Ley 934 de 2004 — Política de Desarrollo Nacional de la Educación Física | Norma jurídica | `docs/Ley_934_de_2004.pdf` | 73,811 B | `1397626a37ecc94148947238e51e8df6e2f904b1` | Presente; falta verificar edición, contenido y modificaciones. |
| SRC-004 | Educación Física, Recreación y Deportes — Serie Lineamientos Curriculares (identificación preliminar por recurso MEN) | Referente curricular | `docs/articles-339975_recurso_15.pdf` | 6,319,125 B | `5d6d85c35fc99b1388303c764134450035a1c6ed` | Presente; confirmar portada, título exacto, año y edición. |
| SRC-005 | Orientaciones Pedagógicas para la Educación Física, Recreación y Deporte — Documento No. 15 (identificación por nombre de archivo) | Orientación pedagógica | `docs/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf` | 989,653 B | `5c6fac808b099d620e448079de1168edc8be61fa` | Presente; confirmar portada, créditos, fecha y edición. |
| SRC-006 | Orientaciones curriculares para la educación física, recreación y deportes en educación básica y media (identificación preliminar por recurso MEN) | Referente / orientación curricular | `docs/articles-411706_recurso_3.pdf` | 22,316,933 B | `4af9dfdf4974c1159d4fcb44285718874c2a0670` | Presente; confirmar portada, créditos, fecha y edición. |
| SRC-007 | Documento aún no identificado; posible fuente territorial o complemento del corpus | Pendiente de clasificación | `docs/articles-379705_recurso_10.pdf` | 22,506,791 B | `91940f79dd290a2a3d3d22ed3273c6006b9127d8` | Nuevo archivo detectado en commit `90ed122`; PDF recuperado en base64 desde GitHub, pero aún no inspeccionado semánticamente. No asignar a SED Bogotá sin comprobar portada y metadatos. |

## Fuentes institucionales de referencia

- Ley 115 de 1994: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=292).
- Ley 181 de 1995: [Gestor Normativo de Función Pública](https://www1.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3424).
- Ley 934 de 2004: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=15592).
- Lineamientos Curriculares: [MEN — Lineamientos Curriculares](https://www.mineducacion.gov.co/1780/w3-article-339975.html).
- Documento 15: [MEN — PDF oficial](https://www.mineducacion.gov.co/1780/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf).
- Orientaciones Curriculares: [MEN — PDF oficial](https://www.mineducacion.gov.co/1780/articles-411706_recurso_3.pdf).
- Orientaciones SED Bogotá: [Catálogo Centro de Documentación SED](https://cendoc.educacionbogota.edu.co/cgi-bin/koha/opac-detail.pl?biblionumber=147) y [PDF del repositorio SED](https://repositoriosed.educacionbogota.edu.co/bitstream/001/961/1/EDUCACION_FISICA.pdf). El catálogo identifica la obra *Orientaciones para el área de Educación Física, Recreación y Deporte: currículo para la excelencia académica y la formación integral*, publicada en Bogotá por Secretaría de Educación del Distrito y Universidad de los Andes en 2014, 57 páginas, ISBN 9789588878218. Esta referencia bibliográfica no demuestra por sí sola que SRC-007 sea ese PDF.

## Documentos institucionales pendientes

| ID | Documento | Estado |
|---|---|---|
| INS-001 | Proyecto Educativo Institucional (PEI) | Pendiente de recepción; información institucional restringida. No subir al repositorio público. |
| INS-002 | Sistema Institucional de Evaluación de Estudiantes (SIEE) | Pendiente de recepción; información institucional restringida. No subir al repositorio público. |
| INS-003 | Plan de área, mallas, formatos y protocolos | Pendiente de confirmar alcance y recepción; clasificar antes de almacenar. |

## Hallazgos

1. Hay **siete PDF presentes** en `docs/`: tres leyes y cuatro documentos todavía por verificar en contenido (tres recursos previamente identificados como MEN y el nuevo SRC-007).
2. El catálogo SED confirma una obra territorial de 2014, pero todavía no se ha demostrado que el nuevo archivo corresponda a ella.
3. Los siete PDF permanecen en `docs/`; no se han movido a subcarpetas de la biblioteca.
4. Los nombres de archivo permiten una clasificación preliminar, no sustituyen la inspección del documento.
5. Los SHA listados son blobs Git; no se ha calculado SHA-256 de los archivos.
6. No se declara ninguna ley como íntegramente vigente ni se certifica que los PDF sean textos consolidados.

## Tareas de verificación pendientes

- [ ] Inspeccionar los siete PDF: portada, título, entidad emisora, fecha, edición, páginas y contenido.
- [ ] Calcular SHA-256 local de cada archivo y registrar tamaño/fecha de descarga.
- [ ] Comparar las leyes con textos oficiales actualizados y construir matriz de artículos modificados, adicionados o derogados.
- [ ] Confirmar la identidad bibliográfica de SRC-004, SRC-005 y SRC-006.
- [ ] Identificar SRC-007 y comprobar si corresponde al documento SED Bogotá de 2014 u otra fuente.
- [ ] Recibir PEI, SIEE y documentos institucionales por canal seguro; mantenerlos fuera de Git.
- [ ] Aprobar el catálogo con el docente antes de cargar el corpus a la futura biblioteca de JARVIS.

## Política de mantenimiento

Cada documento debe tener identificador estable, clasificación, título exacto, entidad emisora, fecha, edición, URL de origen, nombre de archivo, SHA-256 calculado localmente, fecha de consulta, estado de verificación y relaciones de modificación/sustitución. Las versiones anteriores no se sobrescriben en la futura biblioteca documental.
