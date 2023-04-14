Need to have game instance.
```js
...
game.LoadGameAndStart().then((gameStartEvent) => {
    JSGL.log("Game sucessfully loaded!");
}).catch((error) => {
    JSGL.error("Encountered error @ game loading/after loading!", error);
}).finally(() => {
    JSGL.log("After success/error");
});
```