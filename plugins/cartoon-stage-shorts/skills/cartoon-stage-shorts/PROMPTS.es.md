# Los prompts

Son los del vídeo, en el mismo orden. Copia uno, cambia lo que va entre [corchetes] por lo tuyo y pégalo. Mira lo que sale antes de pasar al siguiente.

## 0. Empezar

Prepara todo y te enseña el escenario vacío. Cuéntale aquí tu historia.

```text
Usa la skill cartoon-stage-shorts. Copia su carpeta starter en [una
carpeta vacía], prepárala y enséñame el escenario vacío. Mi historia es:
[dos mineros y un canario: el pájaro se desmaya, uno se ríe y el otro
quiere correr; lo reaniman con una jaula que lleva su botella de
oxígeno].
```

## 1. Medir tus Shorts

Mide los Shorts que te gustan y pasa tu historia a una tabla, plano a plano.

```text
En [referencias] hay [3] Shorts que me gustan. Mira fotogramas enteros y
mide: qué tamaño tienen los personajes, cuánta luz y color hay, cómo de
oscuras son las sombras, cada cuánto cambia algo y cómo se mueve la
cámara. Ponlo en una sola tabla. Después pasa mi historia a
templates/SHEET.md, una fila por plano, con la palabra en la que ocurre
cada cosa. No copies sus personajes, sus frases ni sus escenas.
```

## 1b. Hacer la voz

Copia esto y pégalo. Claude hace la voz y saca en qué segundo se dice cada palabra. Tú solo entras en tu cuenta de ElevenLabs y dices que sí al precio, que se paga con tus créditos. **¿Tu Short no lleva voz? Sáltatelo.** (Este no sale en el vídeo.)

```text
Haz tú la voz de mi Short con ElevenLabs. El texto es el de
mi historia: sácalo de la tabla que hicimos y enséñamelo antes.

1. Si en esta carpeta ya hay un audio con ese texto, úsalo y pasa al
   punto 4.
2. Si ElevenLabs no está conectado, conéctalo tú con su servidor MCP
   oficial, https://api.elevenlabs.io/v1/mcp, y dime paso a paso qué
   pulso para entrar en mi cuenta. Si hay que reiniciar la sesión,
   avísame. No me pidas claves ni contraseñas.
3. Elige una voz que pegue con el texto. Dime cuál es, cuántos créditos
   cuesta y si mi plan me deja usarla en YouTube, y espera mi sí. Haz
   una sola toma, descárgala y guárdala en esta carpeta como voice.mp3.
   Si no puedes descargarla, dime qué botón pulso.
4. Claude Code no puede escuchar audio por sí solo, así que instala una
   herramienta gratuita de voz a texto que funcione en este ordenador.
   Transcribe el audio, corrige con mi texto las palabras que oiga mal y
   guarda en src/words.ts el inicio y el final de cada palabra.
5. Enséñame la lista de palabras con su segundo y para. Desde ahora,
   cada plano y cada subtítulo tienen que cuadrar con ella.
```

## 2. Hacer el mundo

Construye tu sitio, todavía sin personajes.

```text
Construye [una galería de mina] en world.ts, pieza a pieza, con
funciones pequeñas. Que no haya dos piezas iguales. Enséñame cuatro
imágenes desde la misma cámara: solo las formas, en arcilla lisa,
pintado y con luz. La luz sale [del farol del techo]. Todavía sin
personajes.
```

## 2b. Arreglar la luz

Solo si la luz se ve plana.

```text
La luz se ve plana. Antes de cambiar nada, pon nuestro fotograma al lado
de la referencia y dime qué hacen ellos que nosotros no, con números.
Luego haz eso.
```

## 3. Hacer los personajes

Crea tus personajes, para que se distingan solo por la forma.

```text
Diseña a [dos mineros] en cast.ts. Quiero distinguirlos solo por la
forma. [El primero: bigote grande, muy seguro de sí mismo. El segundo:
más bajo, con pañuelo y asustado.] Enséñame a los dos de pie, sus caras
de [tranquilo, asustado y orgulloso], y a uno dándose la vuelta.
```

## 3b. Animar el primer plano

Pone a actuar a los dos en el primer plano. (Este no sale entero en el vídeo.)

```text
Ahora el primer plano. [El primero] quiere [esto]. [El segundo] quiere
[lo otro]. Uno reacciona antes y el otro un momento después. En el
fotograma 0 ya está pasando. Escribe la dirección con
templates/DIRECTION.md antes de animarlo.
```

## 4. Uno hace y otro revisa

Un agente trabaja y otro, que no sabe tus motivos, busca los fallos.

```text
Abre un segundo agente. Dale solo el vídeo, la tabla y el fotograma de
referencia, no tus motivos. Tiene que hacer una lista de lo que está
mal, con el número de fotograma, y no tocar el código. Arregla su lista,
vuelve a renderizar y mándaselo otra vez hasta que solo encuentre cosas
pequeñas. Enséñame la primera versión y la última, una al lado de la
otra.
```

## 5. Cada fallo, una prueba

Convierte cada fallo en una prueba, para que no vuelva.

```text
Mi nota: «[la mano atraviesa la jaula]». Apúntala en NOTES.md con mis
palabras y un número. Arréglala. Después añade una prueba que la habría
pillado, enséñame que falla con la versión vieja y pasa con la nueva, y
pásala en todos los planos a partir de ahora.
```

## 6. Sonido y vídeo final

Pone los sonidos y saca el vídeo terminado. (Este no sale entero en el vídeo.)

```text
Haz la lista de los sonidos que necesita este Short y en qué fotograma
va cada uno. Usa solo archivos de [carpeta] y apunta de dónde sale cada
uno. La voz, siempre por encima. Luego renderízalo a tamaño completo,
rellena reference/GATE.md y dime con sinceridad qué se ve flojo todavía.
```

<details>
<summary><b>Ayuda: qué mirar después de cada prompt</b></summary>

- **0. Empezar:** Tiene que salir una habitación vacía con una lámpara.
- **1. Medir tus Shorts:** ¿Lees la tabla y ya ves el Short en la cabeza?
- **2. Hacer el mundo:** Tapa la lámpara con el dedo. ¿Sigue siendo un sitio o es una caja?
- **3. Hacer los personajes:** Entorna los ojos. ¿Sigues sabiendo quién es quién?
- **3b. Animar el primer plano:** Ponlo sin sonido. ¿Se entiende lo que pasa?
- **4. Uno hace y otro revisa:** Compara el mismo segundo en las dos.
- **5. Cada fallo, una prueba:** Para el vídeo en cinco fotogramas al azar. Fíjate solo en las manos y en los pies.
- **6. Sonido y vídeo final:** Ponlo una vez sin sonido y otra en pequeño, como en un móvil.

**¿Es en la calle y de día?** Mira las sombras: todas tienen que caer hacia el mismo lado.

Si no tienes Shorts guardados, en el prompt 1 cambia las tres primeras frases por esta:

```text
No tengo Shorts de referencia: usa los números de
reference/STYLE_NUMBERS.md.
```

</details>
