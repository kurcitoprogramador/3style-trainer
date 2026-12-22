<div align="center">

<img src="docs/img/banner.webp" alt="3Style Trainer sobre una rueda de memoria de Giordano Bruno de 1582" width="100%">

# 3Style Trainer

**¿Y este par cómo era?** Entrenador para resolver el cubo Rubik a ciegas: te tira un par de letras, piensas el algoritmo, tocas la pantalla y te lo muestra. Además trae un entrenador de memo con cronómetro.

[**Abrir la app**](https://kurcitoprogramador.github.io/3style-trainer/) &nbsp;·&nbsp; [De dónde salen los datos](#de-dónde-salen-los-datos) &nbsp;·&nbsp; [Correrla en tu compu](#si-quieres-correrla-en-tu-compu)

<a href="https://kurcitoprogramador.github.io/3style-trainer/"><img src="docs/img/practica.png" alt="Tres pantallas de la app: el inicio, la selección de sets de aristas y un par de letras con su algoritmo revelado" width="100%"></a>

</div>

## De qué va esto

Soy Kurt y la hice para mí. Resolver el cubo a ciegas (*blindfolded*, o BLD) con *3-style* significa saberte un algoritmo distinto para cada par de letras. Son cientos. Hoy mi hoja tiene 438 de aristas y 378 de esquinas.

La única forma de que se queden es repasarlos una y otra vez. Esta app hace eso: eliges qué letras quieres practicar, te va soltando los pares en desorden y tú decides cuándo ver la respuesta.

Se abre en el navegador y está pensada para el celular, en vertical. No instalas nada y no hay cuentas.

Dos palabras que vas a ver en la pantalla:

- ***Buffer***: la pieza desde la que arrancan todos los algoritmos. Aquí es UF en aristas y UFR en esquinas.
- **Set**: todos los pares que empiezan con la misma letra.

## Lo que puedes hacer

### Repasar algoritmos por sets

Entras a Aristas o a Esquinas y marcas los sets que quieras. Abajo te va diciendo cuántos pares juntaste. Le das a empezar y la app los baraja.

En cada par ves las dos letras. Un toque revela el algoritmo, otro toque pasa al siguiente. Arriba hay una barra de avance y un *timer* que prendes y pausas tú. Al terminar te muestra el tiempo que marcó y te deja repetir la misma sesión, barajada de nuevo.

Los algoritmos salen tal como están escritos en la hoja. Muchos van en notación de conmutador (*commutator*): `[A , B]` es hacer A, B, deshacer A y deshacer B. Si ves dos puntos, `[A : B]` es hacer A, hacer B y deshacer A.

### Entrenar la memo

La tercera opción, Memo M2 OP, no usa algoritmos. Entrena lo otro que cuesta a ciegas: acordarte de las letras.

Eliges si quieres aristas, esquinas o las dos, y cuántas letras de cada una. La app arma una secuencia al azar para cada grupo, sin repetir letras dentro del grupo, y trata de no juntar en un par las combinaciones que tengo marcadas como prohibidas. Te muestra los pares en grande, uno por segundo, primero las esquinas y después las aristas. Al terminar cada grupo deja sus pares a la vista y espera a que tú le des a continuar.

Ahí empieza el test: escribes las letras de memoria con el teclado. Hay dos cronómetros separados, MEMO para lo que tardaste memorizando y EXEC para lo que tardaste escribiendo.

<img src="docs/img/memo.png" alt="Entrenador de memo: memorizando esquinas par por par, escribiendo las aristas de memoria y el resultado con 100 por ciento" width="100%">

### Ver en qué fallaste

El resultado es estricto, como en una competencia: o sale 100% o sale DNF (*did not finish*). Una letra mal y es DNF. Eso sí, te muestra par por par qué había y qué escribiste tú.

Las últimas 30 sesiones se guardan en tu navegador, con fecha y tiempo total. En la pantalla de configuración ves las 8 más recientes y un botón que borra todo el historial.

<p align="center"><img src="docs/img/historial.png" alt="Un resultado con DNF que marca el par equivocado, y la configuración del memo con el historial de tiempos" width="66%"></p>

## De dónde salen los datos

La app no trae los algoritmos adentro. Cada vez que la abres los descarga de una hoja mía de Google Sheets, publicada en la web como CSV. Son cuatro pestañas: aristas, esquinas, palabras para los pares de letras y paridad.

Si la descarga sale bien, guarda una copia en tu navegador (*localStorage*, un espacio que cada página tiene en tu equipo). Si otro día la descarga falla, usa esa copia y abajo te avisa con "modo local". Si tampoco hay copia, sale un error con un botón para reintentar.

Los tiempos del memo también se quedan en tu navegador. No hay servidor propio. Lo único más que viene de fuera es el tipo de letra, de Google Fonts.

¿Quieres usar tus algoritmos y no los míos? Las pestañas de aristas y de esquinas son tablas: la primera fila tiene la primera letra del par, la primera columna tiene la segunda, y en el cruce va el algoritmo. Publica tu hoja como CSV con esa forma y cambia las cuatro direcciones de `URLS`, al inicio del script en `index.html`.

## Si quieres correrla en tu compu

No hay nada que instalar ni que compilar. Es un `index.html` con el CSS y el JavaScript adentro, más `manifest.json` y `sw.js`. Sólo necesitas servir la carpeta. Con Python, por ejemplo:

```bash
git clone https://github.com/kurcitoprogramador/3style-trainer.git
cd 3style-trainer
python -m http.server 8000
```

Y abres `http://localhost:8000`. Igual necesitas internet, porque los algoritmos se bajan de la hoja.

No tiene tests automáticos ni dependencias que instalar.

## Lo que todavía le falta

Prefiero decírtelo yo antes de que lo descubras:

- **La palabra asociada sale vacía.** La pantalla de práctica tiene un espacio para la palabra de cada par, pero hoy muestra una raya. La pestaña de palabras usa encabezados como "UBL (C)" y la app busca por la letra sola, así que no encuentra nada.
- **Sin internet no abre.** El *service worker* (el archivo que debería guardar la app para usarla offline) pide dos íconos que no están en el repo, y por eso no llega a instalarse.
- **La paridad se descarga pero no se ve.** Esa pestaña se baja y se guarda con las demás, pero ninguna pantalla la muestra todavía.
- **En pantalla grande se estira.** Funciona, pero se nota que la pensé para el celular.
- **Las letras son las mías.** Los sets, los algoritmos y las letras del memo siguen mi esquema. Si usas otro, te toca cambiar la hoja y las listas del código.

## La imagen del banner

Es una [rueda de memoria de Giordano Bruno](https://commons.wikimedia.org/wiki/File:Opera_Latine_Conscripta,_Volume_2_-_p123.png), diseño de 1582, sacada de la reedición de *De umbris idearum* en *Opera Latine Conscripta*, vol. II, parte 1 (Nápoles, 1886). Está en dominio público. La saqué de Wikimedia Commons, la recorté y le cambié el color. Bruno combinaba letras en ruedas para convertirlas en imágenes y acordarse de ellas, que es lo mismo que hago yo con los pares de letras.
