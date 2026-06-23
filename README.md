<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Veritas Powered</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Inter',sans-serif;
scroll-behavior:smooth;
}

body{
background:#050505;
color:white;
overflow-x:hidden;
}

.glow{
position:fixed;
width:600px;
height:600px;
background:radial-gradient(circle,#2563eb40,transparent 70%);
top:-200px;
right:-150px;
pointer-events:none;
z-index:-1;
}

nav{
position:fixed;
top:0;
width:100%;
display:flex;
justify-content:space-between;
align-items:center;
padding:25px 8%;
background:rgba(0,0,0,0.7);
backdrop-filter:blur(15px);
border-bottom:1px solid rgba(255,255,255,0.05);
z-index:999;
}

.logo{
font-size:1.4rem;
font-weight:900;
letter-spacing:3px;
}

nav ul{
display:flex;
gap:30px;
list-style:none;
}

nav a{
color:white;
text-decoration:none;
opacity:.8;
transition:.3s;
}

nav a:hover{
opacity:1;
}

.hero{
height:100vh;
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
text-align:center;
padding:20px;
}

.hero h1{
font-size:clamp(3rem,8vw,7rem);
max-width:1100px;
line-height:1;
font-weight:900;
letter-spacing:-3px;
background:linear-gradient(90deg,#fff,#9ca3af);
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
}

.hero p{
margin-top:25px;
font-size:1.2rem;
color:#b0b0b0;
max-width:750px;
line-height:1.8;
}

.buttons{
margin-top:40px;
display:flex;
gap:20px;
flex-wrap:wrap;
}

.btn{
padding:16px 32px;
border-radius:50px;
text-decoration:none;
font-weight:700;
transition:.3s;
}

.primary{
background:white;
color:black;
}

.secondary{
border:1px solid rgba(255,255,255,0.2);
color:white;
}

.btn:hover{
transform:translateY(-4px);
}

section{
padding:120px 8%;
}

.section-title{
font-size:3rem;
text-align:center;
margin-bottom:60px;
}

.cards{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:30px;
}

.card{
background:#0f0f0f;
padding:35px;
border-radius:25px;
border:1px solid rgba(255,255,255,0.05);
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
border-color:#2563eb;
}

.card h3{
margin-bottom:15px;
font-size:1.4rem;
}

.card p{
color:#b0b0b0;
line-height:1.7;
}

.stats{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
gap:30px;
text-align:center;
}

.stat{
background:#0f0f0f;
padding:40px;
border-radius:25px;
}

.stat h2{
font-size:3rem;
font-weight:900;
}

.stat p{
margin-top:10px;
color:#a0a0a0;
}

.showcase{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:30px;
}

.project{
height:250px;
border-radius:25px;
background:linear-gradient(135deg,#111,#222);
display:flex;
align-items:flex-end;
padding:25px;
font-size:1.5rem;
font-weight:700;
transition:.4s;
}

.project:hover{
transform:scale(1.03);
}

.cta{
text-align:center;
padding:150px 8%;
}

.cta h2{
font-size:clamp(2.5rem,6vw,5rem);
max-width:900px;
margin:auto;
line-height:1.1;
}

.cta p{
margin-top:25px;
color:#a0a0a0;
font-size:1.1rem;
}

footer{
padding:50px;
text-align:center;
border-top:1px solid rgba(255,255,255,0.05);
color:#777;
}

@media(max-width:768px){

nav ul{
display:none;
}

.hero p{
font-size:1rem;
}

.section-title{
font-size:2.3rem;
}

}

</style>
</head>

<body>

<div class="glow"></div>

<nav>
<div class="logo">VERITAS</div>

<ul>
<li><a href="#services">Services</a></li>
<li><a href="#work">Projects</a></li>
<li><a href="#stats">Impact</a></li>
<li><a href="#contact">Contact</a></li>
</ul>
</nav>

<section class="hero">

<h1>
Building the Future Through Design, Intelligence & Innovation
</h1>

<p>
Veritas Powered creates world-class digital products,
AI solutions, premium websites, and transformative experiences
for ambitious companies shaping tomorrow.
</p>

<div class="buttons">
<a href="#services" class="btn primary">Explore</a>
<a href="#contact" class="btn secondary">Get Started</a>
</div>

</section>

<section id="services">

<h2 class="section-title">
What We Do
</h2>

<div class="cards">

<div class="card">
<h3>AI Solutions</h3>
<p>
Custom artificial intelligence systems built to automate,
optimize and accelerate business growth.
</p>
</div>

<div class="card">
<h3>Premium Websites</h3>
<p>
High-performance websites crafted with exceptional design,
speed and user experience.
</p>
</div>

<div class="card">
<h3>Digital Products</h3>
<p>
From idea to launch, we create products people love and businesses trust.
</p>
</div>

<div class="card">
<h3>Brand Strategy</h3>
<p>
Helping visionary companies define their identity and stand out globally.
</p>
</div>

</div>

</section>

<section id="work">

<h2 class="section-title">
Featured Projects
</h2>

<div class="showcase">

<div class="project">Nova AI Platform</div>
<div class="project">Atlas Cloud System</div>
<div class="project">Quantum Analytics</div>
<div class="project">Vision Enterprise</div>

</div>

</section>

<section id="stats">

<h2 class="section-title">
Impact At Scale
</h2>

<div class="stats">

<div class="stat">
<h2>50+</h2>
<p>Projects Delivered</p>
</div>

<div class="stat">
<h2>12</h2>
<p>Countries Reached</p>
</div>

<div class="stat">
<h2>99%</h2>
<p>Client Satisfaction</p>
</div>

<div class="stat">
<h2>∞</h2>
<p>Innovation Potential</p>
</div>

</div>

</section>

<section class="cta" id="contact">

<h2>
The Next Generation Of Great Companies Starts Here.
</h2>

<p>
Let's build something extraordinary together.
</p>

<div class="buttons" style="justify-content:center;">
<a href="mailto:hello@veritaspowered.com" class="btn primary">
Start a Project
</a>
</div>

</section>

<footer>
© 2026 Veritas Powered — Designed For The Future
</footer>

</body>
</html>
