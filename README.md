<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<title>🌈 Rainbow Water Simulation</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  body {
    margin: 0;
    overflow: hidden;
    background: #000;
  }
  canvas {
    display: block;
    filter: brightness(1.4) blur(3px);
  }
</style>
</head>

<body>
<canvas id="canvas"></canvas>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let w, h;
function resize() {
  w = canvas.width = window.innerWidth;
  h = canvas.height = window.innerHeight;
}
window.addEventListener("resize", resize);
resize();

// Grid resolution
const COLS = 190;
const ROWS = 110;

let current = [];
let previous = [];

function init() {
  for (let y = 0; y < ROWS; y++) {
    current[y] = [];
    previous[y] = [];
    for (let x = 0; x < COLS; x++) {
      current[y][x] = 0;
      previous[y][x] = 0;
    }
  }
}
init();

let damping = 0.985;
let colorShift = 0;

// موج با موس
canvas.addEventListener("mousemove", (e) => {
  let x = Math.floor((e.clientX / w) * COLS);
  let y = Math.floor((e.clientY / h) * ROWS);

  if (x > 1 && x < COLS - 1 && y > 1 && y < ROWS - 1) {
    current[y][x] = 200;
  }
});

// بروزرسانی موج‌ها
function update() {
  for (let y = 1; y < ROWS - 1; y++) {
    for (let x = 1; x < COLS - 1; x++) {
      current[y][x] =
        ((previous[y - 1][x] +
          previous[y + 1][x] +
          previous[y][x - 1] +
          previous[y][x + 1]) /
          2 -
          current[y][x]) *
        damping;
    }
  }
  let temp = previous;
  previous = current;
  current = temp;

  colorShift += 0.8; // تغییر رنگ خودکار
}

// رسم موج‌ها
function draw() {
  let cw = w / COLS;
  let ch = h / ROWS;

  ctx.clearRect(0, 0, w, h);

  for (let y = 1; y < ROWS - 1; y++) {
    for (let x = 1; x < COLS - 1; x++) {
      let v = current[y][x];

      // رنگین‌کمانی با موج
      let hue = (x * 2 + y * 2 + colorShift + v * 0.8) % 360;
      let light = 50 + v * 0.2;

      ctx.fillStyle = `hsl(${hue}, 100%, ${light}%)`;
      ctx.fillRect(x * cw, y * ch, cw + 1, ch + 1);
    }
  }
}

// حلقه اصلی
function animate() {
  update();
  draw();
  requestAnimationFrame(animate);
}

animate();
</script>
</body>
</html>
