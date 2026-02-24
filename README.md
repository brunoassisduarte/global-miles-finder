<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Global Miles Finder</title>

<style>
body{
  font-family: Arial, sans-serif;
  background:#0f0f0f;
  color:#fff;
  margin:0;
}

header{
  background:#111;
  padding:20px;
  text-align:center;
  font-size:22px;
  font-weight:bold;
  border-bottom:1px solid #222;
}

.container{
  padding:20px;
  max-width:1100px;
  margin:auto;
}

.search-box{
  background:#1a1a1a;
  padding:20px;
  border-radius:12px;
  margin-bottom:25px;
}

input, button{
  padding:10px;
  margin:5px 0;
  border-radius:6px;
  border:none;
}

input{
  width:100%;
  background:#2a2a2a;
  color:white;
}

button{
  background:#1a73e8;
  color:white;
  cursor:pointer;
  width:100%;
  font-weight:bold;
}

.card{
  background:#1a1a1a;
  padding:20px;
  border-radius:12px;
  margin-bottom:20px;
  border:1px solid #222;
}

.airline{
  font-size:20px;
  font-weight:bold;
}

.alliance{
  display:inline-block;
  padding:5px 10px;
  border-radius:6px;
  font-size:12px;
  margin-top:5px;
}

.oneworld{ background:#00205b; }
.star{ background:black; color:gold; }
.skyteam{ background:#0033a0; }

.direct{ color:#00ff99; font-weight:bold; }
.stop{ color:#ff4d4d; font-weight:bold; }

.program{
  background:#141414;
  padding:15px;
  margin-top:15px;
  border-radius:10px;
  border:1px solid #333;
}

.cabin{
  background:#1c1c1c;
  padding:10px;
  margin-top:8px;
  border-radius:8px;
}

.seats-high{ color:#00ff99; font-weight:bold; }
.seats-medium{ color:#ffd000; font-weight:bold; }
.seats-low{ color:#ff4d4d; font-weight:bold; }

.emit{
  display:inline-block;
  margin-top:10px;
  padding:8px 14px;
  background:#1a73e8;
  border-radius:6px;
  text-decoration:none;
  color:white;
  font-weight:bold;
}
</style>
</head>

<body>

<header>✈ Global Miles Finder – Award Search Pro</header>

<div class="container">

<div class="search-box">
  <input type="text" placeholder="Origem (ex: GRU)">
  <input type="text" placeholder="Destino (ex: MCO)">
  <input type="date">
  <button onclick="buscar()">Buscar Voos</button>
</div>

<div id="results"></div>

</div>

<script>

function buscar(){

const results = document.getElementById("results");
results.innerHTML = "";

const dados = [
{
 airline:"American Airlines",
 alliance:"oneworld",
 direct:true,
 departure:"22:30",
 arrival:"05:40",
 programs:[
   {
     name:"AAdvantage",
     link:"https://www.aa.com",
     cabins:{
       economy:{miles:32000,money:390,taxes:170,seats:4},
       business:{miles:88000,money:1050,taxes:240,seats:1}
     }
   },
   {
     name:"British Airways Executive Club",
     link:"https://www.britishairways.com",
     cabins:{
       economy:{miles:30000,money:380,taxes:160,seats:5},
       business:{miles:85000,money:990,taxes:230,seats:2}
     }
   }
 ]
},
{
 airline:"LATAM",
 alliance:"oneworld",
 direct:false,
 departure:"09:10",
 arrival:"18:45",
 programs:[
   {
     name:"LATAM Pass",
     link:"https://www.latamairlines.com",
     cabins:{
       economy:{miles:35000,money:420,taxes:180,seats:6},
       business:{miles:95000,money:1150,taxes:250,seats:3}
     }
   }
 ]
}
];

dados.forEach(voo=>{

let allianceNome="";
if(voo.alliance==="oneworld") allianceNome="Oneworld";
if(voo.alliance==="star") allianceNome="Star Alliance";
if(voo.alliance==="skyteam") allianceNome="SkyTeam";

let tipoVoo = voo.direct 
  ? `<span class="direct">VOO DIRETO</span>` 
  : `<span class="stop">COM ESCALA</span>`;

let html = `
<div class="card">
<div class="airline">${voo.airline}</div>
<div class="alliance ${voo.alliance}">${allianceNome}</div>
<p>${tipoVoo}</p>
<p><strong>${voo.departure}</strong> → <strong>${voo.arrival}</strong></p>
`;

voo.programs.forEach(program=>{

html += `<div class="program">
<strong>Programa:</strong> ${program.name}<br>`;

Object.entries(program.cabins).forEach(([cabine,dadosCabine])=>{

let cor="seats-high";
if(dadosCabine.seats<=2) cor="seats-low";
else if(dadosCabine.seats<=4) cor="seats-medium";

html += `
<div class="cabin">
<strong>${cabine.toUpperCase()}</strong><br>
Milhas: ${dadosCabine.miles.toLocaleString()}<br>
Dinheiro: R$ ${dadosCabine.money}<br>
Taxas: R$ ${dadosCabine.taxes}<br>
<span class="${cor}">
Assentos disponíveis: ${dadosCabine.seats}
</span>
</div>
`;

});

html += `<a href="${program.link}" target="_blank" class="emit">
Emitir no site oficial
</a>
</div>`;
});

html += "</div>";

results.innerHTML += html;

});

}

</script>




</body>
</html>
