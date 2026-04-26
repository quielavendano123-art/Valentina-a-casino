# Valentina-a-casino
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Valentina’s Casino 🎰</title>

<style>
body {
    font-family: Arial;
    text-align: center;
    background: radial-gradient(circle, #0f172a, #020617);
    color: white;
    padding: 30px;
}

h1 {
    color: gold;
    font-size: 40px;
}

button {
    padding: 15px 25px;
    margin: 10px;
    font-size: 16px;
    border: none;
    border-radius: 10px;
    cursor: pointer;
    background: gold;
    color: black;
    transition: 0.3s;
}

button:hover {
    background: orange;
    transform: scale(1.1);
}

.resultado {
    font-size: 28px;
    margin-top: 20px;
    min-height: 40px;
}

.ranking {
    margin-top: 20px;
    font-size: 18px;
    color: lightgreen;
}

.animar {
    animation: blink 0.5s alternate 6;
}

@keyframes blink {
    from {opacity: 1;}
    to {opacity: 0.2;}
}
</style>
</head>

<body>

<h1>🎰 Valentina’s Casino 🎰</h1>
<p>Probá tu suerte... si te animás 😏</p>

<button onclick="moneda()">Moneda 🪙</button>
<button onclick="dado()">Dado 🎲</button>
<button onclick="numero()">Número 🔢</button>

<div class="resultado" id="resultado"></div>
<div class="ranking" id="ranking">Puntos de suerte: 0</div>

<audio id="sonido" src="https://www.soundjay.com/buttons/sounds/button-16.mp3"></audio>

<script>
let puntos = 0;

function playSound(){
    document.getElementById("sonido").play();
}

function animar(){
    let res = document.getElementById("resultado");
    res.classList.add("animar");
    setTimeout(()=> res.classList.remove("animar"), 1000);
}

function actualizar(){
    document.getElementById("ranking").innerText = "Puntos de suerte: " + puntos;
}

function moneda() {
    playSound();
    animar();
    let win = Math.random() < 0.5;
    document.getElementById("resultado").innerText = win ? "Cara 😎 +10" : "Cruz 😢 -5";
    puntos += win ? 10 : -5;
    actualizar();
}

function dado() {
    playSound();
    animar();
    let num = Math.floor(Math.random() * 6) + 1;
    document.getElementById("resultado").innerText = "Salió: " + num;
    puntos += num;
    actualizar();
}

function numero() {
    playSound();
    animar();
    let num = Math.floor(Math.random() * 100) + 1;
    document.getElementById("resultado").innerText = "Número: " + num;
    puntos += num > 50 ? 20 : -10;
    actualizar();
}
</script>

</body>
</html>
