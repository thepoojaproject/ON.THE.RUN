
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>ON THE RUN — Simple Endless Runner</title>
  <style>
    :root{ --bg:#87ceeb; --ground:#6b4f2f; --player:#ff4757; --ob:#2f3542; }
    *{box-sizing:border-box;margin:0;padding:0}
    html,body{height:100%}
    body{
      font-family:Inter,system-ui,Arial,Helvetica,sans-serif;
      background:linear-gradient(180deg,var(--bg),#bfe7ff 60%);
      display:flex;align-items:center;justify-content:center;
      padding:20px;
    }
    .wrap{
      width:100%;max-width:900px;height:560px;
      background:transparent;position:relative;
      display:flex;flex-direction:column;gap:12px;
    }
    header{
      display:flex;justify-content:space-between;align-items:center;color:#05386b;
    }
    header h1{font-size:20px}
    .controls{display:flex;gap:8px;align-items:center}
    .btn{background:#fff;border:1px solid rgba(0,0,0,0.08);padding:8px 12px;border-radius:8px;cursor:pointer}
    #gameCanvas{
      width:100%;height:420px;background:transparent;border-radius:12px;box-shadow:0 8px 24px rgba(3,10,20,0.12);
      background-image:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(0,0,0,0.02));
      display:block;touch-action:none;
    }
    .hud{display:flex;justify-content:space-between;align-items:center;color:#05386b}
    .hint{font-size:13px;color:rgba(5,56,107,0.85)}
    #jumpBtn{
      display:none;position:fixed;right:20px;bottom:22px;padding:14px;border-radius:50%;background:#fff;border:1px solid rgba(0,0,0,0.08);box-shadow:0 6px 18px rgba(0,0,0,0.12);
      font-weight:600;z-index:40;cursor:pointer;
    }
    @media (max-width:700px){ #jumpBtn{display:block} }
    .footer{
      text-align:center;
      margin-top:8px;
      color:#05386b;
      font-size:13px;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <h1>ON THE RUN</h1>
      <div class="controls">
        <div class="score">Score: <span id="score">0</span></div>
        <button id="startBtn" class="btn">Start</button>
        <button id="pauseBtn" class="btn">Pause</button>
        <button id="resetBtn" class="btn">Reset</button>
      </div>
    </header>

    <canvas id="gameCanvas" width="900" height="420"></canvas>

    <div class="hud">
      <div class="hint">Press <strong>Space</strong> or tap to jump • Avoid obstacles</div>
      <div class="best">Best: <span id="best">0</span></div>
    </div>

    <div class="footer">Made with ❤ by Armeen</div>
  </div>

  <button id="jumpBtn">Jump</button>

  <script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const bestEl = document.getElementById('best');
    const startBtn = document.getElementById('startBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const resetBtn = document.getElementById('resetBtn');
    const jumpBtn = document.getElementById('jumpBtn');

    const W = canvas.width;
    const H = canvas.height;

    let running = false;
    let paused = false;
    let lastTime = 0;
    let spawnTimer = 0;
    let spawnInterval = 1400;
    let obstacles = [];
    let speed = 280;
    let gravity = 1400;
    let score = 0;
    let best = Number(localStorage.getItem('armeen_best') || 0);
    bestEl.textContent = best;

    const player = { x: 80, y: H - 100, w: 48, h: 56, vy: 0, onGround: true, color: '#ff4757' };
    const groundY = H - 64;

    function collides(a,b){ return !(a.x + a.w < b.x || a.x > b.x + b.w || a.y + a.h < b.y || a.y > b.y + b.h); }

    startBtn.onclick = () => { if(!running) start(); else if(paused) resume(); };
    pauseBtn.onclick = () => { if(running) togglePause(); };
    resetBtn.onclick = resetGame;
    jumpBtn.onclick = playerJump;

    document.addEventListener('keydown', (e)=>{ if(e.code==='Space') playerJump(); if(e.code==='KeyP') togglePause(); if(e.code==='KeyR') resetGame(); });
    canvas.addEventListener('pointerdown', playerJump);

    function playerJump(){ if(!running) start(); if(paused) return; if(player.onGround){ player.vy=-600; player.onGround=false; } }
    function start(){ running=true; paused=false; lastTime=performance.now(); spawnTimer=0; obstacles=[]; score=0; speed=280; spawnInterval=1400; player.y=groundY-player.h; player.vy=0; player.onGround=true; requestAnimationFrame(loop);}
    function togglePause(){ paused=!paused; if(!paused){ lastTime=performance.now(); requestAnimationFrame(loop); } }
    function resume(){ paused=false; lastTime=performance.now(); requestAnimationFrame(loop); }
    function resetGame(){ running=false; paused=false; obstacles=[]; score=0; scoreEl.textContent=score; player.y=groundY-player.h; player.vy=0; player.onGround=true; draw(); }

    function spawnObstacle(){
      const h=30+Math.random()*66;
      const w=18+Math.random()*40;
      const gapFromGround = Math.random()<0.2?120+Math.random()*80:0;
      obstacles.push({ x: W+20, y: groundY-h-gapFromGround, w:w, h:h, passed:false });
    }

    function loop(now){
      if(!running||paused) return;
      const dt = Math.min(40, now-lastTime)/1000;
      lastTime=now;
      update(dt);
      draw();
      requestAnimationFrame(loop);
    }

    function update(dt){
      player.vy += gravity*dt;
      player.y += player.vy*dt;
      if(player.y+player.h>=groundY){ player.y=groundY-player.h; player.vy=0; player.onGround=true; }

      for(let i=obstacles.length-1;i>=0;i--){
        const o=obstacles[i];
        o.x -= speed*dt;
        if(!o.passed && o.x+o.w<player.x){ score+=1; o.passed=true; scoreEl.textContent=score; if(score%5===0){ speed+=30; if(spawnInterval>650) spawnInterval-=80; } }
        if(o.x+o.w<-50) obstacles.splice(i,1);
        if(collides(player,o)) gameOver();
      }

      spawnTimer += dt*1000;
      if(spawnTimer>spawnInterval){ spawnTimer=0; spawnObstacle(); }
    }

    function gameOver(){
      running=false;
      if(score>best){ best=score; localStorage.setItem('armeen_best', best); bestEl.textContent=best; }
      setTimeout(()=>{ alert('Game Over! Score: '+score); },50);
    }

    function drawRoundedRect(ctx,x,y,w,h,r,color){ ctx.fillStyle=color||'#2f3542'; ctx.beginPath(); ctx.moveTo(x+r,y); ctx.lineTo(x+w-r,y); ctx.quadraticCurveTo(x+w,y,x+w,y+r); ctx.lineTo(x+w,y+h-r); ctx.quadraticCurveTo(x+w,y+h,x+w-r,y+h); ctx.lineTo(x+r,y+h); ctx.quadraticCurveTo(x,y+h,x,y+h-r); ctx.lineTo(x,y+r); ctx.quadraticCurveTo(x,y,x+r,y); ctx.closePath(); ctx.fill(); }

    function draw(){
      ctx.clearRect(0,0,W,H);
      const g = ctx.createLinearGradient(0,0,0,H);
      g.addColorStop(0,'rgba(255,255,255,0.06)'); g.addColorStop(1,'rgba(0,0,0,0.02)');
      ctx.fillStyle=g; ctx.fillRect(0,0,W,H);
      ctx.fillStyle='#6b4f2f'; ctx.fillRect(0,groundY,W,H-groundY);
      drawRoundedRect(ctx,player.x,player.y,player.w,player.h,8,player.color);
      ctx.fillStyle='#222'; ctx.fillRect(player.x+player.w-16,player.y+18,6,6);
      ctx.fillStyle='#2f3542'; for(const o of obstacles){ drawRoundedRect(ctx,o.x,o.y,o.w,o.h,4); }
      ctx.strokeStyle='rgba(255,255,255,0.08)'; ctx.lineWidth=1; ctx.beginPath(); ctx.moveTo(0,groundY); ctx.lineTo(W,groundY); ctx.stroke();
      const shadowW = player.w*(1-(player.y-(groundY-player.h))/220); ctx.fillStyle='rgba(0,0,0,0.12)'; ctx.beginPath(); ctx.ellipse(player.x+player.w/2,groundY+6,shadowW/2,8,0,0,Math.PI*2); ctx.fill();
    }

    draw();
  </script>
</body>
</html>
# ON.THE.RUN
