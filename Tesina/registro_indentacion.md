# Registro de normalización de sangría y alineación

Se tomó `EntregaFinal/proyectoTesinaECOGALLO_final.docx.docx` del commit `824a583`, idéntico byte por byte al Word adjunto. Se guardó una nueva copia en `Tesina/proyectoTesinaECOGALLO_indentacion.docx`.

## Ajustes

Se normalizaron **16 estilos** y las propiedades de sangría y tabulación de **7 niveles de numeración usados**. Las cantidades de la tabla distinguen los cambios directos de los que se heredan del estilo. Se centraron cinco imágenes flotantes respecto al área de texto, con sus tamaños originales.

| Elemento | Revisados | Con ajuste directo |
|---|---:|---:|
| Títulos nivel 1 | 24 | 19 |
| Párrafos de cuerpo | 141 | 62 |
| Extremos de los campos de índices | 2 | 2 |
| Entradas de índices | 124 | 124 |
| Títulos nivel 3 | 44 | 32 |
| Párrafos de lista | 83 | 61 |
| Títulos nivel 2 | 39 | 15 |
| Rótulos y fuentes | 43 | 2 |
| Párrafos de imagen | 7 | 4 |
| Párrafo mixto con figura | 1 | 1 |
| Tablas | 11 | 11 |
| Párrafos dentro de tablas | 294 | 0 |
| Viñetas escritas en tabla 2 | 7 | 7 |
| Referencias bibliográficas | 12 | 0 |

Los títulos empiezan en el margen y conservan su numeración y niveles. Los párrafos en bloque conservan su alineación anterior. Las listas automáticas sitúan la viñeta en 0.63 cm y el texto en 1.27 cm. Las referencias tienen sangría francesa de 1.27 cm. Las entradas de índice quedan a 0, 0.5 o 1 cm según el nivel, con tabulación derecha por puntos. Los separadores existentes entre número de capítulo y título se conservaron como tabuladores semánticos. No encontré espacios ni tabs de relleno al inicio de los párrafos editables que requirieran conversión.

Las 11 tablas se centraron con sangría cero. El ancho de su cuadrícula está entre 8668 y 8820 twips, dentro de los 8839 twips disponibles. Se conservaron los anchos, las columnas y su orden.

## Comprobación de integridad

- Se compararon los caracteres y controles de texto en orden de todos los XML de Word, incluido el texto de tablas, notas, pies, encabezados, cuadros de texto y códigos de campo. El manifiesto es idéntico. SHA-256 `a117620b0a316ccf046bb931be45a4abb8caa880996690b5ca7175ebc3cd26ac`.
- Se comparó el XML completo permitiendo solo propiedades de sangría, alineación, tabulaciones y posición horizontal de imágenes flotantes. Las partes de Word ajenas a esos cambios son idénticas byte por byte. La portada y las dos hojas de Autorizaciones también coinciden píxel por píxel en la exportación a 108 ppp.
- Los campos, resultados guardados, configuración de folios, enlaces, marcadores, recursos y límites de sección se conservaron. El Word de origen no traía marcas de revisión y el ajuste se guardó sin activarlas.

| Objeto | Antes | Después |
|---|---:|---:|
| Dibujos word | 13 | 13 |
| Contenedores vml | 1 | 1 |
| Tablas | 11 | 11 |
| Imágenes representadas en drawingml | 12 | 12 |
| Campos complejos | 139 | 139 |
| Campos simples | 0 | 0 |
| Hipervínculos de word | 143 | 143 |
| Marcadores de inicio | 182 | 182 |
| Marcadores de fin | 182 | 182 |
| Secciones | 13 | 13 |
| Saltos explícitos de página | 0 | 0 |
| Marcas de revisión | 0 | 0 |
| Rótulos seq figura | 8 | 8 |
| Rótulos seq tabla | 11 | 11 |
| Campos toc | 3 | 3 |
| Recursos de imagen | 12 | 12 |

## Paginación y mediciones

En LibreOffice, el documento pasó de **62 a 58 páginas** por la redistribución de las líneas. En los niveles 1 y 2, **54** títulos cambiaron de página física y **49** cambiaron de folio impreso. El PDF de Word adjunto tiene 60 páginas. La [tabla de mediciones](mediciones_indentacion.md) muestra los tres valores para cada título. Los índices conservan sus números guardados, por lo que corresponde comprobar la nueva paginación y actualizar los campos en Microsoft Word.

## Observaciones conservadas

- **Figura 2, §15.3.1.** El objeto flotante está anclado al párrafo sobre acceso. Se centró la imagen y se mantuvo la alineación del texto de ese párrafo. Su ancho de aproximadamente 18.0 cm supera el ancho de texto de 15.6 cm. Centrada, sobresale a ambos lados del área de texto. Se conservó su tamaño.
- **Tabla 2.** Siete viñetas son caracteres escritos. Se ajustaron su punto de inicio y la sangría de las líneas de continuación. Se conservó el espacio literal entre el símbolo y la primera palabra. Convertirlas en listas automáticas implicaría cambiar el texto.
- **Índice general.** Se conservó la cursiva en las entradas que ya la tenían, por ejemplo los subapartados del Apéndice C. También se conservó la numeración guardada.
- **§18 y Referencias.** La entrada añadida como `PlanificacionSprints.pdf` está al final de la lista y usa el nombre del archivo como autor. Su redacción y orden se conservaron.
- **Tabla 3.** Algunas rutas largas se parten entre líneas. Se conservaron todos los caracteres y la estructura de las columnas.

## Identificación de los archivos

- DOCX de partida, SHA-256 `806ef6c20a712e26910d5206e064d35b3115552be8c7f788242a7f60633cd85d`.
- DOCX normalizado, SHA-256 `d6ed8a3b2305aeae8a3211947557c4088ae484ba3f652508604b2cbcb2e7dfde`.
