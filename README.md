# Proposal-

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>I love you Shreya</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&display=swap" rel="stylesheet">
<style>
  html, body { height:100%; margin:0; overflow:hidden; }
  body {
    background: radial-gradient(ellipse at center, #3a0b2a 0%, #1a0514 55%, #0a0208 100%);
    font-family: "Courier New", monospace;
  }
  #stage { position:fixed; inset:0; display:flex; align-items:center; justify-content:center; }

  /* floating background hearts */
  .float {
    position:absolute; bottom:-40px; color:#ff4d7d; opacity:0;
    animation: rise linear infinite; pointer-events:none; user-select:none;
  }
  @keyframes rise {
    0% { transform:translateY(0) rotate(0deg); opacity:0; }
    10% { opacity:.5; }
    90% { opacity:.25; }
    100% { transform:translateY(-110vh) rotate(30deg); opacity:0; }
  }

  /* the heart made of text */
  #heart {
    margin:0; font-size:clamp(7px, 1.9vw, 15px); line-height:1.05;
    letter-spacing:.08em; white-space:pre; text-align:center;
    text-shadow:0 0 6px rgba(255,80,130,.8), 0 0 18px rgba(255,40,100,.45);
    transform-origin:center;
  }
  #heart.beat { animation: beat 1.1s ease-in-out infinite; }
  @keyframes beat {
    0%,100% { transform:scale(1); }
    15% { transform:scale(1.06); }
    30% { transform:scale(1); }
    45% { transform:scale(1.04); }
  }

  /* final message, centered on the screen */
  #msg {
    position:absolute; left:50%; top:50%; transform:translate(-50%,-50%);
    width:92vw; text-align:center; pointer-events:none;
    font-family:"Dancing Script", "Brush Script MT", cursive; font-weight:700;
    font-size:clamp(38px, 11vw, 110px); line-height:1.15;
    background:linear-gradient(90deg,#ff9ab8,#ffe3ec,#ff6f9c,#ffd1e0);
    background-size:250% 100%; -webkit-background-clip:text; background-clip:text;
    color:transparent; -webkit-text-fill-color:transparent;
    filter:drop-shadow(0 0 14px rgba(255,80,130,.8));
    animation: shine 4s linear infinite;
  }
  #msg .cursor { display:inline-block; width:3px; height:.9em; margin-left:4px;
    background:#ffb3c7; vertical-align:-.1em; animation: blink .7s steps(1) infinite;
    -webkit-text-fill-color:initial; }
  @keyframes shine { to { background-position:250% 0; } }
  @keyframes blink { 50% { opacity:0; } }

  #sub { position:absolute; left:50%; top:calc(50% + clamp(40px,9vw,90px)); transform:translateX(-50%);
    font-size:clamp(22px,5vw,38px); color:#ff6f9c; opacity:0; transition:opacity 1.2s;
    filter:drop-shadow(0 0 10px rgba(255,80,130,.9)); pointer-events:none; }
  #sub.show { opacity:1; animation: beat 1.1s ease-in-out infinite; }

  button {
    position:fixed; bottom:22px; left:50%; transform:translateX(-50%);
    background:rgba(255,255,255,.06); border:1px solid #ff8fb0; color:#ffc2d4;
    padding:9px 22px; font:inherit; cursor:pointer; border-radius:999px;
    backdrop-filter:blur(4px);
  }
  button:hover { background:rgba(255,120,160,.2); }
  button:focus-visible { outline:2px solid #ffc2d4; outline-offset:3px; }
  @media (prefers-reduced-motion: reduce) {
    .float, #heart.beat, #sub.show, #msg { animation:none; }
  }
</style>
</head>
<body>
<div id="stage">
  <pre id="heart" aria-hidden="true"></pre>
  <div id="msg" role="status"></div>
  <div id="sub">&#10084;</div>
</div>
<button id="replay">Replay</button>

<script>
const TEXT = "I LOVE YOU ";
const NAME_MSG = "I love you Shreya";
const ROWS = 26, COLS = 69;
const heartEl = document.getElementById("heart");
const msgEl = document.getElementById("msg");
const subEl = document.getElementById("sub");
let runId = 0;

const sleep = ms => new Promise(r => setTimeout(r, ms));

function shuffle(a) {
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

// background floating hearts
(function () {
  const stage = document.getElementById("stage");
  for (let i = 0; i < 22; i++) {
    const h = document.createElement("div");
    h.className = "float";
    h.textContent = "\u2665";
    h.style.left = Math.random() * 100 + "vw";
    h.style.fontSize = 12 + Math.random() * 26 + "px";
    h.style.animationDuration = 7 + Math.random() * 9 + "s";
    h.style.animationDelay = -Math.random() * 14 + "s";
    stage.appendChild(h);
  }
})();

// heart shape using the heart equation
function buildHeart() {
  const cells = [];
  for (let row = 0, y = 13; y > -13; y--, row++) {
    for (let col = 0, x = -34; x < 35; x++, col++) {
      const X = x * 0.038, Y = y * 0.1;
      const f = Math.pow(X*X + Y*Y - 1, 3) - X*X * Math.pow(Y, 3);
      if (f <= 0) cells.push([row, col]);
    }
  }
  return cells;
}

// colour changes from top (light pink) to bottom (deep red)
function colorFor(r, c) {
  const hue = 345 + (c / COLS) * 14;
  const light = 78 - (r / ROWS) * 30;
  return `hsl(${hue} 95% ${light}%)`;
}

function render(cells, visible) {
  const grid = Array.from({length: ROWS}, () => Array(COLS).fill(null));
  cells.forEach(([r, c], i) => {
    if (visible.has(r + "," + c)) grid[r][c] = [TEXT[i % TEXT.length], colorFor(r, c)];
  });
  heartEl.innerHTML = grid.map(row =>
    row.map((cell, c) => cell ? `<span style="color:${cell[1]}">${cell[0]}</span>` : " ").join("")
  ).join("\n");
}

async function run() {
  const my = ++runId;
  msgEl.innerHTML = "";
  subEl.classList.remove("show");
  heartEl.classList.remove("beat");
  const cells = buildHeart();
  const order = shuffle(cells.map(([r, c]) => r + "," + c));
  const step = Math.max(1, Math.floor(order.length / 60));
  const visible = new Set();
  render(cells, visible);

  // Phase 1: heart forms slowly
  for (let i = 0; i < order.length; i += step) {
    if (my !== runId) return;
    order.slice(i, i + step).forEach(k => visible.add(k));
    render(cells, visible);
    await sleep(40);
  }

  // Hold with a heartbeat
  heartEl.classList.add("beat");
  await sleep(2600);
  heartEl.classList.remove("beat");

  // Phase 2: heart is removed slowly
  const removeOrder = shuffle([...visible]);
  for (let i = 0; i < removeOrder.length; i += step) {
    if (my !== runId) return;
    removeOrder.slice(i, i + step).forEach(k => visible.delete(k));
    render(cells, visible);
    await sleep(40);
  }
  await sleep(500);

  // Phase 3: message typed in the center of the screen
  let typed = "";
  for (const ch of NAME_MSG) {
    if (my !== runId) return;
    typed += ch;
    msgEl.innerHTML = typed + '<span class="cursor"></span>';
    await sleep(140);
  }
  msgEl.textContent = typed;
  subEl.classList.add("show");
}

document.getElementById("replay").addEventListener("click", run);
run();
</script>
</body>
</html>
