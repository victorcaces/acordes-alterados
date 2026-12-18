# Cadencias alteradas

Herramienta para estudiar en contexto los acordes alterados de la armonía tonal: el acorde napolitano, las sextas aumentadas italiana, francesa y alemana, y la modulación enarmónica. Reúne **48 frases a cuatro voces de 16 compases**, escritas en pentagrama y con su análisis, que se pueden transportar a las 30 tonalidades y escuchar con coro, clavecín o piano. Material didáctico en español.

▶ **Vista previa (úsalo en el navegador):** https://victorcaces.github.io/cadencias-alteradas/

[![Captura de Cadencias alteradas: partitura a cuatro voces con bajo cifrado y análisis](captura.jpg)](https://victorcaces.github.io/cadencias-alteradas/)

*Haz clic en la imagen para abrir la herramienta.*

**Autor:** Víctor Caces Riquelme · victorcaces@gmail.com · Licenciado en Ciencias y Artes Musicales, PUCV (Chile)
**Versión:** 4.7 (18-12-2026)
**Desarrollo:** con asistencia de Claude (Anthropic) en la programación.

## Las cadencias completas

El centro de la herramienta es el *Manual de armonía* de María Soledad Morales Quintana. Cada frase muestra la cadencia completa, con sus cuatro voces escritas —soprano, contralto, tenor y bajo—, y sigue los acordes, las duplicaciones, el cifrado de grados y las reglas de conducción de voces que el manual expone para el napolitano, las sextas aumentadas y la modulación enarmónica (§§ 91–100). Así se puede ver y escuchar cómo se mueve cada voz al llegar al acorde alterado y al resolverlo.

## El bajo cifrado para tocar al piano

La casilla **Ejercicio: solo el bajo cifrado** oculta las tres voces superiores y el análisis, y deja visible solo el bajo con sus cifras. Es el tipo de ejercicio de R. O. Morris en *Figured harmony at the keyboard*: leer el bajo cifrado y completar la armonía tocando en el teclado. Al desactivar la casilla aparece la realización escrita para comparar.

**Qué es un bajo cifrado.** Viene del bajo continuo de los siglos XVII y XVIII: el compositor escribía solo la línea del bajo con números y alteraciones que indican los intervalos que se forman sobre ella, y el clavecinista u organista improvisaba los acordes a partir de esas cifras. Un 6 indica un acorde en primera inversión; 6/4, en segunda inversión; 7, un acorde de séptima; 6/5, 4/3 y 4/2, sus inversiones; una alteración sola se refiere a la 3ª. En esta herramienta las cifras del bajo van bajo el pentagrama de fa y, debajo de ellas, el análisis en grados romanos al estilo de Morales Quintana: el bajo cifrado dice qué notas tocar, y el análisis dice qué función cumple cada acorde en la tonalidad.

## Detalle técnico

### Contenido

**48 frases de 16 compases**, ocho por grupo, cuatro en 4/4 y cuatro en 3/4:

- **Napolitano** (N6, N en estado fundamental, N6/5, con V7, V6/5, VII°7 y I6/4 cadencial).
- **Sexta italiana**, **sexta francesa** (F4/3 y F6♯/4 en tríada) y **sexta alemana** (incluida la alemana con 4ª doble aumentada), resolviendo en V, V7 o I6/4.
- **Sextas aumentadas sobre el VII grado**, que resuelven en la tónica.
- **Modulación enarmónica** (8 frases, ver tabla).

Las frases tienen antecedente de 8 compases con semicadencia, un centro con dominantes secundarias y un final con el acorde alterado y la cadencia. La soprano sube hacia un único punto más agudo (clímax) y luego baja a la tónica.

### Modulaciones enarmónicas

Las modulaciones enarmónicas se basan en los procedimientos que expone Morales Quintana (2000, pp. 62–64 y 70): la tríada aumentada (§ 93), el acorde de séptima disminuida (§ 94) y la equivalencia entre la sexta alemana y el V7 (§ 100). Sobre esa base, y siguiendo el formato de bajo cifrado de Morris (1933), cada frase desarrolla la modulación en 16 compases, sumando funciones transitorias y otros cifrados:

1. El acorde que será pivote suena primero (c. 3–4) con su función normal en el tono principal.
2. En los c. 5–7 la tónica principal no vuelve en estado fundamental: cadencias rotas, dominantes secundarias y tónica en primera inversión.
3. El pivote dura una blanca en 4/4 (c. 7); en 3/4 ocupa el c. 7 completo y llega en el tiempo fuerte. Se escribe con la ortografía de los ejemplos del libro (pp. 64 y 70): solo la nota que cambia de nombre se divide en dos figuras ligadas.
4. El pivote resuelve en el I6/4 cadencial o en el VI del tono nuevo, no en su tónica (salvo la tríada aumentada, cuya sensible en el bajo obliga a ir a la tónica, que pasa sin cadencia).
5. La tónica nueva en estado fundamental llega hacia el c. 11–12, y los c. 13–16 la confirman.

| Frase | Compás | Pivote en el c. | Destino (desde do) | Morales Quintana (2000) |
|---|---|---|---|---|
| A6♯/5♭ = V7 → tono del napolitano | 4/4 | 7 | tono del napolitano (re♭ mayor) | basado en p. 70 |
| V7/IV = sexta alemana → tono de la mediante | 4/4 | 7 | mi menor / mi mayor | basado en p. 70 |
| VII°7 = VII°7 de la (la♭ → sol♯) | 4/4 | 7 | la menor | basado en p. 63 |
| VII°7 = VII°7 de mi♭ (si → do♭) | 4/4 | 8 | mi♭ menor | basado en p. 63 |
| VII°7 = VII°7 de fa♯ (fa → mi♯, la♭ → sol♯) | 3/4 | 8 | fa♯ menor | basado en p. 64 |
| III+ = V+ de mi mayor (mi♭ → re♯, sol → fa𝄪) | 3/4 | 8 | mi mayor (desde menor) / la♭ mayor (desde mayor) | basado en p. 62 |
| V7 = sexta alemana → tono de la sensible | 3/4 | 8 | si menor / si mayor | basado en p. 70 |
| VII°7/V = VII°7 de mi (mi♭ → re♯) | 3/4 | 8 | mi menor | basado en p. 63 |

### Aportes

- **Bajo cifrado al estilo de Morris** bajo el pentagrama, con alteraciones respecto de la armadura, y debajo el análisis en números romanos al estilo de Morales Quintana (2000).
- **Modo ejercicio:** oculta soprano, contralto, tenor y análisis, y deja solo el bajo cifrado para realizarlo en papel o al teclado; luego se desactiva para comparar.
- **Conducción de voces verificada:** quintas y octavas paralelas, saltos, intervalos aumentados, duplicaciones, sensibles, séptimas, sextas aumentadas y ♭2. Las 288 realizaciones (48 frases × 2 modos × 3 versiones) se revisaron en todas las tonalidades habilitadas sin errores de conducción. En algunas tonalidades una voz queda uno o dos semitonos fuera del registro habitual; la página lo muestra como aviso.
- **Transporte correcto a las 30 tonalidades:** por intervalo, con la ortografía correcta (la sexta aumentada de do es la♭–fa♯) y dobles alteraciones donde corresponden. Las tonalidades cuyo destino sería teórico se desactivan.
- **Tres realizaciones por frase y modo:** las dos primeras llevan notas de paso y bordaduras en negra entre acordes en blanca (sin cifrado, verificadas); la tercera es la realización sin adornos.
- **Audio:** coro, clavecín y piano, con tempo, voces que se silencian y acordes que suenan al tocarlos.
- **Comentario** de cada frase: dominantes secundarias, clímax, acorde alterado, cadencias y citas del libro.
- **Colores por tonalidad**, iguales a los de *Mandala modal*: https://victorcaces.github.io/mandala-modal/

## Cómo se usa

1. Elige el modo (menor o mayor) y la frase.
2. Elige la tonalidad en la fila de colores.
3. Activa **Ejercicio** si quieres practicar con el bajo cifrado solo.
4. Ajusta arriba de la partitura el timbre (coro, clavecín o piano), el tempo, las voces que suenan, las resoluciones y los adornos.
5. Presiona **▶ Escuchar**, o toca un acorde para oírlo solo.
6. Revisa la verificación de la conducción de voces bajo la partitura.

## Derechos

© 2026 Víctor Caces Riquelme. Todos los derechos reservados.
Puedes ver y usar la herramienta en línea. No está permitido copiar, modificar ni redistribuir el código, los textos, las frases ni el diseño sin autorización escrita del autor.

## Referencias y material de terceros

- **Referencia principal:** Morales Quintana, M. S. (2000). *Manual de armonía* (3.ª ed.). Universidad de Chile, Facultad de Artes, Departamento de Música y Sonología. Primera y segunda edición: Ediciones Musicales INTEM, 1989 y 1993. Acordes, cifrado, duplicaciones y reglas de los §§ 91–100 (pp. 60–70).
- **Método de los ejercicios:** Morris, R. O. (1933). *Figured harmony at the keyboard* (Partes 1–2). Oxford University Press. Se imita el tipo de ejercicio; las frases son propias.
- **Citas textuales y «basado en»:** las 48 frases son propias y se basan en los acordes, reglas y ejemplos de los §§ 91–100; el encabezado de cada frase dice «Basado en Morales Quintana (2000), p. X, y en Morris (1933)». Solo estos enlaces tienen en cada voz las mismas notas que un ejemplo del libro (puede cambiar la figura rítmica) y se citan como textuales en el comentario. Donde en un modo cambian notas, el comentario dice «se basa en».

| Frase | Compases | Textual en | Ejemplo en Morales Quintana (2000) |
|---|---|---|---|
| Napolitano: N6 – I6/4 – V7 – I | 14–16 | solo en mayor (en menor: «basado en») | La cadencia clásica N6 – I6/4 – V7 – I, p. 61 |
| Napolitano: N6 – V7 – I (3ª disminuida) | 15–16 | solo en mayor (en menor: «basado en») | El enlace N6 – V7 – I, p. 61 |
| Napolitano: V7/N – N – N6 – V6/5 – I | 14 | mayor y menor | El enlace N6 – V6/5, p. 61 |
| Napolitano: VI – N6/5 – I6/4 – V7 – I | 14–15 | solo en menor (en mayor: «basado en») | El enlace VI – N6/5 – I6/4, p. 62 |
| Sexta italiana: It6♯ – V7 – VI (cadencia rota) | 13–14 | mayor y menor | El enlace It6♯ – V7, p. 67 |
| Sexta francesa: F6♯/4 (tríada) – V – V7 | 14 | mayor y menor | El enlace F6♯/4 (tríada) – V, p. 68 |
| Sexta alemana: A6♯/5♭ – V7 (quintas de Mozart) | 14 | mayor y menor | El enlace A6♯/5♭ – V con quintas de Mozart, p. 68 |
| Sexta alemana: A – I6/4 – V7 – VI – V7 – I | 13–14 | solo en menor (en mayor: «basado en») | El enlace sexta alemana – I6/4, p. 68 |
| Sexta alemana: A con 4ª doble aumentada – V7 – I | 14–15 | solo en mayor (en menor: «basado en») | El enlace A6♯/4♯♯ – V7 – I, p. 69 |

- **Notación:** [VexFlow](https://github.com/0xfe/vexflow) 4.2.3, de Mohit Muthanna Cheppudira y colaboradores, licencia MIT, cargado desde jsDelivr.
- **Muestras de piano** (`piano/*.mp3`): [Salamander Grand Piano V3](https://sfzinstruments.github.io/pianos/salamander), de Alexander Holm, licencia [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Recortadas y convertidas a mono; siguen bajo su licencia original.
- **Coro y clavecín:** sintetizados en el navegador: formantes de vocal y el método de cuerda pulsada de Karplus, K. y Strong, A. (1983), «Digital Synthesis of Plucked-String and Drum Timbres», *Computer Music Journal*, 7(2), 43–55.
- **Tipografía:** Libre Franklin (Impallari Type), cargada desde Google Fonts, licencia SIL Open Font License.
