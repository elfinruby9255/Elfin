# Aarna Birthday
[README.txt](https://github.com/user-attachments/files/37064448/README.txt)


Uploading DigiBouquet.mp4…

<img width="756" height="1344" alt="aarna-collage" src="https://github.com/user-attachments/assets/20e29428-3b54-48bd-ba59-a0d9048dbc1d" />
[Shrinkhal-Divine.mp3](https://github.com/user-attachments/files/37064450/Shrinkhal-Divine.mp3)[README.txt](https://github.com/user-attachments/files/37064451/README.txt)


[index.html](https://github.com/user-attachments/files/37064452/index.html)<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#f8eee7">
<title>A little birthday surprise for Aarna</title>
<style>
:root{--paper:#f8eee7;--ink:#603a39;--rose:#bd7880;--pink:#f8d9dc;--plum:#704b69}
*{box-sizing:border-box}
html,body{margin:0;min-height:100%;font-family:Georgia,"Times New Roman",serif}
body{overflow-x:hidden;background:var(--paper);color:var(--ink)}
button{font:inherit}
.page{position:relative;min-height:100svh;min-height:100dvh;padding:clamp(16px,4vw,28px) 16px 26px;display:flex;flex-direction:column;align-items:center;isolation:isolate;overflow:hidden;background:radial-gradient(ellipse at 50% 42%,rgba(255,255,255,.5),transparent 60%),repeating-linear-gradient(0deg,rgba(120,75,65,.018) 0 1px,transparent 1px 4px),var(--paper)}
.page:before{content:"";position:absolute;inset:9px;border:1px solid rgba(130,76,73,.28);border-radius:15px;pointer-events:none;z-index:-1}
.flowers{position:absolute;inset:0;pointer-events:none;z-index:-1;opacity:.88}
.flower{position:absolute;color:#a96d83;font-size:clamp(28px,8vw,52px);filter:drop-shadow(0 2px 2px #d7b3aa)}
.f1{top:12px;left:-7px;transform:rotate(-22deg)}.f2{top:26px;right:-5px;transform:rotate(20deg)}.f3{bottom:20px;left:-8px;transform:rotate(18deg)}.f4{bottom:70px;right:-8px;transform:rotate(-16deg)}
.vine{position:absolute;top:0;width:2px;height:125px;background:linear-gradient(#bd8b8c,transparent);opacity:.55}
.vine.left{left:34px}.vine.right{right:35px;height:105px}
h1{margin:clamp(28px,6vh,48px) 0 0;text-align:center;font-size:clamp(32px,10vw,52px);letter-spacing:.12em;line-height:1.02;font-weight:500}
.script{font-style:italic;color:var(--rose);font-size:clamp(44px,13vw,70px);line-height:.95;margin-top:2px;text-align:center}
.name{margin:14px 0 15px;font-size:clamp(13px,3.7vw,17px);letter-spacing:.24em;font-weight:bold;text-align:center}
.photo-wrap{position:relative;width:min(72vw,300px);aspect-ratio:.82;max-height:34svh;padding:8px;background:#fffaf5;border:1px solid #d5a2a0;box-shadow:0 7px 18px rgba(89,48,45,.17);transform:rotate(-1.2deg);cursor:pointer;transition:transform .25s}
.photo-wrap:active{transform:rotate(0) scale(.98)}
.photo-wrap img{width:100%;height:100%;display:block;object-fit:cover;object-position:54% 42%;border:1px solid #ead5cc}
.photo-wrap:after{content:"";position:absolute;top:-9px;left:50%;transform:translateX(-50%) rotate(-2deg);width:78px;height:18px;background:rgba(226,169,164,.72);box-shadow:0 1px 3px #b98a83}
.wish{max-width:340px;margin:17px 8px 12px;text-align:center;font-style:italic;font-size:clamp(15px,4.1vw,19px);line-height:1.43;color:#76504c}
.enter{appearance:none;border:1.5px solid var(--rose);background:rgba(255,232,228,.8);color:#824d51;border-radius:999px;padding:11px 40px;font:italic 22px Georgia,serif;box-shadow:inset 0 0 0 4px rgba(255,255,255,.42),0 3px 8px #d8b5ad;cursor:pointer;margin-top:2px}
.hint{font:10px Arial,sans-serif;letter-spacing:.12em;text-transform:uppercase;color:#a77b78;margin-top:10px}
.sheep-wrap{width:100%;display:flex;justify-content:center;align-items:center;margin:8px 0 0;min-height:46px;pointer-events:none}
.sheep-wrap img{display:block;width:76px;height:auto;max-height:65px;object-fit:contain;image-rendering:pixelated}
button:focus-visible{outline:3px solid #a85f6c;outline-offset:4px}

/* Garden page */
.garden{display:none;position:relative;min-height:100svh;min-height:100dvh;padding:clamp(26px,5vh,48px) 18px max(28px,env(safe-area-inset-bottom));overflow:hidden;isolation:isolate;background:#8f718c}
.garden.active{display:flex;flex-direction:column;align-items:center}
.garden:before{content:"";position:absolute;inset:0;background-image:url("images/fairy-garden.png");background-position:center center;background-size:cover;background-repeat:no-repeat;z-index:-2}
.garden:after{content:"";position:absolute;inset:8px;border:1px solid rgba(255,232,232,.7);border-radius:18px;pointer-events:none;z-index:4}
.garden-heading{color:#fff4f2;text-shadow:0 2px 8px #543b62;text-align:center;margin:0 0 8px;font-size:clamp(27px,7vw,38px);font-weight:normal;font-style:italic}
.garden-sub{color:#fff4f2;text-shadow:0 1px 6px #543b62;text-align:center;margin:0 0 clamp(24px,6vh,46px);font-size:14px;letter-spacing:.08em}
.garden-grid{width:min(100%,360px);display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:clamp(12px,3.5vw,18px);margin:auto 0;z-index:2}
.gift-button{aspect-ratio:1/1;min-height:0;min-width:0;border:2px solid rgba(255,231,232,.92);border-radius:24px;background:linear-gradient(145deg,rgba(255,244,239,.97),rgba(249,213,221,.94));box-shadow:0 8px 20px rgba(48,31,58,.25),inset 0 0 0 5px rgba(255,255,255,.42);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:9px;color:#754e69;cursor:pointer;position:relative;overflow:hidden;transition:transform .18s,box-shadow .18s}
.gift-button:before{content:"";position:absolute;inset:7px;border:1px solid rgba(191,126,151,.55);border-radius:17px;pointer-events:none}
.gift-button:after{content:"";position:absolute;top:0;left:50%;width:45px;height:14px;transform:translateX(-50%);background:#d98eaa;border-radius:0 0 10px 10px;opacity:.7}
.gift-button:active{transform:scale(.96);box-shadow:0 3px 9px rgba(48,31,58,.22)}
.gift-art{display:block;width:68%;height:65%;object-fit:contain;image-rendering:pixelated;z-index:1;filter:drop-shadow(0 3px 2px rgba(112,72,105,.14))}.gift-button:nth-child(2) .gift-art{width:78%}.gift-button:nth-child(3) .gift-art{width:82%}.gift-button:nth-child(4) .gift-art{width:55%}
.gift-label{font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:#805a70;z-index:1}
.garden-footer{color:#fff5f2;text-shadow:0 2px 6px #543b62;font-style:italic;margin:28px 0 0;text-align:center;font-size:15px;z-index:2}


/* Fairy memory garden — portrait-first scrapbook */
.memory-garden{display:none;position:relative;min-height:100svh;min-height:100dvh;overflow:hidden;isolation:isolate;padding:34px 15px max(42px,env(safe-area-inset-bottom));color:#62483d;background:
 radial-gradient(ellipse at 50% 0%,rgba(255,255,255,.62),transparent 55%),
 repeating-linear-gradient(0deg,rgba(111,76,50,.035) 0 1px,transparent 1px 4px),
 #ead8bd}
.memory-garden.active{display:block}
.memory-garden:before{content:"";position:absolute;inset:0;z-index:-2;background:linear-gradient(135deg,rgba(255,250,236,.25),rgba(164,119,78,.12)),url("images/fairy-garden.png") center/cover fixed;opacity:.19}
.memory-garden:after{content:"";position:absolute;inset:8px;border:1px solid rgba(129,91,65,.34);border-radius:18px;pointer-events:none;z-index:5}
.memory-head{position:relative;z-index:2;text-align:center;margin:12px auto 25px;max-width:330px}
.memory-head h2{font-size:clamp(27px,7vw,37px);font-weight:normal;font-style:italic;line-height:1.1;margin:0;color:#674a40;text-shadow:0 1px #fff7e9}
.memory-head p{margin:8px 0 0;font:11px Arial,sans-serif;letter-spacing:.18em;text-transform:uppercase;color:#99745e}
.memory-back{position:relative;z-index:7;display:block;margin:0 auto 16px;border:1px solid rgba(123,83,63,.45);background:rgba(255,248,235,.9);color:#765344;border-radius:30px;padding:8px 16px;font-size:13px}
.memory-vine{position:absolute;z-index:0;pointer-events:none;width:min(44vw,210px);height:auto;opacity:.95;filter:drop-shadow(0 4px 5px rgba(85,58,37,.12))}
.memory-vine.left{top:80px;left:-43px;transform:rotate(-7deg)}
.memory-vine.right{right:-55px;bottom:45px;transform:scaleX(-1) rotate(-10deg)}
.memory-grid{position:relative;z-index:2;width:min(100%,470px);margin:0 auto;display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:24px 13px;padding:8px 4px 35px}
.memory-card{position:relative;min-width:0;padding:8px 8px 19px;background:linear-gradient(145deg,#fffdf6,#f7ecda);border:1px solid rgba(157,125,94,.48);box-shadow:0 7px 15px rgba(83,56,39,.2),inset 0 0 0 3px rgba(255,255,255,.65);transform:rotate(var(--rest,0deg));animation:memorySway var(--cycle,9s) ease-in-out infinite;animation-delay:var(--delay,0s);transform-origin:50% 48%;will-change:transform,filter}
.memory-card:before{content:"";position:absolute;z-index:3;top:-8px;left:50%;width:49px;height:16px;transform:translateX(-50%) rotate(var(--tape,-3deg));background:rgba(221,187,139,.74);box-shadow:0 1px 3px rgba(84,58,39,.16)}
.memory-card:after{content:"";position:absolute;inset:5px 5px 16px;border:1px solid rgba(190,158,125,.28);pointer-events:none}
.memory-card img{display:block;position:relative;z-index:1;width:100%;aspect-ratio:4/5;object-fit:cover;object-position:center;border:1px solid #e2d1bc;background:#e8ddca;filter:saturate(.94) contrast(.98);backface-visibility:hidden}
.memory-card:nth-child(2n) img{object-position:50% 42%}
.memory-card:nth-child(5) img{object-position:50% 35%}
.memory-card:nth-child(7) img{object-position:50% 30%}
.memory-pin{position:absolute;z-index:4;top:-10px;right:13px;width:12px;height:12px;border-radius:50%;background:radial-gradient(circle at 35% 30%,#fff1c5,#bd8c4c 58%,#78512e);box-shadow:0 2px 3px #8e6d4d}
@keyframes memorySway{
  0%,16%,100%{transform:rotate(var(--rest,0deg));filter:brightness(1);opacity:1}
  20%,24%{transform:rotate(var(--rest,0deg)) scale(.988);filter:brightness(1.22);opacity:.78}
  28%{transform:rotate(var(--tilt,7deg));filter:brightness(1);opacity:1}
  52%{transform:rotate(var(--tilt,7deg));filter:brightness(1);opacity:1}
  56%,60%{transform:rotate(var(--tilt,7deg)) scale(.988);filter:brightness(1.2);opacity:.8}
  64%,88%{transform:rotate(var(--endtilt,-6deg));filter:brightness(1);opacity:1}
}
.memory-note{position:relative;z-index:2;text-align:center;margin:0 auto 12px;color:#8c6a54;font-style:italic;font-size:14px}
@media(min-width:520px){.memory-grid{gap:30px 20px}.memory-card{padding:10px 10px 22px}}
@media(max-width:360px){.memory-grid{gap:19px 9px;padding-left:2px;padding-right:2px}.memory-card{padding:6px 6px 15px}.memory-card:before{width:40px}}
@media(prefers-reduced-motion:reduce){.memory-card{animation:none!important;transform:rotate(var(--rest,0deg))}}

/* Butterflies with visibly flapping wings */
.flyer{position:absolute;z-index:1;width:26px;height:22px;pointer-events:none;animation:flyAcross var(--duration,9s) linear infinite;animation-delay:var(--delay,0s);left:-45px;top:var(--top,22%)}
.flyer .body{position:absolute;left:12px;top:5px;width:3px;height:14px;border-radius:4px;background:#7c527e;z-index:2}
.flyer .wing{position:absolute;top:1px;width:13px;height:12px;background:linear-gradient(135deg,#fff0fb,#d69ad7 70%);border:1px solid #986b9e;box-shadow:inset 0 0 0 2px rgba(255,255,255,.3)}
.flyer .left{left:0;border-radius:90% 15% 75% 20%;transform-origin:100% 70%;animation:flap .24s ease-in-out infinite alternate}
.flyer .right{right:0;border-radius:15% 90% 20% 75%;transform-origin:0 70%;animation:flap .24s ease-in-out infinite alternate-reverse}
@keyframes flap{from{transform:rotateY(8deg) scaleY(1)}to{transform:rotateY(72deg) scaleY(.72)}}
@keyframes flyAcross{0%{transform:translate(-8vw,0) rotate(-8deg)}25%{transform:translate(28vw,-22px) rotate(7deg)}50%{transform:translate(58vw,14px) rotate(-5deg)}75%{transform:translate(88vw,-18px) rotate(9deg)}100%{transform:translate(115vw,5px) rotate(-5deg)}}
.back{position:absolute;top:17px;left:20px;z-index:5;border:1px solid rgba(255,245,245,.75);background:rgba(255,240,239,.78);color:#704b69;border-radius:30px;padding:8px 14px;font-size:13px}
@media(max-height:760px){.garden{padding-top:38px}.garden-sub{margin-bottom:18px}.garden-grid{width:min(100%,330px);gap:12px}.gift-button{border-radius:19px}.garden-footer{margin-top:18px}}
@media(max-height:690px){h1{margin-top:18px}.name{margin:10px 0}.photo-wrap{width:min(65vw,245px);max-height:30svh}.wish{margin:12px 8px 8px}.script{font-size:clamp(40px,11vw,58px)}.sheep-wrap{min-height:34px}.sheep-wrap img{width:60px;max-height:48px}.garden{padding-top:48px}.garden-sub{margin-bottom:18px}.garden-grid{width:min(100%,340px);gap:12px}.gift-button{border-radius:19px}}
@media(max-width:380px){.garden{padding-left:14px;padding-right:14px}.garden-grid{width:min(100%,310px);gap:10px}.gift-button{border-radius:17px}.gift-art{width:64%;height:62%}.gift-label{font-size:10px}}
@media(prefers-reduced-motion:reduce){.flyer,.flyer .wing{animation:none!important}}

/* Bouquet surprise */
.bouquet-panel{display:none;position:fixed;inset:0;z-index:30;overflow-y:auto;padding:22px 16px 32px;background:radial-gradient(ellipse at top,rgba(255,235,240,.98),rgba(65,47,82,.98) 78%);color:#5d405d}
.bouquet-panel.active{display:flex;flex-direction:column;align-items:center}
.bouquet-card{width:min(100%,520px);margin:auto;padding:24px 18px;border:1px solid rgba(255,255,255,.8);border-radius:25px;background:rgba(255,248,246,.96);box-shadow:0 16px 45px rgba(20,12,34,.3);text-align:center}
.bouquet-card h2{margin:8px 0 8px;font-size:clamp(25px,7vw,34px);color:#81546f}
.bouquet-card p{margin:0 0 18px;line-height:1.55;color:#806579}
.bouquet-links{display:grid;gap:10px;margin:18px 0 22px}
.bouquet-link{display:block;padding:13px 14px;border:1px solid #e5b8c8;border-radius:14px;background:#fff0f3;color:#754b69;text-decoration:none;font-size:14px;overflow-wrap:anywhere;transition:transform .18s,background .18s}
.bouquet-link:hover{transform:translateY(-2px);background:#ffe3eb}
.bouquet-video{display:block;width:100%;max-height:420px;margin:12px auto 0;border-radius:16px;background:#211a29}
.bouquet-back{align-self:flex-start;border:1px solid rgba(255,255,255,.7);border-radius:20px;padding:9px 15px;background:rgba(255,248,246,.92);color:#754b69;cursor:pointer}
.bouquet-caption{font-style:italic;font-size:14px;margin-top:12px!important}


/* Birthday letter */
.letter-panel{display:none;position:fixed;inset:0;z-index:31;overflow-y:auto;padding:20px 14px 30px;background:radial-gradient(ellipse at top,rgba(255,239,243,.98),rgba(65,47,82,.98) 82%);color:#63475d}
.letter-panel.active{display:flex;flex-direction:column;align-items:center}
.letter-card{width:min(100%,650px);margin:auto;padding:clamp(20px,5vw,34px);border:1px solid rgba(255,255,255,.85);border-radius:24px;background:rgba(255,250,247,.97);box-shadow:0 16px 45px rgba(20,12,34,.3)}
.letter-card h2{margin:8px 0 22px;text-align:center;color:#87566f;font-size:clamp(24px,6vw,34px);line-height:1.25}
.letter-card p{font-family:Georgia,"Times New Roman",serif;font-size:clamp(15px,3.8vw,17px);line-height:1.8;margin:0 0 16px;white-space:normal}
.letter-card .letter-signoff{margin-top:20px;color:#87566f;font-style:italic}
.letter-back{align-self:flex-start;margin-bottom:14px;border:1px solid rgba(255,255,255,.7);border-radius:20px;padding:9px 15px;background:rgba(255,248,246,.92);color:#754b69;cursor:pointer}


/* Butterfly photo surprise */
.photo-panel{display:none;position:fixed;inset:0;z-index:32;overflow-y:auto;padding:18px 14px 28px;background:radial-gradient(ellipse at top,rgba(255,239,243,.98),rgba(65,47,82,.98) 82%);align-items:center;flex-direction:column}
.photo-panel.active{display:flex}
.photo-panel img{display:block;width:min(100%,520px);height:auto;max-height:calc(100dvh - 90px);object-fit:contain;margin:auto;border:8px solid rgba(255,250,247,.96);border-radius:8px;box-shadow:0 16px 45px rgba(20,12,34,.35)}
.photo-back{align-self:flex-start;margin-bottom:12px;border:1px solid rgba(255,255,255,.7);border-radius:20px;padding:9px 15px;background:rgba(255,248,246,.92);color:#754b69;cursor:pointer}

</style>
</head>
<body>
<audio id="gardenMusic" preload="auto" src="Shrinkhal-Divine.mp3"></audio>
<main class="page" id="intro">
  <div class="flowers" aria-hidden="true">
    <span class="vine left"></span><span class="vine right"></span>
    <span class="flower f1">✿</span><span class="flower f2">❀</span>
    <span class="flower f3">✿</span><span class="flower f4">❀</span>
  </div>
  <h1>HAPPY</h1>
  <div class="script">Birthday ♡</div>
  <div class="name">AARNA</div>
  <button class="photo-wrap" id="portrait" aria-label="Open your birthday surprise">
    <img src="images/portrait.webp" alt="Birthday portrait">
  </button>
  <div class="sheep-wrap" aria-hidden="true">
    <img src="https://static2.klipy.com/ii/c3a19a0b747a76e98651f2b9a3cca5ff/ab/be/chNyixy1.gif" alt="" loading="eager">
  </div>
  <p class="wish">Wishing you a birthday filled with<br> love, laughter, and cherished memories<br> to last a lifetime. ♡</p>
  <button class="enter" id="enter">Enter ♡</button>
  <div class="hint">a little surprise awaits</div>
</main>

<section class="garden" id="garden" aria-label="Fairy garden gifts">
  <button class="back" id="back">← Back</button>
  <h2 class="garden-heading">A little fairy garden</h2>
  <p class="garden-sub">choose a little surprise ♡</p>
  <div class="flyer" style="--top:17%;--duration:9s;--delay:-1s"><i class="wing left"></i><i class="wing right"></i><i class="body"></i></div>
  <div class="flyer" style="--top:34%;--duration:11s;--delay:-5s"><i class="wing left"></i><i class="wing right"></i><i class="body"></i></div>
  <div class="flyer" style="--top:57%;--duration:10s;--delay:-3s"><i class="wing left"></i><i class="wing right"></i><i class="body"></i></div>
  <div class="flyer" style="--top:76%;--duration:12s;--delay:-7s"><i class="wing left"></i><i class="wing right"></i><i class="body"></i></div>
  <div class="garden-grid">
    <button class="gift-button" type="button" aria-label="Fairy gift"><img class="gift-art" src="images/gift-fairy.png" alt=""><span class="gift-label">A fairy</span></button>
    <button class="gift-button" type="button" aria-label="Bouquet"><img class="gift-art" src="images/gift-flowers.png" alt=""><span class="gift-label">Bouquet</span></button>
    <button class="gift-button" type="button" aria-label="Letter gift"><img class="gift-art" src="images/gift-letter.png" alt=""><span class="gift-label">A letter</span></button>
    <button class="gift-button" type="button" aria-label="Butterfly gift"><img class="gift-art" src="images/gift-butterfly.png" alt=""><span class="gift-label">A butterfly</span></button>
  </div>
  <p class="garden-footer">follow the butterflies to your surprises ✧</p>
</section>

<section class="memory-garden" id="memoryGarden" aria-label="A garden of memories">
  <button class="memory-back" id="memoryBack" type="button">← Back to the garden</button>
  <header class="memory-head">
    <h2>A Garden of Memories</h2>
    <p>little moments, forever ♡</p>
  </header>
  <img class="memory-vine left" src="images/garden-blooms.png" alt="" aria-hidden="true">
  <img class="memory-vine right" src="images/garden-blooms.png" alt="" aria-hidden="true">
  <div class="memory-grid">
    <figure class="memory-card" style="--rest:-2deg;--tilt:7deg;--endtilt:-5deg;--delay:-1.2s;--cycle:10s"><i class="memory-pin"></i><img src="images/memories/friends-festival.webp" alt="A happy photo together" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:2deg;--tilt:-8deg;--endtilt:5deg;--delay:-4s;--cycle:11s"><i class="memory-pin"></i><img src="images/memories/warm-selfie.webp" alt="A warm selfie" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:1deg;--tilt:9deg;--endtilt:-6deg;--delay:-6s;--cycle:9.5s"><i class="memory-pin"></i><img src="images/memories/glasses-selfie.webp" alt="A smiling selfie together" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:-2.5deg;--tilt:-7deg;--endtilt:6deg;--delay:-2.5s;--cycle:10.5s"><i class="memory-pin"></i><img src="images/memories/night-out.webp" alt="A night out memory" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:-1deg;--tilt:8deg;--endtilt:-7deg;--delay:-7s;--cycle:12s"><i class="memory-pin"></i><img src="images/memories/riverside-portrait.webp" alt="A riverside memory" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:2.5deg;--tilt:-9deg;--endtilt:5deg;--delay:-3.4s;--cycle:9s"><i class="memory-pin"></i><img src="images/memories/smiling-portrait.webp" alt="A smiling portrait" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:1.5deg;--tilt:7deg;--endtilt:-4deg;--delay:-5s;--cycle:11.5s"><i class="memory-pin"></i><img src="images/memories/little-pink-dress.webp" alt="A childhood memory" loading="lazy"></figure>
    <figure class="memory-card" style="--rest:-2deg;--tilt:-8deg;--endtilt:6deg;--delay:-8s;--cycle:10s"><i class="memory-pin"></i><img src="images/memories/mirror-selfie.webp" alt="A mirror selfie memory" loading="lazy"></figure>
  </div>
  <p class="memory-note">some moments deserve to bloom forever ✧</p>
</section>


<section class="bouquet-panel" id="bouquetPanel" aria-label="Your bouquet">
  <button class="bouquet-back" id="bouquetBack" type="button">← Back to the garden</button>
  <div class="bouquet-card">
    <h2>A bouquet for you ♡</h2>
    <p>Choose a little bouquet to open. I made these just for you.</p>
    <div class="bouquet-links">
      <a class="bouquet-link" href="https://digibouquet.cc/bouquet/?r=db_55da8217c14246d5a793527d57b9d6a7" target="_blank" rel="noopener noreferrer">Open your first bouquet ✿</a>
      <a class="bouquet-link" href="https://digibouquet.net/bouquet/cff61a0f-7f74-49d1-a50f-351c74d788e8" target="_blank" rel="noopener noreferrer">Open your second bouquet ✿</a>
      <a class="bouquet-link" href="https://digibouquet.vercel.app/bouquet/3406f232-be39-49ea-8bd3-dfe781abecce" target="_blank" rel="noopener noreferrer">Open your third bouquet ✿</a>
    </div>
    <p>And here's a little video for you ♡</p>
    <video class="bouquet-video" controls playsinline preload="metadata">
      <source src="DigiBouquet.mp4" type="video/mp4">
      Your browser does not support the video.
    </video>
    <p class="bouquet-caption">hope these make your day bloom ✧</p>
  </div>
</section>


<section class="letter-panel" id="letterPanel" aria-label="Birthday letter">
  <button class="letter-back" id="letterBack" type="button">← Back to the garden</button>
  <article class="letter-card">
    <h2>Happy New Year and Happiest Birthday, Aarna! ♡</h2>
    <p>First of all, HAPPY NEW YEAR!! And secondly, HAPPY BIRTHDAY!! I guess you get double the wishes this time, so don't complain about me being repetitive.</p>
    <p>I hope this year brings you endless happiness, new experiences, beautiful memories, and all the things you've been wishing for. You deserve a year full of reasons to smile, even though I know you'll probably find some random reason to argue with me anyway.</p>
    <p>Honestly, I don't even know where to begin. There are so many little things about you that have become such a memorable part of my days. Like our legendary junk-food plans, where somehow a simple snack turns into a whole financial discussion. The way we start contributing ₹2 or ₹3 each, as if we're running an entire investment company just to buy something to eat. And the funniest part? We still manage to make it an important event.</p>
    <p>Then there's your unique way of expressing affection: using rude words as your love language. Because apparently, being nice for five consecutive minutes is too much to ask. But somehow, even your ridiculous insults have become familiar little parts of our friendship. Don't get too proud, though. I'm still going to argue back.</p>
    <p>I hope we never lose these silly little traditions, our random conversations, our food missions, our unnecessary arguments, and all those moments that seem ordinary at the time but eventually become the memories we look back on.</p>
    <p>As you step into another year of your life, I hope you grow, achieve everything you work for, and never lose the little things that make you <em>you</em>. May this year be kinder, brighter, and full of adventures worth remembering.</p>
    <p><strong>Happy Birthday once again, Aarna, and Happy New Year!</strong></p>
    <p>Stay chaotic, stay happy, keep making those convincing faces, and please never stop being the person who can turn ₹3 worth of contributions into a whole celebration.</p>
    <p class="letter-signoff">With lots of wishes and a little bit of irritation (obviously),</p>
  </article>
</section>


<section class="photo-panel" id="photoPanel" aria-label="A special photo">
  <button class="photo-back" id="photoBack" type="button">← Back to the garden</button>
  <img src="aarna-collage.webp" alt="A scrapbook collage of Aarna's memories">
</section>

<script>
const intro=document.getElementById('intro');
const garden=document.getElementById('garden');
const memoryGarden=document.getElementById('memoryGarden');
const bouquetPanel=document.getElementById('bouquetPanel');
const letterPanel=document.getElementById('letterPanel');
const gardenMusic=document.getElementById('gardenMusic');
function enterGarden(){
  intro.style.display='none';
  garden.classList.add('active');
  gardenMusic.currentTime=0;
  const playback=gardenMusic.play();
  if(playback && typeof playback.catch==='function'){playback.catch(()=>{});}
  window.scrollTo(0,0);
}
document.getElementById('enter').addEventListener('click',enterGarden);
document.getElementById('portrait').addEventListener('click',enterGarden);
document.getElementById('back').addEventListener('click',()=>{garden.classList.remove('active');intro.style.display='flex';window.scrollTo(0,0)});
const bouquetButton=document.querySelector('.gift-button[aria-label="Bouquet"]');
bouquetButton.addEventListener('click',()=>{garden.classList.remove('active');bouquetPanel.classList.add('active');window.scrollTo(0,0)});
document.getElementById('bouquetBack').addEventListener('click',()=>{bouquetPanel.classList.remove('active');garden.classList.add('active');window.scrollTo(0,0)});
const letterButton=document.querySelector('.gift-button[aria-label="Letter gift"]');
letterButton.addEventListener('click',()=>{garden.classList.remove('active');letterPanel.classList.add('active');window.scrollTo(0,0)});
document.getElementById('letterBack').addEventListener('click',()=>{letterPanel.classList.remove('active');garden.classList.add('active');window.scrollTo(0,0)});
const photoPanel=document.getElementById('photoPanel');
const photoButton=document.querySelector('.gift-button[aria-label="Butterfly gift"]');
photoButton.addEventListener('click',()=>{garden.classList.remove('active');photoPanel.classList.add('active');window.scrollTo(0,0)});
document.getElementById('photoBack').addEventListener('click',()=>{photoPanel.classList.remove('active');garden.classList.add('active');window.scrollTo(0,0)});
const fairyButton=document.querySelector('.gift-button[aria-label="Fairy gift"]');
fairyButton.addEventListener('click',()=>{garden.classList.remove('active');memoryGarden.classList.add('active');window.scrollTo(0,0)});
document.getElementById('memoryBack').addEventListener('click',()=>{memoryGarden.classList.remove('active');garden.classList.add('active');window.scrollTo(0,0)});
</script>
</body>
</html>
