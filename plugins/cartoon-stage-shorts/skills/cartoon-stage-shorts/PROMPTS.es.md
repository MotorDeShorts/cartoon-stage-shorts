# Los prompts

Copia, cambia lo que va entre [corchetes] y pega. De uno en uno y en este orden.

## 0. Empezar

```text
Usa la skill cartoon-stage-shorts. Copia su carpeta starter en
[carpeta], prepárala y enséñame el escenario vacío. Mi historia es:
[quién, dónde, qué sale mal y cómo acaba].
```

## 1. Medir tus Shorts

```text
En [carpeta] hay [número] Shorts que me gustan. Mira fotogramas enteros
y mide: qué tamaño tienen los personajes, cuánta luz y color hay, cómo
de oscuras son las sombras, cada cuánto cambia algo y cómo se mueve la
cámara. Ponlo en una sola tabla. Después pasa mi historia a
templates/SHEET.md, una fila por plano, con la palabra en la que ocurre
cada cosa. No copies sus personajes, sus frases ni sus escenas.
```

## 2. Hacer el mundo

```text
Construye [el sitio] en world.ts, pieza a pieza, con funciones pequeñas.
Que no haya dos piezas iguales. Enséñame cuatro imágenes desde la misma
cámara: solo las formas, en arcilla lisa, pintado y con luz. La luz sale
[del farol del techo]. Todavía sin personajes.
```

## 3. Hacer los personajes

```text
Diseña a [dos personajes] en cast.ts. Quiero distinguirlos solo por la
forma. [El primero: bigote grande, muy seguro de sí mismo. El segundo:
más bajo, con pañuelo y asustado.] Enséñame a los dos de pie, sus caras
de [tranquilo, asustado y orgulloso], y a uno dándose la vuelta.
```

## 3b. Animar el primer plano

```text
Ahora el primer plano. [El primero] quiere [esto]. [El segundo] quiere
[lo otro]. Uno reacciona antes y el otro un momento después. En el
fotograma 0 ya está pasando. Escribe la dirección con
templates/DIRECTION.md antes de animarlo.
```

## 4. Uno hace y otro revisa

```text
Abre un segundo agente. Dale solo el vídeo, la tabla y el fotograma de
referencia, no tus motivos. Tiene que hacer una lista de lo que está
mal, con el número de fotograma, y no tocar el código. Arregla su lista,
vuelve a renderizar y mándaselo otra vez hasta que solo encuentre cosas
pequeñas. Enséñame la primera versión y la última, una al lado de la
otra.
```

## 5. Cada fallo, una prueba

```text
Mi nota: «[la mano atraviesa la jaula]». Apúntala en NOTES.md con mis
palabras y un número. Arréglala. Después añade una prueba que la habría
pillado, enséñame que falla con la versión vieja y pasa con la nueva, y
pásala en todos los planos a partir de ahora.
```

## 6. Sonido y vídeo final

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

Si la luz se ve plana, pega esto:

```text
La luz se ve plana. Antes de cambiar nada, pon nuestro fotograma al lado
de la referencia y dime qué hacen ellos que nosotros no, con números.
Luego haz eso.
```

Pon la imagen nueva al lado de la referencia. ¿Se parece más que antes?

</details>
