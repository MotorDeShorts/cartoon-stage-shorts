# Cartoon Stage Shorts

Una skill gratis para Claude Code: haces Shorts de dibujos solo con código, con personajes de aspecto plano dentro de un mundo 3D con luz. Sin programa de dibujo y sin generador de vídeo.

### [EMPIEZA AQUÍ: instalar y pegar el primer prompt](#instalar)

### [¿Ya la tienes instalada? Todos los prompts, para copiar](plugins/cartoon-stage-shorts/skills/cartoon-stage-shorts/PROMPTS.es.md)

## Qué te llevas

- **Todos los prompts del vídeo** en un solo archivo, para copiar y pegar.
- **Un escenario vacío** que ya funciona: una habitación con una lámpara. El código que dibuja el contorno de tinta y pinta madera, piedra y metal también viene.
- **Un muñeco base, ya montado:** articulado, gris, sin ropa y con una cara sencilla. Luego lo cambias por el tuyo.
- **Las reglas** en una página, y una lista de 19 preguntas que cada plano tiene que pasar.
- **Seis pruebas ya hechas**: choques, cámara, movimiento, personajes quietos, color del suelo y comparación con tu referencia.
- **Tres hojas vacías**: la tabla del Short, los gestos y tus notas.

## Elige el estilo

- **Tienes Shorts que te gustan:** guárdalos en una carpeta. El paso 1 los mide. Comprueba que son del estilo que buscas, no Shorts tuyos antiguos.
- **No tienes ninguno:** en el prompt 1, cambia las tres primeras frases por esta: «No tengo Shorts de referencia: usa los números de reference/STYLE_NUMBERS.md».

## Instalar

Necesitas:

- Un ordenador con Mac o Windows.
- La app de Claude, con un plan de pago que incluya Claude Code.
- [Git](https://git-scm.com/downloads), gratis. Se instala una vez y no hay que aprender a usarlo.

Los pasos:

1. En la app de Claude, abre **Code** y pulsa **+** → **Añadir plugins**.
2. Pulsa **Añadir** → **Añadir marketplace**, pega esto y pulsa **Sincronizar**:

   ```
   https://github.com/MotorDeShorts/cartoon-stage-shorts
   ```

3. En **cartoon-stage-shorts**, pulsa **Instalar**.
4. Abre una sesión nueva en una carpeta vacía y pega esto con tu historia. En [carpeta] pon «esta carpeta»:

   ```
   Usa la skill cartoon-stage-shorts. Copia su carpeta starter en [carpeta], prepárala y enséñame el escenario vacío. Mi historia es: [quién, dónde, qué sale mal y cómo acaba].
   ```

5. ¿Ves una habitación vacía con una lámpara? Ya funciona. Sigue con **[los demás prompts](plugins/cartoon-stage-shorts/skills/cartoon-stage-shorts/PROMPTS.es.md)**.

Si te falta algún programa gratis (Node.js, Python o FFmpeg), Claude te lo dice y te pregunta antes de instalarlo.

<details>
<summary><b>¿Algo no te sale? Ábrelo aquí</b></summary>

**No sé si tengo Git.**

- **Mac:** abre Terminal, escribe `git --version` y pulsa Intro. Si no lo tienes, el Mac te ofrece instalarlo.
- **Windows:** bájalo de [git-scm.com](https://git-scm.com/downloads/win) y deja las opciones que propone.
- Después, cierra del todo la app de Claude y ábrela otra vez.

**No veo esos botones.** Cambian un poco de una versión a otra. Si al pulsar + sale **Plugins**, entra ahí y busca **Explorar plugins** o **Gestionar plugins**. El último botón puede decir **Añadir** en vez de Instalar. En español de Latinoamérica pone **Agregar** en vez de Añadir y **Administrar** en vez de Gestionar.

**Me pregunta algo.** De dónde: **Añadir desde un repositorio**. Dónde instalarla: **Instalar por mí** (o **Instalar para mí**). También te recordará que añadas solo marketplaces de confianza.

**No sé abrir la carpeta.** En la sesión nueva, debajo de donde escribes, elige la primera opción del grupo **Local**, luego **Abrir carpeta…** y una carpeta vacía.

**Uso la terminal.** Escribe estas dos líneas dentro de Claude Code, en vez de los pasos 1, 2 y 3:

```
/plugin marketplace add https://github.com/MotorDeShorts/cartoon-stage-shorts
/plugin install cartoon-stage-shorts@escenario-cartoon
```

**¿Qué se ha probado en Windows?** La preparación, el escenario, los muñecos, un vídeo corto y las comprobaciones.

</details>

## La ruta de trabajo

| Paso | Qué haces | Qué ves al terminar |
|---|---|---|
| 1 | Medir y hacer una tabla | Tu Short entero en una tabla |
| 2 | Construir el mundo | Cuatro imágenes: formas, arcilla, pintura y luz |
| 3 | Hacer los personajes | Dos personajes que se distinguen por la forma |
| 4 | Uno hace y otro revisa | La primera versión al lado de la última |
| 5 | Cada nota pasa a ser una prueba | La prueba falla con lo viejo y pasa con lo nuevo |

Al final, el sonido y el vídeo completo. No pases al siguiente prompt hasta que te convenza la imagen.

## Léelo antes de empezar

- No es un botón mágico. Cada plano necesita varias vueltas, y hay que mirar cada una.
- No trae voz, música, sonidos ni personajes terminados.
- El muñeco base no es una lámina como los mineros del vídeo: tiene algo de volumen y su contorno mira siempre a la cámara.
- Todo se genera en tu ordenador. En el móvil, no.
- Claude Code es de pago. La skill, no. Las piezas que descarga son gratis para particulares y empresas pequeñas.
- No promete visitas ni dinero.
- Aprende cómo están hechos los Shorts que midas. No copies sus personajes, sus frases ni sus escenas.

Licencia MIT, a partir de un proyecto abierto de otro autor: [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) y [CREDITS.md](CREDITS.md).
