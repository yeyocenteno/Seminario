# Registro de cambios · Pasada mínima

10 de diciembre de 2026 · Rama `revision-tesina` · Base `b679a57`.

| Sección | Antes | Después |
|---|---|---|
| Preliminares | Pie sin folio visible. El Contenido mostraba páginas físicas para los preliminares. | El pie muestra romanos minúsculos **i–xiv** desde Autorizaciones hasta Objetivos Específicos. La portada conserva el pie vacío. La Introducción reinicia en **1** y el cuerpo llega al **41**. Se conservaron los saltos de sección. |
| §15.2 · Arquitectura implementada | «corresponde a el commit» | «corresponde al commit». |
| §15.2.1 · Evolución arquitectónica | Relato del MVP y párrafo de trabajo «Si se conserva este antecedente…». | Se retiró el párrafo de trabajo y se dejó constancia neutral de la falta de evidencia sobre la existencia y el alcance del MVP, así como sobre los motivos de los cambios de Kotlin a Flutter y de FastAPI a Flask. Se conservó la comparación entre el diseño inicial y la implementación. |
| §15.1 y §18 · Hitos | El estado se remitía a confirmación de los autores. | Se indica qué evidencia no quedó documentada. Se conservaron las cinco fechas previstas y los artefactos identificados. No se asignaron estados de cumplimiento. |
| Apéndice C.2 | Marcador para insertar una captura. | **Figura 7** con `135622.png`, detalle del job. Debajo, **Figura 8** con `135640.png`, resumen y resultado. Cada figura tiene campo `SEQ Figura`, pie con fuente y una línea de identificación con repositorio, corrida n.º 31, rama y commit completo. |
| Índices | Campos poblados según la paginación anterior y seis figuras. | Se actualizaron los tres campos dinámicos. El Contenido tiene 104 encabezados y usa los folios romanos de preliminares y los arábigos del cuerpo. Los otros dos índices muestran 11 tablas y ocho figuras con sus folios comprobados. |

Los estados por hito, los motivos del cambio de tecnologías y la confirmación del MVP se trataron como campos sin completar. Los cambios de texto y las nuevas figuras conservan marcas de revisión. Los campos de índice y la numeración de sección se configuraron como propiedades activas de Word.

Se comparó la portada píxel por píxel en una exportación a 108 ppp y se comprobó que las dos imágenes insertadas coinciden byte por byte con el ZIP. Se verificaron las 56 páginas físicas en una exportación de LibreOffice, los pies de ambas figuras y la continuidad de la numeración. El orden y el XML del cuerpo fuera del alcance solicitado quedaron intactos. No se modificaron `main`, los originales, `eco-gallo` ni el Word institucional de autorizaciones. [Corrida n.º 31](https://github.com/fabi2309/eco-gallo/actions/runs/45423622239)
