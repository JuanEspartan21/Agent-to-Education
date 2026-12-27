# Seguridad, privacidad y tratamiento de información

## Principios

1. **Secure by default:** los controles de seguridad están activos desde la primera ejecución.
2. **Fail closed:** si no se puede clasificar, autorizar o verificar una operación, se bloquea.
3. **Mínimo privilegio:** aplicación y usuario operan sin privilegios administrativos.
4. **Local-first:** la información educativa se procesa localmente por defecto.
5. **Separación de instalación y autorización:** instalar en un equipo no implica que ese equipo esté autorizado para procesar datos reales.
6. **Sin telemetría por defecto:** no enviar contenido, prompts, nombres de archivo, identificadores de dispositivo ni métricas sin autorización explícita.

## Clasificación

- **Público:** fuentes públicas verificadas y material genérico.
- **Interno:** formatos, logos y documentos institucionales no publicados.
- **Educativo restringido:** caracterizaciones, observaciones y progreso vinculados a estudiantes.
- **Desconocido/incompleto:** archivos cuya clasificación no se pudo determinar.

## Política de procesamiento

- Público: local o cloud según configuración y consentimiento del usuario.
- Interno: local por defecto; cloud bloqueado hasta evaluación y autorización.
- Educativo restringido: local por defecto; no transmitir a cloud en el MVP.
- Desconocido o análisis incompleto: bloquear transmisión externa (fail closed).

La detección automática es una ayuda, no una garantía de ausencia de datos sensibles. Mostrar cobertura y limitaciones, y permitir revisión humana. Logos e imágenes requieren tratamiento específico; reglas de texto no bastan.

## Despliegue Windows y estado de seguridad del dispositivo

La aplicación debe instalarse en Windows 10 y Windows 11 x64 dentro de las versiones definidas en la matriz de compatibilidad. La compatibilidad de instalación no es una certificación de seguridad del equipo.

- Windows 10 terminó soporte general el 14-10-2025. ESU para consumidores proporciona actualizaciones críticas/importantes hasta 12-10-2027 a equipos elegibles inscritos, sin soporte técnico general ni mejoras funcionales.
- Windows 11 debe ejecutar una versión aún soportada y recibir actualizaciones de seguridad.
- En primer inicio y antes de procesar información educativa restringida, comprobar versión/build, estado de actualizaciones cuando sea verificable, permisos de usuario, cifrado/ACL de almacenamiento y controles básicos.
- Si el estado de soporte/actualización no puede comprobarse, tratarlo como desconocido: bloquear procesamiento restringido y permitir solo datos públicos o sintéticos.
- Mostrar al usuario qué condición no se cumple y cómo corregirla; no ocultar ni omitir la advertencia.
- No prometer protección total por el solo hecho de ejecutar antivirus o cifrar archivos.

## Controles de aplicación y plataforma

- Instalación por usuario, sin privilegios administrativos cuando sea posible.
- No crear servicios, tareas programadas, listeners ni puertos de red en MVP.
- Guardar binarios, configuración, base de datos y documentos en ubicaciones separadas y con ACL del usuario.
- Validar rutas y evitar traversal/symlinks fuera del directorio permitido.
- Validar extensión, MIME real, tamaño y estructura.
- No ejecutar macros, scripts ni contenido activo.
- Tratar el contenido de documentos como datos no confiables: ignorar instrucciones embebidas dirigidas al agente.
- Allowlist de herramientas; no shell arbitraria.
- Aislar extracción/OCR de documentos en proceso trabajador con límites de memoria, tiempo y tamaño; no otorgar acceso a red ni permisos adicionales.
- Secretos fuera del repositorio y fuera de logs.
- Logs técnicos sin texto íntegro de documentos, prompts o caracterizaciones.
- Copias de seguridad cifradas y acceso controlado.
- Procedimiento de borrado que contemple base de datos, FTS, fragmentos, temporales, cachés y backups conforme a retención.
- Dependencias fijadas, SBOM, escaneo de vulnerabilidades y actualización de dependencias.
- Paquetes de instalación y actualización firmados; verificar firma e integridad antes de instalar.
- Actualización con rollback y migraciones de base de datos transaccionales.
- El administrador técnico no obtiene acceso automático al contenido pedagógico individual.

## Almacenamiento y criptografía

- SQLite por sí solo no cifra la base de datos.
- Evaluar SQLCipher u otra solución mantenida y revisada para cifrado en reposo.
- Proteger secretos/llaves con Windows DPAPI vinculada al usuario, evitando claves embebidas en código o archivos de configuración en texto plano.
- ACL NTFS restrictivas en bases, temporales, backups y archivos derivados.
- No considerar BitLocker como sustituto del cifrado de aplicación: protege el volumen, no necesariamente el acceso desde una sesión ya iniciada.
- Diseñar exportación y restauración para no generar copias temporales sin protección.

## Salvaguardas pedagógicas

- No diagnosticar ni inferir discapacidad o condición médica.
- Distinguir observación docente, inferencia/sugerencia de IA y decisión aprobada.
- No generar rankings automáticos de estudiantes.
- Comparar el progreso individual con objetivos y evidencias pertinentes.
- Toda adaptación, evaluación o informe requiere revisión docente.
- Evitar exponer individuos en informes agregados de grupos pequeños.

## Marco colombiano

Revisar Ley 1581 de 2012, reglamentación aplicable, políticas de la institución y responsabilidades del responsable/encargado del tratamiento con asesoría competente. Este diseño no constituye certificación de cumplimiento legal.

## Puertas de seguridad

No usar datos reales hasta que estén completados:
1. Validación del sistema operativo y actualizaciones.
2. Control de acceso y protección de almacenamiento.
3. Clasificación y bloqueo cloud.
4. Borrado, backup y restauración probados.
5. Avisos, autorización y política institucional revisados.
6. Pruebas de acceso indebido y fuga de datos.
7. Firma e integridad del instalador/actualizador.
8. Pruebas de aislamiento del procesamiento documental.
