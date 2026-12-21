# Registro de Circuncisiones de la Comunidad Sefardí de Tetuán (1881–1940)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25467494.svg)](https://doi.org/10.5281/zenodo.25467494)

**[Read in English (README.md)](README.md)**

## Descripción y Atribución de la Fuente

Este repositorio publica una transcripción abierta, asistida por inteligencia artificial, del registro de circuncisiones en dos volúmenes (hebreo / judeoespañol *haquetía*) llevado por el **rabino Yishaq Bar Vidal Ha-Serfaty** (ca. 1866–1941) para la comunidad judía sefardí de **Tetuán, Marruecos**, entre **1881 y 1940** (años hebreos 5641–5700):

- **Manuscrito original:** *Registro de circuncisiones de la comunidad sefardí de Tetuán* (1881–1940), R. Yishaq Bar Vidal Ha-Serfaty. Conservado en el **Museo Sefardí** (Toledo, España), signatura `Ed1P1GMV1`, n.º de registro `R. 15502, 15505`.
- **Repositorio digital y titular de las reproducciones:** **Biblioteca Virtual del Patrimonio Bibliográfico (BVPB)**, Ministerio de Cultura de España.
  - **Registro bibliográfico:** https://bvpb.mcu.es/es/consulta/registro.do?id=469476
  - **Volumen 1** (1880–1889 / inicios s. XX; 199 imágenes; 638 registros + 16 páginas de índice): https://bvpb.mcu.es/es/catalogo_imagenes/grupo.do?path=34936
  - **Volumen 2** (recoge los 638 registros del Vol. 1 y continúa hasta agosto de 1940; 429 imágenes; 2.737 registros + 42 páginas de índice): https://bvpb.mcu.es/es/catalogo_imagenes/grupo.do?path=34937

Las imágenes digitalizadas originales **no se redistribuyen** en este repositorio. Cada fila incluye el enlace directo (`bvpb_source_url`) a la página exacta en la BVPB para que genealogistas e historiadores puedan verificar cualquier lectura directamente sobre el manuscrito.

## Archivos Incluidos (`data/`)

Todos los archivos `.csv` están codificados en **UTF-8** (en Microsoft Excel, ábralos mediante *Datos → Desde texto/CSV → Origen del archivo: 65001 UTF-8* para visualizar correctamente los caracteres hebreos). También se incluyen archivos `.json` equivalentes.

- `data/tetouan_circumcisions_1881_1940_master.csv` / `.json`: Tabla maestra unificada (**3.375 filas**) que combina ambos volúmenes, cruzada con los índices alfabéticos y enriquecida con revisiones ampliadas de control de calidad.
- `data/tetouan_circumcisions_vol1_body.csv` / `.json` y `vol1_index.csv` / `.json`: Cuerpo (**638** filas) e índice alfabético (**644** filas) del Volumen 1.
- `data/tetouan_circumcisions_vol2_body.csv` / `.json` y `vol2_index.csv` / `.json`: Cuerpo (**2.737** filas) e índice alfabético (**2.582** filas) del Volumen 2.

## Limitaciones Paleográficas Conocidas

1. **Cursiva solitreo tenue en las páginas izquierdas:** Las páginas derechas (número de registro, nombre y apellido del niño) están escritas en letra hebrea clara y resultan muy fiables. Las páginas izquierdas enfrentadas (nombre del padre, *sandek* y observaciones) están en cursiva solitreo marroquí muy tenue y con traspaso de tinta; verifique siempre el nombre del padre en la imagen de la BVPB cuando `father_qa_checked` sea `False`.
2. **Ambigüedad en transliteración de apellidos:** La transliteración automática puede confundir apellidos sefardíes marroquíes gráficamente parecidos (por ejemplo, `וואעקנין` Ouaknin/Boaknin frente a `וואחניש` Wahnish; `ן׳ נאים` Benaim frente a `ן׳ חיים` Benhaim). Utilice siempre las columnas en hebreo como referencia principal.
3. **Números de margen recortados y comillas de repetición (`״`):** Se conservan literalmente y se señalan en la columna `notes`.

## Licencia y Contribuciones

- **Datos transcritos:** Publicados bajo licencia **CC0 1.0 Universal** (`LICENSE`) para libre uso, indexación y mejora por parte de investigadores y repositorios genealógicos.
- **Imágenes originales:** Todos los derechos y condiciones de uso de las reproducciones digitales pertenecen a la **BVPB (Ministerio de Cultura de España)** y al **Museo Sefardí**.
- **Correcciones:** Se agradecen *Pull Requests* e *Issues* indicando `volume`, `entry_number`, `body_scan` y la lectura verificada sobre la imagen de la BVPB.
