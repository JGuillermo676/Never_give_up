
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">

<title>🌻 Un jardín para Danna</title>

<style>
* {
box-sizing: border-box;
}

body {
margin: 0;
font-family: 'Arial', sans-serif;
background: linear-gradient(135deg, #fff4bd, #f8d66d, #e9aa35);
color: #654214;
text-align: center;
overflow: hidden;
min-height: 100vh;
display: flex;
justify-content: center;
align-items: center;
flex-direction: column;
}

/* DECORACIÓN */
body::before {
content: "🌻";
position: fixed;
top: 15px;
left: 15px;
font-size: 45px;
opacity: 0.6;
}

body::after {
content: "🌻";
position: fixed;
bottom: 15px;
right: 15px;
font-size: 45px;
opacity: 0.6;
}

/* PANTALLAS */
.pantalla {
display: none;
padding: 20px;
width: 100%;
max-width: 500px;
position: relative;
z-index: 2;
}

.activa {
display: block;
}

/* TEXTOS */
h1 {
font-size: 28px;
color: #81520e;
}

h2 {
color: #a56a13;
}

p {
font-size: 18px;
line-height: 1.5;
}

/* BOTONES */
button {
padding: 16px 22px;
font-size: 18px;
border: 2px solid #d69a22;
border-radius: 30px;
cursor: pointer;
margin: 10px;
width: 80%;
max-width: 280px;
background: #f5c542;
color: #68420d;
font-weight: bold;
box-shadow: 0 4px 8px #9b691e40;
transition: 0.2s;
}

button:hover {
background: #ffdc65;
transform: scale(1.04);
}

/* TARJETAS */
.card {
background: #fffdf3;
color: #654214;
padding: 20px;
border-radius: 20px;
margin: 20px auto;
border: 2px solid #e8bd54;
box-shadow: 0 5px 15px #8d5b2430;
}

/* PANTALLA FINAL */
#p5 h1 {
font-size: 30px;
}

/* GIRASOLES FLOTANTES */
.girasol {
position: fixed;
top: -60px;
font-size: 30px;
animation: caer 5s linear forwards;
pointer-events: none;
z-index: 10;
}

@keyframes caer {
0% {
transform: translateY(-50px) rotate(0deg);
opacity: 1;
}
100% {
transform: translateY(110vh) rotate(360deg);
opacity: 0;
}
}

/* MENSAJES */
#mensajeVisita {
font-size: 17px;
font-weight: bold;
margin-top: 20px;
padding: 0 20px;
white-space: pre-line;
color: #805313;
}

#contadorGlobal {
margin-top: 10px;
font-size: 15px;
color: #79551e;
}

/* ADORNO CENTRAL */
.flor {
font-size: 65px;
margin: 5px;
animation: girar 8s linear infinite;
display: inline-block;
}

@keyframes girar {
from { transform: rotate(0deg); }
to { transform: rotate(360deg); }
}

</style>
</head>

<body>

<p id="mensajeVisita"></p>
<h4 id="contadorGlobal">🌻 Cargando visitas...</h4>

<!-- P1 -->
<div id="p1" class="pantalla activa">

<div class="flor">🌻</div>

<h1>🌻 MENSAJE IMPORTANTE 🌻</h1>

<p>
Se ha detectado que alguien muy especial
necesita recibir una dosis extra de amor...
</p>

<p>¿Preparada para descubrirlo? 💛</p>

<button onclick="cambiar('p2')">
Descubrir el mensaje 🌼
</button>

</div>

<!-- P2 -->
<div id="p2" class="pantalla">

<div class="flor">🌻</div>

<h1>Diagnóstico del jardín</h1>

<div class="card">
<p><b>Jardinero:</b> Guillermo 🙋‍♂️</p>
<p><b>Flor más bonita:</b> Danna 🌻</p>
<p><b>Problema:</b> El jardinero hizo enfadar a su flor favorita 🥺</p>
<p><b>Nivel:</b> Necesitamos mucho cariño 💛</p>
</div>

<button onclick="cambiar('p3')">
Ver tratamiento 🌼
</button>

</div>

<!-- P3 -->
<div id="p3" class="pantalla">

<div class="flor">🌻</div>

<h1>🌼 Tratamiento especial</h1>

<div class="card">
<p>💋 Besos infinitos</p>
<p>🤗 Abrazos ilimitados</p>
<p>💛 Mimos de calidad premium</p>
<p>🌻 Un campo entero de girasoles</p>
<p>🥺 Perdón de corazón</p>
</div>

<button onclick="cambiar('p4')">
Continuar 💛
</button>

</div>

<!-- P4 -->
<div id="p4" class="pantalla">

<div class="flor">🌻</div>

<h1>¿Perdonar al jardinero tonto? 🥺</h1>

<p>
Prometo cuidar nuestro jardín
y hacer florecer nuestro amor cada día. 💛
</p>

<button onclick="final()">
Sí, te perdono 💛
</button>

<button id="noBtn">
No 😈
</button>

</div>

<!-- P5 -->
<div id="p5" class="pantalla">

<div class="flor">🌻</div>

<h1>🌻 JARDÍN RESTAURADO 🌻</h1>

<h2>¡El amor vuelve a florecer!</h2>

<div class="card">
<p>
Mi Danna bonita 💛
</p>

<p>
Quiero que sepas que, así como los girasoles
buscan siempre la luz del sol,
yo quiero seguir buscando tu felicidad.
</p>

<p>
Perdón por mis errores.
Quiero cuidar de ti, hacerte sonreír
y llenar nuestros días de momentos bonitos.
</p>

<p>
Te quiero y te amo muchísimo,
mi niña preciosa. 🥺🌻
</p>

<p><b>Con muchísimo amor, Guillermo. 💛</b></p>
</div>

</div>

<script>

/* CAMBIAR PANTALLAS */
function cambiar(id) {

document.querySelectorAll('.pantalla')
.forEach(p => p.classList.remove('activa'));

document.getElementById(id)
.classList.add('activa');

}

/* BOTÓN NO */
const noBtn = document.getElementById("noBtn");

function moverBoton() {

let x = Math.random() * 200 - 100;
let y = Math.random() * 200 - 100;

noBtn.style.transform = `translate(${x}px, ${y}px)`;

}

noBtn.addEventListener("mouseover", moverBoton);

noBtn.addEventListener("touchstart", function(e) {
e.preventDefault();
moverBoton();
});

noBtn.addEventListener("click", function(e) {
e.preventDefault();
moverBoton();
});

/* LLUVIA DE GIRASOLES */
function lluviaGirasoles(cantidad) {

for(let i = 0; i < cantidad; i++) {

let flor = document.createElement("div");

flor.className = "girasol";
flor.innerHTML = "🌻";

flor.style.left = Math.random() * 100 + "vw";

flor.style.animationDuration =
(Math.random() * 4 + 3) + "s";

flor.style.fontSize =
(Math.random() * 20 + 20) + "px";

document.body.appendChild(flor);

setTimeout(() => flor.remove(), 7500);

}

}

/* FINAL */
function final() {

cambiar('p5');

lluviaGirasoles(70);

}

/* VISITAS LOCALES */
let visitas = Number(localStorage.getItem("visitas")) || 0;

visitas++;

localStorage.setItem("visitas", visitas);

/* MENSAJES CADA 5 VISITAS */
const mensajes = [

"5 visitas... parece que alguien ama los girasoles 🌻",

"10 visitas... este jardín ya tiene dueña 💛",

"15 visitas... cada visita hace florecer una flor 🌼",

"20 visitas... Guillermo sigue siendo tu jardinero favorito 😌",

"25 visitas... demasiada belleza para un solo jardín 🌻",

"30 visitas... Danna, eres la flor más bonita 💛",

"35 visitas... el botón NO sigue sin funcionar 😈",

"40 visitas... el jardín detecta mucho amor 🥺",

"45 visitas... cada girasol tiene algo de ti 🌻",

"50 visitas... nuestro jardín sigue creciendo 🌼",

"55 visitas... el jardinero sigue enamorado 💛",

"60 visitas... amor en plena floración 🌻",

"65 visitas... ya tienes tu propio jardín virtual 🏡",

"70 visitas... Danna, este jardín es solo tuyo 🥰",

"75 visitas... imposible marchitar este cariño 💛",

"80 visitas... cada día florece algo bonito 🌻",

"85 visitas... eres mi rayito de sol ☀️",

"90 visitas... el jardín está lleno de amor 🌼",

"95 visitas... estamos cerca de algo especial 👀",

`💯 100 VISITAS 💯

🌻 JARDÍN COMPLETAMENTE FLORECIDO 🌻

Gracias por volver tantas veces...

Guillermo te quiere muchísimo, Danna. 💛`

];

/* MOSTRAR MENSAJE */
let indice = Math.floor(visitas / 5) - 1;

if(indice < 0) {

document.getElementById("mensajeVisita")
.innerText = "Primera visita... una flor acaba de florecer 🌻";

} else if(indice >= mensajes.length) {

document.getElementById("mensajeVisita")
.innerText = mensajes[mensajes.length - 1];

} else {

document.getElementById("mensajeVisita")
.innerText = mensajes[indice];

}

/* CONTADOR GLOBAL */
fetch("https://api.countapi.xyz/hit/sistema-perdon-danna/visitas")

.then(res => res.json())

.then(data => {

document.getElementById("contadorGlobal")
.innerText = "🌻 Visitas a nuestro jardín: " + data.value;

})

.catch(() => {

document.getElementById("contadorGlobal")
.innerText = "🌻 Nuestro jardín sigue floreciendo";

});

</script>

</body>
</html>
