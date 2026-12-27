
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>HEROES: LEGACY</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090e1c;color:#eee;font-family:Arial,sans-serif}
header{background:#111c32;padding:18px;text-align:center;border-bottom:2px solid #65dfff}
h1{color:#65dfff;letter-spacing:3px;margin:0}
main{max-width:1000px;margin:auto;padding:15px;display:grid;grid-template-columns:2fr 1fr;gap:15px}
.panel{background:#15233c;padding:18px;border:1px solid #344b70;border-radius:12px}
h2{color:#8deaff}
button{background:#253c60;color:white;border:1px solid #6082b3;padding:12px;border-radius:8px;cursor:pointer;margin:4px}
button:hover{background:#42618d}
input,select,textarea{background:#091426;color:white;border:1px solid #526c94;padding:10px;border-radius:7px;width:100%;margin:5px 0}
.choice{display:block;width:100%;text-align:left;margin:9px 0;padding:14px}
.stat{background:#0b1528;padding:8px;margin:7px 0;border-radius:6px}
.bar{height:6px;background:#30415c;margin-top:5px}
.bar span{display:block;height:6px;background:#65dfff}
#scene{height:170px;background:linear-gradient(#101d3c,#344a6a);border-radius:10px;position:relative;overflow:hidden;margin-bottom:15px}
.building{position:absolute;bottom:0;background:#111c32;width:45px}
.hero{position:absolute;bottom:15px;left:25%;font-size:55px;filter:drop-shadow(0 0 12px #64dfff)}
.small{font-size:12px;color:#aebed8}
@media(max-width:700px){main{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<h1>HEROES: LEGACY</h1>
<p>Seu poder. Suas escolhas. Seu legado.</p>
</header>

<main>
<section class="panel">
<div id="scene">
<div class="hero">🦸</div>
<div class="building" style="left:5%;height:90px"></div>
<div class="building" style="left:15%;height:120px"></div>
<div class="building" style="left:35%;height:75px"></div>
<div class="building" style="left:65%;height:110px"></div>
<div class="building" style="left:85%;height:85px"></div>
</div>
<div id="game"></div>
</section>

<aside class="panel">
<h2 id="playerName">PERSONAGEM</h2>
<div id="playerInfo">Nenhuma campanha ativa.</div>
<h3>Atributos</h3>
<div id="stats"></div>
<h3>Reputação</h3>
<div id="reputation"></div>
<h3>Relacionamentos</h3>
<div id="relations"></div>
<button onclick="saveGame()">Salvar campanha</button>
<button onclick="showMenu()">Menu de saves</button>
</aside>
</main>

<script>
const $=id=>document.getElementById(id);
let player=null;
let currentSlot=0;

function newPlayer(){
return {
name:"",age:17,personality:"",origin:"",power:"",
chapter:0,level:1,xp:0,
stats:{strength:15,control:15,resistance:15,energy:50,integrity:100},
justice:0,ambition:0,chaos:0,authority:0,
relationships:{Luna:0,Dante:0,Aegis:0,Helena:0,Rafael:0,Family:4},
flags:{},log:[],ending:null
};
}

const story=[
{
title:"O PRIMEIRO DIA",
text:"Você vive em um mundo onde a maioria das pessoas possui Individualidades. Heróis são celebridades e governos disputam poderes raros. Uma convocação chega: a Academia Internacional de Formação Heroica quer avaliar você.",
choices:[
["Entrar na Academia",{justice:2,xp:10,academy:true}],
["Investigar sua família",{ambition:1,xp:10}],
["Recusar a Academia",{chaos:2,ambition:2,xp:10}]
]},
{
title:"SUA ORIGEM",
text:"Durante os exames, os pesquisadores descobrem algo estranho em seu organismo. Um arquivo aparece na tela: PROJETO GÊNESIS. Sua Individualidade pode ser hereditária ou resultado de experimentos.",
choices:[
["Confiar nos pesquisadores",{justice:1,xp:12,tested:true}],
["Copiar os arquivos secretos",{ambition:2,xp:12,files:true}],
["Exigir que destruam seus dados",{chaos:1,justice:2,xp:10}]
]},
{
title:"AMIZADES E RIVALIDADES",
text:"Você conhece Luna, uma garota capaz de criar ilusões; Rafael, que controla a elasticidade; e Dante, um estudante arrogante com poderes explosivos.",
choices:[
["Conversar com Luna",{Luna:2,xp:10}],
["Desafiar Dante",{Dante:-2,ambition:2,xp:10}],
["Formar uma equipe",{Luna:1,Rafael:2,justice:1,xp:12}],
["Ignorar todos e treinar",{control:2,xp:10}]
]},
{
title:"O HERÓI NÚMERO UM",
text:"Aegis, o maior herói do mundo, oferece treinamento secreto no Programa Apex. Ele conhece detalhes sobre sua família que ninguém deveria conhecer.",
choices:[
["Aceitar o Programa Apex",{apex:true,Aegis:2,ambition:1,xp:15}],
["Recusar e continuar na Academia",{Aegis:-1,justice:2,xp:12}],
["Aceitar exigindo arquivos secretos",{apex:true,ambition:2,Aegis:-1,xp:15}],
["Perguntar sobre o governo",{authority:1,xp:10}]
]},
{
title:"A PROPOSTA DO GOVERNO",
text:"Uma agência governamental oferece dinheiro, treinamento e proteção. Em troca, você será uma arma em operações secretas.",
choices:[
["Assinar o contrato",{government:true,authority:3,xp:18}],
["Negociar independência",{government:true,justice:2,authority:1,xp:15}],
["Denunciar o governo",{justice:3,chaos:1,xp:15}],
["Fingir aceitar para investigar",{government:true,ambition:2,double:true,xp:16}]
]},
{
title:"O TORNEIO",
text:"A arena está lotada. Dante é seu adversário. Todos observam sua evolução. Aegis também está presente, mas você não pode revelar o treinamento secreto.",
choices:[
["Lutar com técnica e respeito",{justice:3,Dante:2,control:2,xp:20}],
["Usar força máxima",{ambition:2,chaos:2,energy:-15,strength:3,xp:22}],
["Investigar um observador suspeito",{ambition:2,observer:true,xp:18}],
["Expor a manipulação do torneio",{justice:3,scandal:true,xp:20}]
]},
{
title:"A CIDADE EM PERIGO",
text:"Uma instalação subterrânea explode. Civis estão presos enquanto criminosos tentam roubar arquivos do Projeto Gênesis.",
choices:[
["Salvar os civis primeiro",{justice:4,integrity:-5,xp:22}],
["Perseguir os criminosos",{ambition:2,recovered:true,energy:-10,xp:22}],
["Esperar reforços",{chaos:1,xp:14}],
["Usar seu poder máximo",{chaos:3,strength:2,integrity:-18,energy:-25,xp:24}]
]},
{
title:"A VERDADE SOBRE GÊNESIS",
text:"Os arquivos revelam experiências com Individualidades hereditárias e modificadas. Adrian Voss, cientista considerado morto, acredita que os poderes devem ser controlados.",
choices:[
["Expor todos os envolvidos",{justice:3,truth:true,xp:25}],
["Negociar com Voss",{ambition:3,voss:true,xp:24}],
["Destruir o laboratório",{justice:2,destroyed:true,xp:25}],
["Entregar os arquivos ao governo",{authority:3,government:true,xp:22}]
]},
{
title:"A RUPTURA",
text:"Seus amigos começam a questionar suas decisões. Dante oferece uma aliança temporária. Luna quer saber se ainda pode confiar em você.",
choices:[
["Unir antigos rivais",{Dante:2,Rafael:2,Luna:1,justice:3,xp:25}],
["Agir sozinho",{chaos:2,ambition:2,Luna:-2,Dante:-1,xp:20}],
["Liderar uma força estatal",{authority:3,government:true,xp:22}],
["Organizar uma revolta",{ambition:2,chaos:2,rebels:true,xp:24}]
]},
{
title:"SEU LEGADO",
text:"Uma crise global coloca a Academia, o governo e os antigos membros do Gênesis em confronto. O mundo acompanha sua decisão final.",
choices:[
["Salvar a cidade",{justice:5,chaos:-2,xp:30}],
["Impor sua própria justiça",{ambition:2,justice:1,chaos:1,xp:30}],
["Assumir o controle",{authority:3,chaos:2,xp:30}],
["Tomar a tecnologia Gênesis",{ambition:4,chaos:3,powerup:true,xp:30}],
["Proteger a cidade nas sombras",{justice:2,chaos:1,shadow:true,xp:28}]
]}
];

function applyEffects(e){
for(let k in e){
let v=e[k];
if(k==="xp")player.xp+=v;
else if(k==="flag")player.flags[v]=true;
else if(player.stats[k]!==undefined)
player.stats[k]=Math.max(0,Math.min(100,player.stats[k]+v));
else if(player.relationships[k]!==undefined)
player.relationships[k]=Math.max(-10,Math.min(10,player.relationships[k]+v));
else if(["academy","apex","government","double","observer","recovered","scandal","truth","voss","destroyed","rebels","powerup","shadow"].includes(k))
player.flags[k]=v;
else if(typeof player[k]==="number")player[k]+=v;
}
player.level=1+Math.floor(player.xp/45);
}

function choose(i){
let c=story[player.chapter].choices[i];
applyEffects(c[1]);
player.log.unshift(c[0]);
player.chapter++;
if(player.chapter>=story.length)finish();
else render();
}

function render(){
let s=story[player.chapter];
$("game").innerHTML=`
<p class="small">CAPÍTULO ${player.chapter+1} / ${story.length}</p>
<h2>${s.title}</h2>
<p>${s.text}</p>
${s.choices.map((c,i)=>`<button class="choice" onclick="choose(${i})">${c[0]}</button>`).join("")}`;
updateSide();
}

function updateSide(){
if(!player)return;
$("playerName").textContent=player.name;
$("playerInfo").innerHTML=`Nível ${player.level} · ${player.power}<br>Origem: ${player.origin}`;
$("stats").innerHTML=Object.entries({
Força:player.stats.strength,
Controle:player.stats.control,
Resistência:player.stats.resistance,
Energia:player.stats.energy,
Integridade:player.stats.integrity
}).map(([k,v])=>`<div class="stat">${k}: ${v}<div class="bar"><span style="width:${v}%"></span></div></div>`).join("");
$("reputation").innerHTML=`Justiça: ${player.justice}<br>Ambição: ${player.ambition}<br>Caos: ${player.chaos}<br>Autoridade: ${player.authority}`;
$("relations").innerHTML=Object.entries(player.relationships).map(([k,v])=>`${k}: ${v}`).join("<br>");
}

function createCharacter(){
$("game").innerHTML=`
<h2>Criação de personagem</h2>
<label>Nome</label><input id="name" placeholder="Seu nome">
<label>Idade</label><select id="age"><option>17</option><option>18</option><option>19</option><option>20</option><option>21</option></select>
<label>Personalidade</label><select id="personality">
<option>Corajoso</option><option>Frio e calculista</option><option>Carismático</option><option>Impulsivo</option><option>Ambicioso</option>
</select>
<label>Origem</label><select id="origin">
<option>Hereditário</option><option>Mutação</option><option>Experimento</option><option>Tecnologia</option><option>Despertar tardio</option><option>Sem poderes</option><option>Aleatória</option>
</select>
<label>Alinhamento inicial</label><select id="alignment">
<option>Indefinido</option><option>Herói</option><option>Anti-herói</option><option>Vilão</option>
</select>
<button onclick="startGame()">Começar jornada</button>`;
}

function startGame(){
let name=$("name").value.trim();
if(!name)return alert("Digite um nome.");
player=newPlayer();
player.name=name;
player.age=+$("age").value;
player.personality=$("personality").value;
player.origin=$("origin").value;
let powers=["REATOR","Manipulação cinética","Fogo espectral","Teletransporte","Gravidade","Ilusões","Regeneração"];
player.power=player.origin==="Hereditário"?"Poder hereditário":player.origin==="Tecnologia"?"ARSENAL":player.origin==="Sem poderes"?"Nenhuma Individualidade":player.origin==="Aleatória"?powers[Math.floor(Math.random()*powers.length)]:player.origin;
let al=$("alignment").value;
if(al==="Herói")player.justice=3;
if(al==="Anti-herói")player.chaos=2;
if(al==="Vilão")player.ambition=3;
render();
}

function endings(){
let j=player.justice,a=player.ambition,c=player.chaos,auth=player.authority;
let f=player.flags,r=player.relationships;
let e=[];
if(j>=8)e.push(["HERÓI NÚMERO UM","Você se torna o maior símbolo de esperança do mundo."]);
if(j>=5&&a+c>=4)e.push(["ANTI-HERÓI","Você salva vidas, mas seus métodos assustam a população."]);
if(a+c>=9)e.push(["IMPERADOR DO CAOS","Você derruba o sistema e governa pelo medo."]);
if(auth>=7&&f.government)e.push(["ARMA DO GOVERNO","Você se torna o maior recurso militar do Estado."]);
if(f.powerup)e.push(["EVOLUÇÃO GÊNESIS","Você ultrapassa os limites humanos."]);
if(f.truth&&j>=5)e.push(["FIM DOS SEGREDOS","Você expõe a conspiração mundial."]);
if(f.destroyed)e.push(["LEGADO QUEBRADO","Você destrói o laboratório e liberta os experimentos."]);
if(f.shadow)e.push(["GUARDIÃO DAS SOMBRAS","Você protege a cidade sem reconhecimento."]);
if(f.double)e.push(["AGENTE DUPLO","Você destrói a operação por dentro."]);
if(f.rebels)e.push(["LÍDER DA REVOLTA","Você muda o equilíbrio mundial."]);
if(f.voss&&a>=3)e.push(["HERDEIRO DE VOSS","Você assume o legado do cientista."]);
if(r.Luna>=5)e.push(["UM FUTURO COM LUNA","Vocês constroem uma vida além dos poderes."]);
if(r.Dante>=5)e.push(["IRMÃOS DE BATALHA","A rivalidade vira uma parceria lendária."]);
if(f.scandal)e.push(["REFORMADOR DA ACADEMIA","Você transforma a instituição."]);
if(!e.length)e.push(["DESTINO INDEFINIDO","Seu futuro permanece desconhecido."]);
return e;
}

function finish(){
let e=endings();
$("game").innerHTML=`<p class="small">EPÍLOGO</p><h2>SEU LEGADO</h2>
${e.map(x=>`<div class="stat"><h3>${x[0]}</h3>${x[1]}</div>`).join("")}
<p>Finais conquistados nesta campanha: ${e.length}</p>
<button onclick="showMenu()">Menu de saves</button>
<button onclick="createCharacter()">Nova jornada</button>`;
player.ending=e[0][0];
updateSide();
}

function getSaves(){
try{return JSON.parse(localStorage.getItem("heroesLegacy")||"[]")}
catch{return []}
}

function saveGame(){
if(!player)return alert("Nenhuma campanha ativa.");
let s=getSaves();
s[currentSlot]=player;
localStorage.setItem("heroesLegacy",JSON.stringify(s));
alert("Campanha salva!");
}

function showMenu(){
player=null;
let s=getSaves();
$("game").innerHTML=`<h2>ARQUIVOS DE JOGO</h2>
<p>Escolha uma campanha ou crie uma nova.</p>
${[0,1,2,3,4].map(i=>`<div class="stat">Save ${i+1}: ${s[i]?s[i].name+" — Capítulo "+(s[i].chapter+1):"Vazio"}<br>
<button onclick="openSave(${i})">Abrir / Criar</button>
${s[i]?`<button onclick="exportSave(${i})">Exportar</button>`:""}</div>`).join("")}
<h3>Importar campanha</h3><input type="file" id="importFile" accept=".json">
<button onclick="importSave()">Importar arquivo</button>`;
$("playerName").textContent="MENU";
$("playerInfo").textContent="Escolha seu save.";
$("stats").innerHTML="";
$("reputation").innerHTML="";
$("relations").innerHTML="";
}

function openSave(i){
currentSlot=i;
let s=getSaves();
if(s[i]){player=s[i];render()}
else createCharacter();
}

function exportSave(i){
let s=getSaves()[i];
if(!s)return;
let blob=new Blob([JSON.stringify(s)],{type:"application/json"});
let a=document.createElement("a");
a.href=URL.createObjectURL(blob);
a.download="heroes-legacy-save.json";
a.click();
}

function importSave(){
let file=$("importFile").files[0];
if(!file)return alert("Escolha um arquivo.");
let reader=new FileReader();
reader.onload=()=>{
try{
let data=JSON.parse(reader.result);
if(!data.name||!data.stats)throw Error();
let s=getSaves();
let i=s.findIndex(x=>!x);
if(i<0)i=0;
s[i]=data;
localStorage.setItem("heroesLegacy",JSON.stringify(s));
alert("Campanha importada no Save "+(i+1));
showMenu();
}catch{alert("Arquivo inválido.")}
};
reader.readAsText(file);
}

showMenu();
</script>
</body>
</html>
