## How to handle events in [Game](https://jsglreference.pl/classes/Game.html)
```js
// `game` is a JSGL Game instance
// game.on(CHANNEL_NAME, FUNCTION)
```
`CHANNEL_NAME` is a string of game channel name  
`FUNCTION` is a callback function, called at event fire.  
**EXAMPLE**
```js
game.on('keyUp', (event) => {
    if(event.input.isKeyUp('s')){
        game.timeScale -= 0.1;
    }
    if(event.input.isKeyUp('w')){
        game.timeScale += 0.1;
    }
    game.timeScale = JSGL.Clamp(game.timeScale, 0, 1);
});
```
## GameEvents List
| Game Channel | Class | Description |
| --- | --- | --- |
| none | [GameEvent](https://jsglreference.pl/types/GameEvent.html) | Dedicated to hadling event |
| `start` | [GameStartEvent](https://jsglreference.pl/types/GameStartEvent.html) | Called when game starts |
| `loadAllResources` | [GameEvent](https://jsglreference.pl/types/GameEvent.html) | Called when resources are fully loaded |
| used in gameobj. | [TickEvent](https://jsglreference.pl/types/TickEvent.html) | Called every frame |
| `draw` | [DrawEvent](https://jsglreference.pl/types/DrawEvent.html) | Called before drawing frame |
| `spawnedGameObject` | [GameObjectSpawnEvent](https://jsglreference.pl/types/GameObjectSpawnEvent.html) | Called at game object spawn |
| used in gameobj. | [GameObjectDestroyEvent](https://jsglreference.pl/types/GameObjectDestroyEvent.html) | Called at game object destroy |
| `keyDown` | KeyEvent | Holds information for input |
| `keyUp` | KeyEvent | Holds information for input |
| `mouseMove` | [GameMouseEvent](https://jsglreference.pl/types/GameMouseEvent.html) | Holds information for input |
| `mouseClick` | [GameMouseEvent](https://jsglreference.pl/types/GameMouseEvent.html) | Holds information for input |
| `mouseDown` | [GameMouseEvent](https://jsglreference.pl/types/GameMouseEvent.html) | Holds information for input |
| `mouseUp` | [GameMouseEvent](https://jsglreference.pl/types/GameMouseEvent.html) | Holds information for input |
| `mouseScroll` | [GameMouseEvent](https://jsglreference.pl/types/GameMouseEvent.html) | Holds information for input |
## Usage Events in [GameObject](https://jsglreference.pl/classes/GameObject.html)
[GameObject](https://jsglreference.pl/classes/GameObject.html) uses
* [GameObjectSpawnEvent](https://jsglreference.pl/types/GameObjectSpawnEvent.html)
* [GameObjectDestroyEvent](https://jsglreference.pl/types/GameObjectDestroyEvent.html)
* [TickEvent](https://jsglreference.pl/types/TickEvent.html)
### How to handle [GameObject](https://jsglreference.pl/classes/GameObject.html) events
To handle GameObject events you need to override any of this function.  
| Function Name | Params | Description |
| --- | --- | --- |
| `Start` | [GameObjectSpawnEvent](https://jsglreference.pl/types/GameObjectSpawnEvent.html) | Invoked at game object spawn. |
| `Destroy` | [GameObjectDestroyEvent](https://jsglreference.pl/types/GameObjectDestroyEvent.html) | Invoked at game object destroy. |
| `Update` | [TickEvent](https://jsglreference.pl/types/TickEvent.html) | Invoked at every frame. |
| `FixedUpdate` | [TickEvent](https://jsglreference.pl/types/TickEvent.html) | Invoked at last update in every frame. |