# Arquitectura inicial

## Estilo y objetivo de despliegue

Aplicación de escritorio local, monolito modular, instalable en equipos Windows 10 y Windows 11 x64. La aplicación no debe depender del modelo, marca o configuración de una máquina concreta. Evitar microservicios, contenedores obligatorios y servicios residentes en segundo plano en el MVP.

**Desacoplamiento de hardware:** separar los requisitos de instalación de los perfiles de capacidad. El instalador debe validar compatibilidad del sistema operativo y dependencias; en primer inicio, un diagnóstico local detecta recursos disponibles y selecciona un perfil de ejecución. No se promete igual rendimiento en todos los equipos.

**Regla de seguridad:** el software puede instalarse en un Windows 10 sin soporte, pero no debe habilitar el uso de datos educativos restringidos si el sistema no tiene actualizaciones de seguridad vigentes y no supera las comprobaciones de seguridad definidas. La instalación y la autorización para procesar datos son decisiones distintas.

## Stack propuesto

- Python 3.x: lógica de aplicación.
- PySide6: interfaz de escritorio.
- SQLite: persistencia local.
- SQLite FTS5: búsqueda textual inicial.
- PyMuPDF: extracción PDF.
- python-docx: lectura y generación DOCX.
- pytest: pruebas.
- Empaquetado standalone (evaluar PyInstaller o Nuitka) para que el usuario no tenga que instalar Python.
- Instalador Windows firmado; instalación por usuario sin privilegios administrativos cuando sea posible.
- Ollama/modelo local: experimento opcional, condicionado a benchmark y configuración explícita.
- Adaptador cloud: interfaz independiente, deshabilitada para información restringida.

Las versiones concretas se fijarán en Sprint 1 tras comprobar compatibilidad con Windows 10/11 y arquitecturas soportadas. Distribuir dependencias fijadas, inventario SBOM y proceso de actualización verificable.

## Capas lógicas

1. **Interfaz:** panel, biblioteca, grupos, caracterización, generación e historial.
2. **Aplicación/casos de uso:** importar fuente, buscar, crear planeación, registrar evidencia.
3. **Dominio pedagógico:** objetivos, perfiles, actividades, adaptaciones y evaluación.
4. **Conocimiento:** registro de fuentes, extracción, fragmentación, indexación y recuperación.
5. **Persistencia:** repositorios SQLite y almacenamiento de archivos autorizados.
6. **Seguridad:** autorización, clasificación, política local/cloud, auditoría y borrado.
7. **Adaptadores de plataforma:** detección de SO/recursos, rutas Windows, DPAPI, instalador y actualización. No introducir llamadas específicas de Windows dentro del dominio pedagógico.
8. **Ejecución IA:** interfaz común para motor local, plantillas/reglas y proveedor remoto permitido. La aplicación debe funcionar sin motor LLM.

## Perfiles de capacidad

El diagnóstico local medirá memoria disponible, CPU lógica, espacio libre, velocidad/condición del almacenamiento cuando sea posible, GPU y compatibilidad de aceleración. No recopilar identificadores de hardware ni transmitir telemetría por defecto.

- **Básico:** búsqueda FTS5, plantillas, extracción por lotes pequeños y generación DOCX; sin inferencia local.
- **Estándar:** tareas en segundo plano, lotes medianos y OCR opcional según recursos.
- **Acelerado:** motor local opcional si memoria/GPU y benchmark lo permiten.
- **Remoto restringido:** solo solicitudes clasificadas como públicas y tras consentimiento/configuración; nunca es requisito para que la aplicación funcione.

Los umbrales concretos de RAM, CPU y disco se determinarán mediante benchmark, no por supuestos. Si no hay recursos suficientes, reducir concurrencia y tamaño de lote; no desactivar controles de seguridad.

## Stack y estrategia de instalación

- Entregar una aplicación autocontenida para Windows x64, con runtime y dependencias incluidas.
- Preferir instalación por usuario, sin servicios Windows, puertos abiertos ni permisos elevados.
- Mantener configuración y datos en directorios separados: binarios en instalación de aplicación; datos en perfil del usuario (por ejemplo, AppData/Local o Roaming según tipo); documentos fuente en carpeta autorizada elegida por el usuario.
- No guardar bases de datos, logs o documentos dentro de Program Files ni junto al ejecutable.
- Instalador/actualizador debe verificar firma e integridad del paquete, usar HTTPS, impedir downgrade no autorizado y permitir rollback seguro.
- Actualizaciones no deben alterar ni migrar datos sin backup, migración transaccional y consentimiento cuando corresponda.
- Soportar Windows 10 22H2 y versiones soportadas de Windows 11, sujeto a la puerta de seguridad y ciclo de vida de Microsoft. Las versiones de Windows se revalidan antes de cada release.

## Dos bibliotecas de conocimiento

- **General JARVIS:** normativa y referentes públicos colombianos e internacionales, con metadatos y mantenimiento de versiones.
- **Institucional del cliente:** PEI, SIEE, planes de área, formatos y pautas internas. Separada de la biblioteca general.

La caracterización del grupo y del estudiante no es una biblioteca documental general: es contexto pedagógico restringido, recuperado solo para el grupo y propósito autorizado.

## Flujo de consulta/generación

1. El docente formula la solicitud y selecciona grupo/curso.
2. Se valida identidad, permisos y finalidad.
3. Se comprueba estado de seguridad del dispositivo y se clasifica la información.
4. Se recuperan fuentes aplicables y sus fragmentos.
5. Se recupera la caracterización mínima necesaria (grupal y, si procede, individual).
6. El motor pedagógico propone objetivos, actividades, variantes y evaluación.
7. Se valida consistencia de fuentes y se señalan incertidumbres.
8. Se genera borrador DOCX.
9. El docente revisa, modifica y aprueba.
10. Se registra trazabilidad sin copiar texto sensible en logs.

## Hardware de referencia para pruebas

Lenovo Z480, i5-3210M, 8 GB RAM, HDD 1 TB con unos 500 GB libres, Windows 10 Pro 22H2 build 19045.6466.

Este equipo será un **perfil de prueba de gama baja**, no una plataforma objetivo exclusiva. Se añadirá al menos una matriz de pruebas con equipos Windows 10/11 de capacidades diferentes. No asumir que el Lenovo cumple los requisitos de Windows 11; comprobar elegibilidad por separado.

Implicaciones:
- Procesamiento por lotes pequeños y streaming cuando sea posible.
- SQLite FTS5 antes de introducir una base vectorial.
- No cargar corpus completo en memoria.
- Indexación incremental y programable.
- No asumir inferencia local fluida; comparar modelo pequeño cuantizado contra generación basada en plantillas.
- Medir RAM, CPU, latencia, disco y estabilidad.
- HDD puede penalizar indexación y acceso aleatorio; documentar benchmark.

## Restricción del sistema operativo

Windows 10 alcanzó el fin de soporte general el 14 de octubre de 2025. El programa ESU para consumidores ofrece actualizaciones críticas/importantes hasta el 12 de octubre de 2027 para equipos elegibles inscritos; no sustituye el soporte completo ni añade nuevas funciones. Windows 11 tiene ciclo de soporte por versión y debe mantenerse en una versión vigente. Fuentes: [Microsoft — fin de soporte Windows 10](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/windows-10-support-has-ended-on-october-14-2025) y [Microsoft — ESU](https://www.microsoft.com/en-us/windows/extended-security-updates).

Por tanto:
- Windows 10 puede estar dentro de la matriz de compatibilidad de instalación.
- Antes de habilitar datos reales restringidos, verificar ESU vigente o una excepción formal evaluada por el responsable de seguridad; la recomendación es migrar a Windows soportado.
- Sin actualizaciones de seguridad vigentes, la aplicación debe limitarse a datos públicos/de prueba y mostrar advertencia persistente.
- Revalidar fechas y versiones soportadas en cada release.

## Estructura de código prevista

```
src/jarvis/
  app/
  domain/
    academic/
    characterization/
    pedagogy/
    assessment/
  knowledge/
    ingestion/
    retrieval/
    sources/
  infrastructure/
    database/
    documents/
    security/
    llm/
    platform/
      windows/
      diagnostics/
      packaging/
  ui/
tests/
docs/
```

## Decisiones pendientes

- Versión Python y estrategia concreta de empaquetado.
- Instalador, firma de código y mecanismo de actualización.
- Cifrado de base de datos y archivos; gestión de claves con DPAPI y/o solución criptográfica revisada.
- Matriz mínima de compatibilidad y perfiles de capacidad.
- Si se incorpora OCR local.
- Si el hardware permite un modelo local pequeño tras benchmark.
- Criterios objetivos de bloqueo por estado de seguridad del SO.
