# PROJECT-R
Official development repository for PROJECT R – Open World Multiplayer Game.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PROJECT R MULTIVERSE</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
 background:#050713;
 color:white;
 font-family:Arial,sans-serif;
 overflow-x:hidden;
}
header{
 position:fixed;
 top:0;width:100%;
 padding:20px 7%;
 display:flex;
 justify-content:space-between;
 align-items:center;
 background:rgba(5,7,19,.88);
 backdrop-filter:blur(12px);
 z-index:10;
 border-bottom:1px solid #202b48;
}
.logo{
 font-size:21px;
 font-weight:bold;
 color:#58d8ff;
 letter-spacing:2px;
}
nav a{
 color:white;
 text-decoration:none;
 margin-left:18px;
 font-size:13px;
}
nav a:hover{color:#58d8ff}
.hero{
 min-height:100vh;
 display:flex;
 align-items:center;
 justify-content:center;
 text-align:center;
 padding:120px 20px 70px;
 background:
 radial-gradient(ellipse at 50% 40%,#183d70 0%,#10152d 35%,#050713 75%);
 position:relative;
}
.hero:before{
 content:"";
 position:absolute;
 width:300px;height:300px;
 border-radius:50%;
 background:#147bff;
 filter:blur(130px);
 opacity:.25;
}
.hero-content{position:relative;z-index:1}
.hero h1{
 font-size:clamp(40px,9vw,85px);
 letter-spacing:5px;
 text-shadow:0 0 30px #168dff;
}
.hero h2{
 font-size:clamp(23px,5vw,42px);
 color:#58d8ff;
 letter-spacing:8px;
 margin:12px 0 25px;
}
.hero p{
 color:#c3d5ed;
 font-size:17px;
 line-height:1.8;
 max-width:650px;
 margin:auto;
}
.btn{
 display:inline-block;
 margin-top:35px;
 padding:15px 32px;
 border:1px solid #58d8ff;
 border-radius:30px;
 color:white;
 text-decoration:none;
 transition:.3s;
}
.btn:hover{
 background:#168dff;
 box-shadow:0 0 25px #168dff;
}
section{
 padding:90px 8%;
 text-align:center;
}
.section-title{
 font-size:34px;
 color:#58d8ff;
 margin-bottom:25px;
}
.description{
 max-width:800px;
 margin:auto;
 color:#b9c9df;
 line-height:1.9;
 font-size:16px;
}
.cards{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:22px;
 margin-top:45px;
}
.card{
 background:linear-gradient(145deg,#111e38,#0a1020);
 border:1px solid #263e66;
 border-radius:16px;
 padding:35px 22px;
 transition:.3s;
}
.card:hover{
 transform:translateY(-8px);
 border-color:#58d8ff;
 box-shadow:0 0 25px #1265aa44;
}
.card .symbol{
 font-size:38px;
 margin-bottom:18px;
}
.card h3{
 color:#58d8ff;
 margin-bottom:15px;
}
.card p{
 color:#b9c9df;
 line-height:1.7;
 font-size:14px;
}
.vision{
 background:linear-gradient(180deg,#0b1125,#080b18);
}
.contact{
 background:#090e1d;
}
.contact a{color:#58d8ff}
footer{
 padding:25px;
 text-align:center;
 color:#8295b1;
 border-top:1px solid #1c2a43;
 font-size:13px;
}
@media(max-width:600px){
 header{padding:17px 5%}
 nav a{margin-left:9px;font-size:11px}
 .logo{font-size:16px}
 section{padding:75px 6%}
}
</style>
</head>
<body>

<header>
 <div class="logo">PROJECT R</div>
 <nav>
  <a href="#home">Home</a>
  <a href="#about">About</a>
  <a href="#universe">Universe</a>
  <a href="#vision">Vision</a>
 </nav>
</header>

<main>
<section class="hero" id="home">
 <div class="hero-content">
  <h1>PROJECT R</h1>
  <h2>MULTIVERSE</h2>
  <p>
   One Vision. Infinite Worlds.
   <br>
   Discover a new dimension of imagination,
   technology, creativity and limitless possibilities.
  </p>
  <a href="#about" class="btn">EXPLORE OUR WORLD</a>
 </div>
</section>

<section id="about">
 <h2 class="section-title">ABOUT PROJECT R</h2>
 <p class="description">
  PROJECT R MULTIVERSE is a visionary brand built around
  the future of digital entertainment, immersive worlds
  and innovative technology. Our ambition is to bring
  imagination and technology together to create
  extraordinary experiences.
 </p>
</section>

<section id="universe">
 <h2 class="section-title">EXPLORE THE MULTIVERSE</h2>
 <p class="description">
  Every world has a story. Every possibility opens a new journey.
 </p>
 <div class="cards">
  <div class="card">
   <div class="symbol">🌆</div>
   <h3>MODERN WORLDS</h3>
   <p>Discover vast futuristic cities and immersive environments.</p>
  </div>
  <div class="card">
   <div class="symbol">🎮</div>
   <h3>GAMING</h3>
   <p>Imagine new adventures and next-generation gaming experiences.</p>
  </div>
  <div class="card">
   <div class="symbol">🌌</div>
   <h3>INFINITE UNIVERSE</h3>
   <p>Explore limitless ideas, creativity and new dimensions.</p>
  </div>
  <div class="card">
   <div class="symbol">🚀</div>
   <h3>INNOVATION</h3>
   <p>Build tomorrow through technology and imagination.</p>
  </div>
 </div>
</section>

<section class="vision" id="vision">
 <h2 class="section-title">OUR VISION</h2>
 <p class="description">
  We believe the future belongs to imagination.
  PROJECT R aims to build a universe where creativity,
  technology and entertainment come together.
  This is only the beginning.
 </p>
 <h2 style="margin-top:35px;color:white">
  THE FUTURE STARTS HERE.
 </h2>
</section>

<section class="contact" id="contact">
 <h2 class="section-title">CONNECT WITH US</h2>
 <p class="description">
  Be part of the PROJECT R journey.
  Follow our journey as we build towards the future.
 </p>
 <a class="btn" href="https://www.instagram.com/" target="_blank">
  FOLLOW OUR JOURNEY
 </a>
</section>
</main>

<footer>
 © 2026 PROJECT R MULTIVERSE.
<br><br>
ONE VISION. INFINITE WORLDS.
</footer>

</body>
</html>
