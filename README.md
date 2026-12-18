# Note Taker

App de escritorio para macOS (Apple Silicon) que toma las notas de rodaje
**mientras la clase se graba en vivo** y deja todo listo para **Premiere Pro**:
un XML por clase con el audio adentro y, para la carpeta entera del curso, un
proyecto `.prproj` con cada clase ya precortada.

El profesor dice "3, 2, 1" y la toma se abre; dice "Pausa" y se cierra. Quien
toma notas mira el texto en vivo, corrige los bordes arrastrándolos sobre las
palabras, elige la vista de cada toma y escribe notas. Al final hay **un solo
XML** por clase con todas las tomas y el WAV en A1, que se sincroniza con el
audio de las cámaras por forma de onda.

```
Zoom / micrófono ──► Note Taker ──► xml/clase.xml ─────────► Premiere
                         │      └─► xml/Audio/clase-1.wav
                         ├────────► Proyecto/curso.prproj ──► Premiere
                         └────────► film.html + parts/ ─────► OpenFilm (1.2.0)
```

![En vivo, diseño nuevo: una toma abierta en «Profesor» con el texto de la clase de corrido arriba, y la lista de tomas](docs/capturas/toma-abierta-1180.png)

**Versión publicada: 1.1.1** · [descargas](https://github.com/DanielGutierrezB/Note-Taker/releases/latest) · [qué cambió en cada versión](notas/)

Este README describe lo que hay en `main`, que ya trae lo de la **1.2.0**
todavía sin publicar: **Exportar proyecto**, con la salida a OpenFilm al lado
del `.prproj` ([sus notas](notas/1.2.0.md)). La 1.1.1 instalada exporta solo el
`.prproj`.

## Qué hace

- **Oye las señales.** "3, 2, 1", "Retomamos" y "Pausa" de fábrica, en español
  y en inglés, más las frases que cada uno agregue en Ajustes, incluidas las de
  cambiar de vista («vamos a la pantalla»).
- **Escribe el texto en vivo y lo relee.** Whisper corre en la Mac mientras se
  graba; al cerrar cada toma, el modelo grande la vuelve a leer con el glosario
  del curso. Si la Mac no da abasto, el vivo pasa al modelo liviano y lo dice.
- **Los bordes se corrigen mirando el texto.** El IN y el OUT se arrastran sobre
  las palabras o se ponen con el clic derecho, una toma se divide en dos para
  cambiar de plano sin cortar, y todo se deshace con ⌘Z. En el XML, cada corte
  se corre solo al silencio de al lado.
- **Cinco vistas** —Profesor, Pantalla, Slides, Motion Graphics y Acelerar— con
  las teclas P R S M X, cada una con el color de su marcador.
- **El texto no se va de donde uno lo mira.** «Ahora» muestra la clase de
  corrido: al cerrarse una toma su texto queda arriba, con su color, y lo nuevo
  entra abajo.
- **El audio de la llamada.** De Zoom, del sistema o de un micrófono, y se
  cambia de entrada sin parar la clase.
- **La foto del OUT.** Un fotograma de la cámara de referencia al cerrar cada
  toma, para retomar con la pantalla como estaba.
- **El proyecto de la carpeta, para dos editores.** Un `.prproj` con las
  capturas, cada vista anidada o suelta, una precortada por clase y su versión
  sin cortar; o, desde la 1.2.0, la misma carpeta abierta como proyecto de
  **OpenFilm**, con las secuencias ya cortadas, el transcript palabra por
  palabra y los cortes en segundos para su agente.
- **Dos diseños.** El nuevo, que es el de fábrica —texto grande, vertical u
  horizontal, tamaño de letra a mano, búsqueda con ⌘F y una línea que dice si
  el texto va al día—, y el clásico.
- **Para cuando algo sale mal.** Reanudar una clase que se cortó, Regenerar el
  texto de una ya grabada, Rehacer su XML, y un Reporte en un zip con el diario
  de lo que pasó.
- **Se actualiza sola** desde los releases de GitHub.

## Instalar

1. Bajá `NoteTaker-x.y.z-arm64.pkg` del
   [último release](https://github.com/DanielGutierrezB/Note-Taker/releases/latest)
   y abrilo. Pide macOS 12 o más nuevo y un Mac con Apple Silicon.
2. La app no está firmada con un Developer ID de Apple, así que macOS la frena
   la primera vez: **Ajustes del Sistema → Privacidad y seguridad → Abrir
   igual**. Es solo esa vez.
3. Al abrirla avisa que faltan los modelos de Whisper (unos 2 GB) y los baja con
   **Instalar dependencias**, una sola vez.

Las versiones nuevas aparecen solas en la barra de arriba (**Actualizar**), o en
**Ajustes → Buscar una versión nueva**. Actualizar no borra nada de lo que esté
configurado ni vuelve a bajar los modelos.

Tuvo un segundo modo, **grabarse explicando lo que se hizo en la semana y salir
con el vídeo ya cortado**. Salió de la app: esos vídeos pasaron a editarse en
Claude, y la herramienta para eso es un proyecto aparte que parte del tag
`base-video-para-claude`. Cómo construirlo está en
[`docs/guia-video-para-claude.md`](docs/guia-video-para-claude.md).

---

## El escenario

Una clase en vivo, grabada de corrido, de una a tres horas. El editor no está
en la sala: recibe los archivos después y tiene que armar el corte.

Lo que hace difícil ese trabajo no es cortar, es **saber dónde**. Una clase de
tres horas tiene treinta tomas, la mitad son intentos repetidos, y la única
persona que sabe cuál sirve es la que estaba mirando. Esta app es para esa
persona: toma las notas sin sacarle la vista de encima al profesor, y las deja
en el formato que el editor ya sabe abrir.

Y una cosa más, que es la que de verdad manda el diseño entero: **los tiempos
tienen que cerrar en el total**. Un marcador corrido tres segundos en el minuto
diez es un corte mal puesto; corrido tres segundos en la hora dos es una clase
que hay que volver a mirar entera. Por eso todo lo de acá se estampa contra el
audio grabado y no contra el reloj de pared (ver **Un solo reloj**).

## Cómo funciona

1. **Sesiones** — se elige la carpeta del curso, que es la que le da nombre a
   cada clase que se grabe ahí. Adentro se
   crean `xml/` con el archivo que se importa en Premiere, `xml/Audio/` con el
   WAV y `xml/Datos/` con lo que la app se guarda para sí misma.
2. **Preparar** — una lista de verificación: la entrada de audio con su
   medidor, Whisper, la carpeta, qué clase es, el glosario y los cuadros por
   segundo. **Iniciar grabación** pide tres cosas —Whisper, la carpeta y una
   entrada abierta—; lo demás avisa y no frena: un micrófono local o una entrada
   que todavía no suena se arreglan grabando. Cada renglón dice qué falta y
   ofrece el arreglo ahí mismo.
3. **En vivo** — el timecode grande, la clase cortada, el estado de la sesión
   y, debajo, una línea que dice si el texto va al día («Al día · el texto va
   unos 1 s detrás de lo que decís») o se atrasó. Después la tarjeta **Ahora**
   y la lista de todo lo que ya pasó. Las tomas se abren y se cierran solas; la
   nota se escribe a mano.
4. **Cierre** — qué quedó, dónde está el XML, y qué hay que rehacer si algo
   salió mal.
5. **Exportar proyecto** — desde Sesiones, la carpeta del curso lista para
   editar: cuántas capturas hay y qué se ve en cada vista, con la línea de
   tiempo de una clase dibujada en vivo, y abajo las dos salidas, Premiere u
   OpenFilm (ver **El proyecto de Premiere de la carpeta** y **Exportar para
   OpenFilm**).

Ajustes, Diagnóstico y el Reporte son paneles: se abren encima de cualquier
pantalla, porque la pregunta que contestan aparece en cualquier momento.

### Los dos diseños

Arriba, al lado de la versión, se elige **Clásico** o **Nuevo**, y en el nuevo
la distribución: el texto arriba y las tomas abajo, o los dos lado a lado con el
texto a la izquierda o a la derecha. Lo que se lleva cada parte se ajusta
arrastrando el divisor del medio, y el tamaño de la letra con **A−** / **A+**.
Es cómo se ve esta Mac: se guarda en la ventana y el motor no lo mira nunca.
Desde la 1.0.0 el nuevo es el de fábrica.

![Diseño nuevo en horizontal, con el texto a la izquierda](docs/capturas/en-vivo-horizontal-1440.png)

![Diseño clásico, con la misma toma abierta](docs/capturas/en-vivo-clasico-1180.png)

### Cómo se llama cada clase

    01_curso-jev_2026-09-30_16-01-20.xml
    01_V2_curso-jev_2026-09-30_19-40-00.xml

**El número de clase va primero.** Un curso son las clases 01, 02, 03… y ese
número es cómo se las nombra al hablar de ellas: «en la 04 expliqué los hooks».
La fecha ordena igual de bien, pero no se puede decir en voz alta ni buscar en
el Finder. Lo sugiere la app —**el más alto que haya en la carpeta, más uno**—
así que no hay cuenta que llevar, y se puede cambiar en la lista de verificación
antes de grabar o con el lápiz después.

El más alto y no cuántas hay: si de cinco clases se borra la 02, la próxima
sigue siendo la 06. Reusar el número haría que dos clases distintas se llamaran
igual en los apuntes de quien las vio.

**Si el número se repite, la segunda es `V2`.** Volver a grabar la clase 01 pasa
de verdad: se cortó el Zoom, se volvió a dar, se grabó dos veces el mismo tema.
Las dos son la 01 y lo que las distingue es cuál es la segunda toma de esa clase.
La primera no lleva `V1`: casi todas las clases se graban una sola vez, y un
`V1` en todas sería ruido en todas para decir algo de unas pocas. La versión se
resuelve **al escribir y no al mostrarse**: entre ver el número en la lista de
verificación y apretar Iniciar puede pasar media clase, y esa carpeta suele
estar en un Drive donde otra máquina pudo dejar su 01 mientras tanto.

La pantalla **avisa antes** cuando va a quedar una V2. Es casi siempre a
propósito, pero también es como se ve un número mal tecleado, y es lo único que
se puede decir a tiempo: descubrir después de tres horas que la clase quedó como
V2 porque se escribió 1 en vez de 11 no tiene arreglo barato.

El número y la vez se guardan **aparte en el sidecar** además de ir en el
nombre, y se leen de ahí; el nombre es el respaldo para las clases grabadas antes
de que el número existiera, que siguen leyéndose y listándose igual. El campo se
llama `vez` y no `version` por una razón que ya costó una vez: `version` es la
versión del FORMATO del sidecar, y las dos claves en el mismo objeto dejaban el
archivo diciendo que era de un formato que no es. `tests/sesiones-grabadas.test.js`
lo comprueba, en vez de confiar en que nadie vuelva a elegir ese nombre. El resto del
nombre —curso, fecha y hora— no lo mueve nadie: es lo que el editor empareja con
los archivos de cámara, que traen la hora local de su reloj en su fecha de
creación.

**El nombre del curso es el de la carpeta, y no se escribe en ningún lado.**
Hubo un campo para ponerlo, en Ajustes y al lado de la carpeta; se fue. Un nombre
guardado aparte se escribe una vez y después miente: quien elegía otra carpeta
seguía grabando clases con el nombre del curso anterior, y el ajuste que lo decía
no se veía desde la pantalla donde eso estaba pasando. La carpeta, en cambio, se
elige cada vez y está a la vista.

Lo que sí queda al lado de la carpeta es **el nombre completo que va a tener la
clase siguiente**, que es lo único que se quería de ese campo: ver el nombre
antes de que exista. Lo arma **el motor** y no la pantalla: la ventana no puede
`require` un módulo de `engine/`, así que la única forma de que la convención
viva en un solo archivo es que la pregunta se conteste del lado de Node
(`grabar-nombre-siguiente`). Que la ventana lo dedujera por su cuenta —y lo hacía
en tres sitios— era arriesgarse a mostrar de ejemplo un nombre distinto del que
se iba a grabar, que no se nota hasta que ya está en el disco.

Renombrar una clase vieja **no le cambia el curso**, ni siquiera si la carpeta se
renombró: el nombre de una clase ya grabada es con lo que el editor empareja los
archivos de cámara, y rebautizar diez clases porque alguien le corrigió una tilde
a la carpeta rompería ese emparejamiento sin avisar.

## Lo que se dice y lo que pasa

| se dice | qué pasa |
|---|---|
| **"3, 2, 1"** (o "tres, dos, uno", o **"three, two, one"**) | se abre una toma, en la palabra que sigue |
| **"Retomamos"** | lo mismo |
| **"Pausa"** o **"Pause"** + un segundo de silencio | se cierra, en la última palabra dicha |

Esas son las de fábrica. En **Ajustes → Frases que oye la app** se agregan
otras, se sacan y se apaga la cuenta, también con la clase andando: la pasada
siguiente ya oye las nuevas. Hay tres listas:

- **Abrir toma**: el IN va después de la frase, como con "Retomamos".
- **Cerrar toma**: el OUT va antes de la frase. Una de una sola palabra pide el
  segundo de silencio detrás, igual que "Pausa"; una de varias palabras, no.
- **Cambiar de vista**: cada frase con su vista. Con una toma abierta, la parte
  justo después de la frase y la segunda mitad sigue en esa vista ("vamos a
  nuestra pantalla" → R); ⌘Z lo deshace de una vez. Sin toma abierta, deja
  elegida la vista de la próxima.

Se comparan sin mayúsculas, acentos ni signos. Entre comillas no cuentan: es
alguien explicando la señal, no diciéndola.

Las palabras valen en los dos idiomas siempre, sin tener que decirle en cuál se
va a hablar: una clase puede empezar en español y seguir en inglés y las dos
cuentas abren toma. Lo que sí se elige es **qué idioma transcribe Whisper**, en
Ajustes: **Automático**, **Español**, **Inglés** o **Portugués**. De fábrica va
automático.

**Esas palabras se ven marcadas en el transcript**, que es la única manera de
saber si la app oyó: un "3, 2, 1" que Whisper escribió "3, 2, uña" no abre nada,
y en texto corrido no se distingue del resto. La marca es una plaquita, no un
color —al lado ya hablan los cinco colores de vista, el IN azul y el OUT rojo—
y viene en dos formas: **rellena** cuando la app actuó con esa palabra, y
**hueca** cuando la oyó y no hizo nada, que hoy es el caso de un "Pausa" sin el
segundo de silencio detrás —y la pista de esa dice de cuánto fue el hueco que
faltó. La regla es la misma del motor y no se estima:
`src/js/grabar/senales.js` la tiene escrita para la ventana, y una prueba
compara las dos expresiones letra por letra.

Y lo que se hace a mano, para cuando nada de eso se dijo:

| tecla | qué pasa |
|---|---|
| **Enter** | abre la toma si no hay ninguna abierta, y la cierra si la hay |
| **P R S M X** | la vista de la toma |
| **⌘Z** · **⇧⌘Z** | deshacer · rehacer |

Están a la vista y **son botones**: lo mismo se hace con la tecla o con el
mouse, sin tener que acordarse de cuál era. En el clásico van debajo del
timecode; en el nuevo, las vistas encima de «Ahora» y Enter en el mismo botón
de abrir o cerrar la toma, y la búsqueda en las tomas con ⌘F. El de Enter
dice qué va a hacer —«abrir toma» o «cerrar toma»— en vez de las dos cosas, y el
de vista muestra encendida la de la toma sobre la que caen las teclas.

**Y la barra dice de qué toma está hablando**, porque son tres casos y el botón
encendido no distingue entre ellos:

- Con una toma grabando, la vista es la suya. Dice «toma 7».
- Con una toma hecha **desplegada**, es la de ella: abrir su fila es decir
  «esta», y ahí la tecla la corrige sin buscarle el botón.
- Sin ninguna de las dos, es la de **la que todavía no empezó**. Dice «la que
  viene», y la elección se guarda en el motor (`vistaProxima`) hasta que la
  toma se abra, porque una toma se abre sola cuando el profesor cuenta «3, 2,
  1»: si viviera en la pantalla, la elección llegaría tarde.

Ese tercer caso no existía. Entre dos tomas, la barra caía sobre la última no
desactivada, o sea que apretar una vista le cambiaba la vista **a la toma que
se acababa de cerrar** —una que ya está hecha y que nadie estaba mirando—
cuando lo que uno estaba diciendo era «la que viene va así».

El botón primario de la pantalla es siempre el borde que toca: **Abrir toma**
cuando no hay ninguna, **Cerrar toma** cuando la hay.

**Cada toma nueva arranca con la vista de la anterior**, salvo que se haya
elegido una para ella. Una clase se graba por tramos con la misma vista
—varias de profesor seguidas, después varias de pantalla— así que heredarla
acierta casi siempre, y cuando no, se corrige con una tecla. Con todas
arrancando en `PV` había que elegir la vista en cada toma, y la que se olvidaba
llegaba al XML del color equivocado. La elegida gana sobre la heredada y vale
**una vez**: es una decisión sobre esa toma, no un modo nuevo en el que
quedarse.

**El conteo tiene que terminar en uno y llevar por lo menos dos números.** "Uno
de los problemas más comunes" abre clases de verdad, y "tenemos uno, dos, tres
opciones" también: sin esas dos reglas, las dos abrían una toma en medio de la
clase. En cifra (`3, 2, 1`) alcanza con una sola, porque Whisper escribe en
cifra el conteo y en letra el número hablado.

**"Pausa" pide silencio detrás.** El profesor puede decir "acá hacemos una
pausa en el flujo" y cerrar ahí partiría la clase al medio. Lo que distingue la
señal es que después no se dice nada.

El hueco se mide **desde donde empieza «Pausa»** y no desde donde termina.
Medirlo desde el final parece más exacto y no lo es: ese final lo pone el modelo
o el DTW, que sobre una palabra suelta se corre varias décimas hacia adelante, y
eso se le descontaba al hueco. En la clase del 29/09 el profesor decía «Pausa» y
paraba, y la toma no cerraba: había que cerrarla a mano. Desde el comienzo, lo
único que el hueco mide es cuánto tardó en llegar la palabra siguiente. Cuando
«Pausa» es lo último que se oyó todavía se mide desde el final, porque ahí la
pregunta es otra: si ya pasó el segundo de silencio. Una «Pausa» que no cierra
queda anotada en el registro con su hueco (`senal.pausa-corta`), y el hueco se
dice también en la pista de la plaquita hueca del transcript: es el número que
decide qué pasó —con 0,3 s el profesor siguió hablando y la toma tenía que
seguir abierta, con 0,9 el umbral está pidiendo demasiado— y hasta ahora había
que abrir el diario al día siguiente para saberlo.

**Un conteo adentro de una toma abierta no la parte.** Un profesor explicando
"…porque dije 3, 2, 1" dejaba una toma huérfana de tres segundos y la buena al
lado. Desde adentro de una toma no se puede saber si la cuenta es una señal o
alguien diciendo unos números, y entre partir una toma buena y dejar correr una
que ya estaba corriendo, lo segundo se arregla mirando y lo primero no.

### Abrir a mano, sin perder el arranque

El conteo no siempre se dice: el profesor arranca directo, se lo come, o dice
"bueno, vamos". Sin nada más, lo que sigue no queda en ninguna toma y se pierde
para el XML — la pérdida más cara de esta app, porque no se descubre hasta la
mesa de edición.

**Enter abre la toma, y el IN retrocede solo hasta donde arrancó la frase.**
Quien toma notas se da cuenta unos segundos tarde, siempre; abrir en el momento
del clic dejaría la primera oración afuera. La app se guarda los últimos treinta
segundos de lo que oyó sin ninguna toma abierta, y al abrir camina para atrás
hasta el primer silencio de segundo y medio: ahí pone el IN y se lleva esas
palabras adentro de la toma. El aviso dice cuánto retrocedió, para que el borde
no aparezca en un sitio que nadie pidió.

Si el profesor está callado, no hay nada que retroceder y la toma empieza donde
se apretó. Eso también es correcto: es el caso de abrir **antes** de que alguien
hable, que es como se usa cuando uno se adelanta.

### El campo de espera y los bordes que se arrastran

![La tarjeta «Ahora» sin toma abierta: lo que se oye entra abajo y el IN espera al final](docs/capturas/en-vivo-1180.png)

Sin ninguna toma abierta, la tarjeta **Ahora** es el campo de la toma que
todavía no empezó: borde punteado, lo que se va oyendo entrando abajo en gris y,
al final, la pastilla azul del **IN** esperando.

**Arriba sigue la clase de corrido**: las últimas trescientas palabras, cada
toma con su color y la marca **«fin de la toma N»** donde termina la última, que
el IN no puede cruzar. Antes ahí se veía solo lo dicho después del último OUT, y
al cerrarse una toma —con «Pausa», con Enter o arrastrando su OUT— todo lo que
se estaba leyendo se iba de golpe a la lista, plegado. El texto no tiene que
desaparecer de donde uno lo está mirando. Lo de arriba no cambia con cada
palabra nueva —llega hasta el último OUT, y lo que crece es lo de abajo—, así
que el campo sigue agregando al final sin redibujarse ni perder una selección.

**Arrastrar el IN hasta una palabra abre la toma ahí**, exacto y sin el
retroceso automático de Enter: quien arrastró ya eligió dónde. Es el arreglo
para cuando el profesor arrancó sin conteo y el retroceso no acertó la frase.

Con una toma abierta, la tarjeta pasa a ser **la toma**. Arriba, en gris, sigue
la clase de corrido —también en la primera toma de la clase, que antes veía
solo veinticuatro palabras hacia atrás—, para poder correr el IN, y al final del
texto la pastilla roja del **OUT**: arrastrarla hacia atrás cierra la toma en
esa palabra. En las tomas ya cerradas de la lista, las dos pastillas se mueven
sobre lo que quedó guardado y el tramo se relee. Ninguna de las dos puede pasar
al otro lado de la otra.

Es el mismo gesto que en Class Cut: la línea viaja por el texto mientras se
arrastra y lo gris cambia en el acto, así que se ve qué entra antes de soltar.
Mientras hay una agarrada, la pantalla no se repinta, y en cuanto el motor
contesta se dibuja lo que dijo aunque el mouse siga encima de la línea.

**La línea sigue a la mano desde donde estaba.** Al agarrarla el texto se
reacomoda: la pastilla se vuelve una rayita y, en Compacto, aparece lo gris.
Con la pastilla al final de un renglón, lo de después subía a ese renglón y bajo
el puntero quedaba otro: un temblor de dos píxeles mandaba el borde treinta
palabras más allá, y al soltar se perdía ese pedazo. Ahora se mide cuánto se
corrió la línea al agarrarla, se compensa con el scroll lo que se puede, y el
resto se le suma al puntero mientras dura el arrastre (`seguirALaLinea` en
`src/js/grabar/texto-toma.js`).

**Y con el clic derecho sobre una palabra, el mismo borde se pone sin
arrastrar**: un menú de dos opciones, poner el IN en esa palabra o poner el OUT
detrás. Existe porque arrastrar una línea treinta renglones hacia arriba pide
pulso, y porque en una toma larga el borde que se quiere mover puede estar fuera
de la vista. Va al mismo sitio del motor que el arrastre, así que ⌘Z lo deshace
igual.

![El menú del clic derecho sobre una palabra de la toma abierta](docs/capturas/menu-toma-abierta.png)

Las opciones son las que tienen sentido ahí y no siempre dos. **Sin toma
abierta hay una sola** —«Abrir la toma acá»—, porque el OUT de una toma que no
existe no es nada. Sobre lo gris de antes del IN solo se ofrece el IN, y sobre
lo gris de después del OUT solo el OUT: cruzar una línea al otro lado dejaría
una toma imposible, igual que arrastrando. No se ofrece **poner un borde donde
ya está** —dejaría un paso de deshacer que no deshace nada—, ni cerrar sobre la
última palabra oída, porque el OUT apoya en la siguiente y no hay ninguna (para
eso está el botón **Cerrar toma**, que no necesita pared).

Seleccionar texto de corrido sigue siendo dejar un comentario, que es el otro
gesto sobre el mismo texto: el clic derecho no lo toca, y el menú del sistema
no aparece encima.

### Cada toma, del color de su marcador

![Una toma abierta en «Profesor»: el bloque teñido del mismo rojo que su marcador en Premiere](docs/capturas/toma-abierta-1180.png)

El bloque de cada toma lleva el color de su vista, que es **el mismo color con
el que llega su marcador a Premiere**: rojo para Profesor (PV), naranja para
Pantalla (R), verde para Slides (S), azul para Motion Graphics (MG) y lila para
Acelerar (X2). Sale del mismo entero que se escribe en el XML, así que no pueden
separarse. En el selector de vista, la elegida va rellena de su color y las
otras lo llevan en una rayita abajo.

**En el diseño nuevo, Profesor va cerúleo.** Es la vista de casi todas las
tomas, y una lista entera de bloques rojos se lee densa y como si avisara algo.
El cerúleo es la etiqueta con la que la cámara del profesor llega al proyecto de
Premiere (`ETIQUETA_DE_VISTA` en `engine/prproj-plan.js`), y vale en toda la
interfaz donde aparece esa vista. El marcador del XML sigue siendo el de
siempre, y en el clásico Profesor sigue en rojo.

El color va de **fondo**, nunca de letra: el rojo de Profesor da 3,2:1 sobre la
tarjeta, debajo del 4,5 que pide el texto. La sigla va rellena con la tinta que
contrasta contra su color, y el tinte del bloque está medido para que el texto
más tenue siga pasando 4,5:1 encima con los cinco colores
(`node tools/contrastes.js`). Una toma desactivada pierde el color: su marcador
no va a existir.

### Dividir una toma en dos

El clic derecho sobre una palabra ofrece además **«Dividir la toma acá»**. Lo
pidió el editor grabando: «para poder separar una toma en 2 y cambiar de vista,
sin necesidad de que haya un corte de contenido». Es el caso de hablar de
corrido veinte minutos y pasar en el medio de hablar a cámara a mostrar la
pantalla: una sola tirada de contenido, dos planos.

**Las dos mitades se tocan.** El OUT de la primera ES el IN de la segunda, y el
reparto de palabras usa el OUT exclusivo, así que entre ellas no queda nada
afuera ni nada repetido. Eso es lo que lo distingue de cerrar una toma y abrir
otra, que deja un hueco del tamaño de lo que uno tarde. Sobre la toma abierta
deja cerrado lo de hasta ahí y sigue grabando en la mitad nueva.

Se ofrece en la clase —en vivo y abriendo una clase vieja— y donde se podría
poner el IN sobre una toma que existe: las dos cosas dicen «acá empieza algo», y
lo que cambia es qué pasa con lo de antes.

Qué se lleva cada mitad: la **vista** las dos, que es para lo que se parte; el
**OUT y su foto** son del final y van a la segunda; las **notas sobre el texto**
van a la mitad donde cae su palabra; y la **nota de la toma** se queda en la
primera sin copiarse, porque duplicarla serían dos marcadores iguales en
Premiere.

**Las tomas se renumeran**, que fue la decisión del editor preguntado de frente:
una toma 9 metida entre la 4 y la 5 se lee peor en Premiere que cuatro tomas que
cambian de nombre. El precio es que el número de una toma deja de ser para
siempre, así que todo lo que guarda un número corre en el mismo gesto: las fotos
del OUT y la cola de relecturas. El contador solo sube —un número que ya se usó
no se reparte dos veces— así que deshacer puede dejar un hueco en la numeración
siguiente, igual que descartar una toma. El historial de deshacer NO se renumera
y está dicho por qué en `engine/deshacer.js`: la pila es LIFO, así que un paso
viejo solo se deshace después de deshacer la división, y eso devuelve los
números.

Y el ajuste al silencio **no toca un borde pegado a su vecina**. Los dos bordes
se ajustan por separado, así que correrlos dejaría en el XML un hueco entre los
dos bloques o un pedazo repetido en los dos. El editor eligió esa palabra
mirando: se respeta.

### Mantener, desactivar, descartar

Cada toma cerrada, al desplegarla, tiene sus tres estados en un solo control:

| | qué pasa |
|---|---|
| **Mantener** | va al XML (lo de siempre) |
| **Desactivar** | no va al XML, pero sigue en la lista y se vuelve a mantener |
| **Descartar** | sale de la sesión; ⌘Z la devuelve |

La abierta no se descarta: primero se cierra. **Reabrir** aparece en la última
toma cuando no hay otra abierta, para cuando «Pausa» cerró de más.
**Ocultar desactivadas** las saca de la vista sin tocarlas.

**Compacto** esconde lo gris de antes del IN y de después del OUT de cada toma
terminada, para leer solo su texto; apagado, se ve el antes y el después para
validar dónde quedó cada borde. La toma abierta y el campo de espera no cambian.
**Mientras se arrastra un borde, la toma se ve entera**: escondido lo gris, la
línea solo podía moverse entre las palabras de la toma, así que correrla la
achicaba y lo que quedaba afuera desaparecía sin dónde volver a ponerlo. Y
**cada sesión arranca sin compactar**: no se recuerda, se prende a propósito.

**Y lo gris de después del OUT de una toma cerrada es lo mismo del revés.**
Ahí iba solo la orilla que escribe la relectura, o sea nada hasta que Whisper
termina, y sin palabras el arrastre del OUT no tiene dónde apoyarse:
`bordesQuePuede` necesita una palabra siguiente para calcular la pared. Así que
cerrar una toma y querer estirarla un poco más no se podía, aunque el texto
estuviera a la vista tres centímetros más abajo, en el campo de espera de la
toma que viene. Ahora van las tres cosas en orden: la orilla de la relectura,
lo que se oyó suelto desde el OUT, y veinticinco palabras de la toma siguiente
si ya hay una, con su color y una pastilla que dice **«empieza la toma N»**.

Esa pastilla es el espejo de la de «fin de la toma N» del otro lado, y hace el
mismo trabajo: es la pared. Los dos topes se leen por orden de hermanos en el
DOM, sin ninguna cuenta de tiempos, así que el arrastre se frena solo. Cada
borde tropieza con la marca de **su** lado —si el IN leyera la de la derecha,
dejaría de poder moverse apenas hubiera una toma siguiente, que son casi
todas—. El OUT sí puede quedar pegado al IN de la que viene: dos tomas que se
tocan son legales, lo que no se puede es entrar.

Del lado del motor, adelantar el OUT **se lleva las sueltas que quedaron
abarcadas** (`tragarSueltas`) en vez de esperar a la relectura. Es el mismo
criterio que ya tenía mover el IN: repartir con lo que hay, y que Whisper afine
después.

**Lo gris de antes del IN de la toma abierta no son las palabras de la toma:
son las que el motor tiene sueltas**, más las de la toma anterior. Importa
porque correr el IN hacia adelante —con el clic derecho o arrastrándolo— saca
de la toma todo lo que queda atrás y lo convierte en sueltas de golpe
(`moverInAbierta`). El puente mandaba las últimas 120, que es menos de un
minuto de habla, así que en una toma de un par de minutos el gesto se llevaba
de la pantalla justo el texto contra el que uno estaba decidiendo dónde poner
el borde, y encima el transcript se acortaba debajo del rollo y saltaba al
fondo. Volvía recién al cerrar la toma, cuando la relectura rellena el `antes`
con sus 12 s de orilla. Ahora cruzan 600, que son unos cinco minutos, y lo
anterior al OUT de la última toma cerrada no cruza: la ventana lo descarta
apenas llega (`sueltasLibres`), así que mandarlo era mandar palabras para que
las tiren del otro lado. El tope sigue existiendo porque sin ninguna toma
cerrada las sueltas son todo lo que se oyó, y el motor se guarda diez minutos.

**Lo de entre dos tomas no se va con esos diez minutos.** Al recortarse el
colchón se tiraba también el texto de entre dos tomas viejas, y abierta la
tarjeta de una para correrle el OUT solo quedaban los doce segundos de gris que
escribió su relectura. Ahora, antes de tirar, lo que está a menos de 45 s de un
borde pasa a la orilla de esa toma (`guardarEnLasOrillas`), que viaja con ella
a la ventana y al sidecar; lo lejano de toda toma se tira como antes. Lo mismo
al terminar la clase, porque el sidecar guarda solo las últimas sueltas. Y una
relectura posterior conserva lo de la orilla que quedó fuera del tramo que leyó.

**Al partir una toma, la segunda mitad se ve entera** desde la tarjeta de la
primera, y al revés: de dos tomas pegadas se muestra la vecina completa, no las
veinticinco palabras del asomo de siempre.

**Comentar un pedazo**: seleccionar palabras del texto de una toma abre un campo
para comentarlas. El comentario va al XML como un marcador blanco en ese tramo,
además de la nota de la toma entera, y las palabras comentadas quedan subrayadas.

**Apretar uno ya escrito lo corrige.** Se escriben en medio de una clase,
apurado, y hasta acá lo único que se podía hacer con uno mal escrito era
borrarlo y volver a seleccionar el mismo pedazo con el mouse. Enter guarda,
Escape lo deja como estaba. Lo que NO cambia es el pedazo señalado: el tramo y
las palabras citadas salieron de lo que se eligió con el mouse, y moverlos sin
volver a elegir dejaría un marcador diciendo una cosa sobre un tramo que dice
otra.

**El comentario ES el botón**, y eso resolvió dos cosas a la vez. Antes esto era
un doble clic sobre un texto cualquiera, con el `title` como única pista, y el
editor lo reportó el 13/10 sin haberlo encontrado: «aún los comentarios que dejo
sobre una sección no tienen forma de ser editados, quedan solo para borrar o
rehacer». Un botón más al lado de la × tampoco entraba —dos iconos de 24 px en
un renglón de doce son un renglón de botones con un comentario al lado— pero el
comentario entero sí es un blanco, y de los grandes: se llega con el tabulador y
no agrega un píxel de cromo. Y de paso se va un defecto del doble clic que
grabando se notaba: la lista se repinta cada segundo, así que los dos clics
caían en nodos distintos y el gesto casi no se podía dar.

Los tres gestos —poner, corregir y quitar— nombran el comentario **por su
índice** en la lista de la toma, que es la única forma que hay: no tienen id.
Eso lo hace frágil de una manera concreta y vale saberla: si la lista cambia
debajo mientras uno está corrigiendo, el índice guardado apunta a otro. La
pantalla lo corta por lo sano —si el campo ya no está, no guarda nada— y el
motor ignora un índice que no existe en vez de reventar.

Un detalle que costó descubrir: **el umbral de "todavía está hablando" no puede
ser el mismo que el hueco entre dos palabras.** Lo que la app tiene oído va
siempre atrasado, y se sabe cuánto —el ciclo corre cada segundo, oye con medio
segundo de cola y Whisper tarda otro medio—, así que la última palabra en
memoria puede ser de hace varios segundos con el profesor hablando sin parar. Con el umbral en 1,5 s el
retroceso no se disparaba nunca, o sea que el arreglo no servía justo en el
único caso para el que existe.

## Un solo reloj

Todo se estampa con la **posición en el audio grabado**, no con `Date.now()`.

Las palabras ya venían así: el tiempo de cada una sale de dónde cae en el WAV
(`oir.aHoraDelDia`). Lo que se agregó acá es que **también los gestos del
editor** —abrir o cerrar una toma con el botón— se estampan contra el audio
escrito (`espejo.grabadoHastaMs`).

El motivo es concreto: el audio que se está escribiendo va uno o dos pedazos por
detrás del reloj de pared. Con `Date.now()`, el borde caía adelante de donde
suena. En una clase de tres horas eso son marcas que no coinciden con la onda, y
el editor sincroniza mirando exactamente eso.

**La latencia no perjudica la precisión**, y es lo que hace que todo esto
funcione. Cuando el profesor dice "Pausa", el OUT no se pone donde la
herramienta se dio cuenta: se pone en el timecode de esa palabra, que Whisper
devuelve junto con el texto. Un segundo de demora en enterarse no mueve el corte
ni un cuadro.

### El cero es el botón

El cuadro 0 del XML es el momento de **Iniciar grabación**, que es donde empieza
el WAV de la clase. Desde ahí se sincroniza contra las cámaras por forma de onda.

## Las claquetas, ya no

La app ya no anota claquetas: ni la palabra «claqueta», ni el aplauso, ni la
tecla K. Cada clase se sincroniza por forma de onda —el WAV de las notas contra
el audio de las cámaras— y todo queda en su momento sin una marca física.

Antes las anotaba por tres puertas a la vez, y de eso quedan dos cosas: el
detector de palmadas ya no corre sobre el audio que entra, así que un golpe en la
mesa ya no lanza una transcripción de doce segundos alrededor; y **las clases
grabadas entonces conservan sus claquetas**, que siguen saliendo como marcadores
blancos en su XML y en las anidaciones del proyecto de Premiere. Solo no se ven
en la pantalla ni se editan desde la app.

## La foto del OUT

Cada toma puede guardar **una foto de cómo estaba la pantalla del profesor en el
momento en que la toma cerró**. Es lo que se mira al retomar —«¿en qué quedamos?
¿qué slide estaba?»— y lo que se le manda al profesor cuando hay que repetir un
pedazo. Sale de una cámara del sistema, que se elige en Ajustes.

**No va al XML.** Es una ayuda para quien graba, no material para Premiere: el
XML y el sidecar son byte por byte los mismos con cámara elegida o sin ella, y
una prueba lo fija (`tests/referencias.test.js`). Las fotos viven aparte, en
`xml/Referencias/<clase>/toma-N.jpg`, y se mueven y se borran con su clase.

**Sin cámara elegida —que es como viene— la app es exactamente la de antes**: no
pide permiso de cámara, no abre nada y no dibuja ninguna miniatura.

### La cámara, y el NDI

En Ajustes hay un selector con las cámaras que la Mac tiene, y «Ninguna». La
señal del Rodecaster entra por USB-C y aparece ahí directamente. **El NDI no es
una cámara del sistema**, así que para usarlo hay que ponerlo en una cámara
virtual: el NDI en una escena del OBS y «Iniciar cámara virtual». Por eso el
selector lista cámaras y no fuentes NDI: hablar NDI desde dentro de la app
habría sido meter el SDK de NewTek en un `.pkg` que hoy no depende de nada, para
terminar en el mismo sitio.

Se recuerda **por nombre** y no por identificador, igual que el dispositivo de
audio: el identificador cambia de un arranque a otro y el ajuste se habría
perdido solo. Una cámara elegida que hoy no está conectada sigue en la lista,
dicho, en vez de desaparecer del ajuste.

### El fotograma es el del instante del OUT, no el de cuando se avisa

Es lo único difícil de todo esto. El OUT casi nunca se pone ahora: lo pone
«Pausa», y para creerle hacen falta el segundo de silencio de atrás y la pasada
de Whisper que lee la palabra, así que cuando el motor dice «la toma 4 cerró» el
momento que interesa pasó hace varios segundos. Sacar la foto al enterarse daría
la pantalla de **después** —el profesor ya se movió, ya cambió de slide—, que es
justo la que no sirve.

Así que la cámara, mientras graba, guarda **un fotograma cada medio segundo con
la hora en que se sacó**, y conserva los últimos veinticinco segundos. Cuando
una toma cierra, se busca el fotograma más cercano a la hora de su OUT y se
guarda ese. Son unos cincuenta JPEG en memoria —veinte o treinta megas— y un
encode cada medio segundo: lo más barato que hace esta app mientras graba.

**Una foto por toma, y no se vuelve a sacar nunca.** Si después se corre el OUT,
o se reabre y se cierra la toma, la foto sigue siendo la del momento en que la
clase paró, que es lo que se estaba guardando. Y si no hay fotograma cerca de
ese momento —la cámara se abrió después, el OUT lo corrió el editor a mano— la
toma se queda sin foto, que es mejor que una foto de otro momento.

### Dónde se ve

La miniatura sale en el bloque de la toma, y la de la última toma cerrada sale
en la tarjeta de **Ahora** mientras no hay toma abierta: es el momento en que
esto se mira, con la clase en pausa. Un clic la abre en grande, con **Copiar la
imagen** —que es cómo se le manda al profesor, pegándola en el chat— y
**Mostrar en Finder**.

### Que se pueda leer lo que decía la pantalla

La mitad de para qué existe esta foto es **texto**: el nombre del archivo que el
profesor dejó abierto, el renglón de código a medias, el paso del slide en que
se quedó. Así que la foto se guarda **tal como viene de la cámara**, sin
reescalar, y con el JPEG en calidad alta (0.92).

Estuvo a 1280 px y a 0.82 «porque es una referencia, no material», y eso era
confundir para qué sirve: una cámara de 1920 bajada a 1280 pierde un tercio de
cada letra, el visor la vuelve a estirar a casi 1920 en pantalla Retina, y el
JPEG a 0.82 embarra justo los bordes donde está la información. Lo único que
queda del tope es 2560 px, para que un NDI en 4K no llene la memoria; a la
cámara se le pide eso mismo, así que una de 1080 entrega 1080 y una virtual de
más entrega más.

Y en el visor la foto se puede ver **al 100 %** —el botón, o un clic en la
imagen—, que es el tamaño en que el texto chico se lee. Entera es como se abre,
porque es cómo se mira «qué quedó a medias»; al 100 % el que se desplaza es el
marco de la imagen y no el panel.

Nada de esto puede estorbar una grabación: si la cámara no abre, se dice una vez
y la clase sigue igual, sin fotos. Si la cámara se desconecta en medio, se dice
y las tomas que sigan se quedan sin foto. No hay ningún camino en el que una
foto detenga, retrase o cambie lo que se graba.

**Y apagarla en Ajustes a mitad de clase la apaga de verdad.** El ajuste se
leía una sola vez, al entrar a En vivo, así que elegir «Ninguna» empezada la
grabación guardaba el cambio y no soltaba nada: la cámara seguía encendida y
las tomas que venían seguían llevando foto hasta el final de la sesión. El caso
que lo pide es el que pasa —quedó activada por error y uno se da cuenta cuando
ya empezó—, y la regla es la que uno esperaría: **lo ya fotografiado se queda**
en el disco y en sus bloques, porque se sacó cuando la cámara estaba puesta y
es lo que el editor va a mirar al retomar; lo que cambia es de ahí en adelante.

## El XML

Se importa en Premiere tal cual. Lleva **dos cosas**, y las dos hacen falta:

### El audio en A1

El WAV que la app grabó, en su posición contra el cero. Con él el editor
sincroniza las cámaras por forma de onda o con la sincronía automática de
Premiere, en vez de alinear a ojo contra un marcador.

Si el dispositivo se cayó y se reabrió —o si la sesión se reanudó— hay más de un
WAV, y cada uno entra en **su** offset: entre uno y el siguiente hay un hueco
real, y pegarlos uno detrás del otro correría todo lo que viene después.

### Los marcadores, por triplicado

Cada juego se ve en un sitio distinto de Premiere, y ninguno reemplaza a otro:

- **De secuencia**: en la regla de tiempo. Son con los que se salta de toma en
  toma.
- **Del clip de A1**: dibujados encima del clip, en su pista.
- **Del clip maestro**: los del archivo. Se ven al abrir el WAV en el monitor de
  origen y **acompañan al audio** a otra secuencia o a un multicámara, que es lo
  que hace falta cuando el editor sincroniza a mano y después corta siguiendo
  las notas. Los del clipitem no viajan: son de esa instancia y nada más.

Los tres llevan lo mismo. Por toma van en pares: el de entrada dura diez
segundos y lleva `nota - lo que se dijo`, el de salida no dura y lleva las
últimas palabras.

**El nombre del marcador lleva el número de la toma**: `Toma 1 · PV` el de
entrada y `Toma 1 · OUT` el de salida. Así, en la línea de tiempo, se ve de un
golpe si hay tomas intermedias —una que se desactivó deja su número sin usar— sin
abrir cada comentario. La vista va detrás del separador, que es de donde la lee
el parser al volver a entrar el XML; un marcador llamado solo `PV`, como los
escribían las versiones anteriores y como los escribe Class Cut, se sigue
leyendo igual.

Las claquetas de las clases grabadas cuando la app todavía las anotaba llevan
su número, su hora del día y la frase que se oyó, y la primera dice que es **la
referencia de sincronía**. Todo eso va en el
COMENTARIO del marcador; el nombre es `Claqueta N` y nada más. La nota que se
le haya escrito va también en el comentario, en segundo lugar:

```
Claqueta 2 · Se cambió la tarjeta de la cámara 2 · 09:13:56 · «Claqueta 2, clase 2»
```

Las dos decisiones tienen el mismo motivo. **En el comentario y no en el
nombre**, porque el nombre es por lo que el marcador se reconoce al volver a
entrar: el parser clasifica una claqueta buscando la palabra en su comentario,
y la herramienta del CD espera leer `Claqueta N` limpio en el nombre. **En
segundo lugar y no al final**, porque es lo único del renglón que no se puede
deducir —el resto lo escribió la app— y en el panel de marcadores de Premiere
la columna se corta por la derecha. Es el mismo orden que el marcador de una
toma, donde la nota del director va delante y el cue detrás.

### El corte cae entre palabras, no encima de una

El IN y el OUT salen de las marcas de palabra de Whisper, y esas marcas se
corren una o dos décimas. En el XML no se nota; en Premiere sí, porque el
montajista corta por el marcador y el corte parte la palabra al medio. De los 72
bordes de la clase del 29/09, **58 caían sobre voz clara** —varios en −15 dBFS,
o sea la mitad de una sílaba—.

Así que antes de escribir el XML, `ajustar-corte.js` mira la ONDA del WAV y
corre cada borde al silencio más cercano. El umbral no es un número fijo: se
estima de la distribución del propio archivo, porque el piso de ruido se mueve
diez dB según el micrófono. Con eso quedan 8 de los 58, y los 8 son los que no
tienen ningún silencio cerca.

Un IN y un OUT no se tratan igual: el IN quiere caer antes de que empiece a
sonar la voz y el OUT después de que termine, así que cada uno tiene ventaja
hacia su lado. **Solo se mueven los bordes de las tomas.** Las claquetas no —un
marcador de claqueta señala un golpe, y correrlo rompe justo lo que existe para
hacer, que es correlacionar con las cámaras— y los comentarios sobre el texto
tampoco, que señalan una frase y no un corte.

Los tiempos que el editor marcó no se pisan nunca: el ajuste va aparte en el
sidecar, con el motivo de cada borde —si se movió, si ya estaba en silencio o si
no había hueco—. Sin el WAV en el disco no se ajusta nada y los bordes quedan
como estaban.

### Rehacer el XML de una clase ya grabada

El XML se escribe mientras se graba, así que un arreglo del formato no le llega
solo a las clases de antes. **Rehacer el XML** (en la lista de sesiones y en la
pantalla de Cierre) lo reescribe desde el sidecar con el molde de hoy: tarda un
segundo, no toca el audio y no cambia una palabra de las notas. Es lo que lleva
a una clase vieja los marcadores del clip maestro, el nombre con el número de la
toma o los bordes corridos al silencio, y dice cuántos movió.

No es lo mismo que **Regenerar**, que está al lado: ese vuelve a pasarle cada
toma a Whisper con el modelo grande —arregla el TEXTO de una toma que salió con
el modelo chico— y necesita el WAV. Esto arregla el FORMATO.

Se puede hacer siempre porque **el sidecar es la fuente y el XML la copia**: en
el sidecar está la hora del día de cada palabra y de cada borde, y el XML son
esos mismos datos en cuadros.

### Los cuadros

El fps se elige en Ajustes (23.976 · 24 · 25 · 29.97 · 30 · 50 · 59.94 · 60) y
tiene que ser el de la secuencia donde se va a cortar. Los tres NTSC se escriben
con su fracción exacta y con timecode drop-frame, y la app muestra el **mismo
número** que va a ver el editor: a 29.97, diez minutos son 17.982 cuadros y no
18.000, y esos 18 cuadros de diferencia son imposibles de encontrar mirando.

El fps se congela al arrancar la sesión. Cambiarlo a mitad de una clase de tres
horas movería todos los marcadores ya escritos, contra los que el editor pudo
haber sincronizado ya.

### Compatible con Class Cut

Los marcadores de salida escriben su `out` con el mismo número que su `in` —y no
con el `-1` que el formato permite— porque es la convención con la que el
director de contenido escribe los suyos y la que el parser de
[Class Cut](https://github.com/DanielGutierrezB/Class-Cut) usa para emparejar
los pares. Una clase grabada acá todavía puede pasar por aquel pipeline de
corte.

## El audio de la llamada

En el escenario de esta app la clase llega por una llamada y quien toma notas la
escucha con auriculares, así que **ningún micrófono la oye**. Por eso las dos
primeras entradas de la lista no son micrófonos:

| entrada | qué graba |
|---|---|
| **Audio del sistema (Zoom, Meet, lo que suene)** | todo lo que salga por los altavoces |
| **Audio de Zoom (solo la llamada)** | el sonido que produce Zoom, y nada más |

**La del sistema viene elegida de fábrica**, y la diferencia no es de comodidad.
El tap de Zoom se cuelga de los procesos de Zoom **que haya en ese instante**:
es un punto de contacto con una app que no es nuestra, y si Zoom se reinicia el
tap queda apuntando a procesos que ya no existen y la escucha se queda muda sin
que nadie se entere. El tap global no se engancha a ningún proceso ajeno —pide
lo que sale por la salida del sistema— así que no hay nada debajo que se pueda
reiniciar, y de paso sirve igual con Meet, con un vídeo o con lo que sea.

Lo que se paga: **también entra lo demás que suene en la Mac**, notificaciones
incluidas. Por eso la de Zoom se queda en la lista: cuando la clase es por Zoom
y uno quiere solo la llamada, es más limpia. Lo único que el tap global NO graba
es a Note Taker misma, que se excluye por su bundle.

1. Entrar a la llamada, por donde sea.
2. En Note Taker, pantalla **Preparar**: «Audio del sistema» ya viene elegido.
   No hace falta que ninguna app esté abierta ni sonando.
3. La primera vez, macOS pide permiso para **grabar el audio del sistema**. Hay
   que darlo: sin él, el sonido llega en silencio y no hay forma de preguntarlo
   de otra manera. Se revisa en Ajustes del Sistema → Privacidad y seguridad →
   Grabación de audio del sistema.
4. Apenas empieza la grabación, la tarjeta «Ahora» de En vivo muestra lo que
   Whisper entiende. Si ahí no aparece lo que dice el profesor, se termina y se
   elige otra entrada.

Seguís oyendo la llamada en tus auriculares como siempre: las dos entradas son
una COPIA del sonido, no se lo quitan a nadie.

**El tap arranca cuando algo suena, no antes.** Mientras nadie habla, el
medidor de Preparar se queda en cero, y eso NO es que la escucha se haya
caído: en cuanto llega la primera muestra sigue llegando todo, también el
silencio medido, así que desde ahí un segundo y medio callado sí es una traba.
Antes de la primera no se avisa nada, porque poner la pantalla en rojo por
estar callado es enseñar a ignorar el aviso. Grabando se dice igual aunque
nunca haya llegado nada —puede ser un tap que no enganchó— pero con diez
segundos de plazo.

**Y un error que estuvo ahí desde el principio, encontrado al probar esto.** El
dispositivo agregado se colgaba de `kAudioHardwarePropertyDefaultSystemOutput‑
Device`, que **no es** por donde suenan las apps: ese es el de los sonidos de
alerta del sistema. Mientras los dos coinciden no se nota, y en cuanto no —un
monitor puesto como salida de alertas y los altavoces como salida normal, que
es lo que tenía la Mac donde se probó— el agregado queda colgado de un
dispositivo por donde no pasa nada. El tap se crea, `AudioDeviceStart` dice que
sí, el ayudante dice «listo»… y no entrega una sola muestra. Silencio perfecto,
sin un solo error, en los dos modos. Ahora pide `DefaultOutputDevice`.

**Cómo funciona.** macOS 14.2 trae los *process taps*: se le pide a Core Audio
una copia del sonido que produce una app, y lo entrega sin cambiar a dónde va.
Eso lo hace un ayudante nativo chico (`nativo/escuchar-app.swift`, compilado por
`tools/bundle-binaries.sh`) que Node lanza y lee. Lo que entrega es exactamente lo
mismo que manda la ventana cuando graba un micrófono —PCM mono de 16 bits en
pedazos de 4096 muestras—, así que el resto del motor no distingue de dónde vino.

**La tasa es la del dispositivo, no la del tap.** El primer ayudante declaraba
los 48 kHz del formato del tap, pero las muestras llegan al ritmo del
dispositivo agregado, que sigue a la salida del sistema. Con unos AirPods y Zoom
usando su micrófono, el Bluetooth pasa a modo llamada y la salida baja a 24 kHz:
el WAV quedaba **al doble de velocidad y con la mitad de la duración** (en las
pruebas del 29/09, 84,3 s de clase y 42,1 s de audio). Whisper oía la clase
acelerada —de ahí el texto peor y los «Gracias» inventados— y los marcadores
caían a la mitad de donde van. Ahora el ayudante lee la tasa del agregado,
escucha cuando cambia a mitad de la clase, toma solo los canales del tap (antes
promediaba también el micrófono de los AirPods, y además lo dejaba abierto) y
entrega siempre 48 kHz.

**El WAV va atado al reloj**, porque de eso depende sincronizar con la cámara:
- El hilo de audio del ayudante no escribe el pipe: deja las muestras en un
  anillo de diez segundos y otro hilo las manda. Antes esperaba al pipe, y con
  Node ocupado se perdían ciclos de audio.
- Si la salida de audio cambia o desaparece (los AirPods al estuche), el
  ayudante sale con un código y Node lo vuelve a lanzar solo, sobre la salida
  nueva, sin cortar la grabación.
- **Y si Note Taker se va de golpe, el ayudante se va con ella.** Esto es el
  arreglo de algo feo: un ayudante huérfano se queda con el tap y el
  dispositivo agregado tomados para siempre, y los dos son privados —no salen
  en ninguna lista, ni en Configuración de Audio MIDI— así que es hardware
  ocupado que nadie puede encontrar, y lo único que lo arreglaba era dar con el
  proceso y matarlo a mano. La red que había no alcanzaba: el hilo escritor se
  entera de que nadie lee cuando el `write` devuelve EPIPE, pero sin sonido no
  escribe nunca, y sin sonido es justamente cuando esto pasa; y el SIGTERM solo
  llega si la app alcanzó a mandarlo, que un cierre forzado no lo hace. Ahora
  el ayudante mira cada dos segundos si su padre sigue ahí (`getppid() == 1` es
  el padre adoptado por launchd) y, si no, suelta todo y sale. Comprobado
  contra el binario de antes, matándole el padre a los dos: el viejo sigue
  vivo con el tap tomado y el nuevo se va solo.
- Si no llega audio (una traba, un rearme), Node rellena el hueco con silencio
  para que el WAV no quede más corto que la clase; si lo que faltaba llega tarde,
  se descuenta del relleno. Se avisa en pantalla y queda en el registro.
- Y si sigue sin llegar nada **diez segundos**, no se queda mirando: tira el
  ayudante y abre otro. Antes solo se avisaba, y el proceso trabado seguía vivo
  con el tap tomado mientras el WAV se llenaba de silencio puesto; lo único que
  lo arreglaba era volver a Preparar y elegir la entrada otra vez, a mitad de
  una clase. Diez y no uno y medio porque un rearme tampoco es gratis —hay que
  crear otra vez el tap y el dispositivo agregado— y porque con el tap de una
  app que no llegue nada un rato puede ser normal. Como mucho uno por minuto:
  si no se arregla, insistir tampoco lo arregla.
- La sesión compara cada segundo lo grabado contra el reloj (`vigilarDeriva`).
  Si se atrasa más de dos segundos, lo avisa. Es la pregunta que habría
  encontrado el error del doble de velocidad en el primer minuto.
- Y si el procesado de un pedazo revienta —el disco lleno es el caso—, ese
  pedazo no llegó al WAV y todo lo que viene detrás queda corrido contra la
  cámara. La barra pasa a **`audio perdido`** en rojo y no se borra sola:
  cuántos pedazos se perdieron y por qué están en la explicación del renglón, y
  el aviso sale una sola vez porque esto puede fallar doce veces por segundo.
  Antes el motor lo decía y no lo recibía nadie: el ayudante seguía vivo, el
  medidor seguía moviéndose y el agujero se descubría al abrir el XML.
- **Lo mismo por el lado del micrófono.** Ahí los pedazos los manda la ventana
  y el que revienta revienta del lado de Node, así que hasta ahora terminaba en
  el diario y en ningún otro sitio. Va a la misma pastilla, con una diferencia:
  el puente los cuenta y los junta antes de cruzar —el primero sale en el acto
  y después uno cada dos segundos, con la cuenta acumulada—, porque doce avisos
  por segundo son doce repintados por segundo de una pantalla que ya dijo lo
  que tenía que decir.

La primera versión de esta red medía la tasa por el reloj y remuestreaba si no
coincidía. Una revisión mostró que no distinguía "no llegó nada un rato" de
"llega a otra tasa": una pausa de tres segundos la hacía creer 24 kHz y
estiraba el audio bueno al doble. Se sacó.

**Sobre el silencio no se escribe.** Zoom manda ceros exactos cuando nadie habla,
y sobre eso Whisper escribe lo que aprendió de los subtítulos: «Gracias.»,
«Gracias por ver el video.». `engine/sonido.js` mide el nivel de cada recorte: si
no suena nada no se le pregunta a Whisper, y una palabra sin sonido alrededor se
descarta.

El corte **no es un número fijo**. Uno de −60 dBFS quedaba DEBAJO del ruido de
una sala de verdad —con AirPods el piso está en −65— y no filtraba nada. Lo que
separa es cuánto sobresale del ruido de ESE micrófono: el piso se aprende de las
últimas 300 pasadas y se le piden **+24 dB**, que es la mitad justa entre lo
dicho (nunca bajó de +30) y lo inventado (nunca pasó de +19).

Y no alcanza con el pico: un clic de teclado llega a −33 dB y pasa cualquier
corte de nivel. Lo que un golpe no tiene es duración, así que lo que se mide es
**tiempo sostenido sobre el corte, 150 ms**. Con eso se van las palabras
inventadas de las dos grabaciones reales sin tocar ninguna de las dichas, y de
paso casi la mitad de las pasadas ya ni llegan a Whisper.

**Lo que la lista no deja elegir en verde.** Los nombres de la lista confunden, y
el error se descubría después de la clase:

| entrada | qué pasa |
|---|---|
| Audio de Zoom (la llamada) | la voz de la reunión. En verde |
| **ZoomAudioDevice (Virtual)** | parece la llamada y **no lo es**: es lo que Zoom usa para *mandar* el sonido de la Mac al compartir pantalla. En rojo |
| un micrófono (el de la Mac, el del iPhone, los AirPods) | graba la sala. En ámbar, con «Es una clase presencial: usar el micrófono» para cuando sí es eso |
| BlackHole, Loopback, un dispositivo agregado | sirve si Zoom manda su sonido ahí |

Con los auriculares Bluetooth hay además otro motivo para no elegir su
micrófono: abrirlo los pasa a modo llamada y el sonido en los oídos empeora.

Sin el ayudante —una Mac con macOS anterior a 14.2, o una copia sin
`bundle-binaries.sh`— queda el camino de siempre: instalar
[BlackHole](https://existential.audio/blackhole/), armar un dispositivo de salida
múltiple con BlackHole y los auriculares, ponerlo como altavoz en Zoom y elegir
BlackHole en Note Taker.

Si la fuente es una interfaz o una grabadora, se elige su línea y listo. La app
abre la entrada **sin** cancelación de eco, sin supresión de ruido y sin control
automático de ganancia: las tres están hechas para una llamada y acá arruinan lo
que importa —el automático sube el fondo en los silencios, que es lo que
confirma un «Pausa», y las tres cambian la onda del WAV, que es la que se
sincroniza contra las cámaras—.

## El flujo del editor en Premiere

1. Importar el XML. Entra un bin con el WAV y una secuencia con el audio en A1.
2. Poner los archivos de cámara en la misma secuencia.
3. **Sincronizar por forma de onda**, el WAV de A1 contra el audio de cada
   cámara.
4. Cortar siguiendo los marcadores. Se salta de uno a otro con la navegación de
   marcadores de Premiere; el comentario de cada IN trae la nota y lo primero
   que se dijo.

Para ver cómo queda sin grabar nada:

```bash
node tools/ver-marcadores.js --fps 29.97
```

Escribe un XML de prueba en `/tmp` con las cinco vistas, tres claquetas como las
de una clase vieja y una toma desactivada que no tiene que aparecer.

## El proyecto de Premiere de la carpeta

**Exportar proyecto**, en la cabecera de Sesiones, abre un panel en tres pasos
—cuántas capturas hay, qué se ve en cada vista y cómo queda cada clase, dibujado
en vivo— y abajo tiene **las dos salidas de la misma carpeta**: un proyecto de
Premiere, o la carpeta con la que el agente de OpenFilm arma el primer corte (ver
**Exportar para OpenFilm**). Los tres pasos valen para las dos, así que se eligen
una vez; al exportar, el pie del panel dice qué quedó y trae **Mostrar en
Finder**.

**Exportar .prproj** escribe `<carpeta>/Proyecto/<carpeta>.prproj`.

![El panel del proyecto de Premiere, ya generado](docs/capturas/prproj-listo-1180.png)

**Lo que sale:**

- **Una anidación por captura** (`Captura 1`, `Captura 2`…), vacía de vídeo: es
  donde sueltas el archivo de esa cámara o de esa pantalla y lo sincronizas. Las
  clases van una detrás de otra, con cinco minutos en negro entre clase y clase,
  como en Class Cut. Cada anidación trae, silenciados:
  - el WAV de referencia de cada clase, entero y en su franja, para sincronizar
    contra su onda;
  - en las capturas 2 en adelante, además la Captura 1 anidada en A1, para
    sincronizar cualquier captura contra la primera;
  - en las clases grabadas cuando la app todavía las anotaba, un marcador por
    cada claqueta, y ninguno más: acá adentro lo único que se hace es alinear, y
    la onda tiene que estar a la vista.
- **Una vista puede llevar varias capturas.** En el menú, cada vista es una fila
  de cajitas: las encendidas son las que la componen y el orden es el apilado,
  **de abajo hacia arriba como las pistas de Premiere, así que la de más a la
  derecha es la que tapa**. Se cambia arrastrándolas, o con las flechas si
  llegaste con el teclado. El recuadro que las junta es cómo van las dos:
  - **Con recuadro, anidadas**: las capturas van adentro de una anidación propia
    y el encuadre del recuadro se acomoda **una vez** para toda la carpeta. Dos
    vistas pueden tener la misma pareja apilada al revés, y son dos anidaciones
    distintas. **La anidación se llama como la vista** —`X2`, `R`— y no como su
    composición: en la precortada ese nombre es el del clip, y ahí lo que hace
    falta leer es qué plano es, no de qué capturas está hecho. Si dos vistas
    comparten una, lleva los dos nombres (`PV y R`), porque tocar su encuadre
    las cambia a las dos.
  - **Sin recuadro, sueltas**: cada captura va en **su propia pista** de la
    precortada y se acomoda toma por toma. Las pistas se ordenan para que la de
    encima quede arriba; si dos vistas sueltas piden apilados contrarios no hay
    forma de cumplir las dos —las pistas son las mismas— y se avisa cuál quedó
    sin cumplir y que la solución es anidar una de las dos.
- **Y cada captura dice qué hace en las tomas de las OTRAS vistas**, con la
  palabra que lleva al lado (una sola para la anidación entera, que es un clip
  en una sola pista):
  - **«en todas»**: queda **puesta en todas las tomas** de la clase, apagada
    donde no le toca, y cambiar de plano es encenderla ahí mismo. Es como trabaja
    Class Cut, y es lo que viene puesto.
  - **«solo PV»** (la sigla de su vista): entra **solo en las tomas de su vista**
    y en las demás su pista queda vacía. Línea de tiempo limpia, a cambio de que
    ahí ya no haya un clip para encender. Si dos vistas comparten una pista y no
    piden lo mismo, queda puesta y se avisa cuál quedó sin cumplir.

  Estuvo dibujado —la pista vista de lejos, un clip largo contra uno corto— y a
  15 px eran dos rectángulos que había que apretar para saber qué hacían. Los
  estados de esta app van en palabras, y este no era la excepción.
- **El menú es ancho a propósito.** Una vista que use las seis capturas es una
  fila de seis cajitas con su palabra, y eso mide más que un panel normal: el
  menú usa el panel ancho —el mismo del visor de la foto— y en la ventana más
  chica que la app deja abrir, 900 px, el peor caso entra en un solo renglón. Si
  aun así no cupiera, las cajitas envuelven; lo que no hacen es empujar el panel
  detrás del borde de la ventana, que es lo que pasaba antes: quedaba una barra
  de desplazamiento horizontal y las siglas de las vistas fuera de la pantalla.
  Los párrafos no crecen con el panel: se quedan en la medida de lectura.
- **Una secuencia precortada por clase**: las tomas que van al XML una detrás de
  otra, con los bordes ajustados a la onda. Hay un track de vídeo por cada
  captura o grupo que usan las vistas, y en cada toma solo está encendido el de
  su vista; para cambiar de plano se enciende otro. A1 es el audio de la
  Captura 1 y A2 el WAV de referencia, con el track silenciado.
- **Un color por anidación**, el mismo en el panel que en la línea de tiempo,
  así que una franja de color dice qué se está viendo sin leer el nombre del
  clip. Las **capturas** van cerúleo, lila y mango, que son los que el editor
  eligió, y siguen con lo que queda de la paleta; una anidación que **es una
  vista** va del color de esa vista —el mismo que tiene en las notas— traducido
  a la etiqueta más cercana de Premiere: `R` mango, `S` bosque, `MG` iris, `X2`
  violeta. **`PV` es la excepción**: su rojo no existe en esta paleta —lo más
  cercano es un marrón que no se parece a nada— y va cerúleo, que es además el
  color de la Captura 1, que es la cámara del profesor.
  El color de una ranura de etiqueta **es una preferencia de Premiere**
  (`BE.Prefs.LabelColors.N`), no una constante del formato, y lo que el clip
  guarda al lado del nombre es una caché de cómo estaba esa preferencia el día
  en que se pintó: por eso barrer los proyectos del disco da respuestas
  distintas para la misma ranura y los ocho enteros se leyeron del archivo de
  preferencias, que son los de fábrica.
- **Tres sitios para los marcadores, con tres trabajos.** Mezclarlos los arruina
  a los tres, así que cada uno lleva lo suyo y nada más:
  - **el audio de referencia**, todos los de la sesión, sin cortar y en el
    momento en que se dijeron. Son marcadores de clip, o sea del archivo: están
    en el monitor de origen y viajan con el WAV adonde se lo ponga, también
    adentro de las anidaciones y en A2 de la precortada;
  - **las anidaciones**, solo las claquetas de las clases que las traen;
  - **la precortada**, los marcadores cortados y estirados sobre el bloque de
    cada toma, que es lo que se lee al editar.
- **Y en la precortada, solo donde hay algo que leer.** El plano ya se ve —la
  pista encendida, con su color—, así que las tomas sin nota no llevan marcador:
  uno por toma diciendo «Toma 4 · PV» era repetir en una tira de colores lo que
  la línea de tiempo ya dice, y tapaba los pocos que traen algo escrito. El de
  una toma con nota **abarca el bloque entero**, porque la nota es de la toma y
  no de su principio; los de un pedazo comentado siguen durando lo que dura ese
  pedazo. En el XML siguen estando todos: ahí no hay pistas que mirar.

Como las precortadas cortan SOBRE las anidaciones, en cuanto sincronizas una
captura adentro de su anidación, todos los cortes de todas las clases la
muestran bien.

**Un proyecto que ya existe no se pisa en silencio.** Al generar otra vez sale
la pregunta: guardar uno nuevo al lado (`curso 2.prproj`), reemplazarlo o
cancelar. Si generas uno por día, copias lo que haga falta del nuevo al viejo.

**La configuración se recuerda por carpeta**, en `xml/Datos/prproj.json`, y la
última que usaste es el punto de partida de una carpeta nueva.

### La plantilla

Un `.prproj` no se escribe de cero: se clona una plantilla que guardó Premiere,
porque el formato cambia entre versiones y la plantilla trae todo correcto
(ver la cabecera de `engine/prproj.js`). La app lleva la suya adentro, en
`plantillas/`, así que en otra Mac no hay que buscar nada.

La que viaja hoy salió del proyecto con el que se probó Class Cut, pasada por
`tools/limpiar-plantilla.js`: un proyecto real trae también el curso con el que
se armó, y eso no puede instalarse en otra Mac. La herramienta le saca la
transcripción de esa clase —1,4 de sus 1,8 MB— y cambia todas las rutas y
nombres de archivo por unos neutros que no existen en ninguna máquina. De 516 KB
queda en 33, y lo que queda son las piezas y sus medidas.

**Las huellas de archivo se quitan solo de los medios que apuntan a un
archivo.** La 1.0.0 salió con la plantilla limpiada sin esa distinción: perdió
el `ModificationState` de un medio interno de Premiere («SyntheticTranscript»),
y Premiere daba por dañado todo proyecto que armaba la app. La plantilla lo tiene
de vuelta desde la 1.0.5, la herramienta ya no lo toca, y
`tests/lo-que-va-a-premiere.test.js` falla si una plantilla instalada lo pierde.

```
node tools/limpiar-plantilla.js <proyecto.prproj> /tmp/Plantilla.prproj
node tools/validar-plantilla.js /tmp/Plantilla.prproj --instalar
```

Para hacer una desde cero, en Premiere, con material de prueba cualquiera:

1. Secuencia nueva a **30 fps**, 1920×1080. Los cuadros por segundo de todas las
   secuencias que se generen salen de acá.
2. En esa secuencia, al menos **un clip de vídeo** en V1.
3. **Un clip de audio mono** en una pista de audio (un WAV de un canal; los de
   Note Taker sirven).
4. **Un clip de audio estéreo** en otra pista (un WAV o un vídeo con audio de dos
   canales).
5. **Un bin** cualquiera en el panel de proyecto.
6. Guardar. Nada de lo que tenga adentro llega al proyecto generado: la app
   descuelga todo y lo usa solo como molde.

`tools/validar-plantilla.js` revisa que no falte ninguna de esas piezas, dice a
cuántos cuadros por segundo está, genera un proyecto de juguete con ella y lo
vuelve a leer antes de instalarla. Ojo con una cosa: quien abra el proyecto
necesita **la misma versión de Premiere o una más nueva** que la que guardó la
plantilla.

## Exportar para OpenFilm

La otra salida del mismo panel, nueva en la 1.2.0. [OpenFilm](https://openfilm.dev)
es un editor de vídeo donde el montaje lo hace un agente al lado de la persona, y
un proyecto suyo no es un archivo cerrado como el `.prproj` sino **una carpeta
con un `film.html`**: HTML que dice qué clip entra cuándo, que se lee y se
escribe como texto.

Se entrega igual de armado que el `.prproj` —las mismas anidaciones y los mismos
cortes— y además con lo que el agente necesita para seguir desde ahí: lo que se
dijo palabra por palabra, las tomas en segundos y una guía con los números de
esta carpeta. Lo que él o la persona editen después no se pisa al volver a
exportar.

![El panel después de exportar a OpenFilm: el pie dice qué quedó y qué hacer con eso](docs/capturas/openfilm-listo-1180.png)

**La carpeta del curso ES el proyecto de OpenFilm.** **Exportar a OpenFilm**
escribe al lado de lo que ya hay:

```
<curso>/
  film.html                  las clases precortadas, una detrás de otra
  parts/captura-1/film.html  la anidación de esa captura: ahí se suelta su vídeo
  parts/vista-r/film.html    la de una vista compuesta, con sus capturas apiladas
  parts/clase-01/film.html   la precortada de esa clase, con sus tomas
  parts/clase-01-sin-cortar/ la misma clase de punta a punta
  PRIMER-CORTE.md            la guía: qué hay acá, qué falta y qué sigue
  notas-de-rodaje/
    clases.json              todas las clases y sus tomas, con los tiempos en segundos
    clase-01.md …            el guion de cada clase: toma, vista, nota y lo que se dice
    secuencias.json          la huella de cada film escrito, para no pisar lo editado
  xml/                       lo que la app ya escribía al grabar
    Audio/*.wav              el audio de cada clase, donde siempre estuvo
    Audio/*.vtt              lo que se dijo, palabra por palabra, en segundos de ese WAV
  assets/captura-1/ …        vacías: ahí se suelta el vídeo de cada cámara o pantalla
  Proyecto/                  el `.prproj`, si se exportó también para Premiere
```

**El corte va armado, no explicado.** Al principio esto escribía solo los datos y
la guía le pedía al agente que montara; abrir el proyecto entonces no mostraba
nada, y lo que había que montar es justamente lo que la app ya sabe de memoria.
Ahora escribe las secuencias (`engine/openfilm-film.js`), con el mismo armado que
el `.prproj`: una anidación por captura con las clases en fila y el audio de
referencia muteado, una por vista compuesta, una precortada por clase y la clase
entera al lado. Al abrir, la línea de tiempo ya está cortada y cada clase es una
anidación en la que entrar a iterar.

En la precortada hay **una pista por vista**, igual que en Premiere: en cada toma
está encendida la de su plano y las demás quedan ahí, apagadas con `disabled`
—ni se ven ni se oyen, y su lugar se mantiene— así que cambiar de plano es
encender el clip que ya está. Una pista es de **su vista** y no de su fuente: dos
vistas pueden usar la misma captura, y mirando la fuente el mismo clip quedaba
encendido en dos pistas a la vez.

**Lo que se edite no se pisa.** Al escribir cada secuencia se anota su huella en
`notas-de-rodaje/secuencias.json`; al volver a exportar se refrescan las que
siguen igual que como quedaron y se dejan las que cambiaron, con un aviso que las
nombra. Un `film.html` que ya estaba y que la app no anotó —de otra herramienta,
o del agente— tampoco se toca. Borrar una secuencia la devuelve con los cortes de
hoy. Es la misma pregunta que el `.prproj` resuelve con un diálogo —¿se
reemplaza lo que ya está?— resuelta archivo por archivo.

Las notas de rodaje, la guía y los `.vtt` sí se reescriben en cada exportación:
son datos que salen de los sidecars, y `xml/` es de donde sale todo.

Primero esto escribía una subcarpeta `OpenFilm/` con el audio adentro, y tenía
dos costos. Uno a la vista: en OpenFilm había que abrir la subcarpeta, y quien
abría el curso recibía «No film in this folder». El otro, peor: **el audio ya
está en `xml/Audio/`**, así que llevarlo adentro era duplicar gigabytes o llenar
la carpeta de enlaces. Abriendo el curso, el audio se nombra donde vive y el
`.vtt` va a su lado, que además es donde el protocolo de OpenFilm lo busca.

Una carpeta de curso **copiada** —el editor recibe una copia y la original sigue
en su sitio— deja los sidecars nombrando la original. Para OpenFilm gana el audio
que esta carpeta tiene en su `xml/Audio/`, porque es lo único que puede servir; y
si el audio no está en ninguna parte adentro, se dice en vez de escribir una ruta
que no resuelve.

**Los cortes son los mismos que van a Premiere.** El plan sale de
`prproj-plan.planear` —el mismo que arma el `.prproj`— y el exportador solo lo
traduce a segundos y a nombres de archivo. Dos exportadores de la misma clase
pueden diferir en muchas cosas; en dónde cae un corte, no.

**Cada toma trae su lugar en tres relojes**, y los tres hacen falta:

| Campo | Qué mide | Para qué |
|---|---|---|
| `enElAudio` | dónde cae en el WAV de su clase | recortar el audio limpio, buscar sus palabras |
| `enLaCaptura` | dónde cae en el film de su captura, con la clase en su franja | el `#t=` del clip |
| `enLaPrecortada` | dónde cae en la precortada, con las tomas pegadas | el `at` del clip |

Sin los tres, la cuenta la tiene que hacer el agente, y es la clase de cuenta
cuyo error no se ve hasta mirar el corte.

**El `.vtt` es lo que Premiere no puede recibir.** OpenFilm lee, al lado de cada
audio y con su mismo nombre, un WebVTT con las palabras marcadas una por una
(`engine/vtt.js`): con eso sus subtítulos salen solos y el agente puede editar
leyendo lo que se dijo. Las palabras salen de las tres fuentes que la app tiene
—lo que quedó en cada toma, sus orillas y el colchón del vivo— en ese orden de
confianza y sin repetir, que es la misma regla con la que la pantalla dibuja el
gris de alrededor de una toma.

**La guía lleva los números de esa carpeta y no instrucciones generales**
(`engine/openfilm-guia.js`): las clases con su franja, las capturas con su
carpeta, las vistas con su apilado, cuántas tomas tiene que quedar cada clase, y
qué revisar antes de darlo por hecho. Lo único que no se le puede dar hecho es
**la sincronía** —el desfase entre el vídeo de cada cámara y el WAV—, así que la
guía le pide que lo calcule y que lo diga antes de seguir. Y trae un plan B: si
un film anidado recortado no reproduce bien o la vista previa se arrastra, que
los clips apunten directo al vídeo de la cámara con el desfase ya sumado.

**Lo único que falta es el vídeo de cada captura**, que la app no tiene: se
suelta en su anidación y se sincroniza ahí una vez, contra la onda del audio de
referencia, y con eso queda sincronizado el curso entero. Es lo mismo que se hace
en Premiere, y la guía se lo pide al agente con los números de cada clase.

Lo que el formato de OpenFilm sí tiene y Premiere no es que **una vista anidada,
una precortada y la clase entera son todas films**, y un film puede ser clip de
otro: la misma idea de las anidaciones, sin un formato binario de por medio.

## Las dos lecturas de Whisper

Hay dos ciclos y la separación es lo que protege el transcript.

| | cuándo | modelo | qué queda |
|---|---|---|---|
| **en vivo** | cada 2 s de audio, sobre los últimos 6 s | el grande (`large-v3-turbo`) con DTW, cargado en `whisper-server` | el texto que se ve mientras se habla, y la hora de las señales |
| **toma** | al cerrar cada toma | el grande, con alineación DTW (`whisper-cli`) | el texto del XML |

### Una toma no se lee cortada en seco

La relectura de una toma pide su tramo **con audio a los dos lados**, y eso no
es para mejorar el texto: es lo que hace que el OUT caiga donde se habló.

Reportado grabando el 13/10: «si cierro una toma manualmente después de que dijo
algo, me hace el transcript como si lo parara cuando dije pero no transcribe lo
que dijo en ese último momento». Al cerrar con el botón, el WAV termina justo en
el OUT y la relectura salía al instante, así que Whisper recibía un audio
cortado a mitad de frase. Releyendo la MISMA toma de esa clase de las dos
maneras:

```
cortado en el OUT   …PROMP Research «¡Suscríbete al canal!»   (y nada detrás)
con su orilla       …PROMP Research.  │ buenísimo Alejo Alejo mientras tanto…
```

En ese borde Whisper escribe lo que tiene aprendido de los subtítulos. Y no
quedaba en texto de más: el OUT provisional se acercaba A esa palabra inventada,
así que lo dicho de verdad quedaba FUERA de la toma. Eso es lo que se veía como
«el transcript retoma más adelante».

Así que una toma espera a que el audio pase su OUT antes de releerse, y mientras
tanto muestra el texto del ciclo en vivo, como siempre. Al terminar la clase se
lee con lo que haya: esa orilla ya no va a llegar nunca. Esa última toma, que se
lee cortada por fuerza, **se defiende sola**: se descarta la tirada final que
comparte la misma hora de comienzo —tres palabras dichas no empiezan en el mismo
milisegundo— y los créditos aprendidos, solo en el último segundo y medio del
recorte.

### Lo que se dijo entre dos tomas

La orilla de cada toma llega **hasta su vecina** —el OUT de la anterior y el IN
de la siguiente— con un tope de noventa segundos, en vez de doce fijos. Más
cerca que eso también manda la vecina, y achicar ahí es lo correcto: lo que está
más allá de su borde ya es texto suyo.

Es para poder tocar el tramo entre dos tomas desde cualquiera de las dos, que
es lo que el editor pidió: «si hay transcript entre ambas, debería poder
modificar en cualquiera de los 2 lados». Mientras la clase corre ese texto está
en las palabras sueltas, pero esas **no se guardan**: viven en la memoria de la
sesión, así que cerrada la clase el tramo no existía para nadie. Ahora queda
escrito en las dos tomas, en el `despues` de una y en el `antes` de la otra.

Y abrir una toma con «3, 2, 1» ya no vacía las palabras sueltas. Se vaciaban por
un motivo que sigue siendo cierto —una toma nueva no puede retroceder hasta una
tirada que ya es de otra toma— pero eso es un piso para el retroceso, no una
razón para tirar el texto.

### Nada se tira callado

El filtro de nivel (`engine/sonido.js`) es el único sitio de la app que puede
hacer desaparecer algo que el profesor dijo, y hasta acá lo hacía sin dejar
rastro: el diario decía que la toma se había releído bien y el texto tenía un
hueco. Ahora cada lectura anota qué palabras quitó, a qué nivel sonaban y contra
qué corte se las midió (`lectura.filtrada`), y cada relectura con cuánta orilla
se leyó (`relectura.leida`).

Eso es lo que permitió diagnosticar el otro hueco del 13/10, el de la toma 10:
el profesor calló siete segundos cambiando de slide y después dijo «a raíz de la
ausencia…»; Whisper, leyendo la toma entera, le puso a CINCO palabras la misma
hora —4713,6 s, en mitad de ese silencio— y el filtro tiró cuatro porque ahí de
verdad no sonaba nada: −82,8 dB contra un corte de −35. Las dos piezas hicieron
lo suyo bien y aun así se perdieron palabras dichas.

La red para eso son los **huecos con voz**: si entre dos palabras de una toma
quedan más de dos segundos con voz sostenida y ni una palabra escrita, ese tramo
se lee aparte, con un segundo y medio de margen a cada lado, y lo que salga se
mete en su sitio sin repetir. Un recorte corto no le deja a Whisper dónde
descolocar las palabras. Un silencio de verdad —el de cambiar de slide— no se
relee: no hay nada que rescatar y sería pagar una pasada para que invente.

**Y una lectura que no escribe nada no borra la nota.** Pasa con una voz que
entra muy baja por la llamada —el filtro la deja debajo del corte— o con un
tramo donde Whisper solo inventa: el reparto dejaba la toma sin una palabra, y
como mover un borde manda a releer, se veía como que el gesto había borrado el
texto. Ahora la toma se queda con el texto del vivo y marcada **sin releer**,
para pasarle Regenerar, y el diario lo dice (`relectura.vacia`).

### El texto en vivo

Hasta la versión anterior el ciclo en vivo era el de Class Cut tal cual: cada
3 s, relanzando `whisper-cli` con el modelo chico (`ggml-small`). En Class Cut
ese texto se tiraba —solo servía para oír «3, 2, 1» y «Pausa»— así que no
importaba que fuera malo. Acá se muestra, y se notaba: sobre el audio de una
prueba por Zoom escribía «Proven, no Proven», «¡Sigual!», e inventaba «nos
vemos en el próximo vídeo, ¡hasta la próxima!» sobre los silencios.

Qué modelo usar salió de medir y no de elegir. Para español, en las
comparaciones publicadas de 2026 (FLEURS y similares), el orden en error por
palabra es Qwen3-ASR 1.7B (~3,4 %), Whisper large-v3-turbo (~3,6 %), Parakeet
TDT v3 (~4,5–4,9 %) y el SpeechAnalyzer de macOS (~5,4 %); Whisper small queda
bastante más atrás. Parakeet es el más rápido (corre en el Neural Engine) y
SpeechAnalyzer el de menos latencia, pero los dos se equivocan más en español.
Qwen3-ASR acierta apenas más que el turbo y necesita otro motor entero.

Y en esta máquina (M3 Max), sobre pedazos de 6 s del audio de Zoom:

| | por pasada | texto |
|---|---|---|
| `whisper-cli` + small | 0,76 s | «Esto inicia el primera tomo» |
| `whisper-cli` + turbo | 0,96 s | «esto inicia la primera toma» |
| `whisper-server` + turbo | **0,54 s** | «esto inicia la primera toma» |

Casi todo el costo de una pasada era cargar el modelo. Con el turbo cargado de
una vez en `whisper-server` (`engine/oido-residente.js`), el modelo bueno sale
más rápido que el chico relanzado. Si el servidor no está o se cae, el ciclo
vuelve a `whisper-cli` con el chico y la clase sigue.

Tres cosas más del ciclo, cada una por algo que se vio:

- **Lo del final de cada pasada no se cree todavía** (`COLA_MS`). La última
  palabra de un pedazo suele estar cortada («funcion» por «funcionando»); la
  pasada siguiente la oye entera. Pero se mira para saber qué sigue a «Pausa»,
  o «pausa en el flujo» cerraría la toma.
- **El solape se engancha por el texto y no por la hora.** Sin DTW, la hora de
  una palabra se corre hasta medio segundo de una pasada a otra, y comparar
  horas perdía palabras («Esto inicia la primera toma» llegaba como «inicia la
  toma») y repetía otras. Se busca la cola de lo ya oído adentro de la ventana
  nueva y se sigue después, como hace whisper_streaming.
- **Con DTW, como la relectura.** Son estos tiempos los que ponen el IN de
  «3, 2, 1» y el OUT de «Pausa». Sin la alineación contra el sonido caían hasta
  medio segundo corridos, y la relectura —que sí la usa— después ponía las
  palabras a un lado distinto del borde. Cuesta 0,15 s por pasada.
- **Cada dos segundos de audio, sobre seis.** Whisper procesa la ventana entera
  en cada pasada, así que con una pasada por segundo cada segundo de clase se
  transcribía seis veces: el vivo solo llevaba la GPU de 39 % a 87 %. Cada dos,
  a 67 %, con la misma pasada; con una relectura corriendo, cada tres
  (`NUEVO_MIN_RELEYENDO_MS`). Lo que se dice tarda 1,7 s de mediana en aparecer.

`node tools/medir-vivo.js --wav=<audio> --salida=/tmp/textos.txt` recorre un
audio con la forma vieja y la nueva y deja los dos textos al lado del de
referencia.

`node tools/banco-carga.js --wav=<audio> --minutos=4 --salida=antes.json` mide
lo otro: **cuánto le cuesta a la Mac**. Le pasa la clase al motor a ritmo real
—el PCM contra el reloj, el ciclo con su propio `setInterval`— y dice la GPU, la
CPU y la memoria de cada proceso, cuánto tarda cada pasada y cuánto tarda en
aparecer lo que se dice. Con `--contra=antes.json` pone los dos lados: un cambio
que alivia la Mac pero mueve las tomas o pierde texto no sirve, y así se ve.

#### Lo que se probó para aliviar la Mac y no entró

Todo medido con el banco en un M3 Max, sobre clases de verdad. Queda escrito
para no volver a probarlo a ciegas:

- **Saltear la pasada cuando lo NUEVO de la ventana es silencio.** Dos pasadas
  seguidas comparten casi toda su ventana, así que cuando el profesor se calla
  las siguientes vuelven a transcribir lo mismo de antes hasta que el silencio
  llena los seis segundos. Saltearlas parecía gratis, y llegó a entrar. Medido
  después sobre cinco clases del curso de NemoClaw (88 minutos, las dos
  versiones una atrás de la otra): **un 5 % menos de trabajo** —en la clase 12,
  700 pasadas con Whisper contra 722— y en cuatro de las cinco clases el mismo
  texto y las mismas tomas. En la quinta **se perdió una toma**: la de 21:58,
  que está en el XML de ese día y que la versión anterior abre. Y lo que lo
  cierra: concediendo dos pasadas de confirmación en vez de una, la toma vuelve
  y el ahorro desaparece entero —las mismas 722 pasadas de antes del cambio—.
  O sea que lo único que ahorraba era no confirmar lo último que se dijo antes
  de callarse, que es justo donde viven la «Pausa» y el «3, 2, 1». Aparte, y
  conviene saberlo: el vivo es sensible a la alineación de las ventanas. A la
  1.0.3, corriéndole el audio de esa clase medio segundo, se le pierde esa
  misma toma y además otra. No salva al salteo, pero evita atribuirle a un
  cambio cada toma que baila.
- **El codificador en el Neural Engine (Core ML).** Es la idea más prometedora
  —el codificador se va al ANE, que está ocioso, y el decodificador se queda en
  la GPU—, y funciona: compilando whisper.cpp con `-DWHISPER_COREML=1` y
  poniendo `ggml-large-v3-turbo-encoder.mlmodelc` al lado del modelo, la ventana
  de 6 s baja de 638 a 575 ms, **un 10 %**, con el mismo texto (comparado sobre
  una toma de tres minutos, alternando pedidos entre los dos servidores
  levantados a la vez para que vean la misma Mac). Lo que cuesta: **1,1 GB más
  de descarga** en cada Mac —sobre los 2 GB que ya se bajan—, 23 s la primera
  vez que se carga en cada equipo, y otro binario que mantener. Diez por ciento
  no paga eso. El encoder ya convertido está en el mismo repo del que la app
  baja los modelos, así que el día que convenga es bajarlo y recompilar.
- **El modelo cuantizado (`large-v3-turbo-q5_0`, 547 MB contra 1549).** Sale
  **6 % más lento** (490 ms contra 462) además de peor: en Apple Silicon el
  modelo entero mapea mejor a la GPU y lo cuantizado se paga en
  descuantizar. Solo ahorraría descarga y memoria, que no es lo que falta.
- **Más o menos hilos de CPU** (`-t`): nada. Está anotado en `oido-residente.js`.
- **La ventana de la app**: 2,3 % de un núcleo. Está anotado en `pantalla-vivo.js`.

El de toma sigue siendo el que queda: corre una vez, sobre la toma entera, con
la alineación contra el sonido, y ESE texto es el del XML. Así el transcript
del XML nunca se arma pegando pedazos, que es de donde salen las palabras
cortadas y los tiempos que no cierran.

**Y va por `whisper-cli`, en su propio proceso, aunque el servidor del vivo
tenga el mismo modelo cargado.** Parece desperdicio —recarga 1,6 GB en cada
toma y deja dos copias del modelo en memoria— y se probó pasarlo al servidor.
No sirve, por dos medidas:

- **El servidor atiende de a un pedido.** Con el vivo andando, una relectura de
  tres minutos lo deja esperando 3,6 s, y eso es justo lo que no puede pasar
  mientras alguien habla. En su propio proceso compite por la GPU, pero no
  bloquea a nadie.
- **Y no dice lo mismo.** El servidor del vivo arranca con sus banderas
  (`-sns`, entre otras): sobre el mismo audio devolvió 251 palabras contra las
  261 de `whisper-cli`, y otra puntuación. Que el texto del XML dependa de si
  la toma se releyó durante la clase o al cerrarla es peor que cualquier
  segundo que se ahorre.

Lo que sí se gana con el modelo ya cargado, medido sobre una toma de tres
minutos: 3,8 s contra 5,0 s. Son 1,2 s por toma, y solo se cobrarían al cerrar,
que es el único momento sin vivo a quien bloquear.

**El solape no es un descuido.** Una señal que caiga justo en el borde entre dos
pasadas aparece partida en las dos y completa en ninguna; con el solape llega
entera en la segunda, y los duplicados se descartan donde se sabe qué es una
palabra repetida y qué es una señal repetida.

**Si Whisper se muere, hay política** (`engine/insistir.js`). Se distinguen dos
cosas: si el sistema se lo llevó por delante, eso cede y se insiste una vez; si
whisper.cpp contestó que no puede, eso no cambia repitiéndolo y se baja al
modelo más liviano que haya. Se baja por **peso** y no por calidad, porque el que
sigue en calidad pesa el doble y pedirle el doble de memoria a una máquina que
se acaba de quedar sin memoria no es un plan. Si no se pudo con ninguno, la toma
queda marcada como **sin releer** y «Regenerar» la limpia después, con la clase
ya grabada y la máquina libre.

## Reanudar

Si la app se cierra en medio de una clase, la sesión queda **abierta** y se
puede reanudar: mismo XML, mismo cero, y el audio nuevo entra como otro clip en
su lugar.

Es lo que protege el único invariante que importa: que de una clase salga UN XML
con los tiempos cerrados de punta a punta. Con dos XML, el editor tendría que
sincronizar dos veces, que es justo el trabajo que esta app existe para
ahorrarle.

Una sesión ya cerrada **no** se reanuda: su XML está completo y el editor pudo
haber sincronizado contra él.

## La interfaz

El sistema visual es el de
[HyperPremiere](https://github.com/DanielGutierrezB/HyperPremiere) v1.6.0, que
se construyó midiendo y no eligiendo. Lo que se mantiene:

- **Tres voces hechas con peso y color**, con el tamaño casi quieto (13/12/11
  px). En listas densas el tamaño no puede ser el canal de jerarquía: el rango
  útil da tres pasos de 1 px, y un paso de 1 px no se lee.
- **Estado = guarda de color + la palabra en una pastilla. Acción = rectángulo
  con borde.** Pastilla es información, rectángulo es clic, y no hay una sola
  excepción. Nunca solo color (WCAG 1.4.1).
- **El acento quiere decir una cosa**: acá va tu atención ahora. El foco del
  teclado, la acción principal de la pantalla —una por pantalla— y lo que está
  corriendo. El hover es una capa, no un cambio de color.
- **Retícula de 4 px, filas de 32**, que es el `sm` de Carbon y la fila más
  chica que puede contener un control de 24×24 (WCAG 2.5.8).
- **Todo lo que se aprieta dice al pasar por encima qué va a hacer**, en el
  `title` del sistema, y lo dice en vez de repetir su etiqueta: lo que hace
  falta saber no es cómo se llama el botón —que ya se lee— sino qué pasa al
  apretarlo, y si hay tecla, cuál. `medir-botones.js` falla si aparece uno sin
  hover o con un hover que repite su rótulo.

Lo que cambia respecto de allá es que un panel mide 400 px y esta ventana 1180.
Eso habilita **un elemento grande y no más**: el timecode, que es el que hay que
poder leer sin acercarse mientras el profesor habla. Va en `HH:MM:SS` y sin
cuadros: son dos dígitos que cambian treinta veces por segundo al lado de los
que uno quiere mirar, y quien graba lo que necesita saber es en qué minuto va la
clase. El cuadro sigue donde importa —cada fila de toma, cada marcador del XML— y
con la misma cuenta.

Al lado, en el escalón de los números que se consultan (18 px), **la clase
cortada**: la suma de las tomas que van al XML, o sea lo que el editor va a
entregar. Sube mientras el profesor habla y se queda quieta entre tomas, que es
exactamente la diferencia con el timecode de al lado.

### Medido, no opinado

```bash
node tools/contrastes.js       # la tabla WCAG de los tokens
node tools/auditar.js          # contraste real sobre el DOM, filas, cromo, blancos de clic
node tools/medir-botones.js    # texto fuera de su caja, solapes, desbordes, paneles que no caben, botones sin hover
node tools/capturar.js         # las capturas de docs/capturas/
node tools/maqueta/abrir.js    # la interfaz de verdad, con datos falsos
```

Los criterios de aceptación están escritos como números en `tools/auditar.js`, y
lo que no los cumple sale con código 1. **Sobre los 31 escenarios** a 900, 1180
y 1440 px —93 vistas—, que es todo lo que una persona puede llegar a ver: también
los vacíos y los de error, que son los que se escriben con menos cuidado y los
que más se leen cuando algo salió mal. La lista salía a mano en cada herramienta
y había derivado; ahora las cuatro la sacan del mismo catálogo
(`SE_HACEN` en `tools/maqueta/doble.js`, 32 nombres: la auditoría salta la hoja
de iconos, que no es una pantalla), y `tests/maqueta.test.js` comprueba
que ninguna se la invente aparte —y que cada escenario tenga su propia parada en
el guion, porque uno que no se nombra en ningún sitio sigue de largo y la
herramienta fotografía, mide y audita otra pantalla creyendo que es esa.

Medido el 18/12/2026 sobre `main`:

| | |
|---|---|
| textos por debajo de AA | **0** |
| el peor contraste | **4.65:1** |
| controles apagados, exentos de AA | hasta **2** por vista: un botón apagado tiene que verse apagado |
| tamaños de letra pintados a la vez | hasta **9** (la vara pide 13/12/11 + los dos grandes) |
| controles por debajo de 24×24 | **17** de 2853 |
| texto pintado fuera de su caja | **0** |
| solapes | **0** |
| botones sin un hover que diga qué hacen | **0** |
| fila de toma plegada | **32,5 px** |
| cromo fijo en la pantalla más cargada | **16,5 %** |

**Hoy `auditar.js` no pasa**, y no por el contraste. La vara de tamaños es la
del diseño clásico —tres voces de 13/12/11 más el timecode y el escalón de 18—,
y el nuevo, que es el de fábrica desde la 1.0.0, pinta el texto de la clase a 19
px y suma otros tamaños (20, 16, 15, 14, 10 px) en todas las pantallas, así que
las 93 vistas quedan fuera de la vara por eso. Aparte de los tamaños quedan dos
blancos chicos: el botón de recargar de un rótulo de la barra
(`.rotulo-recargar`, 22×24) en las pantallas de en vivo a 900 px, y una casilla de 13×13
en Ajustes. `medir-botones.js` sí pasa entero: 2634 cajas, ninguna con
problemas.

La maqueta (`tools/maqueta/`) es el HTML y el CSS de verdad con datos falsos:
acá adentro no hay ni una línea de interfaz duplicada. Lo único que se falsea
son las dos puertas por las que la ventana habla con el mundo —`window.nt` y el
micrófono—. Los escenarios se eligen por la URL y se combinan con coma
(`?e=en-vivo,sin-audio`).

## Desarrollo

```bash
npm install
npm start          # la app
npm test           # 1177 pruebas, sin red y sin abrir nada
npm run maqueta    # la interfaz con datos falsos
npm run atajo      # un «Note Taker (Dev).app» en el Escritorio
```

`npm run atajo` deja en el Escritorio un `.app` que abre esta copia del código
con doble clic, sin Terminal de por medio. Es un bundle de verdad y no un
archivo `.command` porque un `.command` deja una ventana de Terminal abierta
mientras la app corre, y cerrarla mataría la grabación.

Lleva su propio identificador (`com.codigo.notetaker.dev`), así que sus
permisos de micrófono y sus preferencias no se pisan con los de la app
instalada. Si el repo se mueve o falta `node_modules`, el atajo lo dice en un
cartel en vez de no hacer nada; lo que la app escriba queda en
`~/Library/Logs/note-taker-dev.log`.

Para las herramientas externas alcanza con Homebrew:

```bash
brew install ffmpeg whisper-cpp
mkdir -p bin/mac/models   # y dejar ahí ggml-large-v3-turbo.bin y ggml-small.bin
```

Se pueden apuntar con `NOTETAKER_WHISPER_MODEL` y
`NOTETAKER_WHISPER_MODELO_LIVIANO`. **Diagnóstico** (arriba a la derecha) dice
qué encontró y dónde.

### Probarlo sin grabar nada

La única forma de ejercitar esto de punta a punta sin un Zoom abierto y sin
ponerse a contar "3, 2, 1" en voz alta:

```bash
node tools/simular-grabacion.js --wav=<audio de una clase> --minutos=6 \
  --contra=<xml de referencia>
```

Le pasa el audio al motor pedazo por pedazo como si estuviera entrando ahora, y
compara las tomas que salieron contra un XML escrito a mano. Funciona a toda
velocidad porque los tiempos no salen de `Date.now()` sino de la posición en el
audio: seis minutos de clase se pasan en dos minutos de reloj y los timecodes
que salen son los que habrían salido en vivo.

Las frases de señal salen de los **Ajustes de esta Mac**, como en la app: con
las de fábrica, una clase de alguien que apagó el conteo y abre con
«retomamos» no da las mismas tomas, y entonces compararla contra el XML de ese
día no dice nada. Con `--de-fabrica` se usan las que trae la app. Al final
también dice lo que costó el vivo —cuántas pasadas hubo, cuántas no le
preguntaron a Whisper porque era silencio, y qué parte de la clase se pasó
transcribiendo—, que es lo que se compara entre dos corridas.

**Los gestos sobre una toma, en cada distribución**, con la ventana de verdad
y el motor de verdad:

```bash
node tools/probar-bordes.js --sidecar=<…_notas-en-vivo.json> [--compacto]
```

Retoma una copia de una clase grabada (el WAV se enlaza y solo se lee) y le
conecta la ventana de la maqueta, así que cada pedido va al motor como iría por
el IPC, relectura con Whisper incluida. En las cuatro distribuciones —clásica,
nueva vertical, nueva horizontal y horizontal con el texto a la izquierda— hace
con el mouse cada gesto: arrastrar el IN y el OUT para los dos lados, un temblor
de pocos píxeles al agarrar la línea, ⌘Z, el clic derecho, dividir, cerrar la
abierta desde «Ahora», la vista, los tres estados, la nota, la letra y Enter.
Un vigilante mira cada cambio de la pantalla y anota toda palabra que estaba a
la vista y deja de estarlo mientras el motor todavía la tiene. Una toma vacía,
una palabra repetida o un texto que desaparece, aunque sea un momento, es un
fallo. Con `--relectura-vacia` el Whisper de mentira no escribe nada, que es lo
que deja el filtro de nivel con una voz que entra baja por la llamada.

Y `node tools/probar-vistas.js` comprueba sobre qué toma caen las vistas de la
barra en los tres casos —grabando, con una fila desplegada y entre dos tomas—,
incluida la parte que no se ve en una captura: que apretar una vista entre dos
tomas no le cambie la vista a NINGUNA de las que ya están hechas.

Lo mismo del lado de las notas: `node tools/probar-comentarios.js` comprueba que
apretar el comentario abra el campo con lo que ya decía, que Escape no mande
nada al motor y que Enter mande `editar-comentario` con la toma y el índice del
renglón. Un detalle del arnés, porque costó: los comentarios están abajo del
todo, `boundingBox` da la posición tal cual —fuera de la ventana— así que hay
que traer el renglón a la pantalla antes de medirlo o el clic cae en cualquier
otra cosa.

**La cámara de referencia se prueba con la cámara falsa de Chrome.** Lo que
`src/js/grabar/ojo.js` hace —abrir una cámara, guardar un fotograma cada medio
segundo y devolver el de una hora dada— no se puede leer en el código: se corre
el módulo de verdad en Chrome con `--use-fake-device-for-media-stream`, con la
misma política de contenido que lleva la app, y se mira que los fotogramas sean
JPEG, que el del instante pedido aparezca, que uno de hace un minuto no, y que
una miniatura en `data:` se dibuje. Las reglas que sí se leen —una foto por
toma, fuera del XML, la ruta comprobada antes de abrirla— están en
`tests/foto-del-out.test.js` y en `tests/referencias.test.js`.

Y unas más, cada una para una pregunta:

| herramienta | qué contesta |
|---|---|
| `node tools/estres-2h.js [--horas=2]` | dos horas de clase por el motor con un Whisper de mentira: si las pasadas se alargan, si crece la memoria, y si el XML y el sidecar salen enteros. Sale con error si encuentra algo |
| `node tools/banco-pasada.js <clase.wav>` | cuánto cuesta una pasada del vivo con el `whisper-server` de verdad, y si un cambio de velocidad cambia el texto (`--recorte`, `--relectura --glosario=…`) |
| `node tools/probar-rotulos.js` | que los rótulos de la barra —idioma y cámara— agarren un clic lento de persona aunque la barra se repinte |
| `node tools/hacer-icono.js` | el icono de la app, sacado del mismo dibujo que usa la interfaz, a `build/icon.icns` |

`tools/rodecaster-xml.js` no se corre: es el lector del XML que usan las pruebas
para la ida y la vuelta, y la simulación para comparar contra el XML del
director.

### Estructura

```
main.js · preload.js     Electron (el motor corre en el proceso principal)
ipc/grabar.js            el puente de la grabación
ipc/prproj.js            el de Exportar proyecto: el .prproj y la carpeta de OpenFilm
ipc/referencias.js       el de las fotos del OUT
ipc/reporte.js           el del botón Report
ipc/con-diario.js        cada pedido de la ventana, anotado en el diario
arranque-seguro.js       la app instalada no acepta variables ni depuradores de desarrollo
engine/
  grabacion.js           la sesión: los relojes y el ciclo de señales
  audio-de-la-sesion.js  la entrada de audio: abrir, cambiarla en medio, reintentar
  espejo.js              lo que se ve de la sesión: el disco y la pantalla
  notas-vivo.js          qué es una toma (fachada de engine/vivo/)
  vivo/                  tomas, señales, el ciclo, las ediciones y las vistas
  notas-xml.js           cómo se escribe todo eso para Premiere
  prproj*.js             el proyecto de Premiere de la carpeta, desde la plantilla
  openfilm-carpeta.js    la misma carpeta para OpenFilm: datos, audio y la guía
  openfilm-film.js       sus secuencias: film.html y parts/, ya cortadas
  openfilm-guia.js       el PRIMER-CORTE.md que lee su agente
  vtt.js                 lo que se dijo, en WebVTT, palabra por palabra
  ajustar-corte.js       correr el IN y el OUT al silencio de al lado
  fcp-xml.js             el formato FCP7, con marcadores de secuencia y de clip
  captura.js             el WAV que se escribe mientras entra
  oir.js · transcribe.js Whisper local, por pedazos
  sonido.js              si algo sonó de verdad, para no creerle a Whisper
  oir-toma.js            volver a oír un tramo, con o sin sesión
  relecturas.js          la cola que le rehace el texto a cada toma cerrada
  insistir.js            qué hacer cuando Whisper se muere
  cambios-toma.js        lo que el editor cambia a mano, y deshacer
  sesiones-grabadas.js   listar, renombrar, borrar y reanudar
  referencias.js         las fotos del OUT en el disco, al lado de las notas
  ajustes.js             las preferencias, fuera de la carpeta del curso
  glosario.js · idiomas.js  lo que Whisper tiene que escribir bien, y en qué idioma
  dependencias.js        lo que la app necesita, y cómo instalarlo
  updates.js             si hay una versión nueva, y cómo bajarla
  registro.js · reporte.js  el diario, y el .zip del botón Report
  workspace.js           dónde escribe la app, y la escritura atómica
  paths.js               dónde están ffmpeg y whisper en esta máquina
src/js/
  app.js                 el cableado: qué pantalla sigue a cuál
  pantalla-*.js          Sesiones · Preparar · En vivo · Cierre
  panel-prproj.js        el panel de Exportar proyecto, con sus dos salidas
  tema.js                el diseño clásico o el nuevo, la distribución y la letra
  estados.js             el vocabulario de estados, en un solo sitio
  formato.js             el timecode, que tiene que dar lo mismo que el XML
  iconos.js              SVG de trazo, un dibujo por concepto
  grabar/oido.js         getUserMedia y el worklet que manda el PCM
  grabar/ojo.js          la cámara de referencia y el anillo de fotogramas
  grabar/lista-tomas.js  las fichas de la lista de tomas
  grabar/texto-toma.js   el texto de una toma con sus dos bordes que se arrastran
  grabar/alrededor-de-la-toma.js  lo gris de cada lado, y la clase de corrido de «Ahora»
  fotos.js               cuándo se guarda la foto de una toma
tools/                   maqueta, auditoría, simulación, build
tests/                   corredor propio: node tests/run.js
```

## Distribución

```bash
bash tools/bundle-binaries.sh        # ffmpeg, ffprobe, whisper-cli, whisper-server y la escucha de Zoom
npm run build                        # el instalador de la app
bash tools/build-pkg.sh --con-modelos   # además, uno con los modelos para pasar a mano
npm run publish                      # el release en GitHub
```

**El instalador que se publica no trae los modelos de Whisper.** Pesan más de
dos gigas, que es el tope de un archivo en un release de GitHub. Tampoco hace
falta: al abrir, la app ve qué le falta y lo ofrece instalar.

### Subir una versión

1. La versión nueva en `package.json`, `version.json` y `package-lock.json`, y
   sus notas en `notas/x.y.z.md`: es lo que se lee en el release y en el aviso
   de **Actualizar**. Commit «Versión x.y.z» y push.
2. `bash tools/build-pkg.sh` arma el `.pkg`. Antes de publicarlo, conviene
   abrir el `app.asar` y ver que `version.json` diga la versión nueva.
3. `bash tools/publish-release.sh notas/x.y.z.md` publica el release en GitHub
   con ese `.pkg`.

`bash tools/subir-version.sh x.y.z notas/x.y.z.md` hace los tres pasos de una;
se planta si la versión no es posterior a la que hay, que es el error que deja a
la app ofreciéndose a sí misma para siempre. El commit lo hace quien lo llama.

Las apps instaladas lo ven al abrir y cada media hora: aparece **Versión x.y.z ·
Actualizar** en la barra de arriba, que baja el `.pkg` mostrando el avance y
después ofrece **Instalar y reabrir**. El aviso vive en la barra y no en un
cartel a propósito: un cartel en medio de una clase es una interrupción, y uno
que aparece al abrir se cierra sin leer. La versión que está corriendo se ve
siempre ahí al lado, que es lo primero que hay que preguntarle a alguien que
reporta algo raro.

**Actualizar no borra nada de lo que la persona configuró.** El `.pkg` reemplaza
`/Applications/Note Taker.app` y nada más; los ajustes, lo que se prefiere de la
pantalla y los modelos de Whisper viven en
`~/Library/Application Support/Note Taker`, que el instalador no toca.

### Lo que falta se instala desde la app

Al abrir la primera vez, si falta algo, aparece el panel de dependencias:
arriba **Instalar dependencias**, con lo que va a bajar y cuánto pesa, y abajo
lo que falta y lo que ya está, en dos desplegables, con un botón por cada cosa.
Lo imprescindible (sin lo que no se puede grabar) se avisa cada vez que se abre
mientras falte; lo recomendado, una sola vez. La misma lista está siempre en
**Ajustes → Lo que la app necesita**.

| qué | cómo se instala |
|---|---|
| modelo grande (large-v3-turbo, 1,6 GB) y liviano (small, 488 MB) | se bajan de Hugging Face a `~/Library/Application Support/Note Taker/models`, sin contraseña, y se verifican contra su SHA-256 |
| ffmpeg, ffprobe, whisper-cli, whisper-server | vienen en la app; si faltan (desarrollo), con Homebrew. Sin Homebrew, el botón abre la Terminal con su instalador oficial |
| escucha de Zoom | viene en la app; si falta, se compila en la Mac con las herramientas de Apple (y si no están, el botón abre su instalador) |

Lo vive `engine/dependencias.js` (qué hay, cómo se instala) y
`src/js/dependencias.js` (la lista con sus botones y el avance).

**La app no está firmada con Developer ID.** La primera vez macOS la va a frenar:
clic derecho sobre el `.pkg` → Abrir, o «Abrir igual» en Ajustes del Sistema →
Privacidad y seguridad.

## Estado

**En uso, en la versión 1.1.1.** El equipo la usa para tomar notas en clases
de verdad, y sus XML y sus proyectos se abren en Premiere Pro 2026. Lo que se
reporta grabando entra en la versión siguiente: lo que cambió en cada una está
en [`notas/`](notas/) y en los
[releases](https://github.com/DanielGutierrezB/Note-Taker/releases). La 1.2.0
—Exportar proyecto y la salida a OpenFilm— está en `main` con sus notas
escritas, y todavía no se publicó.

Cómo se comprueba que una versión no rompe lo que andaba:

- **1177 pruebas** (`npm test`), sin red y sin abrir nada.
- **El XML de cuarenta clases reales**, rehecho con la versión nueva y con la
  0.6.1, sale igual: las mismas tomas, los mismos marcadores en los mismos
  cuadros y los mismos cortes ajustados al silencio.
- **Una clase grabada pasada por el motor** (`tools/simular-grabacion.js`) da
  las mismas tomas, abiertas y cerradas por las mismas señales.
- **Cada gesto en cada distribución** (`tools/probar-bordes.js`), con el
  vigilante de texto que desaparece.
- **El proyecto de Premiere** se abre en Premiere: la plantilla que viaja con la
  app tiene un test que cuida lo que Premiere necesita para no darlo por dañado.
