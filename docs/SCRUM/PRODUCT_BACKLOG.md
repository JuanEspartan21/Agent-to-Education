# Product Backlog inicial

El Product Backlog es vivo. Prioridad: P0 crítica, P1 alta, P2 media, P3 futura. Los puntos son orientativos y se ajustan tras Sprint 0.

| ID | Épica / historia | Prioridad | Criterio de aceptación resumido |
|---|---|---:|---|
| PB-01 | Como docente, quiero importar PDF/DOCX desde una carpeta autorizada | P0 | Solo procesa rutas permitidas; informa errores y metadatos. |
| PB-02 | Como docente, quiero consultar fuentes con referencias | P0 | Cada fragmento muestra documento, versión y ubicación. |
| PB-03 | Como docente, quiero caracterizar un grupo | P0 | Crear, revisar y versionar perfil grupal. |
| PB-04 | Como docente, quiero registrar apoyos individuales autorizados | P1 | Acceso restringido, mínimo dato y trazabilidad. |
| PB-05 | Como docente, quiero generar una planeación de Educación Física | P0 | Objetivos, secuencia, recursos, variantes, evaluación y fuentes. |
| PB-06 | Como docente, quiero diseñar juegos y circuitos con variantes | P1 | Actividades adaptables y revisables. |
| PB-07 | Como docente, quiero crear talleres y evaluaciones | P1 | Plantillas DOCX y criterios explícitos. |
| PB-08 | Como docente, quiero registrar progreso grupal | P1 | Evidencias vinculadas a objetivos. |
| PB-09 | Como docente, quiero registrar progreso individual | P1 | Acceso autorizado, historial y revisión humana. |
| PB-10 | Como docente, quiero incorporar PEI/SIEE | P0 | Ingesta separada de biblioteca general. |
| PB-11 | Como ADMIN, quiero actualizar fuentes y versiones | P1 | Historial, hash y estado de vigencia. |
| PB-12 | Como usuario, quiero exportar DOCX | P0 | Documento editable con referencias y aviso de revisión. |
| PB-13 | Como sistema, quiero bloquear cloud para datos restringidos | P0 | Prueba demuestra que no se transmite contenido restringido. |
| PB-14 | Como usuario, quiero consultar historial | P2 | Filtrado por fecha, grupo y tipo de producto. |
| PB-15 | Como ADMIN, quiero backup y restauración | P0 | Restauración probada y backup protegido. |
| PB-16 | Como usuario, quiero instalar JARVIS sin configurar Python ni dependencias | P0 | Paquete standalone instala y desinstala limpiamente en Windows 10/11 x64 dentro de la matriz soportada. |
| PB-17 | Como sistema, quiero adaptar el procesamiento a los recursos disponibles | P0 | Diagnóstico local selecciona perfil básico/estándar/acelerado; degrada rendimiento sin relajar seguridad. |
| PB-18 | Como sistema, quiero verificar la postura de seguridad del equipo | P0 | SO sin soporte o estado desconocido bloquea datos restringidos y explica la causa. |
| PB-19 | Como usuario, quiero recibir actualizaciones verificadas | P1 | Firma e integridad comprobadas, migración segura y rollback probado. |

## Épicas
- E1: Fundamentos, configuración y seguridad.
- E2: Biblioteca documental.
- E3: Caracterización pedagógica.
- E4: Planeación y diseño de experiencias.
- E5: Evaluación y seguimiento.
- E6: Exportación y experiencia de usuario.
- E7: Instalación, compatibilidad y actualización Windows.

## Orden recomendado
Primero seguridad y esqueleto; después empaquetado/diagnóstico e importación/búsqueda; luego caracterización grupal; después planeación completa; por último individualización y seguimiento. La entrega incremental debe priorizar un flujo vertical funcional y no solo módulos aislados.
