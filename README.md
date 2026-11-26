<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AlphaMobile Houses — Quality Mobile &amp; Modular Homes</title>
<meta name="description" content="AlphaMobile Houses — buy quality mobile, modular and tiny homes. Browse verified listings, book a viewing, and move in faster.">
<style>
/* ---------- RESET & TOKENS ---------- */
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --navy:#0b1b2b;
  --navy-soft:#13293d;
  --gold:#d8a24a;
  --gold-dark:#b98634;
  --cream:#f8f6f2;
  --ink:#16202a;
  --muted:#6b7a88;
  --line:#e5e1d9;
  --white:#fff;
  --radius:18px;
  --shadow-sm:0 6px 18px -10px rgba(11,27,43,.35);
  --shadow:0 24px 50px -24px rgba(11,27,43,.45);
  --max:1200px;
  --font:'Segoe UI',system-ui,-apple-system,'Helvetica Neue',Arial,sans-serif;
}
html{scroll-behavior:smooth}
body{
  font-family:var(--font);
  color:var(--ink);
  background:var(--cream);
  line-height:1.6;
  -webkit-font-smoothing:antialiased;
}
img{display:block;max-width:100%}
a{color:inherit;text-decoration:none}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border:none;background:none}
.container{width:min(100% - 2.5rem,var(--max));margin-inline:auto}
.sr-only{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}

/* ---------- BUTTONS ---------- */
.btn{
  display:inline-flex;align-items:center;justify-content:center;gap:.55rem;
  padding:.85rem 1.6rem;border-radius:999px;font-weight:600;font-size:.95rem;
  transition:transform .2s ease,box-shadow .2s ease,background .2s ease,color .2s ease;
  white-space:nowrap;
}
.btn:active{transform:translateY(1px)}
.btn-primary{background:var(--gold);color:#211603;box-shadow:0 12px 24px -12px rgba(216,162,74,.9)}
.btn-primary:hover{background:#e8b463;transform:translateY(-2px)}
.btn-dark{background:var(--navy);color:#fff}
.btn-dark:hover{background:var(--navy-soft);transform:translateY(-2px)}
.btn-ghost{border:1.5px solid rgba(255,255,255,.45);color:#fff}
.btn-ghost:hover{background:rgba(255,255,255,.14);border-color:#fff}
.btn-outline{border:1.5px solid var(--line);background:#fff;color:var(--ink)}
.btn-outline:hover{border-color:var(--navy);transform:translateY(-2px)}

/* ---------- HEADER ---------- */
.site-header{
  position:fixed;inset:0 0 auto 0;z-index:60;
  padding:1.1rem 0;transition:background .35s ease,box-shadow .35s ease,padding .35s ease;
}
.site-header.scrolled{
  background:rgba(255,255,255,.96);
  backdrop-filter:blur(14px);
  box-shadow:0 10px 30px -22px rgba(11,27,43,.6);
  padding:.65rem 0;
}
.nav-wrap{display:flex;align-items:center;gap:1.5rem}
.logo{display:flex;align-items:center;gap:.7rem;font-weight:800;letter-spacing:-.02em;color:#fff}
.site-header.scrolled .logo{color:var(--navy)}
.logo-mark{
  width:42px;height:42px;border-radius:12px;flex:none;
  background:linear-gradient(140deg,var(--gold),#f0c67e 55%,var(--gold-dark));
  display:grid;place-items:center;color:#231704;font-weight:900;font-size:1.15rem;
  box-shadow:0 8px 18px -8px rgba(216,162,74,.95);
}
.logo-text{display:flex;flex-direction:column;line-height:1.1}
.logo-text b{font-size:1.05rem}
.logo-text span{font-size:.66rem;letter-spacing:.22em;text-transform:uppercase;font-weight:600;opacity:.7}
.nav-links{display:flex;gap:1.9rem;margin-left:auto}
.nav-links a{
  font-size:.92rem;font-weight:600;color:rgba(255,255,255,.85);
  position:relative;padding:.25rem 0;transition:color .2s;
}
.site-header.scrolled .nav-links a{color:var(--muted)}
.nav-links a::after{
  content:'';position:absolute;left:0;bottom:-2px;height:2px;width:0;background:var(--gold);
  transition:width .28s ease;border-radius:2px;
}
.nav-links a:hover{color:#fff}
.site-header.scrolled .nav-links a:hover{color:var(--navy)}
.nav-links a:hover::after{width:100%}
.nav-cta{display:flex;gap:.7rem;align-items:center}
.nav-cta .btn{padding:.7rem 1.35rem;font-size:.88rem}
.menu-toggle{
  display:none;width:44px;height:44px;border-radius:12px;margin-left:auto;
  border:1.5px solid rgba(255,255,255,.35);place-items:center;
}
.site-header.scrolled .menu-toggle{border-color:var(--line)}
.menu-toggle span{display:block;width:20px;height:2px;background:#fff;border-radius:2px;position:relative;transition:.3s}
.site-header.scrolled .menu-toggle span{background:var(--navy)}
.menu-toggle span::before,.menu-toggle span::after{
  content:'';position:absolute;left:0;width:20px;height:2px;background:inherit;border-radius:2px;transition:.3s;
}
.menu-toggle span::before{top:-6px}
.menu-toggle span::after{top:6px}

/* ---------- HERO ---------- */
.hero{
  position:relative;min-height:100svh;display:flex;align-items:center;
  padding:9rem 0 5rem;color:#fff;overflow:hidden;
  background:
    linear-gradient(105deg,rgba(6,16,26,.92) 0%,rgba(8,22,36,.78) 45%,rgba(8,22,36,.35) 100%),
    url('https://images.unsplash.com/photo-1568605114967-8130f3a36994?auto=format&fit=crop&w=1900&q=80') center/cover no-repeat,
    linear-gradient(160deg,#0b1b2b,#1b3a55);
}
.hero::after{
  content:'';position:absolute;inset:auto 0 0 0;height:180px;
  background:linear-gradient(to top,var(--cream),transparent);
  pointer-events:none;
}
.hero-inner{position:relative;z-index:2;max-width:760px}
.eyebrow{
  display:inline-flex;align-items:center;gap:.55rem;
  padding:.4rem .95rem;border-radius:999px;font-size:.76rem;font-weight:700;
  letter-spacing:.16em;text-transform:uppercase;
  background:rgba(216,162,74,.16);color:#f2cd8b;border:1px solid rgba(216,162,74,.38);
  margin-bottom:1.5rem;
}
.eyebrow .dot{width:7px;height:7px;border-radius:50%;background:var(--gold);box-shadow:0 0 0 4px rgba(216,162,74,.25)}
.hero h1{
  font-size:clamp(2.4rem,5.6vw,4.15rem);line-height:1.06;letter-spacing:-.03em;
  font-weight:800;margin-bottom:1.25rem;
}
.hero h1 em{font-style:normal;color:var(--gold);display:inline-block}
.hero p{font-size:clamp(1rem,1.6vw,1.15rem);color:rgba(255,255,255,.82);max-width:56ch;margin-bottom:2.2rem}
.hero-actions{display:flex;flex-wrap:wrap;gap:.9rem;margin-bottom:3rem}

/* Search card */
.search-card{
  background:rgba(255,255,255,.97);border-radius:var(--radius);padding:1.1rem;
  box-shadow:var(--shadow);display:grid;gap:.9rem;
  grid-template-columns:1.4fr 1fr 1fr auto;align-items:end;
  color:var(--ink);
}
.field{display:flex;flex-direction:column;gap:.4rem;min-width:0}
.field label{font-size:.72rem;font-weight:800;letter-spacing:.12em;text-transform:uppercase;color:var(--muted)}
.field input,.field select{
  width:100%;padding:.7rem .85rem;border-radius:11px;border:1.5px solid var(--line);
  background:#fbfaf8;font-size:.94rem;transition:border-color .2s,box-shadow .2s;
}
.field input:focus,.field select:focus{
  outline:none;border-color:var(--gold);box-shadow:0 0 0 3px rgba(216,162,74,.18);background:#fff;
}
.search-card .btn{height:46px;padding-inline:1.7rem}

/* ---------- SECTION HEADS ---------- */
section{padding:5.5rem 0}
.sec-head{max-width:640px;margin-bottom:2.8rem}
.sec-head.center{margin-inline:auto;text-align:center}
.kicker{
  font-size:.74rem;font-weight:800;letter-spacing:.2em;text-transform:uppercase;
  color:var(--gold-dark);margin-bottom:.8rem;display:block;
}
.sec-head h2{font-size:clamp(1.75rem,3.3vw,2.6rem);line-height:1.15;letter-spacing:-.025em;font-weight:800}
.sec-head p{color:var(--muted);margin-top:.85rem;font-size:1.02rem}

/* ---------- FILTER BAR ---------- */
.filter-bar{
  display:grid;grid-template-columns:1.6fr 1fr 1fr 1fr;gap:.85rem;
  background:#fff;border:1.5px solid var(--line);border-radius:var(--radius);
  padding:1rem;margin-bottom:2.2rem;box-shadow:var(--shadow-sm);
}
.results-line{
  display:flex;justify-content:space-between;align-items:center;gap:1rem;
  margin-bottom:1.3rem;font-size:.9rem;color:var(--muted);flex-wrap:wrap;
}
.results-line b{color:var(--ink)}

/* ---------- LISTING GRID ---------- */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(305px,1fr));gap:1.6rem}
.card{
  background:#fff;border-radius:var(--radius);overflow:hidden;
  border:1.5px solid var(--line);display:flex;flex-direction:column;
  transition:transform .3s ease,box-shadow .3s ease,border-color .3s ease;
  animation:rise .5s ease both;
}
@keyframes rise{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:none}}
.card:hover{transform:translateY(-6px);box-shadow:var(--shadow);border-color:#d5cfc2}
.card-media{position:relative;aspect-ratio:4/3;overflow:hidden;background:linear-gradient(140deg,#dbe3ea,#c3cfd9)}
.card-media img{width:100%;height:100%;object-fit:cover;transition:transform .6s ease}
.card:hover .card-media img{transform:scale(1.07)}
.badge{
  position:absolute;top:.9rem;left:.9rem;padding:.34rem .8rem;border-radius:999px;
  font-size:.7rem;font-weight:800;letter-spacing:.1em;text-transform:uppercase;
  background:var(--gold);color:#241804;box-shadow:0 6px 14px -8px rgba(0,0,0,.6);
}
.badge.new{background:#2fbf71;color:#04321a}
.badge.sold{background:#e0483c;color:#fff}
.type-chip{
  position:absolute;bottom:.9rem;left:.9rem;padding:.3rem .75rem;border-radius:999px;
  font-size:.72rem;font-weight:700;background:rgba(11,27,43,.82);color:#fff;backdrop-filter:blur(6px);
}
.card-body{padding:1.15rem 1.25rem 1.35rem;display:flex;flex-direction:column;gap:.55rem;flex:1}
.price{font-size:1.5rem;font-weight:800;letter-spacing:-.03em;color:var(--navy);line-height:1}
.price small{font-size:.82rem;font-weight:600;color:var(--muted);letter-spacing:0}
.card h3{font-size:1.06rem;font-weight:700;letter-spacing:-.01em}
.loc{display:flex;align-items:center;gap:.4rem;font-size:.86rem;color:var(--muted)}
.loc svg{flex:none;opacity:.75}
.specs{
  display:flex;gap:1rem;flex-wrap:wrap;padding:.85rem 0 .2rem;margin-top:auto;
  border-top:1px dashed var(--line);font-size:.85rem;color:var(--navy-soft);font-weight:600;
}
.specs span{display:flex;align-items:center;gap:.35rem}
.specs svg{color:var(--gold-dark);flex:none}
.card .btn{margin-top:.9rem;width:100%;padding:.72rem;font-size:.88rem}
.empty{
  grid-column:1/-1;text-align:center;padding:4rem 1rem;color:var(--muted);
  border:1.5px dashed var(--line);border-radius:var(--radius);background:#fff;
}
.empty strong{display:block;font-size:1.15rem;color:var(--ink);margin-bottom:.4rem}

/* ---------- FEATURES ---------- */
.features{background:var(--navy);color:#fff;position:relative;overflow:hidden}
.features::before{
  content:'';position:absolute;width:640px;height:640px;border-radius:50%;
  background:radial-gradient(circle,rgba(216,162,74,.18),transparent 68%);
  top:-280px;right:-180px;pointer-events:none;
}
.features .sec-head{color:#fff;position:relative}
.features .sec-head p{color:rgba(255,255,255,.7)}
.feat-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1.4rem;position:relative}
.feat{
  background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.12);
  border-radius:var(--radius);padding:1.7rem 1.5rem;transition:background .3s,transform .3s,border-color .3s;
}
.feat:hover{background:rgba(255,255,255,.09);transform:translateY(-4px);border-color:rgba(216,162,74,.5)}
.feat-icon{
  width:50px;height:50px;border-radius:14px;display:grid;place-items:center;margin-bottom:1.1rem;
  background:rgba(216,162,74,.16);color:var(--gold);border:1px solid rgba(216,162,74,.35);
}
.feat h3{font-size:1.05rem;margin-bottom:.5rem;letter-spacing:-.01em}
.feat p{font-size:.92rem;color:rgba(255,255,255,.68);line-height:1.65}

/* ---------- ABOUT ---------- */
.about-grid{display:grid;grid-template-columns:1fr 1fr;gap:3.5rem;align-items:center}
.about-media{position:relative}
.about-media img{border-radius:var(--radius);box-shadow:var(--shadow);aspect-ratio:4/3.4;object-fit:cover;width:100%;background:#dbe3ea}
.about-media .stat-card{
  position:absolute;bottom:-1.6rem;right:-1.2rem;background:#fff;border-radius:16px;
  padding:1.2rem 1.5rem;box-shadow:var(--shadow);border:1.5px solid var(--line);
  display:flex;gap:1.6rem;
}
.stat-card div{text-align:center}
.stat-card b{display:block;font-size:1.5rem;letter-spacing:-.03em;color:var(--navy)}
.stat-card span{font-size:.7rem;text-transform:uppercase;letter-spacing:.12em;color:var(--muted);font-weight:700}
.about-copy h2{font-size:clamp(1.7rem,3vw,2.4rem);line-height:1.15;letter-spacing:-.025em;margin-bottom:1rem}
.about-copy p{color:var(--muted);margin-bottom:1rem}
.check-list{list-style:none;display:grid;gap:.7rem;margin:1.4rem 0 1.9rem}
.check-list li{display:flex;gap:.7rem;align-items:flex-start;font-size:.95rem;font-weight:600}
.check-list svg{flex:none;margin-top:.22rem;color:#2fbf71}

/* ---------- TESTIMONIALS ---------- */
.testi-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem}
.testi{
  background:#fff;border:1.5px solid var(--line);border-radius:var(--radius);
  padding:1.8rem 1.6rem;display:flex;flex-direction:column;gap:1rem;
  transition:transform .3s,box-shadow .3s;
}
.testi:hover{transform:translateY(-5px);box-shadow:var(--shadow)}
.stars{color:var(--gold);letter-spacing:.12em;font-size:.95rem}
.testi p{font-size:.96rem;color:var(--ink);line-height:1.7}
.person{display:flex;align-items:center;gap:.8rem;margin-top:auto;padding-top:.4rem}
.avatar{
  width:42px;height:42px;border-radius:50%;flex:none;display:grid;place-items:center;
  font-weight:800;font-size:.9rem;color:#241804;
  background:linear-gradient(140deg,var(--gold),#f0c67e);
}
.person b{display:block;font-size:.92rem;line-height:1.2}
.person span{font-size:.78rem;color:var(--muted)}

/* ---------- CONTACT ---------- */
.contact{background:#fff;border-top:1.5px solid var(--line)}
.contact-grid{display:grid;grid-template-columns:1fr 1.1fr;gap:3.5rem;align-items:start}
.contact-info h2{font-size:clamp(1.7rem,3vw,2.4rem);line-height:1.15;letter-spacing:-.025em;margin-bottom:1rem}
.contact-info p{color:var(--muted);margin-bottom:2rem}
.info-item{display:flex;gap:1rem;align-items:flex-start;margin-bottom:1.3rem}
.info-icon{
  width:44px;height:44px;border-radius:12px;flex:none;display:grid;place-items:center;
  background:rgba(216,162,74,.14);color:var(--gold-dark);border:1px solid rgba(216,162,74,.3);
}
.info-item b{display:block;font-size:.78rem;text-transform:uppercase;letter-spacing:.12em;color:var(--muted);margin-bottom:.15rem}
.info-item span,.info-item a{font-weight:600;font-size:.97rem}
.info-item a:hover{color:var(--gold-dark)}
.form-card{
  background:var(--cream);border:1.5px solid var(--line);border-radius:var(--radius);
  padding:2rem;box-shadow:var(--shadow-sm);
}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.form-card .field{margin-bottom:1rem}
.form-card textarea{resize:vertical;min-height:110px}
.form-card .btn{width:100%;margin-top:.4rem}
.form-note{font-size:.78rem;color:var(--muted);text-align:center;margin-top:.9rem}
.form-success{
  display:none;margin-top:1rem;padding:.9rem 1rem;border-radius:12px;font-size:.9rem;font-weight:600;
  background:rgba(47,191,113,.12);color:#1c7a48;border:1px solid rgba(47,191,113,.4);
}
.form-success.show{display:block;animation:rise .4s ease}
.err{border-color:#e0483c !important;box-shadow:0 0 0 3px rgba(224,72,60,.14) !important}

/* ---------- FOOTER ---------- */
footer{background:var(--navy);color:rgba(255,255,255,.72);padding:4rem 0 2rem}
.foot-grid{display:grid;grid-template-columns:1.6fr 1fr 1fr 1fr;gap:2.5rem;margin-bottom:3rem}
.foot-brand .logo{color:#fff;margin-bottom:1rem}
.foot-brand p{font-size:.9rem;max-width:34ch;line-height:1.7}
.foot-col h4{
  font-size:.75rem;text-transform:uppercase;letter-spacing:.18em;color:#fff;
  margin-bottom:1.1rem;font-weight:800;
}
.foot-col ul{list-style:none;display:grid;gap:.6rem}
.foot-col a{font-size:.9rem;transition:color .2s,padding-left .2s}
.foot-col a:hover{color:var(--gold);padding-left:4px}
.socials{display:flex;gap:.6rem;margin-top:1.2rem}
.socials a{
  width:38px;height:38px;border-radius:11px;display:grid;place-items:center;
  background:rgba(255,255,255,.07);border:1px solid rgba(255,255,255,.12);transition:.25s;
}
.socials a:hover{background:var(--gold);color:#241804;transform:translateY(-2px)}
.foot-bottom{
  border-top:1px solid rgba(255,255,255,.1);padding-top:1.6rem;
  display:flex;justify-content:space-between;gap:1rem;flex-wrap:wrap;font-size:.83rem;
}
.foot-bottom a:hover{color:var(--gold)}

/* ---------- MODAL ---------- */
.modal{
  position:fixed;inset:0;z-index:100;display:none;place-items:center;padding:1.5rem;
  background:rgba(6,16,26,.72);backdrop-filter:blur(6px);
}
.modal.open{display:grid;animation:fade .25s ease}
@keyframes fade{from{opacity:0}to{opacity:1}}
.modal-box{
  background:#fff;border-radius:20px;max-width:860px;width:100%;max-height:90vh;overflow:auto;
  box-shadow:0 40px 80px -30px rgba(0,0,0,.6);animation:pop .3s cubic-bezier(.2,.9,.3,1.2);
  position:relative;
}
@keyframes pop{from{opacity:0;transform:scale(.96) translateY(12px)}to{opacity:1;transform:none}}
.modal-close{
  position:absolute;top:1rem;right:1rem;width:40px;height:40px;border-radius:50%;
  background:rgba(255,255,255,.92);display:grid;place-items:center;font-size:1.3rem;
  box-shadow:0 6px 18px -8px rgba(0,0,0,.5);transition:.2s;z-index:2;color:var(--ink);
}
.modal-close:hover{background:var(--gold);transform:rotate(90deg)}
.modal-media{aspect-ratio:16/8;background:linear-gradient(140deg,#dbe3ea,#c3cfd9)}
.modal-media img{width:100%;height:100%;object-fit:cover}
.modal-content{padding:1.9rem 2rem 2.2rem}
.modal-content .price{font-size:2rem;margin-bottom:.4rem}
.modal-content h3{font-size:1.4rem;margin-bottom:.5rem;letter-spacing:-.02em}
.modal-content .loc{margin-bottom:1.3rem}
.modal-specs{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:.8rem;margin-bottom:1.5rem;
}
.modal-specs div{
  background:var(--cream);border:1.5px solid var(--line);border-radius:12px;padding:.8rem .9rem;text-align:center;
}
.modal-specs b{display:block;font-size:1.1rem;color:var(--navy)}
.modal-specs span{font-size:.72rem;text-transform:uppercase;letter-spacing:.1em;color:var(--muted);font-weight:700}
.modal-content p.desc{color:var(--muted);font-size:.95rem;margin-bottom:1.4rem}
.tag-row{display:flex;flex-wrap:wrap;gap:.5rem;margin-bottom:1.7rem}
.tag{
  padding:.35rem .8rem;border-radius:999px;font-size:.78rem;font-weight:600;
  background:rgba(216,162,74,.14);color:var(--gold-dark);border:1px solid rgba(216,162,74,.32);
}
.modal-actions{display:flex;gap:.7rem;flex-wrap:wrap}

/* ---------- REVEAL ON SCROLL ---------- */
.reveal{opacity:0;transform:translateY(22px);transition:opacity .7s ease,transform .7s ease}
.reveal.in{opacity:1;transform:none}

/* ---------- RESPONSIVE ---------- */
@media (max-width:980px){
  .search-card{grid-template-columns:1fr 1fr}
  .search-card .btn{grid-column:1/-1}
  .filter-bar{grid-template-columns:1fr 1fr}
  .about-grid,.contact-grid{grid-template-columns:1fr;gap:2.5rem}
  .about-media .stat-card{right:1rem;bottom:-1.2rem}
  .foot-grid{grid-template-columns:1fr 1fr}
  .nav-links{
    position:fixed;inset:0 0 auto 0;top:0;padding:6rem 2rem 2.5rem;
    background:var(--navy);flex-direction:column;gap:1.3rem;margin:0;
    transform:translateY(-110%);transition:transform .38s cubic-bezier(.3,.9,.3,1);
    box-shadow:0 30px 60px -20px rgba(0,0,0,.5);z-index:-1;
  }
  .nav-links.open{transform:none}
  .nav-links a{color:#fff !important;font-size:1.05rem}
  .nav-cta{display:none}
  .menu-toggle{display:grid}
  .site-header.scrolled .nav-links a{color:#fff}
}
@media (max-width:620px){
  section{padding:3.8rem 0}
  .hero{padding-top:7.5rem;min-height:auto}
  .search-card,.filter-bar,.form-row{grid-template-columns:1fr}
  .search-card .btn{grid-column:auto}
  .hero-actions{flex-direction:column;align-items:stretch}
  .hero-actions .btn{width:100%}
  .form-card{padding:1.4rem}
  .modal-content{padding:1.4rem}
  .foot-grid{grid-template-columns:1fr;gap:2rem}
  .about-media .stat-card{position:static;margin-top:1rem;justify-content:space-around}
  .modal-media{aspect-ratio:16/10}
}
@media (prefers-reduced-motion:reduce){
  *{animation-duration:.01ms !important;transition-duration:.01ms !important;scroll-behavior:auto !important}
}
</style>
</head>
<body>

<!-- ================= HEADER ================= -->
<header class="site-header" id="header">
  <div class="container nav-wrap">
    <a href="#top" class="logo" aria-label="AlphaMobile Houses home">
      <span class="logo-mark">α</span>
      <span class="logo-text"><b>AlphaMobile</b><span>Houses</span></span>
    </a>

    <nav class="nav-links" id="navLinks">
      <a href="#listings">Listings</a>
      <a href="#why">Why Us</a>
      <a href="#about">About</a>
      <a href="#reviews">Reviews</a>
      <a href="#contact">Contact</a>
    </nav>

    <div class="nav-cta">
      <a href="#contact" class="btn btn-primary">Book a Viewing</a>
    </div>

    <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu" aria-expanded="false">
      <span></span>
    </button>
  </div>
</header>

<!-- ================= HERO ================= -->
<section class="hero" id="top">
  <div class="container">
    <div class="hero-inner">
      <span class="eyebrow"><span class="dot"></span>Trusted since 2009</span>
      <h1>Find your <em>perfect</em> mobile home — without the wait.</h1>
      <p>
        AlphaMobile Houses connects you with inspected, move-in-ready mobile, modular and tiny homes
        across the region. Transparent pricing, verified titles, and a team that handles the paperwork for you.
      </p>

      <div class="hero-actions">
        <a href="#listings" class="btn btn-primary">Browse Listings</a>
        <a href="#contact" class="btn btn-ghost">Talk to an Advisor</a>
      </div>

      <!-- Search -->
      <form class="search-card" id="heroSearch" role="search">
        <div class="field">
          <label for="heroKeyword">Location or keyword</label>
          <input type="text" id="heroKeyword" placeholder="e.g. Austin, Tiny Home…">
        </div>
        <div class="field">
          <label for="heroType">Home type</label>
          <select id="heroType">
            <option value="">All types</option>
            <option>Mobile Home</option>
            <option>Modular Home</option>
            <option>Tiny Home</option>
            <option>Double-Wide</option>
          </select>
        </div>
        <div class="field">
          <label for="heroPrice">Max price</label>
          <select id="heroPrice">
            <option value="9999999">Any price</option>
            <option value="80000">Up to $80,000</option>
            <option value="120000">Up to $120,000</option>
            <option value="180000">Up to $180,000</option>
            <option value="250000">Up to $250,000</option>
          </select>
        </div>
        <button type="submit" class="btn btn-dark">Search</button>
      </form>
    </div>
  </div>
</section>

<!-- ================= LISTINGS ================= -->
<section id="listings">
  <div class="container">
    <div class="sec-head reveal">
      <span class="kicker">Available Now</span>
      <h2>Featured homes on the market</h2>
      <p>Every listing is inspected, title-verified, and ready for a walkthrough. New homes added weekly.</p>
    </div>

    <div class="filter-bar reveal">
      <div class="field">
        <label for="fKeyword">Search</label>
        <input type="text" id="fKeyword" placeholder="Search by city, name or feature…">
      </div>
      <div class="field">
        <label for="fType">Type</label>
        <select id="fType">
          <option value="">All types</option>
          <option>Mobile Home</option>
          <option>Modular Home</option>
          <option>Tiny Home</option>
          <option>Double-Wide</option>
        </select>
      </div>
      <div class="field">
        <label for="fPrice">Max price</label>
        <select id="fPrice">
          <option value="9999999">Any price</option>
          <option value="80000">Up to $80,000</option>
          <option value="120000">Up to $120,000</option>
          <option value="180000">Up to $180,000</option>
          <option value="250000">Up to $250,000</option>
        </select>
      </div>
      <div class="field">
        <label for="fSort">Sort by</label>
        <select id="fSort">
          <option value="featured">Featured</option>
          <option value="low">Price: Low to High</option>
          <option value="high">Price: High to Low</option>
          <option value="size">Largest first</option>
        </select>
      </div>
    </div>

    <div class="results-line">
      <span id="resultCount">Showing all homes</span>
      <button class="btn btn-outline" id="resetBtn" style="padding:.55rem 1.1rem;font-size:.82rem">Reset filters</button>
    </div>

    <div class="grid" id="listingGrid"></div>
  </div>
</section>

<!-- ================= WHY US ================= -->
<section class="features" id="why">
  <div class="container">
    <div class="sec-head reveal">
      <span class="kicker" style="color:#f0c67e">Why AlphaMobile</span>
      <h2>Buying a manufactured home, made simple</h2>
      <p>We remove the guesswork — from financing to transport to setup on your lot.</p>
    </div>

    <div class="feat-grid">
      <div class="feat reveal">
        <div class="feat-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="m9 12 2 2 4-4"/></svg>
        </div>
        <h3>Inspected &amp; Certified</h3>
        <p>Every home passes a 60-point structural and systems inspection before it reaches the market.</p>
      </div>

      <div class="feat reveal">
        <div class="feat-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
        </div>
        <h3>Financing Options</h3>
        <p>Chattel loans, land-home packages and rent-to-own plans — with pre-approval in 24 hours.</p>
      </div>

      <div class="feat reveal">
        <div class="feat-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="1" y="6" width="15" height="12" rx="2"/><path d="M16 10h3l4 4v4h-7z"/><circle cx="6" cy="18" r="2"/><circle cx="18" cy="18" r="2"/></svg>
        </div>
        <h3>Delivery &amp; Setup</h3>
        <p>Licensed transport, foundation leveling, utility hookups and skirting — handled end to end.</p>
      </div>

      <div class="feat reveal">
        <div class="feat-icon">
          <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><path d="M14 2v6h6M9 15l2 2 4-4"/></svg>
        </div>
        <h3>Clean Titles, Always</h3>
        <p>Our title team verifies liens and ownership so closing day is never a surprise.</p>
      </div>
    </div>
  </div>
</section>

<!-- ================= ABOUT ================= -->
<section id="about">
  <div class="container about-grid">
    <div class="about-media reveal">
      <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1000&q=80"
           alt="Bright interior of a modern manufactured home" loading="lazy">
      <div class="stat-card">
        <div><b>1,400+</b><span>Homes Sold</span></div>
        <div><b>16</b><span>Years</span></div>
      </div>
    </div>

    <div class="about-copy reveal">
      <span class="kicker">Who We Are</span>
      <h2>A family-run dealer with big-company reach</h2>
      <p>
        AlphaMobile Houses started in 2009 with three lots and a single truck. Today we operate across
        four states, partnering with the region's most trusted manufacturers to deliver quality homes
        at prices that still make sense.
      </p>
      <p>
        We don't push inventory — we match families, retirees and first-time buyers with the home
        that actually fits their land, budget and life.
      </p>

      <ul class="check-list">
        <li>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>
          No-pressure walkthroughs, in person or virtual
        </li>
        <li>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>
          Transparent, all-in pricing — no hidden fees
        </li>
        <li>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>
          12-month structural warranty on every home
        </li>
        <li>
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 6 9 17l-5-5"/></svg>
          Bilingual advisors and dedicated closing support
        </li>
      </ul>

      <a href="#contact" class="btn btn-dark">Schedule a Consultation</a>
    </div>
  </div>
</section>

<!-- ================= TESTIMONIALS ================= -->
<section id="reviews" style="background:#fff;border-block:1.5px solid var(--line)">
  <div class="container">
    <div class="sec-head center reveal">
      <span class="kicker">Reviews</span>
      <h2>Families who found their home</h2>
      <p>4.9 out of 5 average across 380+ verified reviews.</p>
    </div>

    <div class="testi-grid">
      <div class="testi reveal">
        <div class="stars">★★★★★</div>
        <p>"We looked at six dealers before AlphaMobile. They were the only ones who explained the land requirements up front. Delivery was on time and the setup crew was spotless."</p>
        <div class="person">
          <div class="avatar">MR</div>
          <div><b>Marcus &amp; Renee T.</b><span>Double-Wide · Cedar Park, TX</span></div>
        </div>
      </div>

      <div class="testi reveal">
        <div class="stars">★★★★★</div>
        <p>"I'm 68 and this was my first solo purchase in decades. My advisor walked me through the title work twice without ever making me feel rushed. Genuinely kind people."</p>
        <div class="person">
          <div class="avatar">DL</div>
          <div><b>Doris Langley</b><span>Tiny Home · Mesa, AZ</span></div>
        </div>
      </div>

      <div class="testi reveal">
        <div class="stars">★★★★★</div>
        <p>"Pre-approval took a day, closing took three weeks. They even coordinated the utility hookups with the county. I moved in before the school year started — that mattered to us."</p>
        <div class="person">
          <div class="avatar">AK</div>
          <div><b>Amara Kone</b><span>Modular Home · Round Rock, TX</span></div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ================= CONTACT ================= -->
<section class="contact" id="contact">
  <div class="container contact-grid">
    <div class="contact-info reveal">
      <span class="kicker">Get In Touch</span>
      <h2>Book a viewing or ask us anything</h2>
      <p>Tell us what you're looking for and a home advisor will reply within one business day — no call centers, no bots.</p>

      <div class="info-item">
        <div class="info-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6A19.8 19.8 0 0 1 2.1 4.2 2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1 1 .4 1.9.7 2.8a2 2 0 0 1-.5 2.1L8.1 9.9a16 16 0 0 0 6 6l1.3-1.3a2 2 0 0 1 2.1-.5c.9.3 1.8.6 2.8.7a2 2 0 0 1 1.7 2z"/></svg>
        </div>
        <div><b>Phone</b><a href="tel:+15125550188">(512) 555-0188</a></div>
      </div>

      <div class="info-item">
        <div class="info-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="m2 7 10 6 10-6"/></svg>
        </div>
        <div><b>Email</b><a href="mailto:hello@alphamobilehouses.com">hello@alphamobilehouses.com</a></div>
      </div>

      <div class="info-item">
        <div class="info-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0z"/><circle cx="12" cy="10" r="3"/></svg>
        </div>
        <div><b>Show Lot</b><span>4820 Prairie View Rd, Austin, TX 78745</span></div>
      </div>

      <div class="info-item">
        <div class="info-icon">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2"/></svg>
        </div>
        <div><b>Hours</b><span>Mon–Sat · 9:00am – 6:00pm</span></div>
      </div>
    </div>

    <div class="form-card reveal">
      <form id="contactForm" novalidate>
        <div class="form-row">
          <div class="field">
            <label for="cName">Full name *</label>
            <input type="text" id="cName" name="name" placeholder="Jane Doe" required>
          </div>
          <div class="field">
            <label for="cPhone">Phone</label>
            <input type="tel" id="cPhone" name="phone" placeholder="(512) 555-0000">
          </div>
        </div>

        <div class="field">
          <label for="cEmail">Email address *</label>
          <input type="email" id="cEmail" name="email" placeholder="jane@example.com" required>
        </div>

        <div class="form-row">
          <div class="field">
            <label for="cInterest">I'm interested in</label>
            <select id="cInterest" name="interest">
              <option>Buying a home</option>
              <option>Booking a viewing</option>
              <option>Financing options</option>
              <option>Selling / trade-in</option>
              <option>Something else</option>
            </select>
          </div>
          <div class="field">
            <label for="cBudget">Budget range</label>
            <select id="cBudget" name="budget">
              <option>Under $80,000</option>
              <option>$80,000 – $120,000</option>
              <option>$120,000 – $180,000</option>
              <option>$180,000+</option>
            </select>
          </div>
        </div>

        <div class="field">
          <label for="cMsg">Message</label>
          <textarea id="cMsg" name="message" placeholder="Tell us about the home you're looking for…"></textarea>
        </div>

        <button type="submit" class="btn btn-primary">Send Message</button>
        <div class="form-success" id="formSuccess">
          ✓ Thanks! Your message has been sent — an advisor will reply within one business day.
        </div>
        <p class="form-note">By submitting you agree to be contacted about your enquiry. We never share your data.</p>
      </form>
    </div>
  </div>
</section>

<!-- ================= FOOTER ================= -->
<footer>
  <div class="container">
    <div class="foot-grid">
      <div class="foot-brand">
        <a href="#top" class="logo">
          <span class="logo-mark">α</span>
          <span class="logo-text"><b>AlphaMobile</b><span>Houses</span></span>
        </a>
        <p>Quality mobile, modular and tiny homes across the Southwest — inspected, financed, delivered and set up by people who answer the phone.</p>
        <div class="socials">
          <a href="#" aria-label="Facebook"><svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor"><path d="M14 9h3V6h-3c-2.2 0-4 1.8-4 4v2H8v3h2v7h3v-7h3l1-3h-4v-2c0-.6.4-1 1-1z"/></svg></a>
          <a href="#" aria-label="Instagram"><svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.5" cy="6.5" r="1" fill="currentColor" stroke="none"/></svg></a>
          <a href="#" aria-label="YouTube"><svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor"><path d="M22 12s0-3.5-.45-5.2a2.8 2.8 0 0 0-2-2C17.85 4.3 12 4.3 12 4.3s-5.85 0-7.55.5a2.8 2.8 0 0 0-2 2C2 8.5 2 12 2 12s0 3.5.45 5.2a2.8 2.8 0 0 0 2 2c1.7.5 7.55.5 7.55.5s5.85 0 7.55-.5a2.8 2.8 0 0 0 2-2C22 15.5 22 12 22 12zM10 15.5v-7l6 3.5-6 3.5z"/></svg></a>
        </div>
      </div>

      <div class="foot-col">
        <h4>Explore</h4>
        <ul>
          <li><a href="#listings">All Listings</a></li>
          <li><a href="#listings">New Arrivals</a></li>
          <li><a href="#listings">Tiny Homes</a></li>
          <li><a href="#listings">Double-Wides</a></li>
        </ul>
      </div>

      <div class="foot-col">
        <h4>Company</h4>
        <ul>
          <li><a href="#about">About Us</a></li>
          <li><a href="#why">Why AlphaMobile</a></li>
          <li><a href="#reviews">Reviews</a></li>
          <li><a href="#contact">Careers</a></li>
        </ul>
      </div>

      <div class="foot-col">
        <h4>Support</h4>
        <ul>
          <li><a href="#contact">Contact Us</a></li>
          <li><a href="#contact">Financing</a></li>
          <li><a href="#contact">Warranty</a></li>
          <li><a href="#contact">FAQ</a></li>
        </ul>
      </div>
    </div>

    <div class="foot-bottom">
      <span>© <span id="year"></span> AlphaMobile Houses. All rights reserved.</span>
      <span><a href="#">Privacy Policy</a> · <a href="#">Terms of Service</a> · <a href="#">Licenses</a></span>
    </div>
  </div>
</footer>

<!-- ================= MODAL ================= -->
<div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
  <div class="modal-box">
    <button class="modal-close" id="modalClose" aria-label="Close">&times;</button>
    <div class="modal-media"><img id="modalImg" src="" alt=""></div>
    <div class="modal-content">
      <div class="price" id="modalPrice"></div>
      <h3 id="modalTitle"></h3>
      <div class="loc" id="modalLoc"></div>
      <div class="modal-specs" id="modalSpecs"></div>
      <p class="desc" id="modalDesc"></p>
      <div class="tag-row" id="modalTags"></div>
      <div class="modal-actions">
        <a href="#contact" class="btn btn-primary" id="modalCta">Book a Viewing</a>
        <a href="tel:+15125550188" class="btn btn-outline">Call (512) 555-0188</a>
      </div>
    </div>
  </div>
</div>

<script>
/* ============================================================
   DATA
   ============================================================ */
const LISTINGS = [
  {
    id: 1,
    name: 'The Aspen',
    type: 'Mobile Home',
    price: 89000,
    beds: 3, baths: 2, sqft: 1450,
    location: 'Willow Creek Park, Austin, TX',
    badge: 'New', badgeClass: 'new',
    img: 'https://images.unsplash.com/photo-1568605114967-8130f3a36994?auto=format&fit=crop&w=900&q=80',
    desc: 'A bright, open-plan single-wide with vaulted ceilings and a fully upgraded kitchen. Energy-rated windows keep summer bills low, and the covered porch faces west for evening shade.',
    tags: ['Vaulted Ceilings', 'New Roof 2024', 'Central A/C', 'Covered Porch', 'Pet Friendly Park']
  },
  {
    id: 2,
    name: 'Cedar Ridge Modular',
    type: 'Modular Home',
    price: 187500,
    beds: 4, baths: 2.5, sqft: 2180,
    location: 'Cedar Ridge Estates, Round Rock, TX',
    badge: 'Featured', badgeClass: '',
    img: 'https://images.unsplash.com/photo-1570129477492-45c003edd2be?auto=format&fit=crop&w=900&q=80',
    desc: 'Our most popular modular floor plan. Site-built feel with 9ft ceilings, a real wood-burning fireplace, and a two-car carport. Sits on a permanent foundation — qualifies for conventional lending.',
    tags: ['Permanent Foundation', 'Fireplace', 'Two-Car Carport', 'Walk-In Closet', 'Laundry Room']
  },
  {
    id: 3,
    name: 'The Drifter',
    type: 'Tiny Home',
    price: 62500,
    beds: 1, baths: 1, sqft: 420,
    location: 'Sunset Mesa, Mesa, AZ',
    badge: 'Hot', badgeClass: '',
    img: 'https://images.unsplash.com/photo-1583608205776-bfd35f0d9f83?auto=format&fit=crop&w=900&q=80',
    desc: 'Minimalist tiny home on a welded steel trailer, fully off-grid capable. Solar-ready prewire, composting toilet, and a clever fold-away dining nook that seats four.',
    tags: ['Off-Grid Ready', 'Solar Prewired', 'Tankless Water', 'Fold-Away Dining', 'Tow Ready']
  },
  {
    id: 4,
    name: 'Magnolia Double-Wide',
    type: 'Double-Wide',
    price: 132000,
    beds: 3, baths: 2, sqft: 1680,
    location: 'Pecan Grove, Kyle, TX',
    badge: '',
    img: 'https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=900&q=80',
    desc: 'Spacious double-wide with a split-bedroom layout for privacy. Primary suite includes a soaking tub, dual vanity and a walk-in closet large enough for two seasons of wardrobe.',
    tags: ['Split Layout', 'Soaking Tub', 'Dual Vanity', 'Kitchen Island', 'Storage Shed']
  },
  {
    id: 5,
    name: 'The Harbor',
    type: 'Mobile Home',
    price: 74500,
    beds: 2, baths: 2, sqft: 1120,
    location: 'Lakeview Community, San Marcos, TX',
    badge: 'Price Drop', badgeClass: 'sold',
    img: 'https://images.unsplash.com/photo-1600596542815-ffad4c1539a9?auto=format&fit=crop&w=900&q=80',
    desc: 'A tidy, well-maintained two-bedroom that has been in the same family for a decade. Fresh interior paint, new laminate flooring throughout, and a large fenced yard.',
    tags: ['Fenced Yard', 'New Flooring', 'Fresh Paint', 'Shed Included', 'Quiet Street']
  },
  {
    id: 6,
    name: 'Skyline Modular',
    type: 'Modular Home',
    price: 224000,
    beds: 4, baths: 3, sqft: 2450,
    location: 'Highland Oaks, Georgetown, TX',
    badge: 'Featured', badgeClass: '',
    img: 'https://images.unsplash.com/photo-1613490493576-7fde63acd811?auto=format&fit=crop&w=900&q=80',
    desc: 'Our flagship model. Two-story modular with a bonus loft, chef\'s kitchen with quartz counters, and a screened-in back porch. Delivered and set on your lot within 90 days.',
    tags: ['Two Story', 'Quartz Counters', 'Bonus Loft', 'Screened Porch', '90-Day Delivery']
  },
  {
    id: 7,
    name: 'The Nook',
    type: 'Tiny Home',
    price: 48900,
    beds: 1, baths: 1, sqft: 320,
    location: 'AlphaMobile Show Lot, Austin, TX',
    badge: 'New', badgeClass: 'new',
    img: 'https://images.unsplash.com/photo-1449844908441-8829872d2607?auto=format&fit=crop&w=900&q=80',
    desc: 'Our entry-level tiny home — perfect as a guest house, home office, or a debt-free first step. Surprisingly roomy with a queen loft and a full-size shower.',
    tags: ['Queen Loft', 'Full Shower', 'Compact Kitchen', 'Guest House Ready', 'Low Maintenance']
  },
  {
    id: 8,
    name: 'Willow Creek Double-Wide',
    type: 'Double-Wide',
    price: 158000,
    beds: 4, baths: 2, sqft: 1920,
    location: 'Willow Creek Park, Austin, TX',
    badge: '',
    img: 'https://images.unsplash.com/photo-1512918728675-ed5a9ecdebfd?auto=format&fit=crop&w=900&q=80',
    desc: 'Family-sized double-wide with an open living and dining area that flows onto a large deck. Kids\' bedrooms share a Jack-and-Jill bath, and there\'s a dedicated mudroom off the side entrance.',
    tags: ['Large Deck', 'Jack & Jill Bath', 'Mudroom', 'Open Plan', 'Family Park']
  }
];

/* ============================================================
   HELPERS
   ============================================================ */
const $ = (sel) => document.querySelector(sel);
const money = (n) => '$' + n.toLocaleString('en-US');

const ICONS = {
  bed: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 20v-8a2 2 0 0 1 2-2h16a2 2 0 0 1 2 2v8"/><path d="M2 16h20M6 10V6h12v4"/></svg>',
  bath: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12h16v3a5 5 0 0 1-5 5H9a5 5 0 0 1-5-5z"/><path d="M6 12V5a2 2 0 0 1 4 0"/></svg>',
  area: '<svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 3h7v7H3zM14 3h7v7h-7zM3 14h7v7H3zM14 14h7v7h-7z"/></svg>',
  pin: '<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M20 10c0 6-8 12-8 12s-8-6-8-12a8 8 0 0 1 16 0z"/><circle cx="12" cy="10" r="3"/></svg>'
};

/* ============================================================
   RENDER LISTINGS
   ============================================================ */
const grid = $('#listingGrid');
const resultCount = $('#resultCount');

function cardHTML(h) {
  return `
    <article class="card" data-id="${h.id}">
      <div class="card-media">
        ${h.badge ? `<span class="badge ${h.badgeClass}">${h.badge}</span>` : ''}
        <span class="type-chip">${h.type}</span>
        <img src="${h.img}" alt="${h.name} — ${h.type} in ${h.location}" loading="lazy"
             onerror="this.style.opacity=0">
      </div>
      <div class="card-body">
        <div class="price">${money(h.price)} <small>USD</small></div>
        <h3>${h.name}</h3>
        <div class="loc">${ICONS.pin}<span>${h.location}</span></div>
        <div class="specs">
          <span>${ICONS.bed}${h.beds} Beds</span>
          <span>${ICONS.bath}${h.baths} Baths</span>
          <span>${ICONS.area}${h.sqft.toLocaleString()} sqft</span>
        </div>
        <button class="btn btn-outline view-btn" data-id="${h.id}">View Details</button>
      </div>
    </article>`;
}

function render(list) {
  if (!list.length) {
    grid.innerHTML = `
      <div class="empty">
        <strong>No homes match those filters</strong>
        Try widening your price range or clearing the search field.
      </div>`;
    resultCount.innerHTML = 'No results';
    return;
  }

  grid.innerHTML = list.map(cardHTML).join('');
  resultCount.innerHTML = `Showing <b>${list.length}</b> of <b>${LISTINGS.length}</b> available homes`;

  // stagger animation
  [...grid.children].forEach((el, i) => {
    el.style.animationDelay = (i * 45) + 'ms';
  });

  grid.querySelectorAll('.view-btn').forEach(btn => {
    btn.addEventListener('click', () => openModal(+btn.dataset.id));
  });
}

/* ============================================================
   FILTERS
   ============================================================ */
const fKeyword = $('#fKeyword');
const fType = $('#fType');
const fPrice = $('#fPrice');
const fSort = $('#fSort');

function applyFilters() {
  const kw = fKeyword.value.trim().toLowerCase();
  const type = fType.value;
  const max = +fPrice.value;
  const sort = fSort.value;

  let out = LISTINGS.filter(h => {
    const hay = (h.name + ' ' + h.location + ' ' + h.type + ' ' + h.tags.join(' ')).toLowerCase();
    return (!kw || hay.includes(kw))
      && (!type || h.type === type)
      && h.price <= max;
  });

  if (sort === 'low') out.sort((a, b) => a.price - b.price);
  if (sort === 'high') out.sort((a, b) => b.price - a.price);
  if (sort === 'size') out.sort((a, b) => b.sqft - a.sqft);

  render(out);
}

[fKeyword, fType, fPrice, fSort].forEach(el => {
  el.addEventListener('input', applyFilters);
  el.addEventListener('change', applyFilters);
});

$('#resetBtn').addEventListener('click', () => {
  fKeyword.value = ''; fType.value = ''; fPrice.value = '9999999'; fSort.value = 'featured';
  applyFilters();
});

/* Hero search → push into the listings filters */
$('#heroSearch').addEventListener('submit', (e) => {
  e.preventDefault();
  fKeyword.value = $('#heroKeyword').value.trim();
  fType.value = $('#heroType').value;
  fPrice.value = $('#heroPrice').value;
  applyFilters();
  document.getElementById('listings').scrollIntoView({ behavior: 'smooth' });
});

/* ============================================================
   MODAL
   ============================================================ */
const modal = $('#modal');

function openModal(id) {
  const h = LISTINGS.find(x => x.id === id);
  if (!h) return;

  $('#modalImg').src = h.img;
  $('#modalImg').alt = h.name + ' — ' + h.type;
  $('#modalPrice').textContent = money(h.price) + ' USD';
  $('#modalTitle').textContent = h.name;
  $('#modalLoc').innerHTML = ICONS.pin + '<span>' + h.location + ' · ' + h.type + '</span>';
  $('#modalSpecs').innerHTML = `
    <div><b>${h.beds}</b><span>Bedrooms</span></div>
    <div><b>${h.baths}</b><span>Bathrooms</span></div>
    <div><b>${h.sqft.toLocaleString()}</b><span>Sq Ft</span></div>
    <div><b>${money(Math.round(h.price / h.sqft))}</b><span>Per Sq Ft</span></div>`;
  $('#modalDesc').textContent = h.desc;
  $('#modalTags').innerHTML = h.tags.map(t => `<span class="tag">${t}</span>`).join('');

  modal.classList.add('open');
  document.body.style.overflow = 'hidden';
  $('#modalClose').focus();
}

function closeModal() {
  modal.classList.remove('open');
  document.body.style.overflow = '';
}

$('#modalClose').addEventListener('click', closeModal);
modal.addEventListener('click', (e) => { if (e.target === modal) closeModal(); });
document.addEventListener('keydown', (e) => { if (e.key === 'Escape') closeModal(); });
$('#modalCta').addEventListener('click', closeModal);

/* ============================================================
   HEADER / NAV
   ============================================================ */
const header = $('#header');
const navLinks = $('#navLinks');
const menuToggle = $('#menuToggle');

window.addEventListener('scroll', () => {
  header.classList.toggle('scrolled', window.scrollY > 40);
}, { passive: true });

menuToggle.addEventListener('click', () => {
  const open = navLinks.classList.toggle('open');
  menuToggle.setAttribute('aria-expanded', open);
  document.body.style.overflow = open ? 'hidden' : '';
});

navLinks.querySelectorAll('a').forEach(a => {
  a.addEventListener('click', () => {
    navLinks.classList.remove('open');
    menuToggle.setAttribute('aria-expanded', 'false');
    document.body.style.overflow = '';
  });
});

/* ============================================================
   CONTACT FORM
   ============================================================ */
const form = $('#contactForm');
const success = $('#formSuccess');

form.addEventListener('submit', (e) => {
  e.preventDefault();
  let valid = true;

  const name = $('#cName');
  const email = $('#cEmail');

  [name, email].forEach(el => el.classList.remove('err'));

  if (!name.value.trim()) { name.classList.add('err'); valid = false; }
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]{2,}$/.test(email.value.trim())) {
    email.classList.add('err'); valid = false;
  }

  if (!valid) {
    success.classList.remove('show');
    return;
  }

  // Simulated submission
  const btn = form.querySelector('button[type="submit"]');
  const original = btn.textContent;
  btn.textContent = 'Sending…';
  btn.disabled = true;

  setTimeout(() => {
    btn.textContent = original;
    btn.disabled = false;
    form.reset();
    success.classList.add('show');
    success.scrollIntoView({ behavior: 'smooth', block: 'center' });
  }, 900);
});

/* ============================================================
   REVEAL ON SCROLL
   ============================================================ */
const io = new IntersectionObserver((entries) => {
  entries.forEach(en => {
    if (en.isIntersecting) {
      en.target.classList.add('in');
      io.unobserve(en.target);
    }
  });
}, { threshold: 0.14, rootMargin: '0px 0px -40px 0px' });

document.querySelectorAll('.reveal').forEach(el => io.observe(el));

/* ============================================================
   INIT
   ============================================================ */
$('#year').textContent = new Date().getFullYear();
render(LISTINGS);
</script>
</body>
</html>
