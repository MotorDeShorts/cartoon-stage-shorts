# Las reglas

Para que Claude no se apruebe a sí mismo. Una prueba que pasa no basta: mira siempre la imagen.

| Paso | Regla | Cómo se comprueba |
|---|---|---|
| 1 | Antes de medir, mira qué estás midiendo: tiene que ser el estilo que buscas | Una línea en `templates/SHEET.md` |
| 1 | Todo el Short, en una tabla antes de construir | `templates/SHEET.md` |
| 1 | Un dato sin fuente no entra en la tabla | La fuente, al lado del dato |
| 1 | Cada gesto, a 2 fotogramas de su palabra, como mucho | `cue()` en `starter/src/words.ts` |
| 2 | Primero el sitio, vacío: 4 imágenes desde la misma cámara | Formas, arcilla, pintura y luz |
| 2 | Una sola luz manda | Tápala con el dedo: ¿sigue siendo un sitio? |
| 2 | Una sombra debajo de cada pie | Recorte de los pies |
| 3 | Se distinguen solo por la forma | Los dos rellenos de negro |
| 3 | Cada gesto, en 3 tiempos: coge impulso, actúa y se asienta | `templates/DIRECTION.md` |
| 3 | Nadie quieto más de 12 fotogramas | `npm run acting` |
| 3 | El otro reacciona entre 6 y 9 fotogramas después | Tira de imágenes |
| 4 | Quien construye no se juzga: revisa otro agente, sin saber los motivos | Su lista, con números de fotograma |
| 4 | 19 preguntas, cada una con su prueba | `reference/GATE.md` |
| 5 | Cada nota se apunta con tus palabras y un número | `templates/NOTES.md` |
| 5 | Si se puede medir, pasa a ser una prueba: falla con lo viejo y pasa con lo nuevo | Las dos salidas |
| 5 | Nada atraviesa nada | `npm run collisions` |
| 5 | La cámara: un solo acelerón por movimiento y nunca parada más de 13 fotogramas | `npm run camera` |

**Trampas que no valen:** mover la cámara para tapar que nadie actúa, aflojar una prueba para que pase o esconder un objeto que choca.
