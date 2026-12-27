# Catálogo de fuentes educativas

**Proyecto:** JARVIS / Agent-to-Education  
**Corte de inventario:** 26 de diciembre de 2026  
**Alcance de esta revisión:** inventario de archivos que aparecen en la rama `main` y organización lógica de la biblioteca.  
**Limitación:** los seis PDF están presentes en GitHub, pero esta revisión de repositorio solo permitió leer el árbol y los metadatos Git; no permitió descargar/inspeccionar el contenido binario de los PDF. Por tanto, los nombres se asignan por denominación de archivo y deben confirmarse contra portada, créditos y contenido.

## Criterios

- **Norma jurídica:** disposición obligatoria expedida por autoridad competente.
- **Referente curricular:** documento técnico que orienta el currículo.
- **Orientación pedagógica:** documento metodológico o de apoyo; no equivale a una ley.
- **SHA Git:** identificador del blob de GitHub, no es un hash SHA-256 del archivo. No usarlo como verificación criptográfica de integridad descargada.
- **Estado:** «archivo presente» confirma que el PDF está en la rama consultada, no que su contenido, edición o vigencia estén validados.

## Inventario de archivos presentes

| ID | Documento identificado | Clasificación | Archivo actual en el repositorio | Tamaño | SHA del blob Git | Estado |
|---|---|---|---|---:|---|---|
| SRC-001 | Ley 115 de 1994 — Ley General de Educación | Norma jurídica | `docs/Ley_115_de_1994.pdf` | 365,056 bytes | `bfe7f05d88289ff2425e46557740edcd16f55ec8` | Archivo presente. Pendiente inspección de edición, contenido, integridad y modificaciones. |
| SRC-002 | Ley 181 de 1995 — Sistema Nacional del Deporte | Norma jurídica | `docs/Ley_181_de_1995.pdf` | 134,184 bytes | `76697e69e756dd3e167022396af5b8deb3baf75f` | Archivo presente. Pendiente inspección de edición, contenido, integridad y modificaciones. |
| SRC-003 | Ley 934 de 2004 — Política de Desarrollo Nacional de la Educación Física | Norma jurídica | `docs/Ley_934_de_2004.pdf` | 73,811 bytes | `1397626a37ecc94148947238e51e8df6e2f904b1` | Archivo presente. Pendiente inspección de edición, contenido, integridad y modificaciones. |
| SRC-004 | Educación Física, Recreación y Deportes — Serie Lineamientos Curriculares (identificación por nombre de recurso MEN) | Referente curricular | `docs/articles-339975_recurso_15.pdf` | 6,319,125 bytes | `5d6d85c35fc99b1388303c764134450035a1c6ed` | Archivo presente. Confirmar título exacto, año y edición en portada/créditos. |
| SRC-005 | Orientaciones Pedagógicas para la Educación Física, Recreación y Deporte — Documento No. 15 (identificación por nombre de archivo MEN) | Orientación pedagógica | `docs/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf` | 989,653 bytes | `5c6fac808b099d620e448079de1168edc8be61fa` | Archivo presente. Confirmar portada, créditos, fecha y edición. |
| SRC-006 | Orientaciones curriculares para la educación física, recreación y deportes en educación básica y media (identificación por recurso MEN) | Referente / orientación curricular | `docs/articles-411706_recurso_3.pdf` | 22,316,933 bytes | `4af9dfdf4974c1159d4fcb44285718874c2a0670` | Archivo presente. Confirmar portada, año editorial, créditos y edición. |
| SRC-007 | Orientaciones SED Bogotá para Educación Física, Recreación y Deporte | Orientación pedagógica territorial | **No aparece como archivo en la rama main** | — | — | Solo se había identificado un enlace de repositorio/catálogo externo. Incorporar el PDF únicamente después de confirmar edición y procedencia. |

## Fuentes institucionales de referencia

- Ley 115 de 1994: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=292).
- Ley 181 de 1995: [Gestor Normativo de Función Pública](https://www1.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=3424).
- Ley 934 de 2004: [Gestor Normativo de Función Pública](https://www.funcionpublica.gov.co/eva/gestornormativo/norma.php?i=15592).
- Lineamientos Curriculares: [MEN — Lineamientos Curriculares](https://www.mineducacion.gov.co/1780/w3-article-339975.html).
- Documento 15: [MEN — PDF oficial](https://www.mineducacion.gov.co/1780/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf).
- Orientaciones Curriculares: [MEN — PDF oficial](https://www.mineducacion.gov.co/1780/articles-411706_recurso_3.pdf).
- Orientación SED: [Catálogo Centro de Documentación SED](https://cendoc.educacionbogota.edu.co/cgi-bin/koha/opac-detail.pl?biblionumber=147) y [PDF del repositorio SED](https://repositoriosed.educacionbogota.edu.co/bitstream/001/961/1/EDUCACION_FISICA.pdf).

## Documentos institucionales pendientes

| ID | Documento | Estado |
|---|---|---|
| INS-001 | Proyecto Educativo Institucional (PEI) | Pendiente de recepción; tratar como información institucional restringida. No subir al repositorio público. |
| INS-002 | Sistema Institucional de Evaluación de Estudiantes (SIEE) | Pendiente de recepción; tratar como información institucional restringida. No subir al repositorio público. |
| INS-003 | Plan de área, mallas, formatos y protocolos | Pendiente de confirmar alcance y recepción; revisar clasificación antes de almacenar. |

## Hallazgos de organización

1. Hay **seis PDF presentes**: tres normas jurídicas y tres documentos técnicos del MEN.
2. La orientación SED Bogotá no está cargada como PDF en la rama `main`.
3. Los seis archivos están actualmente directamente en `docs/`; el índice de biblioteca está en `docs/KNOWLEDGE_BASE/`. Se conserva la ubicación actual de los binarios en esta actualización para evitar recrear o alterar archivos PDF sin haberlos descargado y verificado.
4. Los nombres de archivo permiten una clasificación preliminar, pero no sustituyen la inspección de portada y contenido.
5. El SHA que muestra el árbol Git es un identificador de objeto Git; no se ha calculado SHA-256 de los bytes originales.
6. No se declara ninguna de las leyes como íntegramente vigente ni se certifica que los PDF sean textos consolidados.

## Tareas de verificación pendientes

- [ ] Descargar e inspeccionar los seis PDF: portada, título, emisor, fecha, edición, páginas y contenido.
- [ ] Calcular SHA-256 local de cada archivo y registrar tamaño/fecha de descarga.
- [ ] Comparar los PDF de leyes con textos oficiales actualizados y construir matriz de artículos modificados, adicionados o derogados.
- [ ] Confirmar que `articles-339975_recurso_15.pdf` corresponde exactamente a los Lineamientos Curriculares de Educación Física.
- [ ] Confirmar edición y fecha bibliográfica del Documento 15 y de las Orientaciones Curriculares.
- [ ] Decidir si se incorpora el documento SED Bogotá y cuál edición es aplicable.
- [ ] Recibir PEI, SIEE y documentos institucionales por canal seguro; mantenerlos fuera de Git.
- [ ] Aprobar el catálogo con el docente antes de cargar el corpus a la futura biblioteca de JARVIS.

## Política de mantenimiento

Cada documento debe tener un identificador estable, clasificación, título exacto, entidad emisora, fecha, edición, URL de origen, nombre de archivo, SHA-256 calculado localmente, fecha de consulta, estado de verificación y relaciones de modificación/sustitución. Las versiones anteriores no se sobrescriben en la futura biblioteca documental.
