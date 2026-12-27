
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HEROES: LEGACY</title>
<style>
:root {
  --bg:#090d18; --panel:#151d30; --panel2:#1d2940;
  --purple:#9565ff; --cyan:#52d9e8; --red:#ff526b;
  --text:#eef2ff; --muted:#9ca9c4; --green:#56df9b;
}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:Arial,sans-serif}
button,input,select{font:inherit}
button{border:0;border-radius:9px;padding:11px 15px;background:var(--purple);color:white;font-weight:bold;cursor:pointer}
button:hover{filter:brightness(1.15)}
button.secondary{background:#34415d}
button.danger{background:#a8324b}
button:disabled{opacity:.4;cursor:not-allowed}
header{padding:18px;text-align:center;background:#10182a;border-bottom:1px solid #29334a}
header h1{margin:0;color:var(--cyan);letter-spacing:4px;font-size:25px}
header p{margin:6px 0 0;color:var(--muted);font-size:12px}
main{max-width:1100px;margin:auto;padding:16px}
.panel{background:var(--panel);border:1px solid #293650;border-radius:14px;padding:17px;margin-bottom:14px}
h2,h3{margin-top:0}
h2{color:var(--cyan)}
h3{color:#c5b0ff}
label{display:block;margin:10px 0 5px;color:var(--muted);font-size:13px}
input,select{width:100%;padding:12px;background:#0d1424;border:1px solid #35435f;border-radius:8px;color:white}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px}
.hidden{display:none!important}
.muted{color:var(--muted)}
.small{font-size:12px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(110px,1fr));gap:8px}
.stat{background:#0e1729;padding:10px;border-radius:9px}
.stat strong{display:block;font-size:19px;color:var(--cyan)}
.bar{height:9px;background:#303b53;border-radius:20px;overflow:hidden;margin-top:7px}
.bar span{display:block;height:100%;background:var(--green)}
#gameLayout{display:grid;grid-template-columns: minmax(0,2fr) minmax(260px,1fr);gap:14px}
#world{background:#080e19;border:2px solid #364563;border-radius:12px;width:100%;display:block;touch-action:none}
#log{height:180px;overflow:auto;background:#0c1423;padding:10px;border-radius:9px;font-size:13px;line-height:1.5}
#choices{display:flex;flex-wrap:wrap;gap:8px}
.controls{display:grid;grid-template-columns:repeat(3,55px);justify-content:center;gap:5px;margin-top:12px}
.controls button{padding:12px 0;background:#33415e}
.menu{display:flex;gap:7px;flex-wrap:wrap;margin-bottom:12px}
.menu button{background:#263650}
#toast{position:fixed;bottom:15px;left:50%;transform:translateX(-50%);background:#243653;padding:12px 18px;border-radius:10px;display:none;z-index:10}
@media(max-width:720px){#gameLayout{grid-template-columns:1fr}header h1{font-size:20px}}
</style>
</head>
<body>
<header>
<h1>HEROES: LEGACY</h1>
<p>SEU PODER. SUAS ESCOLHAS. SEU LEGADO.</p>
</header>
<main>

<section id="startScreen" class="panel">
<h2>Uma nova geração de heróis</h2>
<p>O mundo mudou quando pessoas começaram a manifestar habilidades extraordinárias. Algumas se tornaram símbolos de esperança. Outras, armas. E algumas decidiram que o mundo precisava ser reconstruído.</p>
<p>Você ainda não é um herói. Mas alguma coisa dentro de você está prestes a despertar.</p>
<div class="grid">
<div>
<h3>Nova campanha</h3>
<label>Nome do personagem</label>
<input id="charName" maxlength="22" placeholder="Como você se chama?">
<label>Idade</label>
<input id="charAge" type="number" min="15" max="50" value="18">
<label>Origem dos poderes</label>
<select id="origin">
<option value="mutation">Mutação espontânea</option>
<option value="hereditary">Herança familiar</option>
<option value="experiment">Experimento científico</option>
<option value="technology">Tecnologia experimental</option>
<option value="unknown">Origem desconhecida</option>
</select>
<label>Habilidade principal</label>
<select id="power">
<option value="kinetic">Energia cinética</option>
<option value="strength">Superforça</option>
<option value="telekinesis">Telecinese</option>
<option value="speed">Supervelocidade</option>
<option value="fire">Manipulação elemental</option>
<option value="elastic">Elasticidade</option>
<option value="illusion">Ilusões</option>
<option value="regen">Regeneração</option>
</select>
<label>Personalidade</label>
<select id="personality">
<option value="hero">Altruísta — proteger os outros</option>
<option value="ambitious">Ambicioso — chegar ao topo</option>
<option value="rebellious">Rebelde — não aceitar ordens</option>
<option value="calm">Analítico — pensar antes de agir</option>
</select>
<label>Motivação</label>
<select id="motivation">
<option value="justice">Fazer justiça</option>
<option value="family">Proteger minha família</option>
<option value="fame">Conquistar reconhecimento</option>
<option value="truth">Descobrir a verdade</option>
<option value="revenge">Vingar uma injustiça</option>
</select>
<button onclick="newGame()">Começar minha história</button>
</div>
<div>
<h3>Carregar campanha</h3>
<label>Slot de salvamento</label>
<select id="loadSlot"></select>
<button class="secondary" onclick="loadGame()">Carregar jogo</button>
<p class="muted small">Você pode manter campanhas diferentes em slots separados. Também é possível exportar um arquivo de salvamento para compartilhar.</p>
</div>
</div>
</section>

<section id="gameScreen" class="hidden">
<div class="menu">
<button onclick="showTab('story')">História</button>
<button onclick="showTab('explore')">Explorar</button>
<button onclick="showTab('training')">Treinar</button>
<button onclick="showTab('missions')">Missões</button>
<button onclick="showTab('relationships')">Relações</button>
<button onclick="showTab('save')">Salvar</button>
</div>

<div id="gameLayout">
<div>
<section id="storyTab" class="panel">
<h2 id="chapterTitle">Capítulo 1</h2>
<p id="storyText"></p>
<div id="choices"></div>
</section>

<section id="exploreTab" class="panel hidden">
<h2>Exploração livre</h2>
<p class="muted">Explore o ambiente, encontre objetos e evite os perigos. Use WASD, as setas ou os controles na tela.</p>
<canvas id="world" width="640" height="400"></canvas>
<div class="controls">
<span></span><button onclick="move(0,-1)">▲</button><span></span>
<button onclick="move(-1,0)">◀</button><button onclick="usePower()">PODER</button><button onclick="move(1,0)">▶</button>
<span></span><button onclick="move(0,1)">▼</button><span></span>
</div>
<p id="worldMessage" class="muted small">Encontre a saída verde.</p>
<button onclick="startMission()">Iniciar missão de campo</button>
</section>

<section id="trainingTab" class="panel hidden">
<h2>Centro de treinamento</h2>
<p>Desenvolva seu potencial. Cada sessão consome energia, mas melhora seus atributos.</p>
<div class="grid">
<button onclick="train('strength')">Treinar força</button>
<button onclick="train('control')">Treinar controle</button>
<button onclick="train('agility')">Treinar agilidade</button>
<button onclick="train('resistance')">Treinar resistência</button>
<button onclick="train('power')">Praticar poder</button>
</div>
<p id="trainingMessage" class="muted"></p>
</section>

<section id="missionsTab" class="panel hidden">
<h2>Quadro de missões</h2>
<div id="missionList"></div>
</section>

<section id="relationshipsTab" class="panel hidden">
<h2>Relacionamentos</h2>
<div id="relationshipList"></div>
</section>

<section id="saveTab" class="panel hidden">
<h2>Gerenciar campanha</h2>
<label>Salvar no slot</label>
<select id="saveSlot"></select>
<button onclick="saveGame()">Salvar campanha</button>
<button class="secondary" onclick="exportGame()">Exportar salvamento</button>
<label>Importar salvamento JSON</label>
<input id="importFile" type="file" accept=".json,application/json">
<button class="secondary" onclick="importGame()">Importar campanha</button>
<p class="muted small">O progresso também é guardado automaticamente neste navegador.</p>
</section>
</div>

<aside>
<section class="panel">
<h3 id="heroName">Personagem</h3>
<p class="muted small" id="heroInfo"></p>
<div class="stats">
<div class="stat">Vida<strong id="health">100</strong><div class="bar"><span id="healthBar"></span></div></div>
<div class="stat">Energia<strong id="energy">100</strong><div class="bar"><span id="energyBar"></span></div></div>
<div class="stat">Nível<strong id="level">1</strong></div>
<div class="stat">Experiência<strong id="xp">0</strong></div>
</div>
<h3 style="margin-top:18px">Atributos</h3>
<div id="attributes" class="stats"></div>
<h3 style="margin-top:18px">Alinhamento</h3>
<p id="alignment" class="small"></p>
</section>
<section class="panel">
<h3>Registro de acontecimentos</h3>
<div id="log"></div>
</section>
</aside>
</div>
</section>
</main>
<div id="toast"></div>

<script>
const $ = id => document.getElementById(id);
const slots = 5;
let game = null;
let currentTab = "story";
let world = {x:45,y:45,exitX:575,exitY:335,items:[],enemies:[],mission:false,done:false};

const chapters = [
{
title:"Capítulo 1 — Um dia comum",
text:"A cidade de Nova Aurora parece tranquila. Telões anunciam a Academia Atlas, instituição que prepara jovens com habilidades especiais. Você está voltando para casa quando sente uma vibração estranha no corpo. Um ônibus perde o controle perto de uma faixa de pedestres. Pessoas gritam. Você percebe que consegue fazer algo, mas não sabe o quê.",
choices:[
["Salvar as pessoas", {justice:2,integrity:2,xp:30}, "Você corre para ajudar. Seu corpo reage antes da sua mente. Uma energia desconhecida explode ao seu redor."],
["Observar antes de agir", {control:2,xp:20}, "Você analisa a situação e encontra uma maneira de ajudar sem colocar todos em risco."],
["Usar o caos para testar o poder", {chaos:2,ambition:2,xp:25}, "Você sente uma força impressionante. Pela primeira vez, percebe o quanto pode ser poderoso."]
]
},
{
title:"Capítulo 2 — O despertar",
text:"Após o incidente, você acorda em uma sala médica. Uma mulher de jaleco se apresenta como Helena Cross, diretora da Academia Atlas. Ela afirma que seus exames revelaram algo incomum. A imprensa já está chamando você de novo fenômeno.",
choices:[
["Aceitar ajuda da Academia", {authority:2,integrity:1}, "Helena oferece treinamento e proteção. Você aceita conhecer a instituição."],
["Exigir respostas", {justice:2,chaos:1}, "Você exige saber por que seus dados foram coletados. Helena parece desconfortável."],
["Recusar qualquer controle", {ambition:2,chaos:2}, "Você deixa claro que ninguém será dono do seu poder."]
]
},
{
title:"Capítulo 3 — Academia Atlas",
text:"A Academia Atlas é maior do que você imaginava. Jovens de todo o país treinam ali. Você conhece Luna, especialista em ilusões; Dante, que controla combustão; e Rafael, capaz de alterar a elasticidade do próprio corpo. Dante olha para você e sorri: 'Então você é a nova sensação?'",
choices:[
["Responder com simpatia", {luna:2,dante:1,rafael:1}, "Luna sorri. Rafael parece aliviado. Dante ainda quer competir."],
["Desafiar Dante", {dante:-1,ambition:2}, "Dante aceita o desafio. A rivalidade começa."],
["Manter distância", {control:1}, "Você prefere observar. Nem todos na Academia parecem confiáveis."]
]
},
{
title:"Capítulo 4 — O primeiro teste",
text:"O treinamento começa. Um drone de combate é ativado na arena. Os alunos precisam demonstrar controle, não apenas força. O instrutor avisa: 'Um herói que não controla o próprio poder é um perigo.'",
choices:[
["Proteger os colegas", {integrity:2,resistance:1,xp:30}, "Você se coloca entre o drone e os outros. Seu controle ainda falha, mas sua coragem chama atenção."],
["Concentrar toda a força no alvo", {strength:2,ambition:1,xp:30}, "O impacto destrói o alvo. A arena fica em silêncio."],
["Vencer usando estratégia", {control:2,agility:1,xp:30}, "Você identifica o ponto fraco do drone e vence com precisão."]
]
},
{
title:"Capítulo 5 — O segredo da família",
text:"Uma mensagem anônima chega ao seu celular: 'A Academia não contou tudo. Procure o arquivo GENESIS.' Ao mesmo tempo, sua família começa a receber ligações de números desconhecidos.",
choices:[
["Investigar o arquivo", {justice:2,chaos:1}, "Você encontra uma referência a um projeto antigo chamado Genesis."],
["Conversar com a família", {family:2,integrity:1}, "Sua família revela que alguém já procurou por você antes do despertar."],
["Contar tudo a Helena", {authority:2}, "Helena diz que vai investigar. Mas parece saber mais do que admite."]
]
},
{
title:"Capítulo 6 — Programa Ápex",
text:"Helena apresenta um programa reservado: Ápex. Os participantes recebem treinamento avançado, acesso a equipamentos e missões especiais. O programa é patrocinado por uma organização chamada Helix. Dante já aceitou. Luna demonstra preocupação.",
choices:[
["Aceitar o programa Ápex", {ambition:2,authority:2}, "Você assina. Uma nova porta se abre, mas agora seus resultados serão monitorados."],
["Recusar e investigar a Helix", {justice:2,chaos:2}, "Você não confia na proposta. Decide descobrir quem está por trás dela."],
["Aceitar, mas manter um plano próprio", {ambition:1,control:1,chaos:1}, "Você entra no programa sem entregar sua confiança. É um jogo perigoso."]
]
},
{
title:"Capítulo 7 — Primeira missão",
text:"Uma instalação da Helix sofre uma invasão. A equipe Ápex é enviada para resgatar funcionários e recuperar um dispositivo. No local, você encontra documentos com seu nome.",
choices:[
["Priorizar o resgate", {integrity:2,justice:1,xp:40}, "Você salva os funcionários. O dispositivo fica para trás, mas vidas foram preservadas."],
["Recuperar o dispositivo", {ambition:2,authority:1,xp:45}, "Você recupera o objeto. Os documentos revelam que seu caso foi acompanhado antes do despertar."],
["Investigar os arquivos", {justice:2,chaos:1,xp:35}, "Você encontra provas de que a Helix monitorava jovens com potencial especial."]
]
},
{
title:"Capítulo 8 — O arquivo Genesis",
text:"Você invade o arquivo digital e descobre que o projeto Genesis pesquisava formas de fabricar pessoas com poderes. Alguns registros foram apagados. Um nome aparece repetidamente: Adrian Voss, cientista desaparecido.",
choices:[
["Vazar os documentos", {justice:3,authority:-1}, "A opinião pública se volta contra a Helix. A Academia exige explicações."],
["Guardar as provas em segredo", {control:2,ambition:1}, "Você mantém as informações escondidas. Ter conhecimento pode ser uma vantagem."],
["Negociar com a Helix", {chaos:2,ambition:2}, "Você recebe uma proposta: poder e influência em troca de silêncio."]
]
},
{
title:"Capítulo 9 — O torneio",
text:"A Academia organiza um torneio transmitido ao vivo. É sua chance de provar que merece estar entre os melhores. Dante está do outro lado da arena. Luna acompanha tudo da arquibancada.",
choices:[
["Lutar com honra", {integrity:2,dante:1,xp:50}, "A luta é intensa. Você vence ou perde, mas conquista respeito."],
["Usar uma técnica arriscada", {ambition:2,chaos:1,xp:55}, "Você surpreende a plateia. Os avaliadores ficam impressionados com seu potencial."],
["Proteger seu rival de um acidente", {justice:2,dante:2,xp:40}, "Você interrompe a luta para salvar Dante. Ele nunca esquecerá isso."]
]
},
{
title:"Capítulo 10 — A verdade de Voss",
text:"Adrian Voss aparece em uma transmissão clandestina. Ele afirma que a Helix pretende controlar todos os indivíduos com poderes. Segundo ele, a Academia Atlas também participa do plano. Você recebe um convite para encontrá-lo.",
choices:[
["Encontrar Voss", {justice:2,chaos:1}, "Voss entrega parte da verdade. Ele quer destruir o sistema, mas seus métodos são extremos."],
["Avisar a Academia", {authority:2,integrity:1}, "Helena organiza uma operação. Você não sabe se pode confiar nela."],
["Fingir que aceitou a proposta de Voss", {ambition:2,control:1}, "Você entra no jogo dos dois lados. Qualquer erro pode custar caro."]
]
},
{
title:"Capítulo 11 — A queda de Nova Aurora",
text:"A Helix ativa um dispositivo que interfere nos poderes da cidade. Heróis perdem o controle, estruturas desabam e a população entra em pânico. A Academia pede que você escolha: proteger a cidade, assumir o controle do dispositivo ou usar a crise para tomar o poder.",
choices:[
["Salvar a cidade", {justice:3,integrity:3,xp:100}, "Você coloca as pessoas em primeiro lugar. Mesmo diante do risco, luta para impedir a catástrofe."],
["Desativar o dispositivo e expor todos", {justice:2,chaos:2,xp:80}, "Você derruba o sistema e revela os envolvidos. A cidade terá de reconstruir sua confiança."],
["Tomar o controle do dispositivo", {ambition:3,chaos:3,xp:100}, "Você sente o poder crescer. Pela primeira vez, ninguém parece capaz de impedir suas decisões."]
]
},
{
title:"Capítulo 12 — Seu legado",
text:"A crise terminou, mas o mundo mudou. A Academia, a Helix e a população aguardam sua decisão. O que você fará com tudo o que conquistou?",
choices:[
["Ser um símbolo de esperança", {justice:3,integrity:3}, "Você escolhe proteger pessoas e construir um futuro diferente."],
["Agir pelas próprias regras", {chaos:2,ambition:2}, "Você não aceita ser controlado. O mundo terá de aprender a conviver com você."],
["Governar pelo poder", {ambition:4,chaos:3}, "Você acredita que a humanidade precisa de uma mão forte. E está disposto a ser essa mão."]
]
}
];

const missionData = [
{id:"rescue",name:"Resgate no metrô",desc:"Retire civis de uma estação tomada por drones.",reward:50,done:false},
{id:"investigate",name:"Sinais da Helix",desc:"Investigue uma instalação abandonada.",reward:60,done:false},
{id:"patrol",name:"Patrulha noturna",desc:"Interrompa uma ameaça nas ruas.",reward:45,done:false}
];

function blankGame(name,age,origin,power,personality,motivation){
return {
name,age,origin,power,personality,motivation,chapter:0,level:1,xp:0,
health:100,maxHealth:100,energy:100,maxEnergy:100,
stats:{strength:5,control:5,agility:5,resistance:5},
alignment:{justice:0,ambition:0,chaos:0,authority:0,integrity:0},
relations:{luna:0,dante:0,rafael:0,helena:0,family:0,aegis:0},
missions:JSON.parse(JSON.stringify(missionData)),flags:{},finished:false,log:[]
};
}

function newGame(){
let name=$("charName").value.trim();
let age=Number($("charAge").value);
if(!name){alert("Digite o nome do personagem.");return}
if(age<15||age>50){alert("A idade deve ser entre 15 e 50.");return}
game=blankGame(name,age,$("origin").value,$("power").value,$("personality").value,$("motivation").value);
game.stats.control += game.personality==="calm"?2:0;
game.stats.strength += game.personality==="ambitious"?2:0;
game.stats.agility += game.personality==="rebellious"?2:0;
game.stats.resistance += game.personality==="hero"?2:0;
game.log.push("Sua jornada começou em Nova Aurora.");
$("startScreen").classList.add("hidden");
$("gameScreen").classList.remove("hidden");
showChapter();
render();
autoSave();
}

function showTab(tab){
currentTab=tab;
["story","explore","training","missions","relationships","save"].forEach(t=>{
$(t+"Tab").classList.toggle("hidden",t!==tab);
});
if(tab==="explore")drawWorld();
if(tab==="missions")renderMissions();
if(tab==="relationships")renderRelations();
}

function showChapter(){
if(!game)return;
let c=chapters[Math.min(game.chapter,chapters.length-1)];
$("chapterTitle").textContent=c.title;
$("storyText").textContent=c.text;
$("choices").innerHTML="";
if(game.finished){showEnding();return}
c.choices.forEach((choice,i)=>{
let b=document.createElement("button");
b.textContent=choice[0];
b.onclick=()=>choose(i);
$("choices").appendChild(b);
});
}

function choose(index){
let c=chapters[game.chapter],choice=c.choices[index];
Object.entries(choice[1]).forEach(([k,v])=>{
if(k==="xp")gainXP(v);
else if(game.alignment[k]!==undefined)game.alignment[k]+=v;
else if(game.stats[k]!==undefined)game.stats[k]=Math.max(1,game.stats[k]+v);
else if(game.relations[k]!==undefined)game.relations[k]=Math.max(-10,Math.min(10,game.relations[k]+v));
});
log(choice[2]);
game.chapter++;
if(game.chapter>=chapters.length){game.finished=true;showEnding()}
else showChapter();
render();autoSave();
}

function showEnding(){
let a=game.alignment;
let ending,title,desc;
if(a.ambition>=8&&a.chaos>=6){ending="vilain";title="O IMPÉRIO DO MEDO";desc="Você se tornou a maior ameaça que o mundo já conheceu. Sua força mudou o equilíbrio global. Alguns o chamam de salvador. Outros, de tirano. A história será escrita sob sua sombra."}
else if(a.justice>=8&&a.integrity>=5){ending="hero";title="O MAIOR HERÓI";desc="Você se tornou um símbolo de esperança. Sua trajetória inspirou uma nova geração. Mas o trabalho de proteger o mundo nunca termina."}
else if(a.chaos>=7){ending="anti";title="O ANTI-HERÓI";desc="Você não pertence a nenhuma instituição. Age quando acredita ser necessário e desafia qualquer autoridade. O mundo nunca sabe se você será sua salvação ou seu maior problema."}
else if(a.authority>=5&&a.ambition>=4){ending="weapon";title="A ARMA DO GOVERNO";desc="Você aceitou poder, influência e uma posição privilegiada. Agora trabalha para uma estrutura que poucos conhecem. Sua liberdade tem um preço."}
else if(a.justice>=5){ending="guardian";title="O GUARDIÃO DE NOVA AURORA";desc="Você escolheu proteger sua cidade. Não é uma lenda mundial, mas para quem você salvou, é tudo."}
else{ending="unknown";title="UM FUTURO INCERTO";desc="Você não se encaixa em nenhuma definição. Seu caminho ainda está sendo construído. O mundo terá de esperar para descobrir quem você será."}
$("chapterTitle").textContent="FINAL — "+title;
$("storyText").textContent=desc;
$("choices").innerHTML="<p>Final desbloqueado: "+title+"</p><button onclick='restartChapter()'>Revisitar história</button>";
game.flags.ending=ending;
log("Final desbloqueado: "+title);
}

function restartChapter(){
game.finished=false;
game.chapter=0;
game.alignment={justice:0,ambition:0,chaos:0,authority:0,integrity:0};
showChapter();render();
}

function gainXP(amount){
game.xp+=amount;
while(game.xp>=game.level*100){
game.xp-=game.level*100;
game.level++;
game.maxHealth+=10;game.health=game.maxHealth;
game.maxEnergy+=10;game.energy=game.maxEnergy;
game.stats.strength++;game.stats.control++;
log("Você subiu para o nível "+game.level+"!");
}
}

function train(type){
if(game.energy<20){$("trainingMessage").textContent="Energia insuficiente. Descanse antes de treinar.";return}
game.energy-=20;
if(type==="power"){
game.stats.control+=1;
game.stats.strength+=1;
}else game.stats[type]+=2;
gainXP(20);
$("trainingMessage").textContent="Treinamento concluído. Seus atributos melhoraram.";
log("Treinamento concluído: "+type);
render();autoSave();
}

function rest(){
game.energy=Math.min(game.maxEnergy,game.energy+25);
game.health=Math.min(game.maxHealth,game.health+10);
render();
}

function render(){
if(!game)return;
$("heroName").textContent=game.name;
$("heroInfo").textContent=game.age+" anos • "+originName(game.origin)+" • "+powerName(game.power);
$("health").textContent=game.health+"/"+game.maxHealth;
$("energy").textContent=game.energy+"/"+game.maxEnergy;
$("level").textContent=game.level;
$("xp").textContent=game.xp+"/"+(game.level*100);
$("healthBar").style.width=(game.health/game.maxHealth*100)+"%";
$("energyBar").style.width=(game.energy/game.maxEnergy*100)+"%";
$("attributes").innerHTML="";
Object.entries(game.stats).forEach(([k,v])=>{
let d=document.createElement("div");d.className="stat";
d.innerHTML=statName(k)+"<strong>"+v+"</strong>";
$("attributes").appendChild(d);
});
let a=game.alignment;
$("alignment").textContent="Justiça "+a.justice+" • Ambição "+a.ambition+" • Caos "+a.chaos+" • Autoridade "+a.authority+" • Integridade "+a.integrity;
renderMissions();
updateSlots();
}

function renderMissions(){
if(!game)return;
$("missionList").innerHTML="";
game.missions.forEach(m=>{
let d=document.createElement("div");d.className="panel";
d.innerHTML="<h3>"+m.name+"</h3><p>"+m.desc+"</p><p class='muted small'>Recompensa: "+m.reward+" XP</p>";
let b=document.createElement("button");
b.textContent=m.done?"Concluída":"Aceitar missão";
b.disabled=m.done;
b.onclick=()=>missionStart(m.id);
d.appendChild(b);$("missionList").appendChild(d);
});
let r=document.createElement("button");r.className="secondary";r.textContent="Descansar (+energia e vida)";r.onclick=rest;
$("missionList").appendChild(r);
}

function missionStart(id){
world.mission=true;world.done=false;
world.x=45;world.y=45;
world.items=[{x:250,y:120,found:false},{x:430,y:260,found:false}];
world.enemies=[{x:300,y:210,hp:2},{x:500,y:100,hp:2}];
world.exitX=575;world.exitY=335;
world.currentMission=id;
showTab("explore");
$("worldMessage").textContent="Colete os dois registros e alcance a saída. Cuidado com os drones!";
drawWorld();
}

function startMission(){
let m=game.missions.find(x=>!x.done);
if(!m){toast("Todas as missões foram concluídas!");return}
missionStart(m.id);
}

function drawWorld(){
let c=$("world"),ctx=c.getContext("2d");
ctx.clearRect(0,0,c.width,c.height);
ctx.fillStyle="#101b2c";ctx.fillRect(0,0,640,400);
ctx.strokeStyle="#1e304b";ctx.lineWidth=1;
for(let x=0;x<640;x+=40){ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,400);ctx.stroke()}
for(let y=0;y<400;y+=40){ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(640,y);ctx.stroke()}
ctx.fillStyle="#55df9b";ctx.fillRect(world.exitX-15,world.exitY-15,30,30);
ctx.fillStyle="#52d9e8";
if(world.items)world.items.filter(i=>!i.found).forEach(i=>{ctx.beginPath();ctx.arc(i.x,i.y,9,0,Math.PI*2);ctx.fill()});
ctx.fillStyle="#ff526b";
if(world.enemies)world.enemies.forEach(e=>{ctx.fillRect(e.x-11,e.y-11,22,22)});
ctx.fillStyle="#b48cff";ctx.beginPath();ctx.arc(world.x,world.y,12,0,Math.PI*2);ctx.fill();
ctx.fillStyle="white";ctx.font="12px Arial";ctx.fillText(game.name,world.x-20,world.y-20);
}

function move(dx,dy){
if(!game||currentTab!=="explore"||world.done)return;
let speed=world.mission?18:22;
world.x=Math.max(15,Math.min(625,world.x+dx*speed));
world.y=Math.max(15,Math.min(385,world.y+dy*speed));
if(world.mission){
world.items.forEach(i=>{
if(!i.found&&Math.hypot(world.x-i.x,world.y-i.y)<22){
i.found=true;log("Você encontrou um registro da missão.");toast("Registro encontrado!");
}
});
world.enemies.forEach(e=>{
if(e.hp>0&&Math.hypot(world.x-e.x,world.y-e.y)<22){
game.health-=5;
if(game.health<=0){game.health=1;world.x=45;world.y=45;toast("Você foi atingido! Recuou para a entrada.");}
}
});
if(Math.hypot(world.x-world.exitX,world.y-world.exitY)<25){
if(world.items.every(i=>i.found))completeMission();
else toast("Ainda faltam registros para coletar.");
}
}else{
if(Math.hypot(world.x-world.exitX,world.y-world.exitY)<25){
toast("Você encontrou um ponto de interesse!");
gainXP(10);
world.x=45;world.y=45;
}
}
drawWorld();render();autoSave();
}

function usePower(){
if(!game||currentTab!=="explore")return;
if(game.energy<15){toast("Energia insuficiente!");return}
game.energy-=15;
if(world.mission){
let target=world.enemies.find(e=>e.hp>0&&Math.hypot(world.x-e.x,world.y-e.y)<100);
if(target){target.hp=0;toast("Drone neutralizado!");log("Você usou seu poder para neutralizar um drone.");}
else{toast("Poder ativado! Nenhum alvo próximo.");}
}else{
gainXP(5);toast("Você praticou sua habilidade.");
}
drawWorld();render();autoSave();
}

function completeMission(){
world.done=true;world.mission=false;
let m=game.missions.find(x=>x.id===world.currentMission);
if(m&&!m.done){m.done=true;gainXP(m.reward);game.alignment.justice++;game.energy=Math.min(game.maxEnergy,game.energy+15);log("Missão concluída: "+m.name);}
$("worldMessage").textContent="Missão concluída! Você recebeu experiência.";
toast("Missão concluída!");
render();autoSave();
}

function renderRelations(){
let names={luna:"Luna",dante:"Dante",rafael:"Rafael",helena:"Helena Cross",family:"Família",aegis:"Aegis"};
$("relationshipList").innerHTML="";
Object.entries(game.relations).forEach(([k,v])=>{
let d=document.createElement("div");d.className="stat";
let status=v>=5?"Muito próximo":v>=2?"Amizade":v<=-3?"Rivalidade":"Conhecido";
d.innerHTML="<strong>"+names[k]+"</strong><span>"+status+" ("+v+")</span>";
$("relationshipList").appendChild(d);
});
}

function log(msg){
game.log.push(msg);
if(game.log.length>60)game.log.shift();
$("log").innerHTML=game.log.map(x=>"• "+escapeHTML(x)).join("<br>");
$("log").scrollTop=$("log").scrollHeight;
}

function autoSave(){
if(!game)return;
localStorage.setItem("heroes_autosave",JSON.stringify(game));
}

function updateSlots(){
let a=$("saveSlot"),b=$("loadSlot");
if(!a||!b)return;
let oldA=a.value,oldB=b.value;
a.innerHTML="";b.innerHTML="";
for(let i=1;i<=slots;i++){
let label="Slot "+i+(localStorage.getItem("heroes_slot_"+i)?" — salvo":" — vazio");
[a,b].forEach(s=>{let o=document.createElement("option");o.value=i;o.textContent=label;s.appendChild(o)});
}
a.value=oldA||"1";b.value=oldB||"1";
}

function saveGame(){
let slot=$("saveSlot").value;
localStorage.setItem("heroes_slot_"+slot,JSON.stringify(game));
autoSave();toast("Campanha salva no Slot "+slot);
updateSlots();
}

function loadGame(){
let slot=$("loadSlot").value;
let data=localStorage.getItem("heroes_slot_"+slot);
if(!data){alert("Esse slot está vazio.");return}
try{game=JSON.parse(data);openGame();toast("Campanha carregada.");}
catch(e){alert("Arquivo de salvamento inválido.");}
}

function openGame(){
$("startScreen").classList.add("hidden");
$("gameScreen").classList.remove("hidden");
showChapter();render();showTab("story");
}

function exportGame(){
let blob=new Blob([JSON.stringify(game,null,2)],{type:"application/json"});
let url=URL.createObjectURL(blob);
let a=document.createElement("a");a.href=url;a.download="heroes-legacy-"+game.name+".json";a.click();
URL.revokeObjectURL(url);
}

function importGame(){
let file=$("importFile").files[0];
if(!file){alert("Selecione um arquivo JSON.");return}
let reader=new FileReader();
reader.onload=()=>{
try{
let data=JSON.parse(reader.result);
if(!data.name||!data.stats||!data.chapter===undefined)throw new Error();
game=data;openGame();autoSave();toast("Campanha importada!");
}catch(e){alert("Esse arquivo não é um salvamento válido de HEROES: LEGACY.");}
};
reader.readAsText(file);
}

function originName(v){return {mutation:"Mutação",hereditary:"Herança familiar",experiment:"Experimento",technology:"Tecnologia",unknown:"Desconhecida"}[v]||v}
function powerName(v){return {kinetic:"Energia cinética",strength:"Superforça",telekinesis:"Telecinese",speed:"Supervelocidade",fire:"Manipulação elemental",elastic:"Elasticidade",illusion:"Ilusões",regen:"Regeneração"}[v]||v}
function statName(v){return {strength:"Força",control:"Controle",agility:"Agilidade",resistance:"Resistência"}[v]||v}
function escapeHTML(s){return String(s).replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]))}
function toast(msg){let t=$("toast");t.textContent=msg;t.style.display="block";setTimeout(()=>t.style.display="none",1800)}

document.addEventListener("keydown",e=>{
if(currentTab!=="explore")return;
let k=e.key.toLowerCase();
if(["arrowup","arrowdown","arrowleft","arrowright"," "].includes(k))e.preventDefault();
if(k==="w"||k==="arrowup")move(0,-1);
if(k==="s"||k==="arrowdown")move(0,1);
if(k==="a"||k==="arrowleft")move(-1,0);
if(k==="d"||k==="arrowright")move(1,0);
if(k===" "||k==="e")usePower();
});

updateSlots();
try{
let autosave=localStorage.getItem("heroes_autosave");
if(autosave){
let saved=JSON.parse(autosave);
if(saved&&saved.name){
let b=document.createElement("button");
b.className="secondary";
b.textContent="Continuar última campanha — "+saved.name;
b.onclick=()=>{game=saved;openGame()};
$("startScreen").appendChild(b);
}
}
}catch(e){}
</script>
</body>
</html>
