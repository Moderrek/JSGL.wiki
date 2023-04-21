# Creating own GameObject
First you need to choose what type of object you need.  
| GameObject Class | Purpose |
| --- | --- |
| [GameObject](https://jsglreference.pl/classes/GameObject.html) | Plain game object |
| [DrawableGameObject](https://jsglreference.pl/classes/DrawableGameObject.html) | Drawable game object |
| [ClickableGameObject](https://jsglreference.pl/classes/ClickableGameObject.html) | Clickable and drawable game object |
| [Shape](https://jsglreference.pl/classes/Shape.html) | Clickable, drawable shape on canvas |
| [Sprite](https://jsglreference.pl/classes/Sprite.html) | Clickable, drawable image on canvas |
# Creating class
```js
class myGameObject extends JSGL.GAME_OBJECT {}
```
## Example
```js
class MovingRect extends JSGL.Shape {
    Start(){
        this.transform.set(game.GetRandomPosition());
        this.properties.color = 'red';
        this.properties.border = true;
        this.properties.borderColor = 'black';
    }
    Update(event){
        this.transform.translate(this.transform.forward.multiply(event.deltaTime));
    }
    OnMouseClick = () => JSGL.log('mouse click');
    OnMouseDown = () => JSGL.log('mouse down');
    OnMouseUp = () => JSGL.log('mouse up');
    OnMouseHoverStart(){
        JSGL.log('mouse hover start');
        this.properties.color = 'blue';
    }
    OnMouseHoverEnd(){
        JSGL.log('mouse hover end');
        this.properties.color = 'red';
    }
}
```