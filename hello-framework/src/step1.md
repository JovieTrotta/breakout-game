# Step 1 -- create the canvas

<hr>

[Create the canvas and draw on it](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript/Create_the_Canvas_and_draw_on_it)

<br>

* [The Game's HTML](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript/Create_the_Canvas_and_draw_on_it#the_games_html) (without the JavaScript)
* [The Code](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript/Create_the_Canvas_and_draw_on_it#compare_your_code) (this is the JavaScript)

<hr>

## Exercise

* turn the square from red to green, 
* turn the circle from green to light-blue outline, 
* turn the rectangle from light-blue outline to red

<hr>

<style>
* {
    padding: 0;
    margin: 0;
}
canvas {
    background: #eee;
    display: block;
    margin: 0 auto;
}
</style>

<canvas id="myCanvas" width="480" height="320"></canvas>

```js
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");

ctx.beginPath();
ctx.rect(20, 40, 50, 50);
ctx.fillStyle = "green";
ctx.fill();
ctx.closePath();

ctx.beginPath();
ctx.arc(240, 160, 20, 0, Math.PI * 2, false);
ctx.strokeStyle = "rgb(0 0 255 / .5)";
ctx.stroke();
ctx.closePath();

ctx.beginPath();
ctx.rect(160, 10, 100, 40);
ctx.fillStyle = "#FF0000";
ctx.fill();
ctx.closePath();
```
