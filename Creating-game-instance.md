# Creating [Game](https://jsglreference.pl/classes/Game.html) instance
To create Game instance firstly you need to create [grid](https://jsglreference.pl/classes/Vector2.html), Page Settings, Canvas Scale.  
| Param | Description |
| --- | --- |
| `Vector2` Grid | Grid is visible scalable grid on canvas |
| `object` Page Settings | `{ backgroundColor: STRING }` |
| `float` Canvas Scale | Used for canvas scaling. Represents scale of parent element. |
# Constructing
## Constructor for default game
```js
JSGL.DefaultGame.Create(GAME_SETTINGS, PAGE_SETTINGS, CANVAS_SCALE);
```
## Completing parameters
```js
const GRID = new JSGL.Vector2(16, 9); // this is not aspect ratio!
const BACKGROUND_COLOR = 'black';
const CANVAS_SCALE = 1;

const GAME_SETTINGS = { grid: GRID };
const PAGE_SETTINGS = { backgroundColor: BACKGROUND_COLOR };

const game = JSGL.DefaultGame.Create(GAME_SETTINGS, PAGE_SETTINGS, CANVAS_SCALE);
```
## Example short version
```js
const game = JSGL.DefaultGame.Create({ grid: new JSGL.Vector2(10, 10)}, { backgroundColor: 'black' });
```