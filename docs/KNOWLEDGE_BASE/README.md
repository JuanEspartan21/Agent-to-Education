# Biblioteca de conocimiento — JARVIS

Esta carpeta contiene el catálogo y la organización lógica de las fuentes educativas del proyecto.

## Archivos

- [SOURCE_CATALOG.md](SOURCE_CATALOG.md): inventario de fuentes identificadas, clasificación, ubicación actual, metadatos Git y pendientes de verificación.

## Ubicación actual de los documentos

Los seis PDF cargados por el usuario se conservan temporalmente en `docs/`:

### Normativa
- `docs/Ley_115_de_1994.pdf`
- `docs/Ley_181_de_1995.pdf`
- `docs/Ley_934_de_2004.pdf`

### Referentes y orientaciones MEN
- `docs/articles-339975_recurso_15.pdf`
- `docs/articles-340033_archivo_pdf_Orientaciones_EduFisica_Rec_Deporte.pdf`
- `docs/articles-411706_recurso_3.pdf`

El PDF de orientaciones de la SED Bogotá no aparece todavía en la rama principal.

## Próxima reorganización física

Cuando se descarguen y verifiquen los binarios, se propone moverlos a:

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

No se han movido los PDF en este cambio porque no se ha realizado una descarga binaria verificable ni una comparación SHA-256. No confundir el SHA del blob Git con SHA-256 del archivo.
