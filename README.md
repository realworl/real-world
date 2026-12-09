<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>MONDE REEL</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial}
body{background:#0f0f0f;color:#fff}
header{position:fixed;top:0;left:0;right:0;height:56px;background:#0f0f0f;display:flex;align-items:center;gap:10px;padding:0 10px;z-index:10}
.logo{font-weight:900;font-size:19px;cursor:pointer;white-space:nowrap}
.logo b{color:#f03}
.search{flex:1;display:flex;max-width:550px;margin:0 auto}
.search input{flex:1;background:#121212;border:1px solid #333;padding:9px 12px;color:#fff;border-radius:20px 0 0 20px;outline:none}
.search button{background:#222;border:1px solid #333;padding:9px 14px;border-radius:0 20px 20px 0;cursor:pointer}
.ic{background:#272727;border:0;color:#fff;width:38px;height:38px;border-radius:50%;cursor:pointer}
.wrap{display:flex;padding-top:56px}
.side{width:200px;padding:10px;position:fixed;top:56px;bottom:0;background:#0f0f0f}
.side div{padding:10px;border-radius:10px;cursor:pointer}
.side div:hover{background:#272727}
.ct{flex:1;margin-left:200px;padding:12px}
.chip{display:flex;gap:8px;overflow:auto;padding-bottom:10px}
.chip span{background:#272727;padding:7px 12px;border-radius:8px;white-space:nowrap;cursor:pointer}
.chip span.on{background:#fff;color:#000}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:14px}
.card{cursor:pointer}
.card img,.card video{width:100%;aspect-ratio:16/9;object-fit:cover;border-radius:12px;background:#222}
.card h3{font-size:14px;margin:7px 0 3px}
.card p{font-size:12px;color:#aaa}
.box{background:#1a1a1a;padding:13px;border-radius:12px;margin-bottom:12px}
.box input,.box select{width:100%;padding:10px;margin:5px 0;background:#222;border:1px solid #333;color:#fff;border-radius:8px}
.btnR{background:#f03;color:#fff;border:0;padding:10px;border-radius:20px;font-weight:bold;cursor:pointer;width:100%}
.btnW{background:#fff;color:#000;border:0;padding:8px 13px;border-radius:20px;font-weight:bold;cursor:pointer}
#watch{display:none;margin-left:200px;margin-top:56px;padding:12px}
.wm video{width:100%;border-radius:12px;background:#000}
.act{display:flex;gap:7px;flex-wrap:wrap;margin:10px 0}
.act button{background:#272727;color:#fff;border:0;padding:8px 12px;border-radius:20px;cursor:pointer}
.mdl{position:fixed;inset:0;background:rgba(0,0,0,.85);display:none;align-items:center;justify-content:center;z-index:99;padding:12px}
.mdlBox{background:#1a1a1a;width:100%;max-width:360px;padding:18px;border-radius:14px;border:1px solid #f03}
.mdlBox input{width:100%;padding:10px;margin:5px 0;background:#222;border:1px solid #333;color:#fff;border-radius:8px}
@media(max-width:700px){.side{display:none}.ct,#watch{margin-left:0}}
</style>
</head>
<body>
<header>
<div class="logo" onclick="goHome()">▶️ <b>MONDE</b> REEL</div>
<div class="search"><input id="q" placeholder="Rechercher"><button onclick="doSearch()">🔍</button></div>
<button class="ic" onclick="showNotif()">🔔<span id="nc">0</span></button>
<button class="ic" onclick="demanderPoster()">＋</button>
<span id="ua"><button class="btnW" onclick="openAcc()">Compte</button></span>
</header>
<div class="wrap">
<div class="side">
<div onclick="goHome()">🏠 Accueil</div>
<div onclick="showShorts()">⚡ Shorts</div>
<div onclick="showHist()">🕒 Historique</div>
<div onclick="showLib()">📚 Bibliothèque</div>
<div onclick="openAcc()">👤 Mon compte</div>
<div onclick="demanderPoster()">📤 Poster</div>
<div onclick="showDash()">📊 Tableau de bord</div>
<div onclick="showNotif()">🔔 Notifications</div>
<div onclick="logout()">🚪 Déconnexion</div>
<hr style="border-color:#222;margin:8px 0">
<b style="font-size:12px;color:#aaa">ABONNEMENTS</b>
<div id="subs">Aucun</div>
</div>
<div class="ct" id="home">
<div id="notifA"></div>
<div id="dashA" style="display:none"></div>
<div id="upA" style="display:none" class="box">
<h3>📤 Poster</h3><p id="pInfo" style="color:#aaa"></p>
<input id="titre" placeholder="Titre...">
<input id="descI" placeholder="Description...">
<select id="catS"><option>Tous</option><option>Musique</option><option>Jeux</option><option>Sport</option><option>Actualités</option><option>Comédie</option></select>
<input type="file" id="vid" accept="video/*"><br><br>
<button class="btnR" onclick="publier()">Publier</button>
</div>
<div class="chip"><span class="on" onclick="filtre('Tous',this)">Tous</span><span onclick="filtre('Musique',this)">Musique</span><span onclick="filtre('Jeux',this)">Jeux</span><span onclick="filtre('Sport',this)">Sport</span><span onclick="filtre('Actualités',this)">Actualités</span><span onclick="filtre('Comédie',this)">Comédie</span></div>
<div class="grid" id="feed"></div>
</div>
</div>
<div id="watch">
<video id="wv" controls style="width:100%;border-radius:12px"></video>
<h2 id="wt"></h2><p id="wm2" style="color:#aaa"></p>
<div style="display:flex;justify-content:space-between;flex-wrap:wrap;gap:10px;align-items:center;margin:10px 0">
<div style="display:flex;gap:8px;align-items:center"><div id="wa" style="background:#f03;width:40px;height:40px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:bold">M</div><b id="wc"></b><button id="subB" class="btnW" onclick="toggleSub()">S'abonner</button></div>
<div class="act"><button onclick="doLike()">👍 <span id="lc">0</span></button><button onclick="doDis()">👎 <span id="dc">0</span></button><button onclick="partager()">Partager</button><button onclick="down()">⬇️ Télécharger</button></div>
</div>
<div style="background:#272727;padding:12px;border-radius:12px"><b>Description</b><p id="wd"></p></div>
<h3 style="margin-top:12px">💬 Commentaires</h3>
<div style="display:flex;gap:8px;margin-top:8px"><input id="ci" placeholder="Commenter..." style="flex:1;background:transparent;border:0;border-bottom:1px solid #333;color:#fff;padding:8px;outline:none"><button class="btnR" style="width:auto" onclick="addCom()">Commenter</button></div>
<div id="cl"></div>
<button onclick="goHome()" style="margin-top:12px;background:#272727;color:#fff;border:0;padding:8px 14px;border-radius:20px;cursor:pointer">⬅️ Retour</button>
</div>
<div class="mdl" id="mdl"><div class="mdlBox">
<h2 style="text-align:center">🌍 MONDE REEL</h2><p style="text-align:center;color:#aaa;margin:6px 0">Crée ton compte pour poster</p>
<input id="nom" placeholder="Nom de ta chaîne">
<input id="mail" placeholder="Email">
<input id="pass" type="password" placeholder="Mot de passe">
<button class="btnR" onclick="creer()">Créer mon compte</button>
<button style="background:#272727;color:#fff;border:0;padding:10px;border-radius:20px;width:100%;margin-top:8px;cursor:pointer" onclick="login()">J'ai déjà un compte</button>
<button style="background:transparent;color:#aaa;border:0;width:100%;margin-top:6px;cursor:pointer" onclick="closeAcc()">Fermer</button>
<p id="msg" style="text-align:center;color:#f03;margin-top:6px"></p>
</div></div>
<script>
let D=[
{t:"MONDE REEL - Bienvenue",c:"MONDE REEL",k:"Actualités",v:12500,l:1200,d:45,u:"",de:"Bienvenue sur MONDE REEL",cm:["Super !","Je m'abonne"]},
{t:"Musique du Monde - Clip 2026",c:"Musique Monde",k:"Musique",v:89000,l:4500,d:120,u:"",de:"Le meilleur son",cm:["En boucle !"]},
{t:"Les plus beaux buts",c:"Sport TV",k:"Sport",v:45000,l:2300,d:60,u:"",de:"Buts incroyables",cm:["Quel but !"]},
{t:"Je joue à GTA en vrai",c:"Gamer Pro",k:"Jeux",v:34000,l:1800,d:90,u:"",de:"Gameplay fou",cm:["Trop fort !"]},
{t:"Fous rires garantis",c:"Comédie TV",k:"Comédie",v:67000,l:5600,d:200,u:"",de:"MDR",cm:["MDR 😂"]}
];
let V=JSON.parse(localStorage.getItem('v')||'null')||D;
let S=JSON.parse(localStorage.getItem('s')||'[]');
let N=JSON.parse(localStorage.getItem('n')||'[]');
let H=JSON.parse(localStorage.getItem('h')||'[]');
let U=JSON.parse(localStorage.getItem('u')||'null');
let cur=null,cat='Tous';
function sv(){localStorage.setItem('v',JSON.stringify(V));localStorage.setItem('s',JSON.stringify(S));localStorage.setItem('n',JSON.stringify(N));localStorage.setItem('h',JSON.stringify(H));localStorage.setItem('u',JSON.stringify(U));}
function majU(){document.getElementById('ua').innerHTML=U?'<b>'+U.nom+'</b>':'<button class="btnW" onclick="openAcc()">Compte</button>';}
function openAcc(){document.getElementById('mdl').style.display='flex';}
function closeAcc(){document.getElementById('mdl').style.display='none';}
function creer(){let nom=document.getElementById('nom').value.trim();let mail=document.getElementById('mail').value.trim();let pass=document.getElementById('pass').value;if(!nom||!mail||!pass){document.getElementById('msg').innerText
