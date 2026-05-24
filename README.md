<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Alex Piola Fitness</title>

<style>

body{
    margin:0;
    font-family:Arial, Helvetica, sans-serif;
    background:#0f0f0f;
    color:white;
    text-align:center;
}

/* CABEÇALHO */

header{
    background:linear-gradient(90deg,#000000,#1a1a1a);
    padding:40px 20px;
}

/* LOGO */

.logo{
    width:250px;
    border-radius:20px;
    margin-bottom:20px;
    box-shadow:0 0 25px rgba(255,80,0,0.9);
    transition:0.4s;
}

.logo:hover{
    transform:scale(1.05);
}

/* TEXTO */

h1{
    font-size:50px;
    margin:10px 0;
    color:#ff5e00;
}

p{
    font-size:20px;
}

/* BOTÃO */

.btn{
    display:inline-block;
    margin-top:20px;
    padding:15px 30px;
    background:#ff3c00;
    color:white;
    text-decoration:none;
    border-radius:12px;
    font-weight:bold;
    transition:0.3s;
}

.btn:hover{
    background:#ff7300;
    transform:scale(1.05);
}

/* CONTAINER */

.container{
    padding:40px 20px;
}

/* CARDS */

.cards{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:20px;
    margin-top:30px;
}

.card{
    background:#1c1c1c;
    padding:25px;
    width:250px;
    border-radius:15px;
    box-shadow:0 0 10px rgba(255,255,255,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-8px);
    box-shadow:0 0 20px rgba(255,80,0,0.5);
}

.card h3{
    color:#ff5e00;
}

/* INSTAGRAM */

.instagram{
    margin-top:50px;
}

/* FOOTER */

footer{
    background:#111;
    padding:20px;
    margin-top:40px;
    color:#999;
}

</style>
</head>

<body>

<header>

<!-- IMAGEM DO CABEÇALHO -->
<img src="logo.jpeg" alt="Alex Piola Fitness" class="logo">

<h1>💪 Alex Piola Fitness</h1>

<p>
Treinos • Motivação • Evolução
</p>

<a class="btn"
href="https://www.instagram.com/alexpiolafitness"
target="_blank">

📲 Seguir no Instagram

</a>

</header>

<div class="container">

<h2>🔥 Sobre</h2>

<p>
Professor de Educação Física • Conteúdo Fitness Diário •
Foco em Resultado • Evolução Física e Mental
</p>

<!-- CARDS -->

<div class="cards">

<div class="card">
<h3>🏋️ Hipertrofia</h3>
<p>
Treinos para ganho de massa muscular e força.
</p>
</div>

<div class="card">
<h3>🔥 Motivação</h3>
<p>
Disciplina, foco e constância todos os dias.
</p>
</div>

<div class="card">
<h3>📈 Evolução</h3>
<p>
Transformação física e mental através do treino.
</p>
</div>

</div>

<!-- INSTAGRAM -->

<div class="instagram">

<h2>📸 Últimos Conteúdos</h2>

<blockquote class="instagram-media"
data-instgrm-permalink="https://www.instagram.com/alexpiolafitness/"
data-instgrm-version="14">
</blockquote>

</div>

</div>

<footer>

© 2026 Alex Piola Fitness

</footer>

<!-- SCRIPT INSTAGRAM -->

<script async src="//www.instagram.com/embed.js"></script>

</body>
</html>
