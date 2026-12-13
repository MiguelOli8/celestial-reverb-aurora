# Celestial Reverb — Manual

*Firmware alternativo para el Qu-Bit Aurora, por Miguel Oliveira.*  
*Versión 1.0, publicada el 13 de diciembre de 2026.*

*[Português](MANUAL-PT.md) · [English](MANUAL-EN.md) · [Français](MANUAL-FR.md) · [Cymraeg](MANUAL-CY.md)*

![Los ocho tanks](panels/oito-modos.png)

---

## Índice

1. [Qué es](#1-qué-es)
2. [Instalación](#2-instalación)
3. [El panel de un vistazo](#3-el-panel-de-un-vistazo)
4. [Primeros pasos](#4-primeros-pasos)
5. [Elegir el tank: Shift + Mix](#5-elegir-el-tank-shift--mix)
6. [Los tanks del cielo](#6-los-tanks-del-cielo): Halo, Aether, Abyss, Frost
7. [Los tanks de la tierra](#7-los-tanks-de-la-tierra): Strings, Piano, Chapel, Relic
8. [Los tanks con generador: Frost, Strings y Piano](#8-los-tanks-con-generador-frost-strings-y-piano)
9. [Freeze, Purge y Reset](#9-freeze-purge-y-reset)
10. [Los modifiers: Shift + Reverse](#10-los-modifiers-shift--reverse)
11. [Tempo: Pulse y Clock](#11-tempo-pulse-y-clock)
12. [El filtro: Shift + Blur](#12-el-filtro-shift--blur)
13. [Las luces](#13-las-luces)
14. [Arranques especiales](#14-arranques-especiales)
15. [Recetas](#15-recetas)
16. [Especificaciones](#16-especificaciones)

---

## 1. Qué es

Celestial Reverb convierte el Aurora en una reverb para música ambient: sonidos celestiales y etéreos, para tocar despacio, para música generativa o para dar espacio a cualquier voz del rack.

Hay dos familias de opciones, y conviene conocerlas por su nombre:

- **Los tanks** (Shift + Mix): la reverb en sí. Ocho espacios, cada uno con su carácter, su color y su papel para cada knob.
- **Los modifiers** (Shift + Reverse): seis maneras de actuar sobre el tank elegido: hacer que baje, suba, respire, suene al revés o se mueva a tempo. El botón **Reverse** activa y desactiva el modifier elegido.

Se dice así: *"en el tank Halo, activa el modifier Horizon"*.

### Tres tipos de tank

Los ocho tanks se dividen en tres tipos, cada uno con su forma de tocar:

- **Reverbs largas** (Halo, Aether, Abyss): espacios enormes y colas que pueden durar hasta 30 s. Lo que entra se convierte en cielo: octavas que florecen, nubes que crecen, un coro en el fondo del mar.
- **Reverb + generador de sonidos** (Frost, Strings, Piano): un tank de reverb con un **generador** dentro. El módulo escucha las notas que tocas y **crea sonidos nuevos en esas notas**: partículas de luz, un arpa y violines, un piano de fieltro. Tocan de forma **generativa** (solos, al azar, cuando la música lo pide) o **a tempo**, con el modifier Clock (las notas nacen en los pulsos). Nunca salen de tu armonía. Con el Atmosphere a cero, el generador se calla y son una reverb normal (ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano)).
- **Reverbs cortas e íntimas** (Chapel, Relic): espacios pequeños y cercanos, que visten el sonido sin ahogarlo. Una capilla de piedra con ecos que van y vienen, y la placa y el muelle de los estudios de antes.

| Tipo | Tank | Subtítulo | En pocas palabras | Color |
|---|---|---|---|---|
| **Reverb larga** | **Halo** | *golden shimmer* | un hall amplio y luminoso, con octavas que florecen | ![](cores/tank-halo.svg) dorado |
| | **Aether** | *a palette of skies* | una nube grande y clara, con cinco cielos | ![](cores/tank-aether.svg) azul cielo |
| | **Abyss** | *voices from the deep* | el fondo del océano, con un coro que se transforma | ![](cores/tank-abyss.svg) carmesí |
| **Reverb + generador** | **Frost** | *crystals of light* | una reverb larga que genera partículas de luz en tus notas | ![](cores/tank-frost.svg) plata hielo |
| | **Strings** | *the singing strings* | una sala que genera un arpa (y violines) en tus notas | ![](cores/tank-strings.svg) verde esmeralda |
| | **Piano** | *a piano in the mist* | una sala que genera un piano de fieltro que improvisa sobre tu armonía | ![](cores/tank-piano.svg) ámbar |
| **Reverb corta** | **Chapel** | *stone echoes* | una capilla de piedra: ecos que van y vienen | ![](cores/tank-chapel.svg) salmón rosado |
| | **Relic** | *an ode to classic studio reverbs* | la placa y el muelle de los estudios de antes | ![](cores/tank-relic.svg) champán |

En el Shift + Mix, los tanks van en este orden: Halo, Aether, Abyss y Frost en la mitad izquierda del knob (el **cielo**: las colas largas); Strings, Piano, Chapel y Relic en la mitad derecha (la **tierra**: los espacios cortos).

Algunas ideas recorren todo el módulo:

- **Nunca estridente.** Cada tank se afinó para sonar bonito en cualquier posición de los knobs. Si lo giras todo al máximo, el sonido se hace grande, pero no agresivo.
- **Cada knob cambia algo que se oye.** Los papeles cambian de un tank a otro, pero la lógica es parecida: el **Blur** toca la textura, el **Atmosphere** añade el "algo más" del tank y el **Warp** cambia el color o la altura.
- **Las luces cuentan lo que pasa.** Cada nota lanza un punto de luz, cada tank tiene su color y cada knob tiene un reflejo visual.

---

## 2. Instalación

1. Copia el archivo `.bin` del paquete (por ejemplo, `CelestialReverb-1.0.bin`) a un pendrive USB. **Tiene que ser el único archivo `.bin` del pendrive.**
2. Con el rack apagado, conecta el pendrive al Aurora.
3. Enciende el rack. El Aurora instala el firmware y arranca en Celestial Reverb.

El tank y el modifier elegidos se guardan: después de apagar el rack, el módulo vuelve como estaba. El filtro no se guarda: siempre arranca desactivado.

**Para volver al firmware original de Qu-Bit**, haz lo mismo con el `.bin` oficial (por ejemplo, la versión 1.4.4).

---

## 3. El panel de un vistazo

![El panel (Halo)](panels/modos/1-Halo-escuro.png)

### Knobs (cada uno con su entrada de CV, que se suma al knob)

| Knob | Qué hace, en general | Con Shift |
|---|---|---|
| **Time** | Cuánto dura la reverb. En los tanks del cielo, de 1 s a 30 s; en los de la tierra, cada tank tiene su escala | — |
| **Reflect** | El tamaño del espacio (y, en algunos tanks, la anchura del estéreo) | — |
| **Blur** | La textura. Es el knob que más cambia de papel de un tank a otro | **El filtro** (ver la [sección 12](#12-el-filtro-shift--blur)) |
| **Mix** | Seco/mojado | **Elige el tank** |
| **Atmosphere** | El "algo más" de cada tank: shimmer, florecer, canto, partículas, cuerdas, notas de piano, distancia, pre-delay | — |
| **Warp** | El color o la altura: octavas, cielos, materiales, vocales. La entrada de CV es **V/oct** (1 V = 12 semitonos = una quinta parte del knob) | — |

### Botones

| Botón | Solo | Con Shift |
|---|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Congela la cola (y la vuelve a soltar) | **Purge**: borra la cola en 0,3 s. Mantener 3 s: **Reset** |
| ![](cores/painel-reverse.svg) **Reverse** | Activa y desactiva el modifier elegido | **Elige el modifier** (ver la [sección 10](#10-los-modifiers-shift--reverse)) |
| **Shift** | — | Mantenlo y gira el **Mix** (tank) o el **Blur** (filtro), o pulsa **Reverse** (modifier) o **Freeze** (Purge y Reset) |

### Entradas de gate

| Gate | Qué hace |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | Cada gate activa o desactiva el Freeze |
| ![](cores/painel-reverse.svg) **Reverse** | Con los modifiers **Pulse** y **Clock**, es el reloj. Con los demás, cada gate lanza un punto de luz (para que las luces sigan a un secuenciador) |

### Audio

- **Entrada estéreo.** La reverb recibe la suma de las dos entradas (mono); el sonido seco sigue siendo estéreo.
- **Salida estéreo.** La suma del seco y la reverb pasa por un limitador suave: el módulo no distorsiona, ni siquiera con entradas calientes y colas largas.
- **Puerta de ruido en la entrada.** Sin sonido entrando, la reverb se queda en silencio en lugar de convertir el ruido de fondo en una cola continua.

---

## 4. Primeros pasos

1. Conecta una voz (un oscilador con envolvente, un sintetizador, una guitarra) a la entrada, y las salidas a tu mezclador.
2. El módulo arranca en **Halo** (o en el último tank que usaste).
3. **Para sentir el Halo a la primera:** pon todos los knobs a mediodía, excepto el **Warp**, a las 10. Pulsa **Reverse** para activar el modifier **Descend** (es el que viene elegido). Toca notas sueltas.
4. Sube el **Atmosphere**: las octavas empiezan a florecer después de cada nota. Pasado el 50%, el cielo se abre.
5. Gira el **Warp** despacio: a la derecha, el halo sube; a la izquierda, gana una octava por debajo.
6. Pulsa **Freeze**: la cola queda suspendida y puedes tocar encima.
7. **Shift + Freeze** borra la cola, para empezar de nuevo.

Después prueba otros tanks con **Shift + Mix** (siguiente sección).

---

## 5. Elegir el tank: Shift + Mix

1. Mantén **Shift**.
2. Gira el **Mix**. El knob está dividido en ocho zonas, en el orden de la tabla de la [sección 1](#1-qué-es): la mitad izquierda es el **cielo**, la derecha es la **tierra**.
3. Mientras eliges, todo el arco se ilumina con el color del tank, y el color se desliza de un tank al siguiente.
4. Suelta **Shift**. El arco hace un doble pulso con el color del tank nuevo, la cola anterior se apaga en 0,3 s y el tank nuevo empieza limpio. El Freeze se desactiva y el filtro vuelve a desactivado.

Algunos detalles:

- **Pick-up del Mix.** Mientras eliges, el Mix deja de controlar el seco/mojado. Al soltar Shift, el Mix se queda en el valor anterior hasta que el knob vuelve a pasar por él. Así, el volumen nunca salta.
- **Tocar Shift no cambia el tank.** El Mix tiene que moverse un poco con Shift pulsado para contar como elección. Puedes usar Shift para el Purge o para los modifiers sin miedo.
- **El tank se guarda** y vuelve igual cuando enciendes el rack.

---

## 6. Los tanks del cielo

Los cuatro tanks de colas largas: tres reverbs largas (Halo, Aether, Abyss) y una reverb larga con generador (Frost). El **Time** va de **1 s a 30 s**, en una curva que da más resolución a los tiempos cortos.

### 6.1 Halo — *golden shimmer*

![Halo](panels/modos/1-Halo-escuro.png)

**Una reverb larga.** Un hall amplio y luminoso. Las octavas florecen después de la nota: la nota suena limpia primero y las octavas llegan después, una a una, como una escalera que sube. Es el primer tank, donde empezó Celestial Reverb, y la puerta de entrada al módulo.

| Knob | En Halo |
|---|---|
| **Time** | El decay, de 1 s a 30 s |
| **Reflect** | El tamaño, de hall grande a hall enorme. Al girarlo, la afinación se desliza un poco, como en una cinta |
| **Blur** | **La niebla.** A cero, desactivada: el Halo nítido. Al subirlo, las notas se disuelven: el ataque florece en una nube y la nota se enciende despacio dentro del halo (hasta unos 1,5 s al final del knob). Al final del todo, los agudos ganan un brillo de cristal |
| **Mix** | Seco/mojado |
| **Atmosphere** | **El shimmer**: las octavas suben en cascada dentro de la cola. A cero, un hall limpio. **Del 50 al 100%, el cielo se abre**: las octavas florecen más despacio (algunas llegan solo después de 0,7 s), la cola se alarga y las octavas se suavizan. Más vasto, nunca más agudo ni más fuerte |
| **Warp** | **El registro del halo.** En el centro, el Halo puro. A la derecha, el halo sube: primero una octava arriba, luego la octava y quinta, por fin dos octavas arriba, difusas y dentro de la propia cola. A la izquierda, una octava abajo, cálida, como un órgano |
| **Freeze** | La cola se congela, estable para siempre. El shimmer deja de crear octavas nuevas: el brillo que ya había queda suspendido |

**Las luces:** dorado. El Atmosphere lleva el dorado hacia un tono rosado (aurora). El Warp lo lleva hacia un dorado blanco pálido a la derecha y un ámbar profundo a la izquierda.

**Con Clock:** el shimmer florece en el pulso. La octava se enciende justo después de cada pulso y se apaga hasta el siguiente.

### 6.2 Aether — *a palette of skies*

![Aether](panels/modos/2-Aether-escuro.png)

**Una reverb larga.** Una nube grande y clara, inspirada en la reverb del Clouds. El Warp recorre cinco cielos distintos.

| Knob | En Aether |
|---|---|
| **Time** | El decay, de 1 s a 30 s |
| **Reflect** | El tamaño de la nube |
| **Blur** | **La materia.** Del 0 al 50%, de lisa a densa y brillante. Del 50 al 100%, la nube suena **al revés** |
| **Mix** | Seco/mojado |
| **Atmosphere** | **El florecer.** Después de la nota, la nube crece durante unos segundos antes de bajar |
| **Warp** | **El cielo**: **Limpio**, **Seda** (un coro), **Aurora** (una octava arriba), **Abismo** (una octava abajo), **Tormenta** (la nube se balancea). Un LFO lento en el CV hace viajar la nube por los cielos |
| **Freeze** | La nube se congela |

**Las luces:** azul cielo. El Warp lo lleva hacia el turquesa y el Atmosphere hacia un violeta suave. Al cambiar de cielo con el knob, los primeros LEDs pulsan: de 1 a 5, el número del cielo.

**Con Clock:** la nube se hincha en cada pulso (unos 3 dB, sutil; con más Atmosphere, más).

### 6.3 Abyss — *voices from the deep*

![Abyss](panels/modos/3-Abyss-escuro.png)

**Una reverb larga.** El fondo del océano: oscuro, profundo, con un coro que se transforma a medida que se baja.

| Knob | En Abyss |
|---|---|
| **Time** | El decay, de 1 s a 30 s |
| **Reflect** | El tamaño (y el tiempo entre los ecos del sonar) |
| **Blur** | **El sonar.** La nota vuelve en ecos oscuros, de un lado a otro, como las señales del sonar de un submarino, y se hunde en la nube. De ningún eco a muchos ecos desenfocados |
| **Mix** | Seco/mojado |
| **Atmosphere** | **El canto.** La cola gana una voz, sin afinación, que pasa despacio de una "u" grave por "o" hasta "a" y vuelve (unos 11 s). El knob dice cuánta nube canta, sin cambiar el volumen |
| **Warp** | **El descenso.** El coro en la superficie, pleno; después se abre, se hunde y se disuelve. Es continuo: cada posición suena distinta |
| **Freeze** | El fondo se congela |

**Las luces:** carmesí (en el fondo del mar, el rojo es el primer color que desaparece). El Warp lo oscurece hasta color vino. Con el canto, el color respira con las vocales: más claro y rosado en la "a", más oscuro en la "u".

**Con Clock:** los ecos del sonar van a tempo, y el ping-pong se vuelve regular.

### 6.4 Frost — *crystals of light*

![Frost](panels/modos/4-Frost-escuro.png)

**Una reverb larga y un generador de partículas de luz.** El tank es una reverb "constelación" (una cola hecha de puntos que titilan); dentro de ella, el generador crea partículas diminutas a partir del último segundo de sonido, afinadas por el Warp: polvo de estrellas que centellea sobre tus notas. Toca de forma **generativa** (las partículas nacen al azar, más o menos densas según el Atmosphere) o **a tempo**, con el modifier Clock (una partícula en el pulso y una cascada a continuación). Con el Atmosphere a cero, es solo la reverb (ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano)).

| Knob | En Frost |
|---|---|
| **Time** | El decay, de 1 s a 30 s |
| **Reflect** | El tamaño, y la apertura de las partículas en el estéreo |
| **Blur** | **El tamaño de las partículas**: de purpurina diminuta, sin afinación, a gotas afinadas |
| **Mix** | Seco/mojado hasta el 50%. Del 50 al 100%, tu nota sale de la reverb y quedan las partículas |
| **Atmosphere** | **La densidad.** A cero, solo la reverb. Después, de partículas sueltas (una por segundo) a un polvo continuo |
| **Warp** | **La altura de las partículas**, con la nota en el centro: octava abajo → mitad una octava abajo y mitad en la nota → **la nota** → octava arriba → octava arriba y octava y quinta |
| **Freeze** | La reverb y la memoria se congelan; las partículas siguen centelleando sobre lo que queda |

**Las luces:** plata hielo. Cada partícula hace centellear un LED en blanco, como una estrella. El Warp lleva el color hacia un azul acero a la izquierda y un lila pálido a la derecha.

**Con Clock:** una partícula justo en el pulso, y una cascada justo después.

**Rincones bonitos:**
- **Mix al máximo, Blur alto y Warp en el centro**: fragmentos de la nota original centelleando entre las partículas.
- **Mix al máximo y Atmosphere bajo**: solo los clics, la purpurina y los cristales, sin la nota.
- **Frost + Freeze**: la nota se congela en la memoria y las partículas siguen naciendo de ella, sin fin.
- **Frost + el modifier Reverse + Freeze**: las partículas y la cola congelada suenan al revés, sin fin. Los granos crecen en lugar de apagarse.

---

## 7. Los tanks de la tierra

Los cuatro tanks de espacios cortos: dos reverbs con generador (Strings y Piano, cada uno con su sala) y dos reverbs cortas e íntimas (Chapel y Relic). Cada uno tiene su escala de **Time**.

### 7.1 Strings — *the singing strings*

![Strings](panels/modos/5-Strings-escuro.png)

**Una reverb de sala y un generador de cuerdas: un arpa invisible.** El módulo escucha qué notas está tocando la música (y recuerda los últimos segundos) y toca cuerdas sueltas en esas notas: punteadas (arpa, koto) o con arco (violines sueltos en el aire; violonchelos con el Warp abajo). Toca de forma **generativa** (las cuerdas nacen al azar, cuando la música lo pide) o **a tempo**, con el modifier Clock (las cuerdas nacen en los pulsos). Funciona en cualquier tonalidad, sin configurar nada. Cuando la música se detiene, las cuerdas se van espaciando y se callan unos 3 s después del silencio. Con el Atmosphere a cero, el generador se calla y queda la sala, una reverb íntima (ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano)).

| Knob | En Strings |
|---|---|
| **Time** | Solo reverb: el decay de la sala, de 0,8 s a 8 s. Con generador: cuánto dura cada nota, de 0,4 s a 4 s (con arco, también cuánto tarda en crecer) |
| **Reflect** | El espacio: de una sala pequeña y cercana a una sala grande donde las cuerdas se disuelven; y la apertura en el estéreo |
| **Blur** | **El gesto**: punteado (arpa, koto de nailon) → ataque suave → arco (la nota crece, se sostiene y desaparece, con el calor de una caja de violín) |
| **Mix** | Ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano) |
| **Atmosphere** | A cero, solo reverb. A partir del 2%, cuántas cuerdas: de una de vez en cuando a una nube densa |
| **Warp** | **La octava de las cuerdas**, con la nota en el centro: octava abajo → abajo y la nota → **la nota** → la nota y arriba → octava arriba |
| **Freeze** | Solo reverb: la sala se congela. Con generador: las notas escuchadas se guardan y las cuerdas siguen naciendo: un arpa generativa sobre el acorde congelado |

**Las luces:** verde esmeralda, de lechoso (punteado) a limpio (arco). Cada cuerda enciende el LED de su nota (Do y Do# en el 1.º, …, La# y Si en el 6.º): un acorde enciende LEDs dispersos, y el dibujo cambia con la armonía. En el punteado hay una chispa blanca.

**Con Clock:** las cuerdas nacen en los pulsos: ninguna, una, o un acorde arpegiado de hasta tres cuerdas.

**Rincones bonitos:** arpa suelta (Blur a cero, Atmosphere bajo); dedos suaves (Blur a la mitad); violines (Blur al máximo, Reflect alto); violonchelo (Warp a la izquierda, con arco).

### 7.2 Piano — *a piano in the mist*

![Piano](panels/modos/6-Piano-escuro.png)

**Una reverb de sala y un generador de piano: un piano de fieltro invisible**, grabado de cerca, que improvisa despacio sobre lo que tocas. Solo toca las notas que oye: nunca sale de tu armonía, y sin música se calla. Toca como una persona: frases de 2 a 6 notas separadas por silencios, la dinámica creciendo o disminuyendo, a veces dos notas juntas. Toca de forma **generativa** (las frases nacen al azar, cuando la música lo pide) o **a tempo**, con el modifier Clock (las notas nacen en los pulsos). Con el Atmosphere a cero, el generador se calla y queda la sala de madera, una reverb íntima (ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano)).

| Knob | En Piano |
|---|---|
| **Time** | Solo reverb: el decay de la sala, de 0,8 s a 8 s. Con generador: **el pedal**, cuánto tiempo suenan las notas, de 0,5 s a 8 s |
| **Reflect** | La sala: de pequeña y cercana (paredes de madera justo al lado) a grande y abierta |
| **Blur** | **Una paleta de sonidos**: **soplo** (la nota entra despacio, sin ataque) → **fieltro** (apagado, íntimo) → **piano abierto** (brillante) → **piano con campana** → **celesta** (campanas dulces de metal) |
| **Mix** | Ver la [sección 8](#8-los-tanks-con-generador-frost-strings-y-piano) |
| **Atmosphere** | A cero, solo reverb. A partir del 2%, cuántas notas: de una frase de vez en cuando a una lluvia lenta |
| **Warp** | **El registro**, con la nota en el centro: octava abajo → abajo y la nota → **la nota** → la nota y arriba → octava arriba |
| **Freeze** | Solo reverb: la sala se congela. Con generador: las notas escuchadas se guardan y el piano sigue improvisando sobre ellas |

**Las luces:** el color sigue al Blur: rosa empolvado (soplo) → miel (fieltro) → ámbar → marfil (abierto) → perla (celesta). Cada nota enciende un punto color crema en el LED de su altura, con una pequeña chispa al golpe del martillo.

**Con Clock:** las notas nacen en los pulsos. Las frases y los silencios siguen igual, pero contados en pulsos.

### 7.3 Chapel — *stone echoes*

![Chapel](panels/modos/7-Chapel-escuro.png)

**Una reverb corta e íntima.** Dar una palmada en una capilla vacía: las paredes responden. Un eco nítido a cada lado, que va y vuelve entre ellas; en cada vuelta se hace más oscuro, más ancho y más suave, hasta fundirse en la cola de piedra.

| Knob | En Chapel |
|---|---|
| **Time** | Cuánto dura todo (la cola y los ecos), de 0,2 s a 4 s |
| **Reflect** | **La distancia a las paredes**: de un eco rápido (45 ms, una celda de piedra) a ecos separados (300 ms, una capilla grande: "hola… hola…") |
| **Blur** | **La cinta**: limpio (mármol: ecos nítidos y brillantes) → cinta (los ecos ondulan y se calientan) → casete gastada (ondulan mucho, pierden graves y agudos y a veces fallan). Cada eco vuelve a pasar por la cinta: cada uno más gastado que el anterior |
| **Mix** | Seco/mojado |
| **Atmosphere** | **La distancia**: cerca, ecos fuertes y nítidos; lejos, primero un silencio, sin ataque, casi solo cola, como si el sonido viniera de otra sala |
| **Warp** | **La voz de la capilla**: los ecos cantan una vocal, sin cambiar la afinación. En el centro, la capilla normal. A la izquierda, "o" y luego "u" (oscuras y redondas); a la derecha, "a" y luego "e" (luminosas, un coro a lo lejos). Un LFO lento en el CV pasa de vocal en vocal |
| **Freeze** | Todo se congela: los ecos siguen yendo y viniendo para siempre |

**Las luces:** salmón rosado. Cada nota lanza una luz que salta entre las paredes al ritmo de los ecos reales, cada vez más hacia dentro. Con el Atmosphere, la luz se aleja y queda una vela al fondo, titilando.

**Con Clock:** los ecos van a tempo: el pulso dividido entre 2, 4, 8 o 16 (el Reflect elige la división).

**Rincón bonito:** mármol (Blur a cero) con el Reflect alto: ecos separados que suenan mucho tiempo y se funden en la cola.

### 7.4 Relic — *an ode to classic studio reverbs*

![Relic](panels/modos/8-Relic-escuro.png)

**Una reverb corta e íntima**, un homenaje a las reverbs clásicas de estudio: la placa de acero, la lámina de oro y el muelle. Empieza enseguida, densa, sin ecos separados, con agudos sedosos y pocos graves: la reverb "honesta" para voces, pads y notas sueltas.

| Knob | En Relic |
|---|---|
| **Time** | El decay, de 0,5 s a 8 s |
| **Reflect** | El tamaño de la placa y la anchura del estéreo |
| **Blur** | **El ducking de estudio.** A cero, desactivado. Al subirlo, la placa se encoge mientras tocas y se abre en las pausas: las melodías quedan limpias, incluso con colas largas. Es un truco clásico de mezcla. Con el Blur alto y el Mix al máximo, la placa baja bastante mientras tocas (unos 11 dB): es el efecto, no una pérdida de volumen |
| **Mix** | Seco/mojado |
| **Atmosphere** | **El pre-delay de cinta**, de 0 a 150 ms (separa la nota de la cola), con un wow y un flutter muy ligeros |
| **Warp** | **El material**, continuo: chapa de acero (a la izquierda: amplia y sedosa) → lámina de oro (en el centro: más pequeña, más densa y más brillante) → muelle (a la derecha: el "boing" oscuro y cantarín del muelle, con la placa por debajo) |
| **Freeze** | La placa (y el muelle) se congelan |

**Las luces:** el color sigue al material: plata champán (acero) → champán (oro) → bronce rosado (muelle).

**Con Clock:** el pre-delay va a tempo. El Atmosphere elige la fracción del pulso: 0, 1/16, 1/8, 3/16 o 1/4.

**Para empezar:** Warp en el centro (oro), Time de 2 a 3 s, Blur a la mitad (la placa respira alrededor de la música), Atmosphere un poco por encima de cero (de 20 a 40 ms de pre-delay). Es la placa clásica para voces y pads. Con el muelle y un ritmo seco, el sonido de un amplificador antiguo.

---

## 8. Los tanks con generador: Frost, Strings y Piano

Es, quizá, la parte más bonita del módulo. Tres tanks son **una reverb y un generador de sonidos a la vez**: el generador escucha lo que tocas y crea sonidos nuevos en esas notas. Son las partículas de **Frost**, las cuerdas de **Strings** y las notas de **Piano**. Tocan de forma **generativa** (solos, al azar, cuando la música lo pide) o **a tempo**, con el modifier Clock (en la rejilla de tu música). En los tres, el **Atmosphere** activa y desactiva el generador, y el módulo funciona de dos maneras.

**1. Solo reverb (Atmosphere a cero).** El generador está desactivado y el tank es una reverb normal: tu música entra en el espacio del tank y el Mix es un seco/mojado del 0 al 100%. Con el Mix al máximo oyes solo la reverb, nunca silencio.

**2. Reverb + generador (Atmosphere por encima de cero).** Justo al principio del knob (a partir del 2%) nacen los primeros sonidos generados, escasos; el resto del knob decide cuántos. Tu música sigue pasando por el espacio del tank y los sonidos generados se unen a ella. El Mix gana una segunda mitad:

- **Del 0 al 50%**: seco/mojado normal. El sonido seco, la reverb de tu música y los sonidos generados.
- **Del 50 al 100%**: tu música sale poco a poco de la reverb. A partir del 95% del knob quedan **solo los sonidos generados** (y el espacio a su alrededor). Aquí es donde el módulo se convierte en un instrumento: un arpa, un piano o un polvo de estrellas que tocan solos sobre tu armonía.

| | Solo reverb (Atmosphere a cero) | Reverb + generador (Atmosphere por encima de cero) |
|---|---|---|
| **Mix** | Seco/mojado del 0 al 100% | Seco/mojado hasta el 50%; del 50 al 100%, tu música sale de la reverb y quedan los sonidos generados |
| **Time** | El decay de la reverb | Frost: el decay de la reverb. Strings y Piano: cuánto dura cada nota generada |
| **Reflect** | El tamaño del espacio | El tamaño del espacio (en Strings y Piano, también el decay de la sala) |
| **Freeze** | La reverb se congela | Lo que el módulo ha oído se guarda y el generador sigue tocando sobre ello |

El paso de una manera a la otra es suave: puedes girar el Atmosphere en mitad de una pieza sin clics ni saltos.

**Ideas para tocar:**

- Empieza con el Atmosphere a cero (una reverb íntima) y ve abriendo el generador despacio: las primeras notas aparecen una a una.
- **Mix al máximo y Atmosphere a cero**: solo la reverb, sin el sonido seco (útil en un envío).
- **Mix al máximo y Atmosphere alto**: solo el generador. El sonido seco y la reverb de tu música desaparecen, y quedan el arpa, el piano o las partículas.

---

## 9. Freeze, Purge y Reset

![](cores/painel-freeze.svg) **Freeze** (botón o gate): la cola queda suspendida, estable para siempre, y lo que tocas encima pasa por el sonido seco. El LED del botón se pone rojo ![](cores/freeze-ligado.svg). Pulsa otra vez (o envía otro gate) para soltarla.

- En los tanks con generador, el Freeze guarda las notas escuchadas y el generador sigue tocando sobre ellas.
- El modifier Reverse funciona con el Freeze: la cola congelada suena al revés.

**Purge** (**Shift + Freeze**): la cola se apaga en 0,3 s, sin clic, y el Freeze se desactiva. El LED del Freeze hace un destello blanco ![](cores/freeze-purge.svg). Las notas siguientes suenan como en una reverb recién encendida.

**Reset** (**mantener Shift + Freeze durante 3 s**): el Purge ocurre nada más pulsar; si sigues manteniendo, a los 3 s vuelve a su valor de origen todo lo que no se ve en los knobs:

- el **filtro** vuelve al centro (desactivado);
- el **modifier** se desactiva (el modifier elegido sigue elegido);
- el tempo del **Pulse** vuelve a 15 BPM y el del **Clock** a 60 BPM.

El tank sigue siendo el mismo. El LED del Freeze parpadea **3 veces en amarillo** ![](cores/freeze-reset.svg) para confirmar, y el arco hace un barrido blanco del centro a los extremos. Es el gesto de "empezar de cero" sin apagar el rack.

---

## 10. Los modifiers: Shift + Reverse

Los modifiers actúan sobre el tank elegido: hacen que la cola baje, suba, respire, suene al revés o vaya a tempo. Funcionan con todos los tanks. El botón **Reverse** activa y desactiva el modifier elegido.

Para elegir el modifier:

1. Mantén **Shift**.
2. Pulsa **Reverse**: cada pulsación pasa al modifier siguiente. El LED muestra el color.
3. Suelta **Shift**. El LED parpadea dos veces para confirmar.

| Modifier | Color | Qué hace |
|---|---|---|
| **Descend** | ![](cores/mod-descend.svg) rojo | Toda la cola baja suavemente una octava (en 1,5 s). Al desactivarlo, vuelve de la misma forma. Con el shimmer, suena como un acorde de octavas, de lo grave a lo brillante |
| **Ascend** | ![](cores/mod-ascend.svg) amarillo | Las notas ganan un halo una y dos octavas arriba, y la cola se alarga: el sonido sube al cielo. Solo actúa sobre las notas tocadas después de activarlo |
| **Horizon** | ![](cores/mod-horizon.svg) blanco | Descend y Ascend juntos: el halo sube y la cola baja. La línea donde el fondo se encuentra con el cielo |
| **Pulse** | ![](cores/mod-pulse.svg) magenta | La cola respira al ritmo de un reloj (ver la [sección 11](#11-tempo-pulse-y-clock)) |
| **Reverse** | ![](cores/mod-reverse.svg) cian | Toda la cola suena al revés: cada sonido crece en lugar de apagarse. El **Time** elige el tamaño de las olas (Time bajo: trozos de 0,5 s, rápidos; Time alto: olas de 2 s, lentas y amplias) |
| **Clock** | ![](cores/mod-clock.svg) verde | Cada tank pone a tempo sus acontecimientos (ver la [sección 11](#11-tempo-pulse-y-clock)) |

Con el modifier activado, el LED del Reverse se enciende con el color del modifier; desactivado, se queda apagado. El modifier elegido se guarda.

---

## 11. Tempo: Pulse y Clock

Los modifiers **Pulse** y **Clock** siguen un tempo. Hay tres maneras de darlo:

- **Un reloj en el gate del Reverse.** Cada pulso es un tiempo (1:1). El reloj solo da el tempo: no activa ni desactiva el modifier. Si el reloj se detiene, el módulo sigue al último tempo. Para dividir o multiplicar el tempo, usa otro módulo antes.
- **Tap tempo en el botón Reverse**: tres o más toques seguidos (hasta 4,5 s entre ellos) marcan el tempo. Uno o dos toques solo activan y desactivan el modifier, como siempre.
- **Sin nada**: el Pulse va a **15 BPM** (un ciclo de 4 s, el ritmo de una respiración en reposo) y el Clock a **60 BPM**.

El tempo no se guarda: al salir del Pulse o del Clock (o con el Reset), vuelve al valor de origen.

### Pulse

La cola respira en una onda continua y sutil. En cada pulso, se hunde despacio durante un tercio del tiempo (hasta unos −3,7 dB) y vuelve a crecer en el resto. El botón respira con ella.

### Clock

Cada tank pone **a tempo** los acontecimientos que ya tiene. En los tanks con generador, esto te da dos maneras de tocar: **generativa** (sin Clock: las notas nacen al azar, cuando la música lo pide) y **a tempo** (con Clock: las notas nacen en la rejilla del tempo, sincronizadas con tu música).

| Tank | Con Clock |
|---|---|
| Halo | el shimmer florece en el pulso |
| Aether | la nube se hincha en cada pulso |
| Abyss | los ecos del sonar van a tempo |
| Frost | una partícula en el pulso y una cascada a continuación |
| Strings | las cuerdas nacen en los pulsos (ninguna, una o un acorde arpegiado) |
| Piano | las notas nacen en los pulsos |
| Chapel | los ecos van a tempo (el Reflect elige la división del pulso) |
| Relic | el pre-delay va a tempo (el Atmosphere elige la fracción del pulso) |

Con el Atmosphere a cero, los tanks siguen siendo una reverb normal también con el Clock, salvo Abyss y Chapel, donde el Clock actúa sobre los ecos.

El botón parpadea suavemente: en todos los pulsos hasta 120 BPM, cada 2 hasta 180 BPM y cada 4 por encima.

---

## 12. El filtro: Shift + Blur

Un filtro tipo DJ para el "tono" de la reverb, en todos los tanks. Actúa solo sobre el sonido mojado: el sonido seco pasa intacto.

- **En el centro: desactivado.** El sonido queda exactamente igual.
- **A la izquierda: corta los agudos.** La cola se oscurece, hasta que solo queda un fondo cálido (250 Hz al final del knob).
- **A la derecha: corta los graves.** La cola se aligera, hasta que solo queda el brillo (2,5 kHz al final del knob).

No tiene resonancia: oscurece o aligera, nunca silba. Se puede girar en mitad de una pieza sin clics.

**Cómo usarlo:**

1. Mantén **Shift** y mueve un poco el **Blur**. El arco pasa a mostrar el filtro:
   - ![](cores/filtro-desligado.svg) **desactivado**: los dos LEDs del centro en blanco suave;
   - ![](cores/filtro-agudos.svg) **cortando agudos**: ámbar, creciendo del centro hacia la izquierda, más profundo cuanto más corta;
   - ![](cores/filtro-graves.svg) **cortando graves**: azul hielo, creciendo del centro hacia la derecha, más claro cuanto más corta.

   La luz respira despacio, para que se vea que el arco está mostrando el filtro.
2. **Atrapar el filtro.** El knob está donde dejaste el Blur, no donde está el filtro. Un punto blanco tenue muestra dónde está el knob: gíralo hasta la luz del filtro. Cuando llega, el arco brilla y el filtro pasa a seguir al knob. Así, el filtro nunca salta.
3. Suelta **Shift**. El Blur se queda en el valor anterior hasta que el knob vuelve a pasar por él (pick-up, como el Mix).

**Detalles:**

- El filtro **no se guarda**: arranca desactivado al encender el rack y vuelve a desactivado al cambiar de tank. El **Reset** también lo desactiva (ver la [sección 9](#9-freeze-purge-y-reset)).
- Fuera de Shift, no hay luz para el filtro: se oye.
- El filtro ignora el CV del Blur.

---

## 13. Las luces

El arco de seis LEDs muestra el tank y lo que hacen los knobs, de forma tranquila y sutil.

- **El color** es el del tank (ver la tabla de la [sección 1](#1-qué-es)). En varios tanks cambia con el Warp, el Atmosphere o el Blur (ver cada tank).
- **El brillo sigue al Mix**: seco = líneas suaves; mojado = brillo máximo.
- **La respiración sigue al Time**: un ciclo de 2 s con el Time corto, de 10 s con el Time largo.
- **El titilar sigue al Reflect**: en un espacio mayor, más estrellas titilando, más despacio.
- **Cada nota lanza un punto de luz** que recorre el arco de izquierda a derecha. Las notas fuertes brillan más; si la nota se detiene, el punto se apaga. Con el gate del Reverse (fuera del Pulse y del Clock), cada gate también lanza un punto.
- **Con Shift**: al girar el Mix, el color del tank que se está eligiendo; al mover el Blur, el filtro (ver la [sección 12](#12-el-filtro-shift--blur)).

Los botones:

| LED | Qué muestra |
|---|---|
| ![](cores/painel-freeze.svg) **Freeze** | ![](cores/freeze-ligado.svg) rojo = congelado; ![](cores/freeze-purge.svg) destello blanco = Purge; ![](cores/freeze-reset.svg) 3 parpadeos amarillos = Reset |
| ![](cores/painel-reverse.svg) **Reverse** | ![](cores/mod-descend.svg) ![](cores/mod-ascend.svg) ![](cores/mod-horizon.svg) ![](cores/mod-pulse.svg) ![](cores/mod-reverse.svg) ![](cores/mod-clock.svg) el color del modifier cuando está activado; con Shift pulsado, el modifier que se está eligiendo |

---

## 14. Arranques especiales

Mantén un botón mientras enciendes el rack:

- **Shift**: el módulo arranca en **Halo**. Es una salida de emergencia, por si algún día un tank deja el módulo sin respuesta. Mientras no sueltes Shift, se ignora.
- **Freeze**: **modo de diagnóstico**. El arco muestra cuánto procesador se está usando: verde hasta el 70%, ámbar hasta el 90%, rojo por encima (cerca del 100% pueden oírse chasquidos). Con Shift pulsado, el arco vuelve a la normalidad. Para salir, apaga y vuelve a encender el rack.

---

## 15. Recetas

> *Esta sección crecerá con los ajustes favoritos de quienes tocan el módulo.*

- **El shimmer celestial** (Halo): Time a dos tercios, Atmosphere a la mitad, Warp un poco a la derecha (la octava arriba entra en la cola), Blur a cero. Notas sueltas y lentas.
- **El cielo abierto** (Halo): Atmosphere a tres cuartos o más, Time largo. Las octavas llegan despacio y la cola no acaba.
- **Órgano de catedral** (Halo): Warp a la izquierda (la octava abajo), Atmosphere a la mitad, Time largo. Acordes sostenidos.
- **Notas que se encienden** (Halo): Blur a dos tercios. Las notas pierden el ataque y florecen dentro del halo, como un pad que nace de cada nota.
- **Polvo de estrellas** (Frost): Mix al máximo, Blur alto, Warp en el centro, Atmosphere a la mitad.
- **Arpa generativa** (Strings): Atmosphere bajo, Blur a cero, Mix al 75% y una secuencia lenta de acordes.
- **Violonchelo** (Strings): Warp a la izquierda, Blur al máximo (arco), Reflect alto.
- **Piano en la niebla** (Piano): Blur en el fieltro (a un cuarto del knob), Atmosphere bajo, Time largo (el pedal), Mix al 75%.
- **Capilla de mármol** (Chapel): Blur a cero, Reflect alto, Time largo.
- **La placa clásica** (Relic): Warp en el centro, Time de 2 a 3 s, Atmosphere de 20 a 40 ms.
- **La melodía que respira** (Relic): Blur a la mitad. La placa se encoge mientras tocas y se abre en las pausas.
- **Un mundo congelado** (Frost): el modifier Reverse (cian) + Freeze. Las partículas suenan al revés, sin fin.
- **A lo lejos** (cualquier tank): el filtro un poco a la izquierda (Shift + Blur). La cola se oscurece y parece venir de otra sala.

---

## 16. Especificaciones

- Plataforma: Qu-Bit Aurora (Daisy, STM32H750), audio a 48 kHz.
- Entrada estéreo (la reverb recibe la suma mono); salida estéreo.
- Ocho tanks y seis modifiers; el tank y el modifier elegidos se guardan en la memoria del módulo.
- Un filtro tipo DJ en la cola (Shift + Blur), en todos los tanks.
- CV en todos los knobs (se suma al knob). El CV del Warp está calibrado en V/oct.
- Limitador suave en la salida: sin distorsión digital, ni siquiera con entradas calientes.
