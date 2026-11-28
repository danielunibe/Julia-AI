<div align="center">
  <img src="assets/branding/julia-icon.png" width="88" alt="Icono de Julia AI: planeta naranja" />
  <h1>Julia AI</h1>
  <p><strong>Un espacio local-first para conocimiento personal e inteligencia artificial contextual.</strong></p>
  <p><strong>Estado:</strong> Desarrollo pre-release. La primera descarga oficial está pendiente.</p>
  <p><a href="README.md">Read in English</a> · <a href="https://github.com/danielunibe/Julia-AI/releases">Releases</a></p>
</div>

## Acerca de Julia AI

Julia es un espacio de escritorio para conocimiento en desarrollo activo. Busca ayudar a convertir enlaces, documentos, notas, prompts y código compatibles en una biblioteca organizada que las personas puedan consultar, revisar y reutilizar con flujos de trabajo asistidos por IA.

El producto sigue un enfoque local-first: el conocimiento personal cuenta con una ruta de datos local, los índices de búsqueda se derivan de ese conocimiento y las acciones de IA usan límites explícitos de capacidades y consentimiento. Algunos flujos y plataformas siguen en validación; local-first no significa que todas las funciones o proveedores opcionales operen completamente sin conexión.

Julia está dirigido a quienes buscan un espacio duradero para organizar su propio conocimiento, como investigadores, diseñadores, desarrolladores y otros perfiles que trabajan con mucha información. Su dirección de producto combina recuperación con contexto de origen, organización reversible y asistencia contextual en una experiencia de escritorio.

## Galería del producto

Todavía no se incluyen capturas ni grabaciones de la aplicación. Las capturas existentes muestran superposiciones de pruebas o imágenes de perfiles de usuario y no son adecuadas para distribución pública. La próxima serie debe obtenerse de la aplicación real con datos sintéticos y sin información personal.

La lista de capturas pendientes está en el [inventario de recursos](assets/README.md): pantalla de inicio, ingesta en Nimbo, biblioteca Aster, vista de relaciones de Júpiter, una interacción de IA con fuentes y Reader/Editor.

## Funcionalidades principales

- **Captura y normalización:** Nimbo prepara enlaces, texto, código, prompts y documentos compatibles para revisión y almacenamiento en la biblioteca.
- **Biblioteca de conocimiento personal:** Aster permite organizar conocimiento con categorías, etiquetas, colecciones y cambios sujetos a revisión.
- **Búsqueda y recuperación:** Julia puede recuperar información de la biblioteca local; los índices de búsqueda se derivan de los registros almacenados.
- **Relaciones de conocimiento:** Luma puede preparar descubrimientos y candidatos de relación; Orbio gestiona las relaciones confirmadas, que pueden explorarse en Júpiter. Esta área sigue en validación.
- **Lectura y edición:** Reader presenta contenido en modo de solo lectura y Editor ofrece edición por bloques. La persistencia y disponibilidad dependen del entorno.
- **Flujos de IA:** En desarrollo existe una pasarela de IA y una ruta de proveedor local. Aún no hay un paquete de modelo/runtime firmado y aprobado para distribución pública.

Estas descripciones corresponden al producto en desarrollo, no a una versión pública descargable.

## Ecosistema Julia

| Área | Función verificada en desarrollo | Estado público |
| --- | --- | --- |
| Julia | Coordina la intención, el contexto, los permisos, los flujos y la presentación de la aplicación. | En desarrollo |
| Júpiter | Visualiza conocimiento y relaciones confirmadas como un mapa exploratorio. | Parcial; continúa la validación |
| Nimbo | Captura, extrae y normaliza información compatible antes de su revisión e ingesta. | En desarrollo |
| Aster | Organiza conocimiento y propone cambios revisables de clasificación y colecciones. | En desarrollo |
| Luma | Apoya el descubrimiento local, el ranking, la extracción de entidades y las sugerencias de relaciones. | Solo sugerencias; continúa la validación |
| Orbio | Gestiona la confirmación y persistencia de relaciones del grafo de conocimiento. | Parcial; continúa la validación |
| Calix | Gestiona preferencias, capacidades y opciones de política de IA local/remota. | En desarrollo |
| Reader | Presenta contenido compatible en una superficie de lectura de solo lectura. | En desarrollo |
| Editor | Ofrece flujos de creación y persistencia de documentos por bloques. | En desarrollo |
| Encarta | No se ha verificado un módulo independiente en ejecución ni una función para usuarios que pueda describirse públicamente. | Sin anuncio |

Los nombres y responsabilidades siguen la documentación privada de desarrollo vigente. No implican que cada superficie esté terminada o vaya a incluirse en una versión futura.

## Cómo funciona

**Capturar → Organizar → Indexar → Consultar → Relacionar → Reutilizar**

1. **Capturar:** Añade un enlace, texto, código, prompt o documento compatible.
2. **Organizar:** Nimbo prepara una entrada normalizada; la persona puede revisarla antes de guardarla en la biblioteca.
3. **Indexar:** Julia construye estructuras de búsqueda derivadas del conocimiento guardado.
4. **Consultar:** Julia recupera contexto relevante de la biblioteca local para búsquedas y flujos de IA compatibles.
5. **Relacionar:** Luma puede sugerir conexiones; Orbio gestiona las relaciones confirmadas y estas pueden aparecer en Júpiter.
6. **Reutilizar:** Lee, edita y vuelve a consultar el conocimiento en las superficies disponibles de Reader, Editor y la biblioteca.

Los formatos compatibles y la disponibilidad de los flujos dependen de la compilación. Las referencias al origen se conservan cuando el flujo correspondiente lo admite.

## Resumen técnico

| Capa | Tecnología actual de desarrollo |
| --- | --- |
| Contenedor de escritorio | Tauri 2 |
| Interfaz | React 19 y Vite |
| Servicios nativos | Rust |
| Persistencia de escritorio | SQLite |
| Persistencia en entorno de navegador | IndexedDB |
| Búsqueda | Orama y proyecciones nativas de búsqueda textual; los índices derivados no son la fuente de verdad |
| IA | Pasarela con proveedor local y rutas opcionales con consentimiento; la distribución pública del modelo/runtime está pendiente |
| Paquetes de Windows | Hay objetivos de compilación NSIS/MSI configurados; no se ha publicado un instalador |

El código fuente de Julia permanece en un repositorio privado separado. Este repositorio contiene documentación pública y material gráfico del producto aprobado.

## Requisitos del sistema

No se han establecido mínimos públicos de hardware. CPU, RAM, GPU/VRAM y almacenamiento para IA local dependen del modelo y siguen pendientes de validación.

| Plataforma | Estado | Notas |
| --- | --- | --- |
| Windows 11 x64 | Validación parcial | Hay QA interna en escritorio Windows. Siguen pendientes el instalador público, la firma y la calificación de instalación/actualización limpia. |
| Windows 10 x64 | Pendiente de validación | Sin calificación de compatibilidad pública |
| Windows ARM64 | Pendiente de validación | Sin calificación de compatibilidad pública |
| macOS Apple Silicon | Pendiente de validación | Sin calificación de compatibilidad pública |
| macOS Intel | Pendiente de validación | Sin calificación de compatibilidad pública |
| Linux | Pendiente de validación | Sin calificación de compatibilidad pública |

Consulta [Requisitos del sistema](docs/system-requirements.md) para conocer el estado de hardware y conectividad.

## Descarga e instalación

Todavía no hay instalador oficial ni release pública. La primera descarga está pendiente de aprobar un candidato real de distribución.

Cuando esté disponible, el instalador de Windows se adjuntará a una GitHub Release como asset e incluirá arquitectura, tamaño, checksum SHA-256, estado de firma, requisitos e instrucciones. Los instaladores no se incorporarán a Git. Visita [Releases](https://github.com/danielunibe/Julia-AI/releases) para obtener descargas oficiales; no uses compilaciones del repositorio privado de desarrollo.

Consulta [Instalación](docs/installation.md) para ver el estado actual y el proceso futuro.

## Privacidad y seguridad

Julia está diseñada con un enfoque local-first. La arquitectura actual de desarrollo usa SQLite en el runtime de escritorio Tauri e IndexedDB en el runtime de navegador; los índices de búsqueda se derivan del conocimiento almacenado. Las solicitudes a proveedores remotos opcionales requieren consentimiento y pueden enviar contexto seleccionado a ese proveedor. La sincronización en la nube no está disponible en la documentación actual del producto.

Estas son notas técnicas, no un aviso formal de privacidad ni una garantía de funcionamiento sin conexión para todos los flujos. Consulta [Privacidad](PRIVACY.md) y [Seguridad](SECURITY.md). No se ha declarado una licencia pública de software ni las condiciones finales de distribución de binarios; este repositorio no concede acceso ni licencia al código fuente.

## Roadmap

Consulta el [roadmap público](ROADMAP.md). No contiene fechas comprometidas.

## Limitaciones conocidas

- No hay instalador oficial, versión publicada ni descarga pública.
- Siguen pendientes la firma pública y la calificación de instalación limpia, actualización, rollback y desinstalación.
- El paquete del runtime/modelo de IA local no está aprobado para distribución pública; no se publican requisitos de hardware específicos por modelo.
- La compatibilidad fuera del entorno de desarrollo Windows 11 x64, parcialmente validado, está pendiente.
- El OCR completo para PDF grandes o escaneados, el procesamiento de medios pesados, la transcripción de video y la sincronización en la nube no se anuncian como disponibles en la documentación actual del proyecto.
- Algunas superficies del producto y flujos del grafo son parciales o siguen en validación.

## Acerca de su creador

Julia fue creada por **Daniel Unibe**, quien dirige su diseño de producto y desarrollo. Su perfil profesional público describe trabajo en productos digitales complejos, sistemas de interacción y experiencias humano–IA, con prototipado para validar el comportamiento de productos.

[Perfil de GitHub](https://github.com/danielunibe) · [LinkedIn](https://www.linkedin.com/in/danielunibe/)

