# trivia-countries-2.0
El parcial de trivias de países de Desarrollo Web y Mobile en React Native mejorado 

# Tercera prueba 2026sem2 — Country Quiz

Tercera prueba del curso de Desarrollo Web y Mobile.

## Inicialización

Crear un _fork_ privado de este repositorio. Clonar el _fork_, ejecutar `npm i` en la raíz y completar el ejercicio en la carpeta `mobile`. La versión de desarrollo de la app se levanta haciendo `npm start` en la raíz, lo cual levanta tanto el _frontend_ con Expo como el _backend_ de prueba. Entregar mediante un _pull request_ al repo _forkeado_, dentro de los plazos establecidos.

Durante la prueba se podrá usar todo material presente en la computadora, pero no se podrá conectar a Internet, ni usar asistentes de IA.

```bash
npm install
npm start
```

La app se puede probar de cualquiera de estas formas:

- **Web**: apretar `w` en la terminal de Expo, o abrir <http://localhost:8081>.
- **Celular**: escanear el código QR con la app Expo Go (Android) o con la cámara
  (iOS). El celular tiene que estar en la misma red que la computadora.
- **Emulador**: apretar `a` (Android) o `i` (iOS), si hay uno instalado.

La API ya está implementada y no requiere conexión a Internet: se sirve desde el mismo servidor de desarrollo de Expo, con los datos de los 250 países en `mobile/data/db/data.json`.

## Ejercicio

Implementar el juego **Country Quiz** de países. En cada ronda se muestra un país y
cuatro opciones, y hay que elegir la correcta. Según lo que sortee la API, la pregunta
es por la **región** del país o por uno de sus **idiomas**. Cada acierto suma un punto
y sortea un país nuevo. El primer error termina la partida.

Toda la lógica del juego (el sorteo del país, del tipo de pregunta y de las opciones,
la corrección y el puntaje) ya está en la API: la aplicación crea la partida, manda las
respuestas y muestra lo que la API devuelve.

La plantilla ya trae la navegación con Expo Router y las tres pantallas a completar:
`mobile/app/index.jsx`, `mobile/app/games/[id].jsx` y `mobile/app/players/[player].jsx`.

### Qué se pide y qué suma

Al crear la partida se elige con `multipleChoice` cuántas opciones puede pedir cada
ronda, y de ahí sale qué se está resolviendo:

- Sin mandar `multipleChoice`, o con **`multipleChoice: false`**, **todas** las rondas
  piden una sola opción entre cuatro. **Eso es el ejercicio**: las tres pantallas, con
  sus casos a contemplar y esta forma de jugar, son el **100% de la calificación**.
- Con **`multipleChoice: true`**, las rondas de idioma piden **una, dos o tres**
  opciones y hay que acertarlas todas. Es un **extra opcional**: no hace falta para llegar 
  al 100%, pero **suma**, y sirve para compensar errores en el resto del ejercicio.

Conviene en ese orden: primero las tres pantallas andando con una sola opción, y
recién después, si sobra tiempo, la selección múltiple. Donde dice _opcional_ más
abajo es siempre por esto.

No es una elección del jugador: la aplicación manda siempre el mismo valor, el que
corresponda a lo que se haya implementado.

### 1. Inicio — `/`

- Un campo para el nombre del jugador y un botón **Jugar**, deshabilitado mientras el
  nombre esté vacío o tenga solamente espacios. Al jugar se crea la partida con
  `POST /api/games` y se navega a `/games/:id`. Si se hizo la selección múltiple, la
  partida se crea con `multipleChoice: true`.
- Un **ranking** con las mejores partidas, de `GET /api/ranking`: posición, jugador y
  puntaje. Cada jugador enlaza a su historial, en `/players/:player`.
- El ranking tiene que estar actualizado cada vez que se vuelve al inicio: una partida
  que terminó recién aparece ahí sin necesidad de recargar la aplicación.

### 2. Partida — `/games/:id`

- Al entrar se pide la partida con `GET /api/games/:id`. Como el estado vive en la API,
  **al recargar la app (o la página, en web) se sigue en la misma ronda**, con el mismo
  país y las mismas opciones en el mismo orden.
- Mostrar el jugador, el puntaje y el país de la ronda, con su bandera y su nombre.
- La pregunta de la ronda depende del `kind`, por ejemplo _¿En qué región está
  Bélgica?_ o _¿Cuál de estos idiomas se habla en Bélgica?_
- Las cuatro opciones de `options`, con su `label`, en el orden en que vienen. Las de
  idioma además traen el nombre nativo en `nativeLabel`.
- Se puede **seleccionar y deseleccionar** una opción, y un botón **Responder**,
  deshabilitado hasta que haya una elegida, manda `POST /api/games/:id/guess` con su
  `id`. Mientras se espera la respuesta no se puede volver a responder ni cambiar la
  selección.
- Con la respuesta se muestra si se acertó o no, marcando la que eligió y, si erró,
  cuál era la correcta. También se muestra el país ya revelado, con su región y todos
  sus idiomas.
  - Si acertó, un botón **Siguiente** pasa a la próxima ronda, con la partida que
    devolvió la API.
  - Si no, la partida terminó: mostrar el puntaje final, un botón **Jugar de nuevo**
    que crea una partida nueva con el mismo jugador y un botón para volver al inicio.
- Si se entra a una partida que ya terminó, se muestra directamente su resultado, con
  el último país y sus opciones marcadas igual que arriba, y sin poder responder.

#### Selección múltiple _(opcional, suma)_

Con `multipleChoice: true` la ronda puede pedir más de una opción, y la pantalla
cambia en estos puntos:

- `pick` dice cuántas hay que elegir y las opciones pasan a ser `pick + 3`, o sea
  entre 4 y 6: cambian de ronda en ronda, así que no se puede hardcodear la cantidad.
- La pregunta tiene que dejar claro cuántas elegir, por ejemplo _¿Cuáles de estos
  idiomas se hablan en Bélgica? Elegí 2._

  Ojo con cómo se redacta: la ronda pide `pick` de las opciones que se muestran, que
  no son necesariamente todos los idiomas del país. Sudáfrica tiene 10 y una ronda de
  3 pide 3 de esos 10, así que _"¿cuáles son los 3 idiomas de Sudáfrica?"_ sería falso.
- Se pueden seleccionar hasta `pick` a la vez, con un indicador de cuántas faltan (por
  ejemplo _2 de 3_), y **Responder** se habilita recién con exactamente `pick`
  elegidas.
- Hay que acertarlas **todas**: con una que falte, la partida termina. Al revelar hay
  que distinguir **tres** situaciones y no dos: las que eligió y estaban bien, las que
  eligió y estaban mal, y las correctas que **no** eligió.

### 3. Historial del jugador — `/players/:player`

- Las partidas del jugador, de `GET /api/players/:player/games`: de la más nueva a la
  más vieja, con su fecha, su puntaje y su estado.
- Un resumen con la cantidad de partidas y el mejor puntaje.
- Las partidas terminadas enlazan a su resultado, en `/games/:id`.
- Una partida que quedó **en curso** se puede **continuar**, lo que lleva a
  `/games/:id` a seguir jugando esa misma ronda.
- No hay usuarios ni login: el jugador es el nombre con el que se creó cada partida.
  Va en la URL, así que hay que encodearlo (`Ayrton Senna` → `Ayrton%20Senna`).

### Casos a contemplar

- El resultado de una ronda se muestra con el `kind` **de esa ronda**, aunque la
  partida que devolvió la API ya traiga el de la siguiente.
- Las opciones de las rondas de idioma traen `nativeLabel` y las de región no.
- Un país puede hablar más de un idioma, pero entre las opciones hay una sola correcta.
  Al revelarlo, el país trae **todos** sus idiomas, no solamente los de las opciones:
  Sudáfrica tiene 10.
- Las regiones son las ocho del dataset: `Antarctic`, `Antarctic Ocean` y `Polar`
  tienen un solo país cada una, y también se sortean como opciones.
- Las opciones vienen mezcladas de la API y no hay que volver a mezclarlas: el orden
  tiene que ser siempre el mismo mientras dure la ronda.
- Una partida inexistente, por ejemplo `/games/9999`, y un jugador sin partidas, por
  ejemplo `/players/Nadie`.
- **Jugar de nuevo** cambia de partida sin recargar la aplicación: la pantalla tiene
  que mostrar la partida nueva y no quedarse con el resultado de la anterior.
- Los estados de carga y de error de cada pedido a la API.
- `npm run lint` debe correr sin advertencias.

Y si se hizo la selección múltiple, que es opcional:

- El resultado se muestra también con el `pick` de esa ronda, no con el de la
  siguiente.
- La cantidad de opciones cambia de ronda en ronda: son `pick + 3`, o sea entre 4 y 6.
- Una ronda puede pedir menos idiomas de los que habla el país: Sudáfrica tiene 10 y
  una ronda de 3 pide 3 de esos 10.

## API

Todos los códigos de país son **alpha-3** en mayúsculas (`URY`, `ARG`, `BRA`). Los
códigos de idioma son los del dataset, en minúsculas (`es`, `en`, `pap`).

| Método   | Ruta                          | Descripción |
| -------- | ----------------------------- | ----------- |
| `POST`   | `/api/games`                  | Crea una partida. Recibe `{ "player": "Bruno" }`, y opcionalmente `"multipleChoice": true` para que las rondas de idioma puedan pedir más de una opción. Responde la partida nueva, con la primera ronda sorteada, o `400` si falta el nombre, está vacío, o `multipleChoice` no es `true` ni `false`. |
| `GET`    | `/api/games/:id`              | La partida. Responde `404` si no existe. |
| `POST`   | `/api/games/:id/guess`        | Responde la ronda actual. Recibe `{ "options": ["nl", "fr"] }`, con exactamente `pick` `id` distintos de las opciones de la ronda. Responde `409` si la partida ya terminó y `400` si no son `pick` opciones distintas de esa ronda. |
| `GET`    | `/api/ranking`                | Las 10 mejores partidas terminadas, como `[{ "id": 1, "player": "Ayrton Senna", "score": 7, "finishedAt": "…" }]`, ordenadas por puntaje de mayor a menor. |
| `GET`    | `/api/players/:player/games`  | Las partidas de un jugador, terminadas y en curso, de la más nueva a la más vieja. El nombre se compara sin distinguir mayúsculas ni espacios al principio o al final. Un jugador que nunca jugó devuelve una lista vacía, no un `404`. |
| `DELETE` | `/api/games/:id`              | _(No se usa en el ejercicio)_ Borra una partida. |

Una partida en curso tiene esta forma, acá una creada con `multipleChoice`
(`GET /api/games/8`):

```json
{
  "id": 8,
  "player": "Bruno",
  "status": "playing",
  "score": 2,
  "multipleChoice": true,
  "kind": "language",
  "pick": 2,
  "country": { "code": "BEL", "name": "Belgium", "flag": "🇧🇪", "flagUrl": "/static/flags/BEL.png" },
  "options": [
    { "id": "sv", "label": "Swedish", "nativeLabel": "svenska" },
    { "id": "nl", "label": "Dutch", "nativeLabel": "Nederlands" },
    { "id": "pl", "label": "Polish", "nativeLabel": "język polski" },
    { "id": "fr", "label": "French", "nativeLabel": "français" },
    { "id": "tr", "label": "Turkish", "nativeLabel": "Türkçe" }
  ],
  "picked": null,
  "answer": null,
  "createdAt": "2026-10-24T11:30:46.726Z",
  "finishedAt": null
}
```

- `status` es `playing` mientras se juega y `lost` cuando se erra. Si se acertaran los
  250 países, la partida terminaría con `won`.
- `kind` es el tipo de pregunta de la ronda actual: `region` (la región del país) o
  `language` (sus idiomas).
- `pick` es cuántas opciones hay que elegir, y hay `pick + 3` opciones con exactamente
  `pick` correctas. Es siempre `1` en las rondas de región y en las partidas sin
  `multipleChoice`; en las de idioma de una partida con `multipleChoice` puede ser
  `1`, `2` o `3`.
- `multipleChoice` es con lo que se creó la partida, y no cambia mientras dure. Si no
  se pidió, vale `false` y todas las rondas son de una sola opción.
- Las opciones de una ronda de región son el nombre de la región, sin `nativeLabel`:
  `{ "id": "Americas", "label": "Americas" }`.
- Mientras la partida está en curso, `country` **no trae la región ni los idiomas**, y
  `answer` y `picked` son `null`: la respuesta recién se conoce al contestar, así que no
  se puede ver en las herramientas de red.
- Cuando la partida terminó, `country` viene con su región y sus idiomas, `answer` son
  las opciones correctas de la ronda en la que se erró, `picked` son los `id` que había
  elegido el jugador, y `kind` y `pick` son los de esa ronda.
- La bandera viene como emoji (`flag`) y como imagen PNG (`flagUrl`). Los emojis de
  banderas no se ven en todas las plataformas (por ejemplo en Windows), así que se
  recomienda usar la imagen.

`POST /api/games/8/guess` con `{ "options": ["nl", "fr"] }` responde:

```json
{
  "options": ["nl", "fr"],
  "kind": "language",
  "pick": 2,
  "correct": true,
  "answer": [
    { "id": "fr", "label": "French", "nativeLabel": "français" },
    { "id": "nl", "label": "Dutch", "nativeLabel": "Nederlands" }
  ],
  "country": {
    "code": "BEL", "name": "Belgium", "flag": "🇧🇪", "flagUrl": "/static/flags/BEL.png",
    "region": "Europe",
    "languages": [
      { "code": "nl", "name": "Dutch", "nativeName": "Nederlands" },
      { "code": "fr", "name": "French", "nativeName": "français" },
      { "code": "de", "name": "German", "nativeName": "Deutsch" }
    ]
  },
  "game": {
    "id": 8,
    "player": "Bruno",
    "status": "playing",
    "score": 3,
    "multipleChoice": true,
    "kind": "region",
    "pick": 1,
    "country": { "code": "PRY", "name": "Paraguay", "flag": "🇵🇾", "flagUrl": "/static/flags/PRY.png" },
    "options": [
      { "id": "Africa", "label": "Africa" },
      { "id": "Americas", "label": "Americas" },
      { "id": "Polar", "label": "Polar" },
      { "id": "Asia", "label": "Asia" }
    ],
    "picked": null,
    "answer": null,
    "createdAt": "2026-10-24T11:30:46.726Z",
    "finishedAt": null
  }
}
```

- `kind` y `pick` son los de la ronda que **se acaba de responder**, `answer` son sus
  opciones correctas y `country` es el país de esa ronda, ya revelado con su región y
  todos sus idiomas. `answer` no viene en el mismo orden que `options`.
- `correct` es `true` solamente si se eligieron **exactamente** las correctas. Con
  `pick: 3`, acertar dos de tres es una respuesta incorrecta y la partida termina.
- `game` es la partida ya actualizada: si se acertó, hay una ronda nueva, con otro país,
  otras opciones y un `game.kind` y un `game.pick` que pueden ser distintos. Si se erró,
  `game` es la partida terminada, con su resultado.

`GET /api/players/Ayrton%20Senna/games` responde:

```json
[
  {
    "id": 1,
    "player": "Ayrton Senna",
    "status": "lost",
    "score": 7,
    "createdAt": "2026-10-20T13:02:11.000Z",
    "finishedAt": "2026-10-20T13:04:40.000Z"
  }
]
```

- Las partidas en curso también aparecen, con `status: "playing"` y
  `finishedAt: null`: son las que se pueden continuar desde el historial.
- El nombre del jugador viene en cada partida, así que de ahí sale el título de la
  pantalla, con mayúsculas y minúsculas como las escribió quien jugó.

La API está implementada en `mobile/app/api` y `mobile/data/games.js`, y los datos en
`mobile/data/db/data.json`, validados por `mobile/data/db/schema.json`. **No es
necesario modificar ninguno de esos archivos**, pero se pueden leer para entender las
respuestas. Todos los países del dataset tienen región y al menos un idioma, así que
los 250 participan del juego.

El _seed_ trae cinco partidas terminadas, para que el ranking no arranque vacío, y dos
en curso, una por modo, para poder probar sin depender del sorteo: `/games/6` tiene
`multipleChoice` y una ronda de **tres** idiomas, y `/games/7` no lo tiene, con una
ronda de una sola opción. Si se las termina jugando, se pueden volver a dejar como
estaban con `git restore mobile/data/db/data.json`.

## Útiles

La interacción con la API puede realizarse mediante la función `fetchJSON`, disponible
en `mobile/common/fetch.js`. Cuando la respuesta no es exitosa lanza un `Error` con la
propiedad `status` (por ejemplo `404`).

En el celular la app no corre en el mismo servidor que la API, así que las rutas
relativas no alcanzan para las imágenes. La función `expoDevServerUri` de
`mobile/common/utils.js` arma la URL completa, por ejemplo
`<Image source={{ uri: expoDevServerUri(country.flagUrl) }} />`. `fetchJSON` ya la usa
internamente.

El módulo `mobile/common/styles.js` tiene estilos que se pueden usar o modificar a
gusto, y `mobile/components/Button.jsx` es un botón simple.

Para probar la API por separado mientras corre `npm start` hay dos colecciones con
todos los _endpoints_ y sus casos de error, con lo mismo adentro: la carpeta `bruno`
para [Bruno](https://www.usebruno.com/) y la carpeta `postman` para
[Postman](https://www.postman.com/), que trae el `baseUrl` ya configurado y además un
_environment_ `Local` por si se prefiere usarlo. Las dos corren enteras y son
idempotentes: la última request borra la partida que creó la primera.

## Diseño

El diseño es libre, siempre que se cumpla la consigna. Como guía se incluye un boceto
de las cinco pantallas en `specs/mock-country-quiz.png`, que se abre sin necesidad de
conexión, y el mismo boceto editable en `specs/mock-country-quiz.excalidraw`, para
[Excalidraw](https://excalidraw.com/).
