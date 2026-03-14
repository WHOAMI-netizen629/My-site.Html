<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:#0f0f0f;
    color:white;
}

header{
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:20px 10%;
    background:#111;
}

header h1{
    color:#00ffe5;
}

nav a{
    margin-left:20px;
    text-decoration:none;
    color:white;
}

nav a:hover{
    color:#00ffe5;
}

.hero{
    height:90vh;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    flex-direction:column;
}

.hero h2{
    font-size:50px;
}

.hero span{
    color:#00ffe5;
}

.btn{
    margin-top:20px;
    padding:10px 20px;
    background:#00ffe5;
    color:black;
    border:none;
    cursor:pointer;
    font-weight:bold;
}

section{
    padding:80px 10%;
}

.projects{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#1a1a1a;
    padding:20px;
    border-radius:10px;
}

footer{
    text-align:center;
    padding:20px;
    background:#111;
}
</style>
</head>

<body>

<header>
<h1>MyPortfolio</h1>
<nav>
<a href="#about">About</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</nav>
</header>

<div class="hero">
<h2>Hello, I'm <span>Your Name</span></h2>
<p>I make cool stuff on the internet.</p>
<button class="btn">View My Work</button>
</div>

<section id="about">
<h2>About Me</h2>
<p>
Hi! I'm a developer who loves coding, design, and building fun projects.
</p>
</section>

<section id="projects">
<h2>My Projects</h2>

<div class="projects">

<div class="card">
<h3>Project 1</h3>
<p>A cool project I made.</p>
</div>

<div class="card">
<h3>Project 2</h3>
<p>Another awesome project.</p>
</div>

<div class="card">
<h3>Project 3</h3>
<p>Something creative.</p>
</div>

</div>
</section>

<section id="contact">
<h2>Contact</h2>
<p>Email: your@email.com</p>
</section>

<footer>
<p>© 2026 Your Name</p>
</footer>

</body>
</html>
