# Registro de cambios de la tesina · Lote 1

9 de diciembre de 2026 · Copia de revisión: `proyectoTesinaECOGALLO_v2.docx`

Base documental: Seminario `2ccb385`. Evidencia técnica: `fabi2309/eco-gallo` `190d501aec90a9fb82d218ae7998f34f8099b645`.

La copia contiene revisiones nativas de Word para sustituciones e inserciones de texto, estilos de encabezado y filas nuevas. Para inspeccionarlas, usar **Revisar → Todas las marcas**. El registro también cubre la recomposición de secciones, los campos y los movimientos de ilustraciones y tablas. Los índices se actualizan desde Word. Para leer los rótulos y el contenido actualizado antes de aceptar las marcas, elegir **Sin marcas**. La numeración y la estabilidad de los campos deben verificarse otra vez después de actualizar los índices.

Los resúmenes, los resultados del §16, la discusión, las conclusiones, el marco teórico, la portada, referencias y márgenes están programados para lotes posteriores. El §16 lleva un aviso de revisión pendiente.

## Cambios por sección

| Sección | Antes | Después | Motivo |
|---|---|---|---|
| Índices y estilos | Listados estáticos con enlaces y páginas desfasadas. Parte del esquema usaba estilos de lista. | Campos nativos TOC con encabezados 1–3 y campos para las series Tabla y Figura. Los títulos de los índices no se listan a sí mismos. | Actualizar en Word, sin entradas escritas a mano. |
| Numeración | Preliminares con números impresos desde Autorizaciones. | Preliminares con pie en blanco. La primera sección de Introducción inicia en 1. Se retiró el quiebre de sección heredado a mitad de un párrafo de Introducción. | Aplicar Unidad IV, p. 34, de forma provisional. Los márgenes quedan para el lote 4. |
| Autorizaciones | Declaración de aprobación, fecha y espacios de firma sin carta firmada. | Marcador de inserción de la carta institucional firmada. | La firma real la integra el equipo de autores. |
| §15.1 Metodología | Narrativa de Scrum y despliegue como hechos acreditados. | Plan de tres sprints como antecedente, separado de la validación observable. | Distinguir planeación y ejecución. |
| §15.2 Arquitectura | Aplicación móvil nativa, microservicios, datos híbridos, nube. | Flutter/Dart, PWA, Flask modular, SQLite y gateway Java opcional; nueva Figura 1 basada en el código. | Alinear diseño, implementación y pruebas con el commit cotejado. |
| §15.2.1 Evolución | El diseño de las entregas se presenta como la implementación definitiva. | Se distinguen diseño original e implementación verificada. La razón del cambio queda pendiente de confirmar con los autores. | Evitar atribuir decisiones sin respaldo. |
| 15.3.1 Autenticación y validación de egresados | Figura anterior 1. de bienvenida y acceso institucional. | Figura 2 conservada y rotulada como prototipo; se corrigió la descripción técnica. | Preservar la ilustración original sin darla por captura verificada. |
| 15.3.2 Publicaciones y administración | Figura anterior 2. de captura de una publicación. | Figura 3 conservada y rotulada como prototipo; se corrigió la descripción técnica. | Preservar la ilustración original sin darla por captura verificada. |
| 15.3.3 Catálogo, búsqueda y lista de deseos | Figura anterior 3. de catálogo y búsqueda. | Figura 4 conservada y rotulada como prototipo; se corrigió la descripción técnica. | Preservar la ilustración original sin darla por captura verificada. |
| 15.3.4 Chat, encuentro y notificaciones | Figura anterior 4. de chat y gestión de encuentro. | Figura 5 conservada y rotulada como prototipo; se corrigió la descripción técnica. | Preservar la ilustración original sin darla por captura verificada. |
| 15.3.5 Indicadores de impacto | Figura anterior 5. del panel de impacto. | Figura 6 conservada y rotulada como prototipo; se corrigió la descripción técnica. | Preservar la ilustración original sin darla por captura verificada. |
| §§15.4–15.5 | Matrices de riesgos y Eisenhower mezcladas con afirmaciones de implementación. | Se preservaron ambas matrices originales, con rótulos SEQ y contexto de planificación. | Distinguir instrumentos de planeación de resultados. |
| §15.6 CI/CD | YAML histórico con PostgreSQL, Elasticsearch, SonarQube y staging; Docker multietapa. | Se describe ci.yml real y Docker de una etapa, con Java, Pytest, E2E, Flake8, Bandit, pip-audit y GHCR. | La corrida #31 prueba ejecución y empaquetado. |
| §15.7 Validación | Cifras no acreditadas de cobertura, SonarQube, latencia y despliegue. | Ejecución pública y verificación local identificadas, y reporte de estrés acotado a su escenario. Las metas se etiquetan como metas. | Evitar presentar cifras históricas sin evidencia como resultados. |
| §15.8 Matriz | Objetivos, historias y pruebas sin correspondencia en un cuadro común. | Matriz con la cadena objetivo → historia/requisito → componente → prueba → resultado → conclusión. | Comprobar concordancia entre niveles y señalar pendientes. |
| Resultados y tablas posteriores | Leyendas manuales, incluida la anterior Tabla 7. | Campos SEQ en las leyendas, sin editar las celdas ni la interpretación del bloque de resultados. Se añadió un aviso de revisión pendiente del lote 2. | Incorporar la matriz al índice de tablas y conservar el contenido para el lote 2. |
| Apéndices A y B | Títulos como texto corriente o dentro de una tabla. | Encabezados reales de Word; los datos de los apéndices se conservaron. | Permitir que el índice dinámico los incluya. |
| Apéndice C | Resultados históricos sin corrida identificable. | Ficha de la corrida #31, enlaces, un job, tabla de pasos y estados, evidencia local y marcador de captura. | Hacer verificable la evidencia de CI/CD. |
| Estructura de secciones de §15 | Saltos heredados de la maquetación anterior. | Recomposición del capítulo con sus figuras conservadas y un límite de sección al final. | Dejar que Word pagine la nueva narrativa y la matriz. |

## Figuras, esquemas e imágenes

En el DOCX original, las cinco figuras de §15.3 muestran pantallas del diseño previo. No son diagramas técnicos de microservicios o Kotlin. El esquema previo que identifica expresamente esa pila aparece en **`Entregas/Nivel_Meso_y_Micro_ECO_GALLO_UAA.pdf`, p. 2**, §3.2.2, con la cadena «Cliente Kotlin / Microservicios Python … Staging / Producción UAA». `Entregas/Nivel 1 y 2.pdf`, p. 8, la describe en §4.1. Las entregas anteriores conservan valor como registro histórico.

| Material original | Ubicación en la copia | Acción propuesta |
|---|---|---|
| Esquema CI/CD de nivel meso, p. 2 | Diseño inicial descrito en §15.2.1. | Usar la **Figura 1 nueva** para los componentes reales. Para el flujo de entrega usar §15.6 y la corrida del Apéndice C. Un diagrama futuro del workflow debe terminar en empaquetado y GHCR, sin agregar un job de staging. |
| Figura 1, acceso institucional, PDF original p. 26 | Figura 2, imagen previa conservada. | Sustituir por captura del acceso en el cliente que se decida documentar, con la versión y el entorno indicados. |
| Figura 2, captura de producto, p. 26 | Figura 3, imagen previa conservada. | Sustituir por evidencia del formulario real. Los tres pasos citados corresponden al formulario web. |
| Figura 3, catálogo y búsqueda, p. 27 | Figura 4, imagen previa conservada. | Capturar los filtros de la implementación SQLite y retirar alusiones a Elasticsearch de la evidencia visual. |
| Figura 4, encuentro y chat, p. 28 | Figura 5, imagen previa conservada. | Sustituir por una prueba de conversación y coordinación de encuentro con cuentas de demostración. |
| Figura 5, impacto, p. 28 | Figura 6, imagen previa conservada. | Sustituir por una captura que identifique qué valores son estimados y qué datos se declararon. |

La nueva Figura 1 se elaboró exclusivamente a partir de `README.md`, `webapp.py`, `backend/app.py`, `backend/db.py`, `gateway/Gateway.java` y el cliente `mobile/lib/`, en el commit técnico citado. [Código fuente](https://github.com/fabi2309/eco-gallo/tree/190d501aec90a9fb82d218ae7998f34f8099b645)

## Evidencia de ejecución

- **GitHub Actions, corrida n.º 31.** 24 de noviembre de 2026, 09:16:39 hora de Ciudad de México. Evento `push` en `main`, para el commit `190d501aec90a9fb82d218ae7998f34f8099b645`. El job y sus pasos finalizaron con éxito. Se consultaron los metadatos públicos. La consola detallada no se pudo descargar desde este entorno, de modo que el anexo no atribuye un conteo de pruebas ni cobertura a esa corrida. [Corrida](https://github.com/fabi2309/eco-gallo/actions/runs/45423622239) · [Job](https://github.com/fabi2309/eco-gallo/actions/runs/45423622239/job/138549504959)
- **Ejecución local del 9 de diciembre.** Copia desechable de `190d501`, Debian 13 x86-64, Python 3.12.14, Pytest 9.2.0 y bases SQLite temporales. `python -m pytest tests -q --junitxml=../lote1-pytest-final.xml` terminó con **157 aprobadas, 0 fallidas y 0 omitidas**. Se publicó el JUnit en `evidencia/lote1_pytest.xml`, con el nombre del host retirado. En una primera corrida, el ajuste `ECOGALLO_NO_DOTENV=1` bloqueó el caso que prueba precisamente la lectura de archivos de entorno. Se repitió sin ese ajuste y se conservó el JUnit de esa ejecución final. La copia del repositorio carecía de un archivo `.env` local.
- **E2E local del 9 de diciembre.** `python tests/run_e2e.py` terminó con `RESULTADO: TODO OK` y código de salida 0. El ejecutor usa Waitress local, base desechable y pagos simulados. El log de demostración se mantuvo en el área de trabajo, fuera de GitHub.
- **Alcance.** No se ejecutaron pruebas de carga en producción ni se reprodujeron las cifras de JMeter, SonarQube, cobertura o staging. No se encontraron los reportes o la configuración histórica necesarios para atribuir esas cifras al sistema revisado. El estado de éxito de CI justifica lo que muestra el workflow.

## Procedencia de la observación docente

El texto sobre «la redacción estructura de todo el documento de tesina al nivel 3» fue aportado por el estudiante en el mensaje de autorización del paso 4, después del inventario de entregas. No se localizó en los PDF de `Entregas/`, en las rúbricas ni como anotación en el DOCX. No hay archivo y página verificables. La observación no se cita ni se atribuye documentalmente en la copia. La matriz de concordancia se apoya en la solicitud de revisión y en los objetivos, historias y requisitos del manuscrito.
