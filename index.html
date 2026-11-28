<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Félicitations ! Vous avez gagné (ou pas)</title>
<style>
:root{--bg:#ffe14d;--fg:#111111;--card:#ffffff;--red:#e63946;--blue:#1d4ed8;--muted:#4a4320;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#171300;--fg:#fff1a8;--card:#2a2300;--red:#ff5563;--blue:#7aa2ff;--muted:#d9cb7a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#171300;--fg:#fff1a8;--card:#2a2300;--red:#ff5563;--blue:#7aa2ff;--muted:#d9cb7a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:inherit}
[hidden]{display:none!important}
body{margin:0;background:var(--bg);color:var(--fg);font-family:system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif;line-height:1.5;overflow-x:hidden;min-height:100vh}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:60}
button{font:inherit;cursor:pointer;color:inherit}
button:focus-visible{outline:3px solid var(--blue);outline-offset:3px}
.big{font-family:Impact,Haettenschweiler,"Arial Narrow Bold","Arial Black",sans-serif;font-weight:900;letter-spacing:.01em}

#loader{position:fixed;inset:0;z-index:50;background:var(--bg);display:grid;place-items:center;padding:24px}
.lbox{width:min(520px,100%);text-align:center}
.lt{font-size:clamp(1.8rem,7vw,2.8rem);line-height:1.05;margin:0 0 20px}
.track{height:28px;border:3px solid var(--fg);background:var(--card);box-shadow:5px 5px 0 var(--fg)}
#bar{height:100%;width:0;background:var(--red);transition:width .25s linear}
#status{margin:16px 0;min-height:3em;font-weight:600}
.btn{border:3px solid var(--fg);background:var(--card);padding:12px 20px;font-weight:700;box-shadow:4px 4px 0 var(--fg)}
.btn:active{transform:translate(3px,3px);box-shadow:1px 1px 0 var(--fg)}

.ticker{overflow:hidden;white-space:nowrap;background:var(--fg);color:var(--bg);font-weight:700;padding:6px 0}
.tk{display:inline-block;padding-left:100%;animation:run 26s linear infinite}
@keyframes run{to{transform:translateX(-100%)}}

.hero{max-width:760px;margin:0 auto;padding:28px 20px 40px;text-align:center}
#car{font-size:clamp(4rem,18vw,7rem);line-height:1;background:none;border:0;padding:0;transition:transform .15s}
#car:active{transform:scale(1.15) rotate(-6deg)}
h1{font-size:clamp(2.2rem,9vw,4.6rem);line-height:1;margin:10px 0 14px;text-transform:uppercase}
.sub{font-size:1.2rem;margin:0 0 8px}
#prize{display:inline-block;background:var(--card);border:3px solid var(--fg);padding:2px 10px;margin-top:6px}
.slot{min-height:96px;display:grid;place-items:center;margin:26px 0 8px}
#claim{background:var(--red);color:#fff;border:3px solid var(--fg);padding:16px 26px;font-size:1.25rem;font-weight:800;box-shadow:5px 5px 0 var(--fg);z-index:20;white-space:nowrap}
.small{margin:0;color:var(--muted);font-size:.95rem}
#win{margin-top:24px;background:var(--card);border:3px solid var(--fg);box-shadow:6px 6px 0 var(--fg);padding:20px}
#win h2{margin:0 0 6px;font-size:clamp(1.8rem,7vw,2.8rem)}
#win p{margin:6px 0}
footer{max-width:760px;margin:0 auto;padding:0 20px 120px;text-align:center;color:var(--muted);font-size:.9rem}

#cookie{position:fixed;left:0;right:0;bottom:0;z-index:40;background:var(--card);border-top:3px solid var(--fg);padding:14px 16px calc(14px + env(safe-area-inset-bottom,0px));display:flex;flex-wrap:wrap;gap:10px;align-items:center;justify-content:center}
#cookie p{margin:0;flex:1 1 240px}
#toast{position:fixed;left:50%;bottom:calc(120px + env(safe-area-inset-bottom,0px));transform:translateX(-50%);background:var(--fg);color:var(--bg);padding:10px 16px;font-weight:700;z-index:70;max-width:90vw;text-align:center;opacity:0;pointer-events:none;transition:opacity .2s}
#toast.on{opacity:1}
.cf{position:fixed;top:-3rem;z-index:55;pointer-events:none;animation:fall linear forwards}
@keyframes fall{to{transform:translateY(115vh) rotate(540deg)}}
@media (prefers-reduced-motion:reduce){.tk{animation:none;padding-left:0}#bar{transition:none}}
</style>
</head>
<body>

<div id="loader">
  <div class="lbox">
    <p class="lt big">Installation de votre prix…</p>
    <div class="track"><div id="bar"></div></div>
    <p id="status"><span id="pct">0 %</span> · <span id="msg">Démarrage du moteur…</span></p>
    <button id="enter" class="btn" hidden>Entrer quand même</button>
  </div>
</div>

<main id="app" hidden>
  <div class="ticker"><div class="tk">🚨 ALERTE : vous êtes sur Internet ● un garagiste honnête a été aperçu (fausse alerte) ● le compteur de cette page affiche 0 km ● ne touchez pas au bouton rouge (si vous y arrivez) ● le vendeur jure que la voiture n’a roulé que le dimanche ● les 4 pneus sont d’origine (de 4 voitures différentes) ● attention : cette page roule à 0 km/h ● le GPS dit « tournez à gauche » depuis 2009 ● aucun hamster n’a été blessé dans la fabrication de ce site ● bruit de moteur disponible en option (par la bouche) 🚨</div></div>
  <section class="hero">
    <button id="car" aria-label="Klaxonner">🚗</button>
    <h1 class="big">Vous êtes le visiteur n° <span id="n">999 990</span></h1>
    <p class="sub">Vous avez gagné :</p>
    <strong id="prize">un tour de rond-point 🚗</strong>
    <div class="slot"><button id="claim">Réclamer mon prix</button></div>
    <p class="small">Tentatives de capture du bouton : <b id="tries">0</b>/10</p>
    <div id="win" hidden>
      <h2 class="big">Prix remporté !</h2>
      <p id="wp" class="sub"></p>
      <p id="wf" class="small"></p>
      <button id="again" class="btn">Rejouer pour un autre prix</button>
      <p class="small">Cliquez sur la voiture pour klaxonner.</p>
    </div>
  </section>
  <footer>Page 100 % blague : aucune donnée collectée, aucun vrai cookie, aucun prix à gagner. Kilométrage garanti : 0 km (le compteur est très honnête).</footer>
</main>

<div id="cookie" hidden>
  <p>🍪 Ce site utilise des cookies… au chocolat. Les acceptez-vous ?</p>
  <button class="btn" data-ck>Accepter</button>
  <button class="btn" data-ck>Accepter aussi</button>
</div>
<div id="toast" role="status"></div>

<script>
(function(){
  var $=function(s){return document.querySelector(s)};
  var PRIZES=["un tour de rond-point 🚗","un klaxon virtuel 📯","une clé… sans voiture 🔑","un compteur remis à 0 km (promis) 🔧","un lavage de pare-brise imaginaire 🧽","un câlin virtuel 🤗","une Clio III à 4 500 € (en Lego) 🧱","un désodorisant sapin « neuf », déjà mâché 🌲","une place de parking… sur la Lune 🌙","un siège passager invisible 👻","un volant sans voiture 🛞","un contrôle technique en chocolat 🍫","une autoroute à péage mental 🛣️","un pneu crevé de collection 🛞","le droit de dire « vroum » 10 fois 🏎️","un rétroviseur qui montre le passé 🪞","un GPS qui dit « faites demi-tour » en permanence 🧭","un essuie-glace pour votre mauvaise humeur 🌧️","un plein d’air (0 €/litre) 💨","une ceinture de sécurité pour votre canapé 🛋️","un bouchon de circulation en 3D 🚦","un 0 à 100 km/h en 3 jours 🐌","une carte grise… de la couleur grise 🩶","un autocollant « bébé à bord » (sans bébé) 👶","un porte-gobelet vide 🥤","un moteur qui fait « bruuum » (bouche incluse) 😮","un régulateur de vitesse pour votre sieste 😴","un trèfle à 4 feuilles pour trouver une place 🍀","un klaxon qui fait « meuh » 🐮","une voiture de course… en carton 📦","un permis de conduire en pâte à modeler 🧸","un bonhomme de neige garé au garage ☃️","un moteur V12 (V pour « virtuel ») 🔌","une remise de 100 % sur un article à 0 € 🏷️","un passage à la station-service sans essence ⛽","un lavage auto avec vous dedans (on plaisante) 🚿","2 chevaux, ils sont dans le champ d’à côté 🐎","une tasse « Meilleur vendeur de l’année » (la vôtre) ☕","un siège chauffant pour votre chaise 🔥","un coffre immense (vide, il y a de la place) 🧳","un klaxon pour chaque doigt de la main ✋","un parfum « voiture neuve » en spray 🧴","un chauffeur imaginaire prénommé Gérard 🎩","une roue de secours pour votre moral 🛞","un tapis de sol en gazon synthétique 🌱","une remorque pour vos soucis 🚛","une carte routière en papier, à replier (bon courage) 🗺️","une écharpe pour votre voiture, il fait froid 🧣","un siège bébé pour votre peluche 🧸","un certificat « Meilleur conducteur du salon » 🏆","un freinage d’urgence en cas de glace à la vanille 🍦","une voiture électrique branchée sur votre patience 🔋","un tour d’auto-tamponneuse 🎪","la clé de la 2CV de votre grand-père (introuvable) 🗝️","un permis de rire (12 points) 😂","un monospace pour votre hamster 🐹"];
  var FINE=["Valable 0 jour, non remboursable, livré par la pensée.","Non échangeable, non reprenable, non lavable.","Garantie : 0 mois, 0 km, 0 réclamation.","Offre non cumulable avec la réalité.","Livraison estimée : jamais, mais avec le sourire.","Sans engagement, sans ceinture, sans casque.","Votre prix a été emballé dans du vent.","Retrait dans notre garage imaginaire, 12 rue de Nulle Part.","Photo non contractuelle, objet non plus.","Le vendeur a dit « c’est une affaire », il dit toujours ça.","Ce prix a eu un seul propriétaire (une dame, le dimanche).","Effets secondaires : fou rire et envie de klaxonner."];
  var lastPrize=-1;
  function roll(){var i;do{i=Math.floor(Math.random()*PRIZES.length)}while(i===lastPrize);lastPrize=i;$("#wp").textContent="Votre prix : "+PRIZES[i];$("#wf").textContent=FINE[Math.floor(Math.random()*FINE.length)]}
  var reduce=window.matchMedia&&matchMedia("(prefers-reduced-motion: reduce)").matches;
  var toastT;
  function toast(t){var e=$("#toast");e.textContent=t;e.classList.add("on");clearTimeout(toastT);toastT=setTimeout(function(){e.classList.remove("on")},2600)}

  // Klaxon (uniquement après un clic du visiteur)
  var ac;
  function horn(){try{
    ac=ac||new (window.AudioContext||window.webkitAudioContext)();
    var t=ac.currentTime,g=ac.createGain(),a=ac.createOscillator(),b=ac.createOscillator();
    a.type=b.type="sawtooth";a.frequency.value=392;b.frequency.value=494;
    g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(.12,t+.03);g.gain.exponentialRampToValueAtTime(.0001,t+.6);
    a.connect(g);b.connect(g);g.connect(ac.destination);a.start();b.start();a.stop(t+.65);b.stop(t+.65);
  }catch(e){}}

  // Prout (synthétisé, uniquement après un clic sur la voiture)
  function fart(){try{
    ac=ac||new (window.AudioContext||window.webkitAudioContext)();
    var t=ac.currentTime,d=.5+Math.random()*.5;
    var o=ac.createOscillator(),l=ac.createOscillator(),lg=ac.createGain(),f=ac.createBiquadFilter(),g=ac.createGain();
    o.type="sawtooth";o.frequency.setValueAtTime(95+Math.random()*40,t);o.frequency.exponentialRampToValueAtTime(40,t+d);
    l.type="square";l.frequency.value=28+Math.random()*14;lg.gain.value=22;l.connect(lg);lg.connect(o.frequency);
    f.type="lowpass";f.frequency.value=700;
    g.gain.setValueAtTime(.0001,t);g.gain.exponentialRampToValueAtTime(.35,t+.04);g.gain.setValueAtTime(.35,t+d-.12);g.gain.exponentialRampToValueAtTime(.0001,t+d);
    o.connect(f);f.connect(g);g.connect(ac.destination);
    o.start(t);l.start(t);o.stop(t+d+.05);l.stop(t+d+.05);
  }catch(e){}}

  // Faux chargement bloqué à 99 %
  var msgs=["Chargement des chevaux…","Gonflage des pneus…","Remise à zéro du compteur (par erreur)…","Négociation avec le vendeur…","Recherche des clés…","Lavage de la voiture (à sec)…"];
  var p=0,mi=0,bar=$("#bar"),pct=$("#pct"),msg=$("#msg");
  var load=setInterval(function(){
    p=Math.min(99,p+Math.random()*7+2);
    bar.style.width=p+"%";pct.textContent=Math.floor(p)+" %";
    if(p<99){if(Math.random()<.45)msg.textContent=msgs[mi++%msgs.length]}
    else{clearInterval(load);msg.textContent="Bloqué à 99 %, comme toutes les vraies installations.";setTimeout(function(){$("#enter").hidden=false},1500)}
  },260);

  $("#enter").addEventListener("click",function(){
    horn();
    $("#loader").hidden=true;$("#app").hidden=false;
    // compteur de visiteurs
    var n=999990,el=$("#n"),c=setInterval(function(){n++;el.textContent=n.toLocaleString("fr-FR");if(n>=1000000)clearInterval(c)},260);
    // prix qui changent
    
    setInterval(function(){$("#prize").textContent=PRIZES[Math.floor(Math.random()*PRIZES.length)]},1700);
    setTimeout(function(){$("#cookie").hidden=false},1400);
  });

  // Bouton qui s’enfuit
  var claim=$("#claim"),tries=0,last=0;
  var taunts=["Raté !","Trop lent !","Allô ?","Presque… non.","Hihi","Vous chauffez (pas)","Courage !","Encore un effort","Dernière chance…","Même pas mal","Plus rapide qu’une Supra","Vous visez mal","Pas aujourd’hui","Essayez avec l’autre main","On s’est déjà vus ?","Je file à l’anglaise"];
  function dodge(){
    if(tries>=10)return;
    tries++;$("#tries").textContent=tries;
    if(tries>=10){claim.textContent="OK, j’abandonne. Cliquez.";return}
    claim.textContent=taunts[Math.floor(Math.random()*taunts.length)];
    claim.style.position="fixed";
    var w=claim.offsetWidth,h=claim.offsetHeight,m=12;
    var x=m+Math.random()*Math.max(0,innerWidth-w-2*m);
    var y=Math.max(70,m+Math.random()*Math.max(0,innerHeight-h-2*m-110));
    claim.style.left=x+"px";claim.style.top=y+"px";
  }
  claim.addEventListener("pointerenter",function(){var now=Date.now();if(now-last<200)return;last=now;dodge()});
  claim.addEventListener("click",function(){
    if(tries<10){dodge();return}
    horn();claim.hidden=true;$("#win").hidden=false;roll();$("#win").scrollIntoView({block:"center"});
    if(!reduce){var e=["🎉","🚗","🍪","📯","🔑","🤗"];
      for(var i=0;i<40;i++){(function(){var s=document.createElement("span");s.className="cf";s.textContent=e[i%e.length];
        s.style.left=Math.random()*100+"vw";s.style.fontSize=(1.2+Math.random()*1.6)+"rem";
        s.style.animationDuration=(2.2+Math.random()*2)+"s";s.style.animationDelay=Math.random()*.8+"s";
        document.body.appendChild(s);setTimeout(function(){s.remove()},5200)})()}}
  });

  $("#again").addEventListener("click",function(){horn();roll();toast("Nouveau prix tiré au sort 🎰")});
  // Voiture = klaxon
  $("#car").addEventListener("click",function(){
    if(Math.random()<.4){fart();var o=["Prout ! 💨","Oups… 💨","C’était pas moi 😳","Excusez-moi 🙈"];toast(o[Math.floor(Math.random()*o.length)])}
    else{horn();toast("Pouet pouet !")}
  });

  // Faux cookies : les deux boutons font la même chose
  document.querySelectorAll("[data-ck]").forEach(function(b){b.addEventListener("click",function(){
    $("#cookie").hidden=true;toast("Merci ! Vos cookies ont été mangés. 🍪");
  })});
})();
</script>
</body>
</html>
