<!DOCTYPE html>
<html>
<head>
  <title>Ages of War 3 - English Version</title>
  <style>
    body { font-family: Arial; text-align:center; }
    canvas { border:1px solid black; background:#87CEEB; margin-top:20px; }
    button { margin:5px; padding:10px 20px; font-size:16px; }
  </style>
</head>
<body>
<h1>Ages of War 3</h1>

<canvas id="map" width="900" height="500"></canvas>

<div id="info">
  <p id="USAInfo"></p>
  <p id="USSRInfo"></p>
  <p id="FinlandInfo"></p>
  <p id="ChinaInfo"></p>
</div>

<script>
window.onload = function() {
  const canvas = document.getElementById("map");
  const ctx = canvas.getContext("2d");

  // --- Nations ---
  const nations = {
    USA: {gold:500, pop:50, infantry:0, tank:0, plane:0, city:0, factory:0, goldmine:0, color:"#FF0000"},
    USSR: {gold:500, pop:50, infantry:0, tank:0, plane:0, city:0, factory:0, goldmine:0, color:"#0000FF"},
    Finland: {gold:300, pop:30, infantry:0, tank:0, plane:0, city:0, factory:0, goldmine:0, color:"#00FF00"},
    China: {gold:400, pop:40, infantry:0, tank:0, plane:0, city:0, factory:0, goldmine:0, color:"#FFFF00"}
  };

  // --- Map positions ---
  const areas = {
    USA: {x:150, y:300},
    USSR: {x:750, y:150},
    Finland: {x:600, y:50},
    China: {x:200, y:100}
  };

  function drawMap(){
    ctx.clearRect(0,0,canvas.width,canvas.height);
    ctx.font="14px Arial";
    for(let n in areas){
      const a=areas[n];
      const nat=nations[n];
      ctx.fillStyle=nat.color;
      ctx.beginPath();
      ctx.arc(a.x,a.y,30,0,Math.PI*2);
      ctx.fill();
      ctx.fillStyle="black";
      ctx.fillText(n,a.x-20,a.y+45);
      ctx.fillText(`Inf:${nat.infantry} Tank:${nat.tank} Plane:${nat.plane}`, a.x-40,a.y-40);
      ctx.fillText(`Pop:${nat.pop} Gold:${nat.gold}`, a.x-40,a.y-55);
    }
  }

  function updateInfo(){
    for(let n in nations){
      document.getElementById(n+"Info").innerText=
        `${n} - Gold: ${nations[n].gold}, Population: ${nations[n].pop}, Units: Inf:${nations[n].infantry} Tank:${nations[n].tank} Plane:${nations[n].plane}`;
    }
  }

  function armyStrength(nat){
    return nat.infantry*1 + nat.tank*5 + nat.plane*10;
  }

  // --- Bots build automatically ---
  function botsBuild(){
    ["USSR","Finland","China"].forEach(n=>{
      const nat=nations[n];
      if(nat.gold>=700 && Math.random()<0.3){ nat.goldmine++; nat.gold-=700; }
      else if(nat.gold>=500 && Math.random()<0.5){ nat.factory++; nat.gold-=500; }
      else if(nat.gold>=100 && Math.random()<0.7){ nat.city++; nat.gold-=100; nat.pop+=5; }
      if(nat.gold>=500 && nat.pop>=10 && Math.random()<0.3){ nat.plane++; nat.gold-=500; nat.pop-=10; }
      else if(nat.gold>=200 && nat.pop>=5 && Math.random()<0.5){ nat.tank++; nat.gold-=200; nat.pop-=5; }
      else if(nat.gold>=50 && nat.pop>=1 && Math.random()<0.7){ nat.infantry++; nat.gold-=50; nat.pop-=1; }
    });
  }

  // --- Bots attack automatically ---
  function botsAttack(){
    const alive = Object.keys(nations).filter(n=>n.pop>0);
    if(alive.length<=1) return;
    for(let i=0;i<alive.length;i++){
      for(let j=i+1;j<alive.length;j++){
        const n1 = nations[alive[i]];
        const n2 = nations[alive[j]];
        const power1 = armyStrength(n1);
        const power2 = armyStrength(n2);
        if(power1===0 && power2===0) continue;
        if(power1>power2){
          const loot=Math.floor(n2.gold*0.05);
          n1.gold+=loot;
          n2.gold-=loot;
          n2.pop=Math.max(0,n2.pop-Math.floor(power1/10));
        } else if(power2>power1){
          const loot=Math.floor(n1.gold*0.05);
          n2.gold+=loot;
          n1.gold-=loot;
          n1.pop=Math.max(0,n1.pop-Math.floor(power2/10));
        }
      }
    }
    drawMap();
    updateInfo();
  }

  // --- Gold production per second ---
  setInterval(()=>{
    for(let n in nations){
      const nat=nations[n];
      nat.gold+=nat.city*2 + nat.factory*10 + nat.goldmine*50;
    }
    updateInfo();
  },1000);

  // --- Main loop every minute ---
  setInterval(()=>{
    botsBuild();
    botsAttack();
  },60000);

  drawMap();
  updateInfo();
};
</script>
</body>
</html>
