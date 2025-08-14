<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>矢を当てるシューティング（障害物回避）</title>
  <style>
    :root{
      --bg:#0f1226; --panel:#1a1f3b; --accent:#65d6ff; --good:#7CFC00; --bad:#ff6b6b; --gold:#ffd166;
      --text:#e5e9ff;
    }
    html,body{height:100%;}
    body{
      margin:0; font-family:"Segoe UI",system-ui, -apple-system, Roboto, "Hiragino Kaku Gothic ProN", Meiryo, sans-serif;
      background: radial-gradient(1200px 600px at 70% 30%, #1b2040 0%, var(--bg) 50%, #0b0e1e 100%);
      color:var(--text);
      display:grid; place-items:center; padding:12px;
    }
    .frame{width:min(100%, 960px);}
    .hud{display:flex; gap:8px; align-items:center; justify-content:space-between; margin:8px 0 6px;}
    .chip{background:var(--panel); border:1px solid #303864; padding:8px 12px; border-radius:999px; box-shadow:0 2px 10px rgba(0,0,0,.25) inset, 0 4px 14px rgba(0,0,0,.25);} 
    .btn{cursor:pointer; user-select:none; border-radius:10px; border:1px solid #3a4375; background:linear-gradient(#2a3160,#232956); color:var(--text); padding:10px 14px; box-shadow:0 6px 16px rgba(0,0,0,.35); transition:.2s transform, .2s filter;}
    .btn:hover{filter:brightness(1.1);} .btn:active{transform:translateY(1px);}
    .btn.primary{background:linear-gradient(180deg, #2f7bff, #215be4);} 
    .row{display:flex; gap:8px; align-items:center;}
    #gameCanvas{width:100%; max-width:960px; aspect-ratio: 16/10; background:linear-gradient(#121731,#090b17);
      border:1px solid #2c3563; border-radius:16px; box-shadow:0 18px 40px rgba(0,0,0,.45), 0 0 0 4px rgba(101,214,255,.05) inset;}
    .help{opacity:.9; font-size:.92rem; line-height:1.4; margin-top:8px}
    /* モバイル用の仮想ボタン */
    .touch{display:none; margin-top:8px; gap:8px;}
    .tbtn{flex:1; padding:14px; text-align:center; border-radius:12px; background:#1f2547; border:1px solid #313a6b}
    @media (max-width: 720px){ .touch{display:flex;} }
  </style>
</head>
<body>
  <div class="frame">
    <div class="hud">
      <div class="row" style="flex-wrap:wrap; gap:10px 12px">
        <div class="chip" id="scoreChip">得点: 0</div>
        <div class="chip" id="levelChip">レベル: 1</div>
        <div class="chip" id="lifeChip">ライフ: ❤️❤️❤️</div>
      </div>
      <div class="row">
        <button class="btn" id="soundBtn" aria-pressed="false">🔈 音OFF</button>
        <button class="btn" id="pauseBtn">⏸ いったん停止</button>
        <button class="btn primary" id="restartBtn">🔄 リスタート</button>
      </div>
    </div>
    <canvas id="gameCanvas" width="960" height="600" aria-label="矢を当てるシューティングゲーム"></canvas>
    <div class="touch">
      <div class="tbtn" data-act="up">⬆️ 上へ</div>
      <div class="tbtn" data-act="shoot">🏹 射つ</div>
      <div class="tbtn" data-act="down">⬇️ 下へ</div>
    </div>
    <div class="help">
      <b>操作:</b> ⬆️⬇️ または <b>W/S</b> で上下移動、<b>スペース</b>で矢を発射。障害物（右から飛来）を避けつつ、<b>右端の的</b>に矢を当ててください。的に命中すると得点 + レベルUPで難度が上がります。ライフが0でゲームオーバー。<br/>
      <small>ヒント: 障害物は矢をはじきます。空いた隙間を狙ってタイミングよく射ちましょう。</small>
    </div>
  </div>

  <script>
  (()=>{
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');

    // 便利用: ランダム / クランプ
    const rand = (a,b)=>Math.random()*(b-a)+a;
    const clamp = (v,min,max)=>Math.max(min, Math.min(max,v));

    // サウンド（WebAudio; 簡易なビープや命中音）
    const audioCtx = new (window.AudioContext||window.webkitAudioContext)();
    let soundOn = false;
    function beep(freq=440, dur=0.08, type='sine', vol=0.05){
      if(!soundOn) return; 
      const o = audioCtx.createOscillator();
      const g = audioCtx.createGain();
      o.type = type; o.frequency.value = freq; 
      g.gain.value = vol; o.connect(g).connect(audioCtx.destination);
      o.start(); o.stop(audioCtx.currentTime + dur);
    }

    // ゲームステート
    const state = {
      run:true, over:false, score:0, level:1, lives:3,
      time:0,
      keys: new Set(),
      arrows:[],
      obstacles:[],
      particles:[],
    };

    // プレイヤー（弓兵）
    const player = {x:80, y:canvas.height/2, r:18, speed: 360};

    // 的（右端）
    const target = {
      x: canvas.width - 40,
      y: canvas.height/2,
      r: 28,
      vy: 100,
    };

    // UI 更新
    const scoreChip = document.getElementById('scoreChip');
    const levelChip = document.getElementById('levelChip');
    const lifeChip = document.getElementById('lifeChip');
    function refreshHUD(){
      scoreChip.textContent = `得点: ${state.score}`;
      levelChip.textContent = `レベル: ${state.level}`;
      lifeChip.textContent = `ライフ: ${'❤️'.repeat(state.lives)}`;
    }

    // 生成関数
    function spawnObstacle(){
      const size = rand(18, 40) * (1 + state.level*0.05);
      const speed = rand(150, 260) + state.level*25;
      const y = rand(40, canvas.height-40);
      const wobble = rand(-30, 30);
      state.obstacles.push({x:canvas.width + 20, y, r:size*0.5, w:size, h:size*0.6, vx:-speed, wobble, t:rand(0,Math.PI*2)});
    }

    function shoot(){
      // クールダウン: 連射しすぎ防止
      const last = state.arrows[state.arrows.length-1];
      if(last && state.time - last.t < 140) return; 
      const speed = 520 + state.level*10;
      state.arrows.push({x:player.x+16, y:player.y, vx:speed, vy:0, len:22, t:state.time});
      beep(740, .07, 'triangle', .06);
    }

    // 入力
    const keymap = {ArrowUp:'up', ArrowDown:'down', KeyW:'up', KeyS:'down', Space:'shoot'};
    addEventListener('keydown', e=>{
      const act = keymap[e.code]; if(!act) return;
      if(act==='shoot'){ shoot(); e.preventDefault(); }
      else state.keys.add(act);
    });
    addEventListener('keyup', e=>{ const act = keymap[e.code]; if(act) state.keys.delete(act); });

    // タッチボタン
    document.querySelectorAll('.tbtn').forEach(btn=>{
      const act = btn.dataset.act;
      const down = ()=>{ if(act==='shoot') shoot(); else state.keys.add(act); };
      const up = ()=> state.keys.delete(act);
      btn.addEventListener('touchstart', e=>{e.preventDefault(); down();});
      btn.addEventListener('touchend', e=>{e.preventDefault(); up();});
      btn.addEventListener('mousedown', down); btn.addEventListener('mouseup', up);
      btn.addEventListener('mouseleave', up);
    });

    // ボタン
    const pauseBtn = document.getElementById('pauseBtn');
    const restartBtn = document.getElementById('restartBtn');
    const soundBtn = document.getElementById('soundBtn');

    pauseBtn.onclick = ()=>{ state.run = !state.run; pauseBtn.textContent = state.run ? '⏸ いったん停止' : '▶️ 再開'; };
    restartBtn.onclick = ()=>reset();
    soundBtn.onclick = ()=>{
      soundOn = !soundOn; 
      if(soundOn && audioCtx.state==='suspended'){ audioCtx.resume(); }
      soundBtn.textContent = soundOn ? '🔊 音ON' : '🔈 音OFF';
      soundBtn.setAttribute('aria-pressed', String(soundOn));
      beep(880,.06,'sawtooth', .06);
    };

    // リセット
    function reset(){
      state.run = true; state.over=false; state.score=0; state.level=1; state.lives=3; state.time=0;
      state.obstacles.length=0; state.arrows.length=0; state.particles.length=0;
      player.y = canvas.height/2; target.y = canvas.height/2; refreshHUD();
    }

    // パーティクル（命中や爆発のキラッ）
    function puff(x,y,color){
      for(let i=0;i<10;i++){
        state.particles.push({x,y,vx:rand(-120,120), vy:rand(-120,120), life:400, color});
      }
    }

    // 距離/当たり判定
    const hitCircle = (a,b,ra,rb)=>{const dx=a.x-b.x, dy=a.y-b.y; return dx*dx+dy*dy <= (ra+rb)*(ra+rb)};

    // メインループ
    let last = 0;
    function loop(ts){
      requestAnimationFrame(loop);
      if(!last) last = ts; const dt = Math.min(33, ts-last); last = ts; if(!state.run) return;
      state.time += dt; 

      // スポーン（レベルに応じて間隔短縮）
      const interval = Math.max(400, 1200 - state.level*80);
      if(state.time % interval < dt){ spawnObstacle(); }

      // 入力→移動
      if(state.keys.has('up'))   player.y -= player.speed * dt/1000;
      if(state.keys.has('down')) player.y += player.speed * dt/1000;
      player.y = clamp(player.y, 30, canvas.height-30);

      // 的の上下ゆらぎ
      target.y += Math.sin(state.time/600) * target.vy * dt/1000;
      if(target.y<60 || target.y>canvas.height-60) target.vy *= -1;

      // 矢の更新
      state.arrows = state.arrows.filter(a=>a.x<canvas.width+40);
      state.arrows.forEach(a=>{ a.x += a.vx * dt/1000; a.y += a.vy * dt/1000; });

      // 障害物の更新
      state.obstacles = state.obstacles.filter(o=>o.x>-60);
      state.obstacles.forEach(o=>{ o.x += o.vx * dt/1000; o.t += dt/1000; o.y += Math.sin(o.t*1.8)*0.8*o.wobble*dt/1000; });

      // 当たり判定: 矢 vs 的
      for(const a of state.arrows){
        if(hitCircle(a, target, 2, target.r)){
          state.score += 10; 
          if(state.score % 30 === 0) state.level++;
          puff(target.x, target.y, 'var(--gold)');
          beep(1040, .09, 'square', .08);
          // 矢は貫通せず消える
          a.x = canvas.width+100;
        }
      }

      // 矢 vs 障害物
      for(const o of state.obstacles){
        for(const a of state.arrows){
          if(hitCircle(a, o, 2, o.r)){
            puff(a.x, a.y, 'var(--accent)');
            a.x = canvas.width+100; // 消す
            beep(340, .05, 'sine', .04);
          }
        }
      }

      // プレイヤー vs 障害物
      for(const o of state.obstacles){
        if(hitCircle(player, o, player.r, o.r)){
          state.obstacles = state.obstacles.filter(k=>k!==o);
          state.lives--; puff(player.x+6, player.y, 'var(--bad)'); beep(220,.12,'sawtooth',.08);
          if(state.lives<=0){ state.over = true; state.run=false; }
          refreshHUD();
          break;
        }
      }

      // 描画
      draw(ctx, dt);

      if(state.over){
        drawGameOver(ctx);
      }
    }

    function draw(ctx, dt){
      // 背景
      ctx.clearRect(0,0,canvas.width,canvas.height);
      drawBackground(ctx);

      // 的
      ctx.save();
      ctx.translate(target.x, target.y);
      // 外輪
      for(let i=3;i>0;i--){
        ctx.beginPath(); ctx.arc(0,0, target.r * (i/3), 0, Math.PI*2);
        ctx.fillStyle = i===3? '#2b2f57' : i===2? '#ff8c8c' : '#ffd166';
        ctx.fill();
      }
      ctx.restore();

      // プレイヤー（簡易アーチャー）
      ctx.save();
      ctx.translate(player.x, player.y);
      // 体
      ctx.fillStyle = '#7aa2ff';
      roundRect(ctx,-18,-18,36,36,8); ctx.fill();
      // 弓
      ctx.strokeStyle = '#f5c07a'; ctx.lineWidth = 3; ctx.beginPath(); ctx.arc(8,0,20,-Math.PI/2,Math.PI/2); ctx.stroke();
      // 顔
      ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(-4,-6,5,0,Math.PI*2); ctx.fill();
      ctx.fillStyle = '#000'; ctx.beginPath(); ctx.arc(-4,-6,2,0,Math.PI*2); ctx.fill();
      ctx.restore();

      // 矢
      ctx.strokeStyle = '#e6f1ff'; ctx.lineWidth = 2; ctx.fillStyle = '#e6f1ff';
      for(const a of state.arrows){
        ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(a.x - a.len, a.y); ctx.stroke();
        // 矢尻
        ctx.beginPath(); ctx.moveTo(a.x, a.y); ctx.lineTo(a.x-6, a.y-3); ctx.lineTo(a.x-6, a.y+3); ctx.closePath(); ctx.fill();
      }

      // 障害物（結晶風）
      for(const o of state.obstacles){ drawCrystal(ctx, o.x, o.y, o.r, '#6be7ff'); }

      // パーティクル
      state.particles = state.particles.filter(p=>p.life>0);
      for(const p of state.particles){
        p.x += p.vx*dt/1000; p.y += p.vy*dt/1000; p.life -= dt;
        ctx.globalAlpha = Math.max(0,p.life/400);
        ctx.fillStyle = getComputedStyle(document.documentElement).getPropertyValue(p.color.replace('var','')).trim() || '#fff';
        ctx.beginPath(); ctx.arc(p.x,p.y,2.5,0,Math.PI*2); ctx.fill();
        ctx.globalAlpha = 1;
      }
    }

    function drawBackground(ctx){
      // 星屑ライン
      const bands = 6; const h = canvas.height/bands;
      for(let i=0;i<bands;i++){
        ctx.fillStyle = `rgba(40,60,110,${0.08 + i*0.02})`;
        ctx.fillRect(0, i*h + (i%2? 6:0), canvas.width, 2);
      }
      // グリッド感
      ctx.strokeStyle = 'rgba(120,140,220,0.06)'; ctx.lineWidth = 1;
      for(let x=0;x<canvas.width;x+=80){ ctx.beginPath(); ctx.moveTo(x,0); ctx.lineTo(x,canvas.height); ctx.stroke(); }
      for(let y=0;y<canvas.height;y+=80){ ctx.beginPath(); ctx.moveTo(0,y); ctx.lineTo(canvas.width,y); ctx.stroke(); }
    }

    function drawCrystal(ctx, x, y, r, color){
      ctx.save(); ctx.translate(x,y);
      ctx.fillStyle = color; ctx.globalAlpha = 0.9;
      ctx.beginPath();
      ctx.moveTo(0,-r);
      ctx.lineTo(r*0.7, -r*0.3);
      ctx.lineTo(r*0.9, 0);
      ctx.lineTo(r*0.7, r*0.3);
      ctx.lineTo(0, r);
      ctx.lineTo(-r*0.7, r*0.3);
      ctx.lineTo(-r*0.9, 0);
      ctx.lineTo(-r*0.7, -r*0.3);
      ctx.closePath(); ctx.fill();
      ctx.globalAlpha = 1;
      ctx.restore();
    }

    function roundRect(ctx,x,y,w,h,r){
      const rr = Math.min(r, w/2, h/2);
      ctx.beginPath(); ctx.moveTo(x+rr,y); ctx.arcTo(x+w,y,x+w,y+h,rr); ctx.arcTo(x+w,y+h,x,y+h,rr); ctx.arcTo(x,y+h,x,y,rr); ctx.arcTo(x,y,x+w,y,rr); ctx.closePath();
    }

    function drawGameOver(ctx){
      ctx.save();
      ctx.fillStyle = 'rgba(0,0,0,.55)'; ctx.fillRect(0,0,canvas.width, canvas.height);
      ctx.fillStyle = '#fff'; ctx.textAlign='center';
      ctx.font = '700 46px system-ui, sans-serif';
      ctx.fillText('GAME OVER', canvas.width/2, canvas.height/2 - 16);
      ctx.font = '500 20px system-ui, sans-serif';
      ctx.fillText(`得点: ${state.score} / レベル: ${state.level}`, canvas.width/2, canvas.height/2 + 18);
      ctx.fillText('🔄 リスタートを押すか、スペースで再挑戦', canvas.width/2, canvas.height/2 + 48);
      ctx.restore();
    }

    // スペースで再スタート
    addEventListener('keydown', e=>{
      if(e.code==='Space' && state.over){ reset(); }
    });

    refreshHUD();
    requestAnimationFrame(loop);
  })();
  </script>
</body>
</html>
