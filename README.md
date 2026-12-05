<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Russ | IT Student Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@600;800&family=Poppins:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{--bg:#0D0D0D;--bg2:#1F1F1F;--mut:#A0A0A0;--fg:#F5F5F5;--line:#333;--on:#0D0D0D;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark}
:root[data-theme="light"]{--bg:#F5F5F5;--bg2:#E4E4E4;--mut:#555;--fg:#0D0D0D;--line:#c8c8c8;--on:#F5F5F5;color-scheme:light}
html{scroll-padding-top:env(safe-area-inset-top,0px);scroll-behavior:smooth}
*,*::before,*::after{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--fg);font:400 16px/1.65 Poppins,system-ui,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
h1,h2,h3{font-family:Montserrat,system-ui,sans-serif;line-height:1.1;margin:0}
a{color:inherit}
:focus-visible{outline:2px solid var(--fg);outline-offset:3px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:9;background:var(--bg);border-bottom:1px solid var(--line)}
.bar{max-width:1040px;margin:auto;padding:12px 20px;display:flex;align-items:center;gap:16px;flex-wrap:wrap}
.logo{font:800 22px Montserrat,sans-serif;text-decoration:none;margin-right:auto;letter-spacing:-.5px}
nav{display:flex;gap:4px;flex-wrap:wrap}
nav a{text-decoration:none;color:var(--mut);padding:6px 12px;border-radius:99px;font-size:15px}
nav a:hover{color:var(--fg)}
nav a[aria-current="page"]{background:var(--fg);color:var(--on)}
.tog{background:none;border:1px solid var(--line);color:var(--fg);border-radius:99px;padding:6px 14px;font:inherit;font-size:14px;cursor:pointer}
.tog:hover{border-color:var(--fg)}
main{max-width:1040px;margin:auto;padding:0 20px}
.view{display:none;padding:56px 0 72px}.view.on{display:block}
.hero h1{font-weight:800;font-size:clamp(52px,13vw,128px);letter-spacing:-3px;margin-bottom:28px}
.hero .o{color:transparent;-webkit-text-stroke:2px var(--fg)}
.lede{max-width:52ch;color:var(--mut);font-size:18px}
.who{margin:0 0 6px;font:600 15px Montserrat,sans-serif}
.row{display:flex;gap:12px;flex-wrap:wrap;margin-top:28px}
.btn{display:inline-block;background:var(--fg);color:var(--on);border:1px solid var(--fg);padding:11px 22px;border-radius:99px;font:500 15px Poppins,sans-serif;text-decoration:none;cursor:pointer}
.btn.ghost{background:none;color:var(--fg);border-color:var(--line)}
.btn.ghost:hover{border-color:var(--fg)}
h2{font-weight:800;font-size:clamp(30px,6vw,48px);letter-spacing:-1px;margin-bottom:20px}
section.blk{margin-top:72px;padding-top:32px;border-top:1px solid var(--line)}
.two{display:grid;grid-template-columns:1fr 1fr;gap:32px}
@media(max-width:720px){.two{grid-template-columns:1fr}}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.card{background:var(--bg2);border-radius:14px;overflow:hidden;display:flex;flex-direction:column}
.art{aspect-ratio:16/9;display:grid;place-items:center;background:var(--bg);border-bottom:1px solid var(--line)}
.art svg{width:46%;height:auto}
.cb{padding:18px 20px 22px;display:flex;flex-direction:column;gap:10px;flex:1}
.cb h3{font-size:19px}.cb p{margin:0;color:var(--mut);font-size:15px}
.more{display:none;border-top:1px solid var(--line);padding-top:10px;color:var(--fg)!important}
.more.on{display:block}
.chips{display:flex;gap:8px;flex-wrap:wrap;padding:0;margin:12px 0 0;list-style:none}
.chips li{border:1px solid var(--line);border-radius:99px;padding:5px 14px;font-size:14px}
.chips li.hl{background:var(--fg);color:var(--on);border-color:var(--fg)}
.facts{margin:0;display:grid;grid-template-columns:auto 1fr;gap:8px 20px}
.facts dt{color:var(--mut)}.facts dd{margin:0}
.hob{display:flex;gap:14px;flex-wrap:wrap;margin-top:12px}
.hob div{display:flex;align-items:center;gap:10px;background:var(--bg2);padding:12px 18px;border-radius:12px}
.hob svg,.soc svg{width:26px;height:26px;stroke:var(--fg);fill:none;stroke-width:1.7;stroke-linecap:round;stroke-linejoin:round}
.tl{list-style:none;margin:0;padding:0 0 0 22px;border-left:1px solid var(--line)}
.tl li{position:relative;padding:0 0 28px 8px}
.tl li::before{content:"";position:absolute;left:-28px;top:7px;width:11px;height:11px;border-radius:50%;background:var(--fg)}
.tl b{font-family:Montserrat,sans-serif}.tl span{display:block;color:var(--mut);font-size:15px}
.panel{display:none;background:var(--bg2);border-radius:14px;padding:22px 24px;margin-top:20px}.panel.on{display:block}
form{display:grid;gap:16px;max-width:560px}
label{display:grid;gap:6px;font-size:15px}
input,textarea{background:var(--bg2);color:var(--fg);border:1px solid var(--line);border-radius:10px;padding:12px 14px;font:inherit}
input:focus,textarea:focus{border-color:var(--fg);outline:none}
textarea{min-height:130px;resize:vertical}
.err{color:var(--fg);font-size:14px;min-height:20px;margin:0}
.ok{display:none;background:var(--bg2);border-radius:14px;padding:22px 24px;max-width:560px}.ok.on{display:block}
footer{border-top:1px solid var(--line);margin-top:24px}
.fin{max-width:1040px;margin:auto;padding:28px 20px;display:flex;gap:20px;flex-wrap:wrap;align-items:center;justify-content:space-between;color:var(--mut);font-size:14px}
.soc{display:flex;gap:10px}
.soc a{display:grid;place-items:center;width:42px;height:42px;border:1px solid var(--line);border-radius:50%}
.soc a:hover{border-color:var(--fg)}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}}
</style>
</head>
<body>
<header><div class="bar">
<a class="logo" href="#home">Russ</a>
<nav aria-label="Main">
<a href="#home">Home</a><a href="#about">About</a><a href="#projects">Projects</a><a href="#resume">Resume</a><a href="#contact">Contact</a>
</nav>
<button class="tog" id="tog" type="button" aria-label="Switch between dark and light mode">Light mode</button>
</div></header>

<main>
<!-- HOME -->
<div class="view hero" id="v-home">
<p class="who">Russell Brent P. Rabanes, IT student</p>
<h1>Build.<br><span class="o">Showcase.</span><br>Connect.</h1>
<p class="lede">An aspiring IT professional who enjoys learning, solving problems, and exploring technology.</p>
<div class="row"><a class="btn" href="#projects">See my projects</a><a class="btn ghost" href="#contact">Get in touch</a></div>

<section class="blk two">
<div><h2>About me</h2></div>
<div><p class="lede" style="margin-top:0">Hi! I’m Russell, an IT student passionate about technology and continuous learning. I’m always looking for opportunities to improve my skills and gain new experiences.</p><div class="row"><a class="btn ghost" href="#about">Read my story</a></div></div>
</section>

<section class="blk"><h2>Featured projects</h2>
<div class="grid">
<a class="card" href="#projects" style="text-decoration:none"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-qr"/></svg></div><div class="cb"><h3>QR Code Attendance System</h3><p>Records attendance using QR codes.</p></div></a>
<a class="card" href="#projects" style="text-decoration:none"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-lib"/></svg></div><div class="cb"><h3>Library Management System</h3><p>Manages library records and book information.</p></div></a>
<a class="card" href="#projects" style="text-decoration:none"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-web"/></svg></div><div class="cb"><h3>Personal Portfolio Website</h3><p>Showcases my information, skills, and projects.</p></div></a>
</div></section>

<section class="blk two">
<div><h2>Have an idea or an opportunity?</h2></div>
<div><p class="lede" style="margin-top:0">I’d like to hear about it. Send me a message and I’ll get back to you.</p><div class="row"><a class="btn" href="#contact">Contact me</a></div></div>
</section>
</div>

<!-- ABOUT -->
<div class="view" id="v-about">
<h2>About me</h2>
<div class="two">
<div>
<p class="lede" style="margin-top:0">I chose IT because technology is becoming increasingly important and in demand in today’s world. I enjoy exploring how technology works and creating solutions through programming.</p>
<h3 style="margin-top:32px;font-size:20px">Outside school</h3>
<div class="hob">
<div><svg viewBox="0 0 24 24"><path d="M12 3v4"/><rect x="8" y="7" width="8" height="13" rx="3"/><path d="M8 12h8"/></svg>Combative sports</div>
<div><svg viewBox="0 0 24 24"><circle cx="6" cy="16" r="3.5"/><circle cx="18" cy="16" r="3.5"/><path d="M6 16l4-7h5l3 7M9 9H7"/></svg>Motorcycles</div>
</div></div>
<div>
<dl class="facts"><dt>Course</dt><dd>BSIT, Network &amp; Security</dd><dt>Section</dt><dd>CITCS 1-O</dd><dt>Year level</dt><dd>1st year college</dd></dl>
<h3 style="margin-top:32px;font-size:20px">Strengths</h3>
<ul class="chips"><li class="hl">Problem solving</li><li>Adaptable</li><li>Perseverant</li></ul>
<h3 style="margin-top:32px;font-size:20px">Skills</h3>
<ul class="chips"><li>HTML</li><li>CSS</li><li>PHP</li><li>MySQL</li><li>JavaScript (learning next)</li></ul>
</div></div></div>

<!-- PROJECTS -->
<div class="view" id="v-projects">
<h2>Projects</h2>
<p class="lede" style="margin-top:0">Select “View details” on a card to read more.</p>
<div class="grid" style="margin-top:28px">
<article class="card"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-qr"/></svg></div><div class="cb"><h3>QR Code Attendance System</h3><p>Records attendance using QR codes.</p><p class="more">The project I’m most proud of.</p><button class="btn ghost" type="button" data-more aria-expanded="false">View details</button></div></article>
<article class="card"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-lib"/></svg></div><div class="cb"><h3>Library Management System</h3><p>Manages library records and book information.</p><p class="more">Keeps book and library records in one organized place.</p><button class="btn ghost" type="button" data-more aria-expanded="false">View details</button></div></article>
<article class="card"><div class="art"><svg viewBox="0 0 60 60" fill="currentColor"><use href="#i-web"/></svg></div><div class="cb"><h3>Personal Portfolio Website</h3><p>Showcases my information, skills, and projects.</p><p class="more">The site you’re on now: five pages with a dark and light theme, built with HTML, CSS, and JavaScript.</p><button class="btn ghost" type="button" data-more aria-expanded="false">View details</button></div></article>
</div></div>

<!-- RESUME -->
<div class="view" id="v-resume">
<h2>Resume</h2>
<p class="lede" style="margin-top:0">Where I’ve studied and what I’m good at.</p>
<div class="row"><button class="btn" type="button" id="rbtn" aria-expanded="false">View resume summary</button></div>
<div class="panel" id="rpanel"><b style="font-family:Montserrat,sans-serif">Russell Brent P. Rabanes</b><br>IT student, BSIT (Network &amp; Security), CITCS 1-O<br><span style="color:var(--mut)">Strengths: problem solving, adaptability, perseverance. Skills: HTML, CSS, PHP, MySQL.</span></div>
<h3 style="margin:48px 0 20px;font-size:22px">Education</h3>
<ul class="tl">
<li><b>Bachelor of Science in Information Technology</b><span>Network &amp; Security, CITCS 1-O. Currently pursuing, 1st year.</span></li>
<li><b>Senior high school</b><span>Started in 2024.</span></li>
</ul></div>

<!-- CONTACT -->
<div class="view" id="v-contact">
<h2>Let’s connect</h2>
<p class="lede" style="margin-top:0;margin-bottom:28px">Have a question or an opportunity? Fill in the form and I’ll reply as soon as I can.</p>
<form id="f" novalidate>
<label>Name<input id="n" autocomplete="name"></label>
<label>Email<input id="e" type="email" autocomplete="email"></label>
<label>Message<textarea id="m"></textarea></label>
<p class="err" id="err" role="alert"></p>
<div><button class="btn" type="submit">Send message</button></div>
</form>
<div class="ok" id="ok" role="status"></div>
</div>
</main>

<footer><div class="fin">
<span>© Russell Brent P. Rabanes</span>
<div class="soc" aria-label="Social links">
<a href="#contact" aria-label="GitHub"><svg viewBox="0 0 24 24"><path d="M9 19c-4 1.5-4-2-6-2m12 4v-3.5a3 3 0 0 0-.8-2.3c2.700-.3 5.500-1.300 5.500-6a4.600 4.600 0 0 0-1.300-3.200 4.300 4.300 0 0 0-.1-3.200s-1-.3-3.400 1.300a11.700 11.700 0 0 0-6.200 0C6.300 2.600 5.300 2.900 5.300 2.900a4.300 4.300 0 0 0-.1 3.200A4.600 4.600 0 0 0 4 9.300c0 4.600 2.800 5.700 5.500 6A3 3 0 0 0 8.700 17.600V21"/></svg></a>
<a href="#contact" aria-label="Facebook"><svg viewBox="0 0 24 24"><path d="M18 2h-3a5 5 0 0 0-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 0 1 1-1h3z"/></svg></a>
<a href="#contact" aria-label="LinkedIn"><svg viewBox="0 0 24 24"><path d="M16 8a6 6 0 0 1 6 6v7h-4v-7a2 2 0 0 0-4 0v7h-4v-7a6 6 0 0 1 6-6zM2 9h4v12H2zM4 2a2 2 0 1 1 0 4 2 2 0 0 1 0-4z"/></svg></a>
</div></div></footer>

<svg width="0" height="0" style="position:absolute" aria-hidden="true">
<defs>
<g id="i-qr"><path d="M6 6h18v18H6zM36 6h18v18H36zM6 36h18v18H6z" fill="none" stroke="currentColor" stroke-width="3"/><path d="M11 11h8v8h-8zM41 11h8v8h-8zM11 41h8v8h-8zM36 36h6v6h-6zM48 36h6v6h-6zM42 42h6v6h-6zM36 48h6v6h-6zM48 48h6v6h-6z"/></g>
<g id="i-lib"><rect x="8" y="10" width="10" height="40" rx="2"/><rect x="22" y="14" width="10" height="36" rx="2"/><rect x="36" y="8" width="10" height="42" rx="2"/><path d="M6 54h48" stroke="currentColor" stroke-width="3" fill="none"/></g>
<g id="i-web"><rect x="6" y="10" width="48" height="40" rx="4" fill="none" stroke="currentColor" stroke-width="3"/><path d="M6 20h48" stroke="currentColor" stroke-width="3"/><rect x="12" y="27" width="20" height="4" rx="2"/><rect x="12" y="35" width="30" height="3" rx="1.500" opacity=".5"/><rect x="12" y="41" width="24" height="3" rx="1.500" opacity=".5"/></g>
</defs></svg>

<script>
(function(){
var pages=['home','about','projects','resume','contact'];
var links=document.querySelectorAll('nav a');
function route(){
  var h=(location.hash||'#home').slice(1);if(pages.indexOf(h)<0)h='home';
  pages.forEach(function(p){document.getElementById('v-'+p).classList.toggle('on',p===h)});
  links.forEach(function(a){if(a.getAttribute('href')==='#'+h)a.setAttribute('aria-current','page');else a.removeAttribute('aria-current')});
  window.scrollTo(0,0);
}
window.addEventListener('hashchange',route);route();

var tog=document.getElementById('tog'),root=document.documentElement;
tog.addEventListener('click',function(){
  var d=root.getAttribute('data-theme')==='dark';
  root.setAttribute('data-theme',d?'light':'dark');
  tog.textContent=d?'Dark mode':'Light mode';
});

document.querySelectorAll('[data-more]').forEach(function(b){
  b.addEventListener('click',function(){
    var m=b.parentNode.querySelector('.more'),on=m.classList.toggle('on');
    b.textContent=on?'Hide details':'View details';b.setAttribute('aria-expanded',on);
  });
});

var rb=document.getElementById('rbtn'),rp=document.getElementById('rpanel');
rb.addEventListener('click',function(){
  var on=rp.classList.toggle('on');
  rb.textContent=on?'Hide resume summary':'View resume summary';rb.setAttribute('aria-expanded',on);
});

var f=document.getElementById('f');
f.addEventListener('submit',function(ev){
  ev.preventDefault();
  var n=document.getElementById('n').value.trim(),e=document.getElementById('e').value.trim(),m=document.getElementById('m').value.trim(),er=document.getElementById('err');
  if(!n){er.textContent='Enter your name.';return}
  if(!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(e)){er.textContent='Enter a valid email address, like name@example.com.';return}
  if(!m){er.textContent='Write a short message.';return}
  er.textContent='';f.style.display='none';
  var ok=document.getElementById('ok');
  ok.textContent='Thanks, '+n+'! Your message has been noted. This prototype does not deliver messages yet.';
  ok.classList.add('on');
});
})();
</script>
</body>
</html>
