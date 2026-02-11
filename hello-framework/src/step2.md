# Step 2 -- move the ball

<hr>

[Move the Ball](https://developer.mozilla.org/en-US/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript/Move_the_ball)

* You need to draw repeatedly
  * use [`setInterval()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval) or 
  [`requestAnimationFrame()`](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)
  * tutorial uses the former -- will use the latter later
  * `requestAnimationFrame()` improves rendering (relatively modern)
* Create the `draw()` function
  * increment positions this every time you draw
  * clear the canvas before every draw
  * modularize (thinking ahead); create a separate `drawBall()` function

<hr>

## Exercise

* Change the speed and angle of the ball
* Center the button below the game
* Change the "Start Game" button to restart the game

<hr>

<style>
canvas {
    background: #eee;
}

button {
    display: block;
    margin-left: 200px;
}

</style>


<canvas id="myCanvas" width="480" height="320"></canvas>
<button id="runButton">start game</button>

```js
const canvas = document.getElementById("myCanvas");
const ctx = canvas.getContext("2d");
let x = canvas.width / 2;
let y = canvas.height - 30;
const dx = 5;
const dy = -5;
let intervalId;

function drawBall() {
  ctx.beginPath();
  ctx.arc(x, y, 10, 0, Math.PI * 2);
  ctx.fillStyle = "#0095DD";
  ctx.fill();
  ctx.closePath();
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawBall();
  x += 5 + dx;
  y += 1 + dy;
}

function startGame() {
  clearInterval(intervalId);
  intervalId = setInterval(draw, 10);
}

document.getElementById("runButton").addEventListener("click", function () {
  startGame();
}

})
```
