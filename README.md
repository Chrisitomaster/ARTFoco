# ART Rápida — generador de ART para Foco Prevención

App de un solo archivo (`ART.html`) para armar el **Análisis de Riesgos de la Tarea** en segundos
y después copiarlo campo por campo dentro de la app **Foco Prevención**.

Obra: Condominio Alberto Fuchslocher, Osorno.

## La idea

En vez de escribir el ART entero cada mañana, se parte por **quién trabaja hoy**:

```
personas presentes → sus labores → peligros (01, 02, 04, 12…) → medidas de control + RCO + checklist
```

Si alguien falta, su labor sale del ART y con ella sus peligros y sus riesgos críticos.
Si alguien hace hoy una labor que normalmente no hace, se activa como "parcial" con un toque.

## Uso diario (3 minutos)

1. **Paso 1 · Datos** — fecha, partida, área de trabajo, charla de seguridad. Tres campos se
   autocompletan si los dejas vacíos (lo que escribas a mano manda, y un botón vuelve al automático):
   - **Trabajo a realizar** (2000): el nombre de cada labor de la cuadrilla.
   - **Nombre del proceso o instructivo** (2000): los procesos principales del día, uno por etapa,
     y entre paréntesis las labores de las etapas acopladas. Las etapas solo de base no entran.
     La v20 borró una vez el texto corto que había quedado escrito de antes (en el borrador y en
     los ART del historial), porque tapaba al automático.
   - **Tema a tratar** (100): *Correcto uso de EPP en obra* más el riesgo principal del día, que es
     el primer RCO en Sí en este orden: 3 carga suspendida, 1 altura, 19 vanos y shaft, 4 y 5
     conducción y maquinaria, 6 hombre-máquina, 8 eléctrico, 9 bloqueo, 2 caída de materiales,
     18 herramientas, 10 sustancias, 15 incendio. Con ventanas sale el arnés en altura; con izaje,
     *nadie bajo carga suspendida en maniobras de izaje*.
2. **Paso 2 · Cuadrilla** — toca a los presentes. Bajo cada uno aparecen sus labores: naranjas
   las principales, con borde las parciales. Botón *Misma cuadrilla que la última* para repetir.
3. **Paso 3 · Revisión** — etapas ya armadas y numeradas, con sus peligros. Se pueden reordenar (↑↓),
   quitar (✕), agregar a mano, y tocar `+ peligros` para sumar o sacar peligros de una etapa.
   Debajo van el checklist previo (SÍ/NO/N-A con observación) y los 19 RCO ya precargados.
4. **Paso 4 · Salida** — dos modos:
   - **Campo por campo**: cada tarjeta lleva la etiqueta exacta de Foco Prevención y un botón
     *Copiar*. Al copiar queda en verde, así no se pierde el hilo al saltar entre las dos apps.
     Las etapas vienen **comprimidas, una por acordeón**: se abre solo la que se está pasando a
     Foco y el resto queda fuera del camino. Dentro de cada una: el texto de la etapa (editable,
     con contador de 2000 caracteres y botón *Copiar texto de la etapa*), los peligros a
     seleccionar y las medidas a marcar. *Restaurar* devuelve el texto original del catálogo.
     Arriba hay *Copiar las N etapas*, *Abrir todas* y *Cerrar todas*.
   - **Texto completo**: todo el ART en un bloque, para copiar, compartir o guardar.

**Editar el texto de una etapa** cambia solo ese ART; el catálogo de labores queda intacto. Para
cambiarlo de forma permanente hay que hacerlo en la pestaña **Labores**.

**El texto oficial de las 13 preguntas previas** está dentro de la app: bajo cada pregunta hay una
viñeta *texto oficial de la pregunta* que despliega el enunciado completo tal cual aparece en
Foco Prevención, en letra chica. Está tanto en el paso de revisión como en la salida.

## Comentarios fijos de las etapas previas

Siete preguntas traen un comentario que se repite en todos los ART y se carga solo:

| # | Pregunta | Comentario |
|---|---|---|
| 1 | Área de trabajo en condiciones | Se coordina orden y aseo para mantener las buenas condiciones durante la jornada. |
| 3 | Estados de emergencia | Se considera evacuación a zonas seguras ante sismos, incendio estructural y condiciones climáticas adversas. |
| 4 | EPP específico | Se usa arnés de seguridad con doble cabo de vida, máscara respirador doble vía de medio rostro y careta facial. |
| 5 | Personal capacitado | Personal cuenta con inducción de obra vigente y capacitación en trabajos en altura, uso de herramientas eléctricas y manejo manual de carga. |
| 6 | Herramientas manuales | Herramientas manuales presentarán los códigos de colores del mes correspondiente. |
| 10 | Andamios y plataformas | Se habilita el tránsito a andamios siempre que presenten tarjeta que lo autorice. |
| 12 | Herramientas eléctricas | Herramientas y extensiones revisadas por el depto. de mantención de obra, con código de color del mes; se retira de uso toda la que no lo presente o tenga el cable dañado. |

La **pregunta 2** se deja sin comentario fijo a propósito: la llenan las labores del día con los
productos que se van a usar (silicona, Sikatop 107 Seal, mortero EIFS). Si no hay químicos en la
jornada, queda vacía.

Se editan en **Peligros → Comentarios fijos de las etapas previas**, y en el paso de revisión se
pueden cambiar solo para esa jornada sin alterar el fijo.
5. **Guardar en historial** para poder reusarlo otro día.

## Las 4 pestañas de mantención

| Pestaña | Para qué |
|---|---|
| **ART** | El del día (los 4 pasos de arriba) |
| **Personal** | Nómina por **iniciales** y cargo, y qué labores hace cada uno (principales / parciales). El RUT es un campo opcional que queda solo en el teléfono |
| **Labores** | Cada labor: su texto, su grupo, su orden, sus peligros y qué fuerza en el checklist |
| **Peligros** | Catálogo numerado igual que Foco (01 Golpeado contra, 04 Caída de Altura, …) con sus medidas de control |
| **Historial** | ART guardados: copiar de nuevo o reusar como borrador |

Las labores marcadas **BASE** entran siempre: ingreso a obra, traslado, orden y aseo, retiro de obra.

## Grupos: varias labores en una sola etapa

El campo "Etapas de desarrollo del trabajo" de Foco acepta **2000 caracteres**, no 100. Eso permite
acoplar labores relacionadas en una sola etapa en vez de gastar un casillero por cada una.

Las labores del mismo **grupo** se juntan: el texto encadena sus descripciones y los peligros son
la unión de todos. Los grupos que vienen armados:

| Grupo | Labores que acopla |
|---|---|
| Accesos y desplazamientos en obra | ingreso a obra + traslado y escaleras + retiro de obra |
| Movimiento, instalación, reparación y sellado de ventanas | traslado + instalación + cambio de termopaneles + reparación de PVC + cuadratura y funcionamiento + sellos en altura + sellado en primeros pisos |
| Corte y carpintería con herramientas | corte con esmeril + carpintería en madera |
| Demolición y pulido de hormigón, reparación, estanqueidad e impermeabilización de rasgos | pulido + demolición con cango + pruebas de estanqueidad + Sikatop 107 Seal + albañilería |
| Orden, aseo y limpieza | limpieza de ventanas y celosías + orden y aseo (o el aseo detallado) |

Ventanas y rasgos van en **una etapa cada uno** porque en Foco las medidas de cada peligro se marcan
una vez por etapa, y 01, 02, 03, 18 y 27 están en casi todas. Con la cuadrilla de un día normal
(todos menos A.C y C.F, con la albañilería activada) eso bajó el ART de **9 etapas a 5**, de 94
peligros a seleccionar a 58 y de **435 medidas a marcar a 268**, con los mismos peligros, RCO y
etapas previas que antes. El consolidado con el izaje queda en **8 etapas**.

**Resumen automático:** cuando el texto completo de una etapa no cabe en los 2000 caracteres, cada
labor pasa a su resumen (campo `breve`: antes, durante y después en una línea). Pasa hoy con las
etapas de ventanas y de rasgos, que llegan a 1920 y 1159 caracteres. El encabezado lo indica con
*(resumido)*. Si ni el resumen cabe, quedan solo los nombres de las labores.

## Detalle de cada etapa

Cada labor lleva un campo `detalle` con la descripción de **antes, durante y después**, que es lo
que el formulario pide explícitamente ("el responsable debe indicar las etapas principales — antes,
durante y después del trabajo"). Ese texto es el que se pega en Foco.

Con el detalle activado y la cuadrilla completa, las 7 etapas usan entre **562 y 1429 caracteres**
de los 2000 disponibles. Sin detalle, entre 32 y 211.

En el paso de revisión hay un segundo interruptor, **Con antes, durante y después / Solo el
título**, para bajar el nivel de detalle sin tocar el catálogo. Cuando se acoplan varias labores,
el texto las numera —`1) … 2) …`— para que se lea la secuencia.

Los encabezados de la app siempre muestran el **título corto** y el largo del texto
(`1429 car. · 13 peligros · …`); el texto completo está dentro del acordeón, editable. El detalle
de cada labor se edita en **Labores → Editar → Detalle**.

En el paso de revisión hay un interruptor **Etapas acopladas por grupo / Una etapa por labor** para
cambiarlo en el momento, sin tocar el catálogo. Los grupos se crean y se editan en **Labores →
Editar → Grupo**, incluido *+ grupo nuevo*.

Al quitar una etapa acoplada se quitan todas sus labores, y cada una se puede devolver por separado
desde la lista de *Quitadas*.

## Partidas: ventanas, consolidado y solo izaje

En el **Paso 1**, bajo la fecha, se elige qué cubre el ART:

| Opción | Qué entra |
|---|---|
| **Ventanas** | Lo de siempre. Es la opción por defecto y da exactamente el mismo ART que antes. |
| **Ventanas + izaje** | El consolidado: las labores de la cuadrilla de ventanas más las del izaje, en un solo ART. |
| **Solo izaje** | Solo el desarme de la instalación de faena con camión pluma, más las labores de base. |

Las labores de izaje no las activa una persona: entran todas al elegir una opción con izaje, y se
quitan o devuelven una por una ahí mismo, en el Paso 1 (por ejemplo, el traslado del generador si
ese día no va). Al pasar a una opción con izaje se marca *Gestión del cambio*, que se puede desmarcar.

Con la cuadrilla completa, el consolidado da **8 etapas** de las 13 que acepta Foco.

### Partida de izaje con camión pluma

Equipo y operador son subcontratados; desenergizar y desconectar contenedores y generador lo hace el
área responsable, no esta cuadrilla.

| Etapa | Labores | Peligros |
|---|---|---|
| Preparación de la maniobra de izaje | habilitación y segregación del radio, permiso, rigger único · posicionamiento y estabilización del camión pluma | 01 02 03 21 23 28 |
| Izaje, traslado y descarga de contenedores | aparejamiento e izaje · traslado con señalero a pie · descarga en destino | 01 02 05 07 18 20 21 23 27 |
| Traslado e instalación de generador | etapa propia | 10 19 20 24 28 30 |

- **RCO**: el izaje enciende 2, 3, 4, 5, 6, 8, 9, 10 y 15. **No** enciende la 18 (las herramientas
  portátiles las usa otra cuadrilla con su propio ART) ni la 19 (el 03 es subir y bajar del camión,
  no vanos ni shaft). En *Solo izaje* las labores de base heredan esa exclusión; en el consolidado
  la 18 y la 19 siguen encendidas por ventanas.
- El peligro **07 Colisionado por** ahora enciende la RCO 4.
- **Etapas previas**: el izaje pone SÍ en 7 (interferencias), 8 (permiso), 9 (bloqueo, por el
  generador), 11 (elementos de izaje) y 13 (equipos mayores), con sus comentarios. En *Solo izaje*
  no se cargan los comentarios fijos de ventanas de las preguntas 4, 5, 6, 10 y 12 (arnés,
  capacitación en altura, herramientas, andamios), y la 6 y la 12 parten en N/A: la cuadrilla del
  camión pluma no usa herramientas.
- **Personal**: tres entradas de subcontrato —Operador camión pluma, Rigger / señalero y Conductor
  camión— que solo aparecen en el Paso 2 cuando hay izaje, para que firmen.

Las medidas de los peligros **19, 20, 21, 23 y 24** están transcritas del selector de Foco del
29/10/2026, con sus erratas. Ojo: las del **20 Caída de carga suspendida** hablan solo del estado y la
compatibilidad de los elementos de izaje; que nadie quede bajo la carga se marca en el **23**
(*Segregar el área de trabajo carga y descarga de materiales*, *Habilitar señalero y/o paletero*) y
está escrito en el texto de las etapas de izaje y descarga.

Si la fábrica trae un peligro sin medidas y el usuario se las carga en **Peligros → Editar**, una
actualización del catálogo no las pisa.

## Partida cargada: instalación de ventanas

| # | Labor | Quién |
|---|---|---|
| BASE | Ingreso a obra · Traslado y desplazamiento por escaleras · Orden y aseo · Retiro de obra | todos |
| 10 | Traslado, movimiento y distribución de ventanas y elementos pesados | M.N, A.T, A.O |
| 20 | Instalación de ventanas: rotomartillo y atornillador inalámbrico, nivel láser | C.R, F.A, C.Ñ · (A.T parcial) |
| 22 | Cambio de termopaneles con cartonero, espátula y cinta doble contacto | C.R, F.A, C.Ñ, A.T, M.N, A.O |
| 23 | Reparación de PVC: retiro de siliconas, masilla mágica con catalizador, lija y pintura en spray | C.R, F.A, C.Ñ, A.T, M.N, A.O |
| 24 | Cuadratura, aplomo, reinstalación y funcionamiento de ventanas con atornillador | C.R, F.A, C.Ñ, A.T, M.N, A.O |
| 30 | Sellos exteriores **en altura** con pistola calafatera y silicona | C.R, F.A, C.Ñ |
| 40 | Corte de tornillos, enfierradura y rasgos con esmeril angular | A.T |
| 50 | Carpintería en madera: sierra circular, serrucho, tizador | A.T |
| 60 | Pulido de rasgos con pulidora de hormigón | Canguero-pulidor |
| 61 | Demolición y picado de hormigón con cango en rasgos, muros y losas: rectificación de rasgos, búsqueda de filtraciones, destape de cañerías y alcantarillado | Canguero-pulidor |
| 70 | Pruebas de estanqueidad: cinta de aluminio y llenado de agua | A.C, C.F |
| 75 | Impermeabilización con Sikatop 107 Seal, mezclador eléctrico y brocha | M.N, A.T, C.F |
| 80 | Rectificación de rasgos y albañilería EIFS | M.N (parcial — hoy nadie fijo) |
| 89 | Aseo, limpieza y orden con escoba: materiales, cortantes y residuos que liberan polvo | M.N, A.T, A.O |

**Reparación de ventanas** (22 a 24) entra todos los días con quienes la hacen, dentro de la etapa
de ventanas.
El cambio de termopaneles en pisos superiores se hace **desde el interior** del departamento o del
área común: el riesgo es el vano abierto y la caída del vidrio hacia abajo (03 y 27, con el área
inferior segregada), no la caída de altura con arnés.

**Aseo detallado** (89): cuando hay un jornal o A.T presente, **reemplaza** al orden y aseo de
base, que ya está contenido en él (juntos pasarían los 2000 caracteres de la etapa). Los días sin
ellos, y en el ART solo de izaje, vuelve el de base.

Las labores nuevas se sumaron a la nómina del teléfono al actualizar a la v21, sin quitar nada y
solo a las personas de fábrica que siguen con su nombre. Un borrador que ya estaba en curso no
cambia: hay que desmarcar y volver a marcar a esas personas en el Paso 2.

Cargos: M.N jornal · A.T ayudante de carpintero · C.R, F.A y C.Ñ ventaneros · M.P maestra
polifuncional · canguero-pulidor (nombre genérico hasta cargar sus iniciales en Personal) · A.C y
C.F por definir. **A.O** (jornal pulidor) quedó **inactivo** en la v23: no aparece en el Paso 2 ni
cuenta en el ART aunque haya quedado marcado en un borrador, y se puede reactivar en Personal.
Las filas de arriba que lo nombran son lo que hacía mientras estaba activo.

**Canguero-pulidor:** pule y demuele con cango todo lo de rasgos de ventanas y puertas ventana,
y pica hormigón en muros y losas para buscar filtraciones o destapar alcantarillado. Las dos
labores entran todos los días con él. Su EPP —traje Tyvek, máscara full face o media careta con
filtros P100 según el caso, y antiparras— va en el texto de las dos labores y en el comentario de
la etapa previa 4. Las aguas servidas se cubren con los peligros 10 y 30, porque Foco no tiene un
peligro biológico, y el texto pide guantes de nitrilo y lavado de manos.

Los únicos con trabajo en altura son **C.R**, **F.A** y **C.Ñ**, así que el RCO N°1 (caída por
trabajos en altura) solo se enciende cuando alguno de los tres está marcado presente.

## Catálogo de peligros

Están cargados los **31 de Foco Prevención**, con su numeración exacta. De esos, **18 se usan**
en la partida de instalación de ventanas:

| N° | Peligro | Dónde aparece |
|---|---|---|
| 01 | Golpeado contra | todas |
| 02 | Caída mismo Nivel | todas |
| 03 | Caída Distinto Nivel | todas menos ingreso y retiro |
| 04 | Caída de Altura | solo sellos exteriores |
| 05 | Aprisionamiento | movimiento de ventanas, instalación |
| 06 | Atrapamiento | instalación, corte, carpintería, pulido, impermeabilización, albañilería |
| 08 | Contacto con fuentes de calor | corte con esmeril |
| 09 | Contacto con elementos corto punzante | movimiento, instalación, corte, carpintería, estanqueidad, aseo, albañilería |
| 10 | Contacto con sustancias peligrosas | sellos (silicona), impermeabilización, albañilería |
| 11 | Intoxicación | sellos, impermeabilización |
| 12 | Exposición a Sílice | instalación, corte, pulido, albañilería |
| 13 | Exposición a Ruido | instalación, corte, carpintería, pulido, albañilería |
| 15 | Exposición a vibraciones | instalación, corte, pulido, albañilería |
| 17 | Proyección de partículas | instalación, corte, carpintería, pulido, impermeabilización, albañilería |
| 18 | Sobreesfuerzo | todas menos ingreso y retiro |
| 27 | Caída de materiales | todas menos ingreso y retiro |
| 28 | Contacto Eléctrico | instalación, corte, carpintería, pulido, impermeabilización, albañilería |
| 30 | Contaminación Ambiental | impermeabilización, albañilería, aseo |

La partida de izaje suma seis más:

| N° | Peligro | Dónde aparece |
|---|---|---|
| 07 | Colisionado por | traslado de contenedores en camión |
| 19 | Incendio | generador |
| 20 | Caída de carga suspendida | izaje, descarga, generador |
| 21 | Choque o volcamiento | posicionamiento de la pluma, izaje, traslado, descarga |
| 23 | Interacción hombre maquina | habilitación del área, izaje, traslado, descarga |
| 24 | Liberación descontrolada de energía | generador |

Los que quedan (14, 16, 22, 26, 29, 31) existen en la app para que la numeración calce con Foco,
pero **sin medidas de control** porque no aplican a ninguna partida (radiación UV, inmersión,
derrumbes, tronaduras, humos metálicos, flora y fauna). El 25 (planchón en túneles) se quitó a pedido
del supervisor. Si alguna vez se necesita uno, se le escriben las medidas en **Peligros → Editar**;
mientras tanto, si se selecciona uno vacío la app avisa en el paso de revisión.

**Origen de las medidas de control:** todas están transcritas del propio selector
"Seleccione elementos" de Foco Prevención, así que el texto calza palabra por palabra con lo que
hay que marcar. No queda ninguna medida redactada a mano.

## Cómo se ve la salida de una etapa

Cada etapa produce las tres columnas que pide el formulario:

1. **Etapa** — el texto breve de la labor (máx. 100 caracteres)
2. **Identificación de peligros y riesgos** — `01.Golpeado contra, 02.Caída mismo Nivel, …`
3. **Medidas de control operacional** — agrupadas por peligro, con casilla para ir marcando:

```
04.Caída de Altura
   [ ] Mantener protegidas con barreras duras trabajos en altura
   [ ] Uso de arnés de seguridad con dos cabos de vida, 100% amarrado a un punto fijo
   [ ] Verificar que cuente con línea de vida independiente o punto de anclaje
   [ ] Verificar que plataforma de trabajo cuente con la tarjeta verde de aprobado
```

El botón *Copiar* de esa tarjeta entrega el mismo contenido en el formato de una línea que usa
Foco (`04.Mantener protegidas…,04.Uso de arnés…`), por si conviene pegarlo en vez de marcarlo.

El texto de medidas se genera con el mismo formato del documento impreso:

```
01.Coordinación de trabajos con mas de una persona en traslado de materiales,01.Mantener distancia segura…
```

## Temas de la charla diaria

El campo "Indicar tema a tratar" trae un catálogo de **61 temas** en 10 categorías, todos bajo los
100 caracteres que acepta Foco y orientados a la partida: altura, esmeril, silicona, Sikatop,
sílice, manejo de ventanas.

| Categoría | Temas |
|---|---|
| EPP | 10 |
| Trabajo en altura | 7 |
| Herramientas | 7 |
| Manejo de carga y ergonomía | 5 |
| Sustancias y medio ambiente | 6 |
| Salud ocupacional | 5 |
| Orden, aseo y entorno | 5 |
| Emergencias | 6 |
| Conducta y factores humanos | 5 |
| Riesgos críticos (RCO) | 5 |

En el **Paso 1**, con la charla en "Sí", aparecen dos botones:

- **Sugerir tema** — elige uno que no se haya usado nunca, mirando los ART del historial. Cuando se
  agotan los 61, recicla entre los diez más antiguos. Da para unos tres meses sin repetir.
- **Elegir de la lista** — despliega las categorías; los temas usados en los últimos 30 días salen
  atenuados y con los días transcurridos, para no repetir sin darse cuenta.

Los temas se editan en **Peligros → Temas de charla diaria**: un cuadro por categoría, un tema por
línea, más *+ Agregar categoría*. Viajan en el respaldo JSON.

## Cartillas RCO

La pestaña **RCO** guarda las doce Cartillas de Verificación que se llenan en Foco como actividad
aparte: N°1, 2, 6, 8, 10, 15, 18 y 19, con las respuestas de los ejemplares firmados del
23/09/2026, y N°3, 4, 5 y 9 de la partida de izaje, transcritas de las capturas de Foco del
29/10/2026. Las preguntas están en el orden del formulario y conservan sus erratas.

Cada RCO tiene **una sola versión** de respuestas. Las de izaje parten en **NO** donde falta un
documento del proveedor: plan de izaje (RCO 3), GPS y registro de velocidad (RCO 4 y 5). Se
cambian a SÍ al recibirlo.

El "Trabajo a realizar" de la cartilla acepta **100 caracteres** en Foco. Si el texto que arma la
cuadrilla del día se pasa (pasa en el consolidado con la RCO 6), la tarjeta lo marca en rojo.

- Cada respuesta es un botón grande **SÍ / NO / N/A**; al tocarlo cambia y queda guardado para las
  siguientes. *Restaurar mi ejemplar* devuelve la cartilla a como venía.
- Las que el ART en curso deja en Sí salen primero, marcadas **HOY**. Si el ART deja en Sí un RCO
  sin cartilla cargada, sale un aviso.
- Cada cartilla trae dos textos para "Trabajo a realizar": el del ejemplar y el que arma la
  cuadrilla del día (las labores cuyos peligros encienden ese RCO).
- En la salida del ART aparece una tarjeta con las cartillas que tocan ese día.

## Maestra polifuncional

M.P (iniciales provisorias) tiene dos labores, ambas bajo 1,8 m de altura, así que no suman
caída de altura (04) ni RCO 1:

- **Sellado interior y exterior en primeros pisos** desde plataforma portátil o escalera tipo A,
  acoplada con los sellos en altura de los ventaneros en la etapa *Sellado de ventanas*.
- **Limpieza de ventanas, celosías y bajadas de agua** con diluyente Duco y paños, acoplada con
  orden y aseo en la etapa *Orden, aseo y limpieza*.

Cuando de un grupo viene una sola labor ese día, la etapa lleva el nombre de esa labor y no el del
grupo.

## Pantalla dividida

Sin bloqueo de orientación en el manifiesto: con orientación fija, Android achica la app entera
al dividir la pantalla. El contenido ocupa todo el ancho del teléfono, y cuando la ventana queda
baja (menos de 560 px) la cabecera y la barra inferior se compactan sin achicar la letra.

## Actualizaciones del catálogo

La app guarda su catálogo en el navegador la primera vez que se abre. Sin un mecanismo de
migración, ese catálogo queda congelado y las mejoras del código nuevo **nunca llegan al
teléfono**, aunque la app se recargue.

Por eso el código lleva `CAT_VER`. Cuando ese número sube, al abrir la app se actualizan
**peligros, grupos y labores de fábrica**, se conservan los que haya creado el usuario, y no se
tocan personas, historial ni el borrador en curso. Antes de migrar se guarda un respaldo completo
en `art_v1_respaldo`, restaurable desde **Peligros → Volver al estado anterior a la actualización**.

**Al cambiar el catálogo semilla hay que subir `CAT_VER`**, además de la `CACHE` de `sw.js`. Si una
labor de fábrica se elimina, su id va a la lista `RETIRADAS` dentro de `migrarCatalogo()` para que
se borre de los teléfonos en vez de quedar colgando.

La versión activa se ve en el encabezado (`v16`) y en **Peligros**, abajo del todo.

El service worker busca actualización al abrir la app y cada vez que se vuelve a ella; cuando entra
una versión nueva, la página se recarga sola una vez.

## Respaldo

Pestaña **Peligros** → *Exportar respaldo (JSON)* guarda personal, labores, peligros e historial.
*Importar respaldo* lo devuelve. Conviene exportar después de cargar la nómina completa: los datos
viven solo en el navegador del teléfono (localStorage), no hay servidor.

## Instalar en el celular

Abrir la URL en Chrome → menú → **Agregar a pantalla de inicio**. Funciona sin señal.

## Publicar

GitHub Pages sobre este repo. Cada vez que se edita `ART.html` hay que subir el número de
`CACHE` en `sw.js` (`art-v1` → `art-v2`), si no los teléfonos siguen con la versión vieja.

## Probar en el PC

```bash
npx http-server C:\Proyectos\ART -p 8082 -c-1
```

Después abrir `http://localhost:8082/ART.html`.

## Notas

- "Etapas de desarrollo del trabajo", "Trabajo a realizar" y "Nombre del proceso o instructivo"
  aceptan 2000 caracteres; la observación de cada etapa previa, 500; los demás campos, 100. La app avisa en rojo cuando un texto se pasa del límite que
  corresponde.
- El formulario acepta 13 etapas como máximo; si se pasan, sale aviso en el paso de revisión.
- Los RCO se encienden solos según los peligros presentes (04 → RCO 1, 27 → RCO 2, 28 → RCO 8 y 18,
  03 → RCO 19). Igual se pueden cambiar uno por uno a mano.
