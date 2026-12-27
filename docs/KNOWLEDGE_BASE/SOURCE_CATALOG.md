# Catálogo de fuentes educativas

**Proyecto:** JARVIS / Agent-to-Education  
**Corte de inventario:** 27 de diciembre de 2026  
**Alcance:** archivos visibles en la rama `main`, identificación bibliográfica preliminar y estado de verificación.  
**Limitación:** la identidad de SRC-006 se registra conforme a la aclaración del usuario y se contrasta con el catálogo institucional SED. No se ha inspeccionado todavía la portada del binario ni calculado su SHA-256 local.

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
| SRC-006 | *Orientaciones para el área de Educación Física, Recreación y Deporte: currículo para la excelencia académica y la formación integral* — SED Bogotá / Universidad de los Andes, 2014 | Orientación curricular territorial | `docs/articles-411706_recurso_3.pdf` | 22,316,933 B | `4af9dfdf4974c1159d4fcb44285718874c2a0670` | Identificación reportada por el usuario y corroborada bibliográficamente en catálogo SED: 2014, 57 páginas, ISBN 9789588878218. Pendiente cotejar portada y contenido del binario. |
| SRC-007 | *Orientaciones pedagógicas para la educación inicial de niñas y niños pertenecientes a comunidades de grupos étnicos* — MEN / OEI, 2018 | Orientación pedagógica diferencial e intercultural | `docs/articles-379705_recurso_10.pdf` | 22,506,791 B | `91940f79dd290a2a3d3d22ed3273c6006b9127d8` | Identificación preliminar corroborada por referencias públicas que citan el recurso MEN con este nombre. Pendiente cotejar portada, créditos, paginación y edición del binario. No es un documento específico de Educación Física; puede aportar contexto transversal sobre educación inicial, diversidad cultural e interculturalidad. |

## Fuentes institucionales de referencia

- Ley 115 de 1994: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=292).
- Ley 181 de 1995: [Gestor Normativo de Función Pública](https://www1.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3424).
- Ley 934 de 2004: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=15592).
- Lineamientos Curriculares: [MEN — recurso 339975](https://www.mineducacion.gov.co/1780/w3-article-339975.html).
- Documento 15: [MEN — PDF oficial](https://www.mineducacion.gov.co/1780/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf).
- SRC-006, Orientaciones SED Bogotá: [Catálogo Centro de Documentación SED](https://cendoc.educacionbogota.edu.co/cgi-bin/koha/opac-detail.pl?biblionumber=147) y [PDF del repositorio SED](https://repositoriosed.educacionbogota.edu.co/bitstream/001/961/1/EDUCACION_FISICA.pdf). El catálogo registra publicación conjunta de Secretaría de Educación del Distrito y Universidad de los Andes, Bogotá, 2014, 57 páginas, ISBN 9789588878218.
- SRC-007, Orientaciones para educación inicial de comunidades étnicas: [MEN — recurso 379705](https://www.mineducacion.gov.co/1780/articles-379705_recurso_10.pdf). Las referencias públicas lo identifican como publicación de 2018 del MEN / OEI.
- **Fuente distinta pendiente de incorporación/cotejo:** el MEN también enlaza un recurso denominado *Orientaciones Curriculares para el Área de Educación Física, Recreación y Deportes* bajo el identificador 411706. No se debe confundir automáticamente esa referencia web con SRC-006: el archivo local se registra como la obra SED de 2014 según la aclaración del usuario y el registro bibliográfico SED. Si el recurso MEN 411706 es requerido para el corpus, debe descargarse y registrarse como una fuente separada tras verificar su identidad.

## Documentos institucionales pendientes

| ID | Documento | Estado |
|---|---|---|
| INS-001 | Proyecto Educativo Institucional (PEI) | Pendiente de recepción; información institucional restringida. No subir al repositorio público. |
| INS-002 | Sistema Institucional de Evaluación de Estudiantes (SIEE) | Pendiente de recepción; información institucional restringida. No subir al repositorio público. |
| INS-003 | Plan de área, mallas, formatos y protocolos | Pendiente de confirmar alcance y recepción; clasificar antes de almacenar. |

## Hallazgos

1. Hay **siete PDF presentes** en `docs/`: tres normas jurídicas y cuatro orientaciones/referentes pedagógicos o curriculares.
2. SRC-006 queda identificado como la obra territorial SED Bogotá de 2014, conforme a la aclaración del usuario y al catálogo bibliográfico institucional. Falta el cotejo visual del PDF local.
3. SRC-007 es una orientación MEN/OEI de 2018 sobre educación inicial de niñas y niños de comunidades de grupos étnicos. Su pertinencia es transversal y no sustituye fuentes específicas de Educación Física.
4. La referencia web MEN con identificador 411706 debe tratarse como fuente distinta hasta cotejarla; no se atribuye al binario local sin evidencia documental.
5. Los siete PDF permanecen en `docs/`; no se han movido a subcarpetas de la biblioteca.
6. Los SHA listados son blobs Git; no se ha calculado SHA-256 de los archivos.
7. No se declara ninguna ley como íntegramente vigente ni se certifica que los PDF sean textos consolidados.

## Tareas de verificación pendientes

- [ ] Inspeccionar los siete PDF: portada, título, entidad emisora, fecha, edición, páginas y contenido.
- [ ] Calcular SHA-256 local de cada archivo y registrar tamaño/fecha de descarga.
- [ ] Comparar las leyes con textos oficiales actualizados y construir matriz de artículos modificados, adicionados o derogados.
- [ ] Confirmar la identidad bibliográfica de SRC-004 y SRC-005.
- [ ] Cotejar SRC-006 contra el registro y PDF oficial SED; resolver documentalmente la posible confusión con el recurso MEN 411706.
- [ ] Cotejar SRC-007 contra la publicación MEN/OEI 2018 y determinar su pertinencia en la biblioteca transversal.
- [ ] Recibir PEI, SIEE y documentos institucionales por canal seguro; mantenerlos fuera de Git.
- [ ] Aprobar el catálogo con el docente antes de cargar el corpus a la futura biblioteca de JARVIS.

## Política de mantenimiento

Cada documento debe tener identificador estable, clasificación, título exacto, entidad emisora, fecha, edición, URL de origen, nombre de archivo, SHA-256 calculado localmente, fecha de consulta, estado de verificación y relaciones de modificación/sustitución. Las versiones anteriores no se sobrescriben en la futura biblioteca documental.
