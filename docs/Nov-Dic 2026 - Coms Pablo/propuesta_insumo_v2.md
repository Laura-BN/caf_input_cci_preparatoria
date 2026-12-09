# Propuesta de ajuste del insumo Evid+Recom (v2)

Documento de trabajo para acordar, sección por sección, el contenido del insumo a partir de los
comentarios de Pablo (diciembre de 2026). Primero el contenido; el formato del Word va al final.
Los notebooks no se tocan hasta aprobar la propuesta.

## Estado

| Sección | Estado |
|---|---|
| Estructura general | Acordada |
| 1. La operación en breve (resumen + justificación) | Aprobada (7 de diciembre de 2026) |
| 2. Evidencia, condiciones y preguntas para la evaluación | Aprobada (7 de diciembre de 2026) |
| 3. Cadena de impacto e indicadores | Aprobada (7 de diciembre de 2026) |
| 4. Implicaciones prioritarias para el diseño y la ejecución | Aprobada (7 de diciembre de 2026) |
| 5. Recomendación para explorar posible evaluación | Sin cambios (decisión de la usuaria) |
| Referencias | Sin cambios |

## Estructura del documento

- Título de la operación, sector y fecha (ya).
- 1. La operación en breve: resumen (ya) + justificación (nuevo).
- 2. Evidencia, condiciones y preguntas para la evaluación (ajuste).
- 3. Cadena de impacto e indicadores (nuevo).
- 4. Implicaciones prioritarias para el diseño y la ejecución (ajuste menor de la sección 2
  actual, con semáforo).
- 5. Recomendación para explorar posible evaluación (ya, sin cambios).
- Referencias (ya).

Decisiones generales:

- Se mantiene el criterio actual: las condiciones de las que depende el efecto van en la
  sección 2; los riesgos de ejecución, mantenimiento, licencias, predios, consulta y
  coordinación institucional van en la sección 4, que tiene prioridad.
- El paso 2 no cambia por ahora. Solo se revisará la selección de filas del 02.03 si, al probar
  con Palmas, faltan hallazgos.

## Sección 2. Evidencia, condiciones y preguntas para la evaluación

### Encabezado

- Línea de nivel de confianza y cobertura geográfica (ya).
- Frase fija, sin Azure: la evidencia es referencia de impactos posibles, no una predicción
  para la operación.

### Criterios para leer la evidencia

- Agrupar por resultado o mecanismo, no por estudio ni por fila; un hallazgo puede combinar
  varias filas.
- Entre 2 y 4 hallazgos, solo de resultados relacionados con los componentes que financia la
  operación.
- Clasificar cada hallazgo:
  - Resultado directo: cambio en la disponibilidad, calidad, capacidad, acceso o uso del bien o
    servicio financiado; se observa poco después de entregar el producto y depende sobre todo
    de la operación (por ejemplo, capacidad, confiabilidad e interrupciones en transmisión).
  - Resultado de segundo orden: efecto sobre comportamiento o bienestar (empleo, ingresos,
    salud, productividad, pobreza) que requiere eslabones que no dependen solo de la operación
    (adopción, mercados, servicios complementarios, otras inversiones).
- Orden: primero los directos.

### Estructura de cada subsección 2.x (título = el resultado)

1. Tipo de resultado: directo o de segundo orden; si es de segundo orden, en una frase los
   eslabones adicionales que requiere.
2. Qué dice la evidencia (300–600 caracteres): hallazgo con contexto (país, intervención),
   solidez (experimental, cuasiexperimental, correlacional) y límites de traslado, con citas.
   Cifras solo si son relevantes, con su contexto y como máximo 1 o 2 por hallazgo.
3. Condiciones para que el efecto se materialice (250–500 caracteres): por qué cada condición
   es necesaria en esta operación. Temas: focalización, escala e intensidad,
   complementariedades (mercados, insumos, crédito), última milla, uso o adopción, calidad del
   servicio, equidad y género, efectos negativos documentados.
4. Qué conviene verificar durante la evaluación: 3 o 4 preguntas concretas, respondibles en la
   misión o en la revisión documental. Sin preguntas vagas ni de riesgos de ejecución (van en
   la sección 4).

### Anclaje en el IDO (aprobado)

1. Partes del IDO que Azure lee al redactar esta sección (el "mensaje" que le envía el
   notebook): hoy recibe ficha, objetivo, intervención, 2.2 descripción y 2.3 negocio
   potencial; se agregan 2.1 antecedentes (el problema) y 3 justificación y beneficios (para
   saber qué condiciones ya prevé la operación). Las 4.1 y 5.1 (riesgos) no se envían aquí:
   se usan solo en la sección 4, para no mezclar condiciones del efecto con riesgos de
   ejecución.
2. Cada hallazgo lleva el campo `componentes`: los componentes del IDO con los que se
   relaciona, como figuran en el IDO. Si no se relaciona con ninguno, no entra. Campo de
   revisión, no va al Word.
3. Qué dice la evidencia: la evidencia sale solo de las filas del repositorio; el límite de
   traslado se explica contrastando el estudio con la operación (país, escala, tipo de
   intervención, población). Sin magnitudes atribuidas a la operación.
4. Condiciones: cada una dice qué prevé ya la operación y qué no se precisa ("La operación
   prevé X; no se precisa Y"). Solo se afirma que algo no está previsto si se envió la sección
   donde debería estar; si la sección trae texto de plantilla, se dice que no hay información.
5. Preguntas: nacen de la distancia entre la condición y el IDO. Si el IDO no dice nada, se
   pregunta si existe; si lo menciona sin detalle, se pregunta por lo concreto (criterio,
   escala, responsable, ubicación). Cada pregunta nombra un elemento real de la operación
   (componente, obra, lugar o cifra).
6. Campo de control `anclaje_ido`: por cada condición, la frase del IDO en que se apoya; se
   verifica localmente como las citas. No va al Word.
7. Redacción: no se menciona "el IDO", "el repositorio" ni "la fila"; se escribe "la operación
   prevé...".

### Decisiones tomadas

- Mantenimiento: se mantiene el criterio; va solo en la sección 4.
- Confianza y cobertura: una línea general al inicio de la sección.
- Extensión total del documento: de unas 3 páginas a unas 4 o 5.

### Columnas del CSV del 03.02

Las 58 columnas que vienen del paso 2 y del 03.01 no cambian. De las 14 propias del 03.02:

- Se conservan (9): `huella_mensaje_seccion1`, `resumen_operacion`, `subtitulo_sector`,
  `cobertura_geografica`, `referencias`, `origen_seccion1`, `nivel_confianza`,
  `detalle_confianza`, `referencias_no_localizadas`.
- Salen (5): `titulo_impactos`, `introduccion_impactos`, `impactos`, `titulo_consideraciones`,
  `consideraciones_diseno`.
- Entran (2): `hallazgos` (lista en JSON; cada hallazgo con `titulo`, `tipo_resultado`,
  `eslabones_adicionales`, `componentes`, `evidencia`, `condiciones`, `anclaje_ido` y
  `preguntas`) y `anclajes_no_localizados` (control local).
- Total: de 72 a 69 columnas. Leen estas columnas el 03.03 (para no repetir) y el 03.04 (Word),
  que se ajustan después.

## Sección 3. Cadena de impacto e indicadores

- Tabla con los niveles de la guía de teoría de cambio: Productos, Resultado inicial,
  Resultado intermedio, Resultado final (los mismos del 04.02 y 04.06). Por cada vía, una fila
  con los eslabones y debajo una fila con sus indicadores.
- Una vía por hallazgo de la sección 2. Hallazgo directo en producto o resultado inicial; de
  segundo orden en intermedio o final. Los productos son los componentes del campo
  `componentes`.
- Entre 8 y 12 indicadores, en este orden de preferencia: IAD del IDO, otro IAD oficial,
  propuesto. Etiquetas: "IAD n · en IDO", "IAD n · sugerido", "Propuesto" (y "(condición)" si
  mide una condición crítica). Cada IAD en el eslabón que realmente mide. Sin línea de base ni
  metas.
- Controles locales: Azure da solo el ID del IAD; nombre y unidad salen de
  `data/raw/NEW Indicadores de Aportes al Desarrollo.xlsx`; la etiqueta "en IDO" sale de leer
  la sección 3 del IDO.
- Decisiones tomadas: va en el cuerpo del documento (no en anexo); sin fila de condición entre
  eslabones (las condiciones están en la sección 2 y en los indicadores marcados "(condición)").
- Se produce en un notebook nuevo entre el actual 03.02 y el 03.03, que lee los hallazgos del
  03.02, la sección 3 del IDO y la lista oficial de IADs.

## Sección 1. La operación en breve

Basada en la sección 5 ("Justificación") del Prompt.docx de Pablo, con tres ajustes acordados:
va dentro de la sección 1, es más corta y limita las condiciones a dos.

- Resumen (ya, 400–800 caracteres): qué financia, país, monto, ejecutor y componentes.
- Subtítulo: "¿Por qué esta operación puede generar desarrollo y por qué CAF debería
  financiarla?".
- Justificación (500–900 caracteres, un párrafo en prosa), argumento integrado que conecta:
  1. el problema o la restricción de desarrollo (2.1 y 3 del IDO);
  2. la intervención financiada y el mecanismo principal (de los hallazgos de la sección 2,
     sin repetirlos);
  3. los resultados razonablemente esperables (primero los directos; los de segundo orden como
     potenciales, coherente con la cadena de la sección 3);
  4. las condiciones críticas (máximo dos, las de más peso en la sección 2);
  5. el papel y la adicionalidad de CAF.
- Adicionalidad de CAF, sin inventar: casillas de Adicionalidad o Rol catalítico marcadas en
  la sección 3 del IDO; o lo que el IDO diga en el texto (cliente nuevo, CT, operaciones
  anteriores, movilización de recursos). Si no hay sustento, se dice en una frase y se señala
  qué debería precisarse (regla de Pablo). El alineamiento con las agendas marcadas se puede
  mencionar, pero como alineamiento, no como adicionalidad.
- Revisión del 7 de diciembre: solo 3 de 13 IDOs PPI marcan casillas de Adicionalidad o Rol
  catalítico (Palmas, San Jacinto, OSE 4.0); las agendas vienen marcadas en todos.
- Sin citas ni cifras de estudios, sin lista de beneficios y sin mencionar "el IDO".
- Se redacta al final, como campo `justificacion` del notebook de Implicaciones (última llamada
  a Azure), que pasa a recibir también los hallazgos, la cadena y la sección 3 del IDO.

## Sección 4. Implicaciones prioritarias para el diseño y la ejecución

Se mantiene del 03.03 actual: criterio de qué entra (riesgos técnicos, financieros, de
contratación y ejecución; mantenimiento y sostenibilidad; licencias, predios y consulta;
coordinación institucional; lecciones de proyectos anteriores), prioridad sobre la sección 2,
semáforo (Prevista/Parcial/Ausente × Alta/Media/Baja, máximo 3 rojos), `vacios_ido` y fuentes
(columna S del repositorio; 2.2, 2.3, 3, 4.1 y 5.1 del IDO).

Se toma de la sección 4 del prompt de Pablo:

- Título "Implicaciones prioritarias para el diseño y la ejecución".
- Títulos de bloque sugeridos (3 o 4, los que apliquen): diseño técnico y focalización;
  arreglos institucionales y gobernanza; implementación y gestión de riesgos; operación,
  mantenimiento y sostenibilidad; participación, inclusión y salvaguardas; datos, monitoreo y
  gestión adaptativa.
- Filtro: solo recomendaciones materiales, controlables, oportunas y concretas.
- No repetir condiciones, preguntas ni cadena: el notebook recibe las secciones 2 y 3 ya
  redactadas.
- En cada recomendación, qué hacer y quién (ejecutor, CAF o misión); sin cuándo ni cómo se
  comprueba.
- Si la justificación indica que la adicionalidad de CAF no está sustentada, puede entrar una
  recomendación para precisarla en el DEC, con su semáforo.

No se toma: la estrategia de evaluación (sección 6 de Pablo) ni los anexos de preguntas
consolidadas e indicadores con línea de base.

CSV: se mantienen `bloques`, `vacios_ido` y conteos del semáforo; se agrega `justificacion`.

## Plan de implementación (por acordar)

El paso 2 no cambia. Orden propuesto del paso 3, cada notebook probado con Palmas antes de
seguir:

| Notebook nuevo | Antes | Cambio |
|---|---|---|
| 03.01 datos del IDO | 03.01 | Sin cambios |
| 03.02 evidencia, condiciones y preguntas | 03.02 | Se reescribe el esquema y las instrucciones |
| 03.03 cadena de impacto e indicadores | (nuevo) | Lee hallazgos, sección 3 del IDO y lista de IADs |
| 03.04 implicaciones y justificación | 03.03 | Ajuste de instrucciones y nuevo campo `justificacion` |
| 03.05 Word del insumo | 03.04 | Nuevo orden de secciones; formato al final |
| 03.00 ejecutar todo | 03.00 | Nueva lista de notebooks |

También se actualizan el README y las carpetas de `data/interim/3. Insumo Evid+Recom/`.

## Avance de la implementación

### 03.02 (7 de diciembre de 2026)

- Hecho: `03.02_evidencia_condiciones.ipynb` (antes `03.02_seccion1_evidencia.ipynb`), salida
  `03.02_evidencia_condiciones/idos_evidencia.csv`. La huella y el origen se llaman
  `huella_mensaje_evidencia` y `origen_evidencia` (no `..._seccion1`, para no chocar con las
  columnas `..._seccion2` del 03.03). Salida máxima de Azure: 12.000 tokens.
- Prueba con Palmas: esquema válido; citas, referencias y anclajes localizados; condiciones con
  "la operación prevé X; no se precisa Y" y preguntas que nombran elementos de la operación.
- Hallazgo de la prueba: Palmas llega con una sola fila (43, información climática). El 02.03
  asigna candidatas por un solo gran sector (Palmas = ACCIÓN CLIMÁTICA: filas 26, 43, 46), y el
  repositorio sí tiene filas para sus otros componentes (40 zonas verdes urbanas, 44
  infraestructura verde e inundaciones, 45 áreas protegidas, 9 y 24 agua y residuos). Las
  operaciones multicomponente quedan con evidencia de un solo componente. Pendiente de decidir.
- Mientras no se ajusten, el 03.03, el 03.04 y el 03.00 no corren (buscan el archivo anterior).

### 03.03 cadena (7 de diciembre de 2026)

- Hecho: `03.03_cadena_indicadores.ipynb` (nuevo), salida
  `03.03_cadena_indicadores/idos_cadena.csv`. Renombrados: `03.03_seccion2_implicaciones` →
  `03.04_implicaciones_justificacion` y `03.04_word_insumo` → `03.05_word_insumo` (contenido
  aún sin ajustar).
- IAD del IDO: se reconocen por el nombre oficial y, de respaldo, por el número (descartado si
  la línea trae el nombre de otro IAD). Motivo: muchos IDOs escriben el IAD sin número, con
  numeración propia ("N1") o con número equivocado (Caranavi: "53" con el nombre del 351).
- Corrida con los 13 IDOs: 12 cadenas de 9 a 12 indicadores, controles en orden; OSE 4.0 sin
  cadena por no tener hallazgos. Predominan los indicadores propuestos en resultados
  intermedios y finales, como se anticipó (la lista oficial cubre sobre todo productos y
  beneficiarios).

### 03.04 implicaciones y justificación (7 de diciembre de 2026)

- Hecho: `03.04_implicaciones_justificacion.ipynb` (antes `03.03_seccion2_implicaciones`),
  entrada `idos_cadena.csv`, salida `03.04_implicaciones_justificacion/idos_implicaciones.csv`.
  Una sola llamada redacta las implicaciones y el párrafo de justificación (12.000 tokens).
- Se mantienen el criterio, el semáforo y las reglas de citas. Se agregan los bloques sugeridos,
  el filtro (material, controlable, oportuna, concreta), "qué hacer y quién" y el "no repetir"
  ahora con las condiciones, preguntas y cadena del 03.02 y el 03.03.
- Adicionalidad: campo `fuente_adicionalidad` (casillas, texto o sin sustento). Las casillas
  marcadas se leen localmente desde "Rol catalítico" en la sección 3; si Azure dice "casillas"
  y no hay ninguna, se avisa. Si no hay sustento, una viñeta recomienda precisarlo.
- Corrida con los 13 IDOs: justificaciones de 742 a 858 caracteres; adicionalidad por casillas
  en San Jacinto, OSE 4.0 y Palmas, por texto en los demás; citas localizadas. 12 de 13 llegan
  al tope de 3 rojos: revisar si el semáforo resulta demasiado severo.

### 03.05 Word (7 de diciembre de 2026)

- Hecho: `03.05_word_insumo.ipynb` lee `idos_implicaciones.csv` y arma el nuevo orden: 1 resumen
  y justificación; 2 hallazgos 2.x (tipo de resultado, evidencia, condiciones, preguntas) con la
  confianza en nota al pie y la frase fija; 3 tabla de la cadena; 4 implicaciones con semáforo;
  5 Sí/No del paso 2; referencias. IDOs sin hallazgos (OSE 4.0): frase fija en 2 y 3.
- `03.00` actualizado para correr del 03.01 al 03.05. Formato fino pendiente.
