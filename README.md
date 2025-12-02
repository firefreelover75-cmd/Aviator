<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Aviator (Crash) — Demo</title>
  <style>
    :root{
      --bg:#0b1220;
      --panel:#0f1b2b;
      --accent:#00d1b2;
      --muted:#90a0b5;
      --danger:#ff6b6b;
      --card:#0e1622;
      --glass: rgba(255,255,255,0.03);
    }
    *{box-sizing:border-box;font-family:Inter,ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;}
    html,body{height:100%;margin:0;background:linear-gradient(180deg,var(--bg),#071018);color:#cfe7ef}
    .app{max-width:980px;margin:28px auto;padding:20px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));box-shadow:0 6px 30px rgba(2,6,23,0.6);}
    header{display:flex;justify-content:space-between;align-items:center;margin-bottom:14px}
    header h1{margin:0;font-size:20px;letter-spacing:0.4px}
    .layout{display:grid;grid-template-columns:1fr 360px;gap:16px}
    .card{background:var(--card);padding:14px;border-radius:10px;box-shadow:inset 0 1px 0 rgba(255,255,255,0.02)}
    /* Left — game canvas & info */
    #gameArea{display:flex;flex-direction:column;gap:12px}
    #canvasWrap{position:relative;height:360px;background:linear-gradient(180deg,#071826 0%, #02101b 100%);border-radius:8px;overflow:hidden;border:1px solid rgba(255,255,255,0.03)}
    canvas{width:100%;height:100%;display:block}
    .multDisplay{position:absolute;left:12px;top:12px;background:var(--glass);padding:8px 12px;border-radius:6px;font-weight:700}
    .roundInfo{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
    .bigMult{font-size:30px}
    /* Right — controls */
    .controls{display:flex;flex-direction:column;gap:10px}
    label{font-size:13px;color:var(--muted);display:block;margin-bottom:6px}
    input[type="number"], input[type="text"]{width:100%;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit}
    button{padding:10px;border-radius:8px;border:0;background:linear-gradient(90deg,var(--accent),#00bfa0);color:#022;cursor:pointer;font-weight:700}
    button.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted);font-weight:600}
    .controls .row{display:flex;gap:8px}
    .history{max-height:200px;overflow:auto;padding:8px;border-radius:8px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);}
    .history .item{display:flex;justify-content:space-between;padding:6px;border-radius:6px;margin-bottom:6px;background:rgba(255,255,255,0.01)}
    .win{color:var(--accent);font-weight:700}
    .lose{color:var(--danger);font-weight:700}
    footer{margin-top:12px;font-size:13px;color:var(--muted)}
    .small{font-size:13px;color:var(--muted)}
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1>Aviator (Crash) — Demo</h1>
      <div class="small">Demo-only • सीखने के लिए</div>
    </header>

    <div class="layout">
      <!-- LEFT: Game area -->
      <div id="gameArea">
        <div class="card" id="canvasWrap">
          <div class="multDisplay">
            <div class="small">Multiplier</div>
            <div id="multText" class="bigMult">1.00x</div>
          </div>
          <canvas id="gameCanvas" width="900" height="360"></canvas>
        </div>

        <div class="card roundInfo">
          <div>
            <div class="small">Round:</div>
            <div id="roundId">—</div>
          </div>
          <div>
            <div class="small">State:</div>
            <div id="roundState">IDLE</div>
          </div>
          <div>
            <div class="small">Time:</div>
            <div id="roundTime">0s</div>
          </div>
          <div style="margin-left:auto">
            <div class="small">Balance:</div>
            <div id="balanceText">₹1000</div>
          </div>
        </div>
      </div>

      <!-- RIGHT: Controls -->
      <div class="controls">
        <div class="card">
          <label for="betInput">Bet Amount (₹)</label>
          <input id="betInput" type="number" min="1" value="50" />

          <div style="height:8px"></div>

          <label for="autoCash">Auto Cashout (multiplier)</label>
          <input id="autoCash" type="number" min="1" step="0.01" placeholder="Leave empty for manual" />

          <div style="height:8px"></div>

          <div class="row">
            <button id="placeBetBtn">PLACE BET</button>
            <button class="secondary" id="startBtn">START ROUND</button>
          </div>

          <div style="height:8px"></div>

          <div class="row">
            <button id="cashoutBtn" class="secondary">CASH OUT</button>
            <button class="secondary" id="resetBtn">RESET</button>
          </div>
        </div>

        <div class="card">
          <div class="small" style="margin-bottom:8px">Recent rounds</div>
          <div class="history" id="historyList">
            <!-- items go here -->
          </div>
        </div>

        <div class="card">
          <div class="small">How it works</div>
          <ol style="padding-left:18px">
            <li>Place a bet, then start a round.</li>
            <li>Multiplier grows with time.</li>
            <li>Click CASH OUT before crash to win <strong>bet × current multiplier</strong>.</li>
            <li>If crash happens before you cash out → you lose the bet.</li>
          </ol>
        </div>
      </div>
    </div>

    <footer>
      <div class="small">Tip: यह सिर्फ़ डेमो है — अपने अनुसार multiplier, crash-logic और UI बदल सकते हैं।</div>
    </footer>
  </div>

  <script>
    /* ====== Game logic (JS) ====== */
    // Simple demo implementation of "Aviator / Crash" style game.
    // Core concepts:
    // - Each round we generate a random crashMultiplier (>=1.0).
    // - While round is playing, multiplier increases (exponentially-ish).
    // - Player can "cash out" to lock in payout = bet * currentMultiplier.
    // - If crash happens before cashout -> player loses the bet.

    // DOM refs
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const multText = document.getElementById('multText');
    const roundIdEl = document.getElementById('roundId');
    const roundStateEl = document.getElementById('roundState');
    const roundTimeEl = document.getElementById('roundTime');
    const balanceText = document.getElementById('balanceText');
    const historyList = document.getElementById('historyList');

    const betInput = document.getElementById('betInput');
    const autoCash = document.getElementById('autoCash');
    const placeBetBtn = document.getElementById('placeBetBtn');
    const startBtn = document.getElementById('startBtn');
    const cashoutBtn = document.getElementById('cashoutBtn');
    const resetBtn = document.getElementById('resetBtn');

    // Game state
    let balance = 1000;
    let placedBet = 0;
    let hasActiveBet = false;
    let autoCashValue = 0;

    let roundId = 0;
    let roundState = 'IDLE'; // IDLE, COUNTDOWN, PLAYING, CRASHED
    let crashMultiplier = 1.0;
    let currentMultiplier = 1.0;
    let startTime = 0;
    let raf = null;

    // Visual state for plane (simple)
    let planeX = 80; // starting x
    let planeY = canvas.height - 40;

    // Utility: format multiplier
    function fm(x){ return x.toFixed(2) + 'x'; }

    // Update UI
    function updateUI(){
      multText.textContent = fm(currentMultiplier);
      roundIdEl.textContent = roundId || '—';
      roundStateEl.textContent = roundState;
      roundTimeEl.textContent = startTime ? ((Date.now()-startTime)/1000).toFixed(1)+'s' : '0s';
      balanceText.textContent = '₹' + balance.toFixed(2);

      // Buttons
      if(roundState === 'PLAYING'){
        placeBetBtn.disabled = true;
        startBtn.disabled = true;
        cashoutBtn.disabled = false;
      } else if(roundState === 'COUNTDOWN'){
        placeBetBtn.disabled = true;
        startBtn.disabled = true;
        cashoutBtn.disabled = true;
      } else {
        placeBetBtn.disabled = false;
        startBtn.disabled = false;
        cashoutBtn.disabled = true;
      }
    }

    // History append
    function addHistory(item){
      const div = document.createElement('div');
      div.className = 'item';
      const left = document.createElement('div');
      left.textContent = 'Round ' + item.id;
      const right = document.createElement('div');
      right.innerHTML = item.won ? `<span class="win">Won ₹${item.amount.toFixed(2)} @ ${item.mult.toFixed(2)}x</span>`
                                : `<span class="lose">Crashed ${item.crash.toFixed(2)}x</span>`;
      div.appendChild(left); div.appendChild(right);
      historyList.prepend(div);
      // keep only last 20
      while(historyList.children.length > 50) historyList.removeChild(historyList.lastChild);
    }

    // Generate a crash multiplier (demo randomness)
    function generateCrashMultiplier(){
      // We want mostly small crashes but occasional big ones.
      // Use an exponential distribution-ish tweak.
      // Draw u ~ Uniform(0,1), then transform:
      const u = Math.random();
      // tweak parameter for risk: higher => rarer big multipliers
      const risk = 0.12; // adjust from 0.05 (safer) to 0.2 (riskier)
      // formula that gives majority near 1-3 and occasional large numbers
      const crash = Math.max(1.0, Math.floor((1 + Math.pow(1/(u+1e-9), risk)) * 100) / 100);
      // ensure we have at least 1.0
      return crash;
    }

    // Start a round
    function startRound(){
      if(roundState !== 'IDLE') return;
      roundId++;
      roundState = 'COUNTDOWN';
      updateUI();

      // 2 second countdown (visual only) then PLAYING
      setTimeout(()=> {
        // Prepare round
        crashMultiplier = generateCrashMultiplier();
        currentMultiplier = 1.0;
        startTime = Date.now();
        roundState = 'PLAYING';
        // visual: reset plane
        planeX = 80; planeY = canvas.height - 40;
        // start animation loop
        loop();
        updateUI();
      }, 800); // slightly shorter countdown so it's snappy
    }

    // Place Bet
    placeBetBtn.addEventListener('click', ()=>{
      const bet = Number(betInput.value) || 0;
      if(bet <= 0){ alert('कृपया वैध बेट राशि डालें'); return; }
      if(bet > balance){ alert('बेट आपकी बैलेंस से अधिक है'); return; }
      placedBet = bet;
      hasActiveBet = true;
      alert('Bet placed: ₹' + bet.toFixed(2));
      updateUI();
    });

    // Start btn
    startBtn.addEventListener('click', ()=>{
      if(roundState !== 'IDLE'){
        alert('Round already in progress or countdown.');
        return;
      }
      startRound();
    });

    // Cashout logic
    cashoutBtn.addEventListener('click', ()=>{
      if(roundState !== 'PLAYING') return;
      // if no active bet => nothing to do
      if(!hasActiveBet){ alert('आपने बेट नहीं लगाई'); return; }
      // payout
      const payout = placedBet * currentMultiplier;
      balance += payout;
      // record history
      addHistory({ id: roundId, won: true, amount: payout, mult: currentMultiplier, crash: crashMultiplier });
      // reset bet
      placedBet = 0; hasActiveBet = false;
      // stop round early: mark as cashed out by player and end round visually
      roundState = 'IDLE';
      startTime = 0;
      cancelAnimationFrame(raf);
      raf = null;
      updateUI();
      alert('Cashed out: ₹' + payout.toFixed(2) + ' @ ' + currentMultiplier.toFixed(2) + 'x');
      drawCrashEffect(); // one last visual
    });

    // Reset (for debugging)
    resetBtn.addEventListener('click', ()=>{
      balance = 1000; placedBet = 0; hasActiveBet = false; roundId = 0; roundState = 'IDLE';
      historyList.innerHTML = '';
      updateUI();
    });

    // Animation & multiplier growth
    function loop(){
      // delta time
      const now = Date.now();
      const t = (now - startTime) / 1000; // seconds
      // growth model:
      // multiplier increases roughly exponentially but controlled:
      // base growth speed - tweak as you like
      const speed = 0.7; // increase speed; higher => faster multiplier growth
      // formula: mult = e^(speed * t)
      currentMultiplier = Math.exp(speed * t);
      // clamp min 1
      if(currentMultiplier < 1) currentMultiplier = 1;

      // check auto-cash
      const autoVal = parseFloat(autoCash.value);
      if(!isNaN(autoVal) && autoVal > 1 && hasActiveBet && currentMultiplier >= autoVal){
        // auto cashout
        // simulate user clicking cashout
        const payout = placedBet * currentMultiplier;
        balance += payout;
        addHistory({ id: roundId, won: true, amount: payout, mult: currentMultiplier, crash: crashMultiplier });
        placedBet = 0; hasActiveBet = false;
        roundState = 'IDLE';
        startTime = 0;
        cancelAnimationFrame(raf);
        raf = null;
        updateUI();
        alert('Auto-cashed out: ₹' + payout.toFixed(2) + ' @ ' + currentMultiplier.toFixed(2) + 'x');
        drawCrashEffect();
        return;
      }

      // Check crash
      if(currentMultiplier >= crashMultiplier){
        // crash happened
        // if player had active bet -> they lose that bet (deduct already from balance? we deduct at placement)
        // design choice: deduct bet when placed or after crash? We'll deduct at placement (to simulate lock).
        // Implementing: deduct bet from balance when placed. So adjust: on placing bet we should have subtracted.
        // But earlier we didn't subtract — so handle now: when crash happens and player hasn't cashed out, they lose bet (deduct).
        if(hasActiveBet){
          balance -= placedBet;
          addHistory({ id: roundId, won: false, amount: 0, mult: 0, crash: crashMultiplier });
          placedBet = 0; hasActiveBet = false;
        } else {
          addHistory({ id: roundId, won: false, amount: 0, mult: 0, crash: crashMultiplier });
        }
        roundState = 'CRASHED';
        startTime = 0;
        cancelAnimationFrame(raf);
        raf = null;
        updateUI();
        drawCrashEffect(true);
        return;
      }

      // visual: plane moves up with multiplier
      // map multiplier -> y position (higher mult => higher y offset)
      const maxRise = canvas.height - 80;
      const norm = Math.min(currentMultiplier / (crashMultiplier * 1.2), 1);
      planeY = canvas.height - 40 - (norm * maxRise);

      // draw frame
      drawFrame();

      // continue loop
      raf = requestAnimationFrame(loop);
      updateUI();
    }

    // Drawing functions
    function drawFrame(){
      // clear
      ctx.clearRect(0,0,canvas.width,canvas.height);

      // background stars (subtle)
      for(let i=0;i<6;i++){
        ctx.fillStyle = 'rgba(255,255,255,0.03)';
        ctx.fillRect(20 + i*140, 20, 2,2);
      }

      // draw multiplier curve baseline
      ctx.strokeStyle = 'rgba(255,255,255,0.03)';
      ctx.beginPath();
      ctx.moveTo(60, canvas.height - 50);
      ctx.lineTo(canvas.width - 20, canvas.height - 50);
      ctx.stroke();

      // plane (simple triangle)
      ctx.save();
      ctx.fillStyle = '#00d1b2';
      ctx.beginPath();
      ctx.moveTo(planeX, planeY);
      ctx.lineTo(planeX-18, planeY+10);
      ctx.lineTo(planeX-18, planeY-10);
      ctx.closePath();
      ctx.fill();
      ctx.restore();

      // draw multiplier number inside canvas
      ctx.font = '20px Inter, Arial';
      ctx.fillStyle = 'rgba(255,255,255,0.12)';
      ctx.fillText('x ' + currentMultiplier.toFixed(2), planeX+10, planeY+6);
    }

    function drawCrashEffect(crashed = false){
      // brief flash or message
      drawFrame();
      ctx.fillStyle = 'rgba(0,0,0,0.5)';
      ctx.fillRect(0,0,canvas.width,canvas.height);
      ctx.fillStyle = crashed ? 'rgba(255,107,107,0.9)' : 'rgba(0,209,178,0.9)';
      ctx.font = '28px Inter, Arial';
      ctx.textAlign = 'center';
      ctx.fillText(crashed ? 'CRASHED @ ' + crashMultiplier.toFixed(2) + 'x' : 'CASHED OUT', canvas.width/2, canvas.height/2);
      setTimeout(()=> { ctx.clearRect(0,0,canvas.width,canvas.height); drawFrame(); }, 900);
    }

    // INITIAL UI state
    updateUI();

    // Minor UX: deduct bet when starting a round if bet exists (lock the bet)
    // Alternative: you may choose to deduct on placing bet. Here we deduct at the moment round starts (safer UX).
    startBtn.addEventListener('click', ()=>{
      if(hasActiveBet && roundState === 'COUNTDOWN'){
        // nothing
      }
    });

    // Improve: if user places bet and then starts, lock the bet (deduct)
    // We'll intercept startRound to deduct when betting exists
    const origStartRound = startRound;
    startRound = function(){
      if(hasActiveBet && placedBet > 0 && placedBet <= balance){
        // lock the bet by temporarily 'reserving' it (we'll deduct only if they lose; to keep logic simple, we'll deduct now)
        // For clarity: deduct immediately from balance and if they win we add payout later (so net works).
        balance -= placedBet;
      }
      origStartRound();
    };

    // attach the overwritten startRound to button (safe-guard)
    startBtn.onclick = ()=> {
      if(roundState !== 'IDLE'){ alert('Round already in progress'); return; }
      // read autoCash value
      const av = parseFloat(autoCash.value);
      if(!isNaN(av) && av > 1) autoCashValue = av;
      startRound();
    };

    // small protective behavior: disable place bet while round is active
    // note: placeBetBtn already disabled via updateUI depending on state

    // Keyboard shortcut: space => cashout when playing
    window.addEventListener('keydown', (e)=>{
      if(e.code === 'Space' && roundState === 'PLAYING' && !cashoutBtn.disabled){
        cashoutBtn.click();
      }
    });

    // On load, pre-populate history with sample
    addHistory({ id: 0, won: false, crash: 1.45 });
    addHistory({ id: -1, won: true, amount: 125, mult: 2.5, crash: 3.12 });

  </script>
</body>
</html>
