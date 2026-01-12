<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Arham Games</title>
<style>
body{margin:0;font-family:sans-serif;background:#0d1117;color:white}
header{background:#161b22;padding:15px;text-align:center;font-size:24px}
nav{display:flex;justify-content:center;gap:20px;background:#010409;padding:10px}
nav a{color:#00f2ff;text-decoration:none;font-weight:bold}
nav a:hover{color:white}
section{padding:40px;text-align:center}
.card{background:#161b22;padding:20px;border-radius:15px;max-width:300px;margin:auto}
button{padding:10px 20px;border:0;border-radius:10px;background:#00f2ff;font-size:16px;cursor:pointer}
button:hover{transform:scale(1.05)}
footer{background:#010409;text-align:center;padding:10px}
input,textarea{width:90%;padding:10px;margin:5px;border-radius:8px;border:0}
</style>
</head>

<body>

<header>🎮 Arham Games</header>

<nav>
<a href="#home">Home</a>
<a href="#games">Games</a>
<a href="#contact">Contact</a>
</nav>

<section id="home">
<h1>Welcome!</h1>
<p>I create awesome mobile & web games.</p>
</section>

<section id="games">
<h2>My Games</h2>
<div class="card">
<h3>Block Blast</h3>
<p>A fun puzzle game</p>
<button onclick="alert('Game Coming Soon!')">Play</button>
</div>
</section>

<section id="contact">
<h2>Contact Me</h2>
<input placeholder="Your Name"><br>
<input placeholder="Your Email"><br>
<textarea placeholder="Your Message"></textarea><br>
<button onclick="send()">Send</button>
<p id="msg"></p>
</section>

<footer>© 2026 Arham Games</footer>

<script>
function send(){
 document.getElementById("msg").innerText="Message Sent Successfully!";
}
</script>

</body>
</html>
