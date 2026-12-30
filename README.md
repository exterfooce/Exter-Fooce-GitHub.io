index.html


```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ads Opinion Reward</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-light: #334155;
      --primary: #22c55e;
      --primary-dark: #16a34a;
      --accent: #38bdf8;
      --warning: #f59e0b;
      --danger: #ef4444;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* Header & Nav */
    header {
      background: #0b1120;
      border-bottom: 1px solid var(--card-light);
      padding: 14px 20px;
      position: sticky;
      top: 0;
      z-index: 100;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 10px;
    }

    .brand {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--primary);
      cursor: pointer;
    }

    nav {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    nav button {
      background: transparent;
      color: var(--text);
      border: 1px solid transparent;
      padding: 8px 12px;
      border-radius: 8px;
      cursor: pointer;
      font-size: 0.9rem;
      transition: 0.2s;
    }

    nav button:hover,
    nav button.active {
      background: var(--card);
      border-color: var(--primary);
      color: var(--primary);
    }

    /* Main Container */
    main {
      flex: 1;
      max-width: 1100px;
      width: 100%;
      margin: 0 auto;
      padding: 20px;
    }

    .page {
      display: none;
      animation: fadeIn 0.25s ease;
    }

    .page.active {
      display: block;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Cards & Grid */
    .card {
      background: var(--card);
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 18px;
      border: 1px solid rgba(255,255,255,0.06);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 14px;
    }

    h1, h2, h3 {
      margin-bottom: 10px;
    }

    p {
      color: var(--muted);
      line-height: 1.6;
      margin-bottom: 10px;
    }

    /* Buttons & Inputs */
    .btn {
      background: var(--primary);
      color: #052e16;
      font-weight: 700;
      border: none;
      padding: 11px 18px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 0.95rem;
      transition: 0.2s;
    }

    .btn:hover:not(:disabled) {
      background: var(--primary-dark);
      color: #fff;
    }

    .btn:disabled {
      background: var(--card-light);
      color: var(--muted);
      cursor: not-allowed;
    }

    .btn-secondary {
      background: var(--accent);
      color: #082f49;
    }

    .btn-outline {
      background: transparent;
      border: 1px solid var(--card-light);
      color: var(--text);
    }

    input, select {
      width: 100%;
      padding: 11px 12px;
      border-radius: 8px;
      border: 1px solid var(--card-light);
      background: #0f172a;
      color: var(--text);
      margin-bottom: 12px;
      font-size: 0.95rem;
    }

    /* Flow Map on Home */
    .flow-map {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      padding: 16px 0;
    }

    .flow-step {
      background: #0f172a;
      border: 1px solid var(--primary);
      padding: 10px 20px;
      border-radius: 20px;
      font-size: 0.95rem;
      text-align: center;
    }

    /* Video Ads Player */
    .video-stage {
      background: #020617;
      border: 2px dashed var(--card-light);
      border-radius: 14px;
      padding: 36px 20px;
      text-align: center;
      margin: 16px 0;
    }

    .ad-badge {
      display: inline-block;
      background: var(--warning);
      color: #000;
      font-weight: 700;
      font-size: 0.75rem;
      padding: 3px 10px;
      border-radius: 12px;
      margin-bottom: 10px;
    }

    /* Progress Bar */
    .progress-wrap {
      background: #0f172a;
      border-radius: 10px;
      height: 12px;
      overflow: hidden;
      margin: 6px 0 12px;
    }

    .progress-bar {
      height: 100%;
      background: var(--primary);
      width: 0%;
      transition: width 0.3s ease;
    }

    /* Reels Feed */
    .reel-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
      gap: 14px;
      max-height: 460px;
      overflow-y: auto;
      padding-right: 6px;
    }

    .reel-item {
      background: #0f172a;
      border: 1px solid var(--card-light);
      border-radius: 12px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 8px;
    }

    .reel-thumb {
      background: linear-gradient(135deg, #1e3a8a, #0f766e);
      border-radius: 8px;
      height: 110px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-size: 2rem;
    }

    /* Modal for Ad after Reel */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,0.8);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 200;
      padding: 16px;
    }

    .modal-overlay.open {
      display: flex;
    }

    .modal {
      background: var(--card);
      border: 1px solid var(--primary);
      border-radius: 14px;
      max-width: 440px;
      width: 100%;
      padding: 24px;
      text-align: center;
    }

    /* Games */
    .game-area {
      background: #0f172a;
      border-radius: 12px;
      padding: 18px;
      margin-top: 12px;
      border: 1px solid var(--card-light);
    }

    .ttt-grid {
      display: grid;
      grid-template-columns: repeat(3, 64px);
      gap: 6px;
      margin: 12px auto;
      width: fit-content;
    }

    .ttt-cell {
      width: 64px;
      height: 64px;
      background: var(--card);
      border: 1px solid var(--card-light);
      border-radius: 8px;
      font-size: 1.5rem;
      color: var(--text);
      cursor: pointer;
    }

    .memory-grid {
      display: grid;
      grid-template-columns: repeat(4, 60px);
      gap: 8px;
      margin: 12px auto;
      width: fit-content;
    }

    .mem-card {
      width: 60px;
      height: 60px;
      background: var(--card-light);
      border: none;
      border-radius: 8px;
      font-size: 1.4rem;
      cursor: pointer;
      color: var(--text);
    }

    .stat-value {
      font-size: 1.6rem;
      font-weight: 700;
      color: var(--primary);
    }

    footer {
      background: #0b1120;
      border-top: 1px solid var(--card-light);
      text-align: center;
      padding: 16px;
      font-size: 0.85rem;
      color: var(--muted);
    }

    footer button {
      background: none;
      border: none;
      color: var(--accent);
      cursor: pointer;
      margin: 0 8px;
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand" onclick="showPage('register')">💰 Ads Opinion Reward</div>
    <nav id="mainNav">
      <button data-page="register" class="active" onclick="showPage('register')">Register</button>
      <button data-page="videoAds" onclick="showPage('videoAds')">🏠 Video Ads</button>
      <button data-page="reels" onclick="showPage('reels')">🎞️ Reels</button>
      <button data-page="games" onclick="showPage('games')">🎮 Games</button>
      <button data-page="dashboard" onclick="showPage('dashboard')">📊 Dashboard</button>
    </nav>
  </header>

  <main>

    <!-- 1. REGISTRATION PAGE -->
    <section id="register" class="page active">
      <div class="grid-2">
        <div class="card">
          <h1>Welcome to Ads Opinion Reward</h1>
          <p>Watch Google Ads, enjoy 500 short bird & gaming reels, play lightweight games, and complete the starter challenge to unlock cash rewards.</p>
          <form id="registerForm">
            <label>Full Name</label>
            <input type="text" id="regName" placeholder="Enter your full name" required />
            <label>Email Address</label>
            <input type="email" id="regEmail" placeholder="you@example.com" required />
            <label>Password</label>
            <input type="password" id="regPass" placeholder="Create password" required />
            <label>Referral Code (Optional)</label>
            <input type="text" id="regRef" placeholder="Enter friend's referral code" />
            <button type="submit" class="btn" style="width:100%;">Create Account & Start</button>
          </form>
          <p id="regStatus" style="margin-top:10px; color:var(--primary);"></p>
        </div>

        <div class="card">
          <h2>How the Website Works</h2>
          <div class="flow-map">
            <div class="flow-step">1. Registration Page</div>
            <div>⬇️</div>
            <div class="flow-step">🏠 2. Video Ads (10s countdown between ads)</div>
            <div>⬇️</div>
            <div class="flow-step">🎞️ 3. 500 Reels Video Ads (35s–40s each)</div>
            <div>⬇️</div>
            <div class="flow-step">🎮 4. 5 Lightweight Games (Reach Level 5)</div>
            <div>⬇️</div>
            <div class="flow-step">📊 5. Dashboard, Cash-Out & Affiliate</div>
          </div>
          <p style="font-size:0.85rem; text-align:center;">
            <strong>Starter Challenge:</strong> Watch 50 Video Ads + 200 Reel Video Ads + Reach Level 5 in 2 Games to unlock earnings!
          </p>
        </div>
      </div>
    </section>

    <!-- 2. VIDEO ADS PAGE -->
    <section id="videoAds" class="page">
      <div class="card">
        <h2>🏠 Video Ads Center</h2>
        <p>Click the button below to play a Google Video Ad. After each ad ends, the button will count down <strong>10 seconds</strong> before the next ad is available.</p>

        <!-- Google AdSense Placeholder -->
        <div class="video-stage" id="adStage">
          <span class="ad-badge">GOOGLE ADS SLOT</span>
          <h3 id="adTitle">Ready to watch Video Ad #1</h3>
          <p id="adDesc">Paste your official Google AdSense / IMA Video Tag inside this container when deploying live.</p>
          <div id="adTimerDisplay" style="font-size:1.5rem; font-weight:bold; color:var(--accent); margin:12px 0;"></div>
        </div>

        <div style="display:flex; gap:12px; align-items:center; flex-wrap:wrap;">
          <button id="playVideoAdBtn" class="btn" onclick="startVideoAd()">▶ Play Video Ad</button>
          <span id="videoAdStats" style="color:var(--muted);">Watched: 0 / 50 (Challenge)</span>
        </div>
      </div>
    </section>

    <!-- 3. REELS VIDEO ADS PAGE (500 REELS) -->
    <section id="reels" class="page">
      <div class="card">
        <h2>🎞️ Reels Video Feed (500 Clips)</h2>
        <p>Enjoy short <strong>35s – 40s</strong> clips featuring exotic birds & their sounds and video game highlights. <strong>After every reel you watch, a Video Ad plays automatically.</strong></p>
        <div style="display:flex; gap:10px; flex-wrap:wrap; margin-bottom:14px;">
          <select id="reelFilter" style="max-width:220px; margin:0;" onchange="renderReels(1)">
            <option value="all">All Categories (500 Reels)</option>
            <option value="Birds">🐦 Birds & Sounds</option>
            <option value="Gaming">🎮 Video Games</option>
          </select>
          <div style="align-self:center; color:var(--muted);" id="reelStatsText">Watched: 0 / 200 (Challenge)</div>
        </div>

        <div class="reel-list" id="reelList"></div>

        <div style="display:flex; justify-content:space-between; align-items:center; margin-top:14px;">
          <button class="btn btn-outline" onclick="changeReelPage(-1)">⬅ Prev</button>
          <span id="reelPageInfo">Page 1 / 25</span>
          <button class="btn btn-outline" onclick="changeReelPage(1)">Next ➡</button>
        </div>
      </div>
    </section>

    <!-- 4. GAMES PAGE (5 LIGHTWEIGHT GAMES) -->
    <section id="games" class="page">
      <div class="card">
        <h2>🎮 Games Arcade (5 Lightweight Games)</h2>
        <p>Play any of the 5 lightweight games below. Reach <strong>Level 5 in at least 2 games</strong> to complete the gaming part of your starter challenge.</p>
        <div class="grid-3" id="gameSelector">
          <button class="btn btn-outline" onclick="openGame('ludo')">🎲 1. Ludo Dice Race</button>
          <button class="btn btn-outline" onclick="openGame('whot')">🃏 2. Whot Card Match</button>
          <button class="btn btn-outline" onclick="openGame('ttt')">❌ 3. Tic-Tac-Toe</button>
          <button class="btn btn-outline" onclick="openGame('memory')">🧠 4. Memory Match</button>
          <button class="btn btn-outline" onclick="openGame('guess')">🔢 5. Number Guess</button>
        </div>
        <div id="gameContainer" class="game-area">
          <p>Select a game above to start playing and leveling up!</p>
        </div>
        <div id="gameLevelsSummary" style="margin-top:14px; font-size:0.9rem; color:var(--muted);"></div>
      </div>
    </section>

    <!-- 5. DASHBOARD PAGE -->
    <section id="dashboard" class="page">
      <div class="grid-3">
        <div class="card">
          <p>Account Status</p>
          <div class="stat-value" id="dashStatus" style="font-size:1.2rem; color:var(--warning);">Challenge Locked</div>
        </div>
        <div class="card">
          <p>Current Balance</p>
          <div class="stat-value" id="dashBalance">$0.00</div>
        </div>
        <div class="card">
          <p>Total Video Ads + Reels</p>
          <div class="stat-value" id="dashTotalAds">0</div>
        </div>
      </div>

      <!-- Challenge Progress -->
      <div class="card">
        <h2>Starter Challenge (Required Before Earning)</h2>
        <p>Complete all three targets to unlock money earning on your account:</p>

        <div>Video Ads: <strong id="chVideoText">0 / 50</strong></div>
        <div class="progress-wrap"><div class="progress-bar" id="chVideoBar"></div></div>

        <div>Reel Video Ads: <strong id="chReelText">0 / 200</strong></div>
        <div class="progress-wrap"><div class="progress-bar" id="chReelBar"></div></div>

        <div>Games at Level 5+: <strong id="chGameText">0 / 2</strong></div>
        <div class="progress-wrap"><div class="progress-bar" id="chGameBar"></div></div>
      </div>

      <div class="grid-2">
        <!-- Cash Out -->
        <div class="card">
          <h2>Cash-Out Request</h2>
          <p>Minimum withdrawal: <strong>$10.00</strong> (Challenge must be completed first).</p>
          <label>Payment Method</label>
          <select id="payoutMethod">
            <option value="Bank Transfer">Bank Transfer</option>
            <option value="PayPal">PayPal</option>
            <option value="Mobile Money">Mobile Money</option>
          </select>
          <label>Account / Wallet Details</label>
          <input type="text" id="payoutDetails" placeholder="Account number or email" />
          <label>Amount ($)</label>
          <input type="number" id="payoutAmount" placeholder="10" min="10" />
          <button class="btn" onclick="requestCashout()">Request Cash-Out</button>
          <p id="cashoutMsg" style="margin-top:8px;"></p>
        </div>

        <!-- Affiliate Marketing Mini-Dashboard -->
        <div class="card">
          <h2>Affiliate Marketing Dashboard</h2>
          <p>Invite friends to Ads Opinion Reward and earn bonus rewards when they complete their challenge.</p>
          <label>Your Referral Link</label>
          <input type="text" id="refLink" readonly />
          <button class="btn btn-secondary" onclick="copyRefLink()">Copy Referral Link</button>
          <div style="margin-top:14px; display:flex; justify-content:space-between;">
            <div>Invited Friends: <strong id="affCount">0</strong></div>
            <div>Affiliate Earnings: <strong id="affEarn">$0.00</strong></div>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. PRIVACY POLICY -->
    <section id="privacy" class="page">
      <div class="card">
        <h2>Privacy Policy</h2>
        <p><strong>Effective Date:</strong> December 2026</p>
        <p>Ads Opinion Reward respects your privacy. This website collects only basic information you voluntarily provide during registration (name, email address, and optional referral code) to track your progress and rewards.</p>
        <p><strong>Google Ads & Cookies:</strong> We display third-party advertisements served by Google Ads. Google uses cookies to serve ads based on a user's prior visits to this or other websites.</p>
        <p><strong>Data Security:</strong> Your demo progress in this single-file version is stored locally in your browser via LocalStorage. For production monetization, connect a secure backend server.</p>
      </div>
    </section>

    <!-- 7. ABOUT US -->
    <section id="about" class="page">
      <div class="card">
        <h2>About Us</h2>
        <p><strong>Ads Opinion Reward</strong> is an interactive entertainment and reward platform built to connect advertisers with engaged viewers.</p>
        <p>Our mission is to make online ad viewing fun and rewarding by combining video ads, short bird and gaming reels, lightweight casual games, and an affiliate program inside one easy-to-use platform.</p>
        <p>Contact us at: <strong>support@adsopinionreward.com</strong></p>
      </div>
    </section>

  </main>

  <!-- MODAL: VIDEO AD AFTER EVERY REEL -->
  <div class="modal-overlay" id="reelAdModal">
    <div class="modal">
      <span class="ad-badge">SPONSORED VIDEO AD</span>
      <h3 id="modalReelTitle">Video Ad Playing...</h3>
      <p>Thank you for watching the reel. Please wait for this short video ad to finish.</p>
      <div id="modalAdCountdown" style="font-size:2rem; font-weight:700; color:var(--primary); margin:16px 0;">5</div>
      <button class="btn" id="closeReelAdBtn" disabled onclick="closeReelAd()">Wait...</button>
    </div>
  </div>

  <footer>
    © 2026 Ads Opinion Reward ·
    <button onclick="showPage('about')">About Us</button> ·
    <button onclick="showPage('privacy')">Privacy Policy</button>
  </footer>

  <script>
    // ---------- STATE & STORAGE ----------
    const defaultState = {
      user: null,
      videoAdsWatched: 0,
      reelsWatched: 0,
      balance: 0,
      affiliateCount: 0,
      affiliateEarnings: 0,
      gameLevels: { ludo: 1, whot: 1, ttt: 1, memory: 1, guess: 1 }
    };

    let state = JSON.parse(localStorage.getItem('aor_state')) || defaultState;

    function saveState() {
      localStorage.setItem('aor_state', JSON.stringify(state));
      updateUI();
    }

    // ---------- NAVIGATION ----------
    function showPage(pageId) {
      document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
      document.getElementById(pageId).classList.add('active');
      document.querySelectorAll('#mainNav button').forEach(b => {
        b.classList.toggle('active', b.dataset.page === pageId);
      });
      if (pageId === 'reels') renderReels(currentReelPage);
      if (pageId === 'dashboard') updateUI();
      if (pageId === 'games') updateGameLevelsSummary();
    }

    // ---------- REGISTRATION ----------
    document.getElementById('registerForm').addEventListener('submit', function(e) {
      e.preventDefault();
      const name = document.getElementById('regName').value.trim();
      const email = document.getElementById('regEmail').value.trim();
      const refCode = 'AOR-' + Math.random().toString(36).substring(2, 8).toUpperCase();
      state.user = { name, email, refCode };
      saveState();
      document.getElementById('regStatus').textContent = `Welcome, ${name}! Redirecting to Video Ads...`;
      setTimeout(() => showPage('videoAds'), 900);
    });

    // ---------- VIDEO ADS (WITH 10s COUNTDOWN BUTTON) ----------
    let videoAdRunning = false;

    function startVideoAd() {
      if (videoAdRunning) return;
      videoAdRunning = true;

      const btn = document.getElementById('playVideoAdBtn');
      const title = document.getElementById('adTitle');
      const timerDisplay = document.getElementById('adTimerDisplay');

      btn.disabled = true;
      btn.textContent = 'Playing Video Ad...';
      title.textContent = `Playing Google Video Ad #${state.videoAdsWatched + 1}`;
      timerDisplay.textContent = '📺 Ad Playing (5s)...';

      let adTime = 5;
      const adInterval = setInterval(() => {
        adTime--;
        timerDisplay.textContent = `📺 Ad Playing (${adTime}s)...`;
        if (adTime <= 0) {
          clearInterval(adInterval);
          // Count ad completed
          state.videoAdsWatched++;
          if (isChallengeComplete()) state.balance += 0.05;
          saveState();

          // Now start the 10-second countdown on the button before the next ad
          let cooldown = 10;
          title.textContent = 'Ad Finished! Next ad unlocks after countdown.';
          btn.textContent = `Next Ad in ${cooldown}s`;
          timerDisplay.textContent = `⏳ Cooldown: ${cooldown}s`;

          const coolInterval = setInterval(() => {
            cooldown--;
            btn.textContent = `Next Ad in ${cooldown}s`;
            timerDisplay.textContent = `⏳ Cooldown: ${cooldown}s`;
            if (cooldown <= 0) {
              clearInterval(coolInterval);
              videoAdRunning = false;
              btn.disabled = false;
              btn.textContent = '▶ Play Next Video Ad';
              title.textContent = `Ready to watch Video Ad #${state.videoAdsWatched + 1}`;
              timerDisplay.textContent = '';
            }
          }, 1000);
        }
      }, 1000);
    }

    // ---------- 500 REELS GENERATOR ----------
    const birdTitles = [
      'African Grey Parrot Calling', 'Canary Morning Song', 'Peacock Display & Call',
      'Eagle Soaring Sounds', 'Nightingale Melody', 'Macaw Jungle Chirps', 'Owl Night Hoot'
    ];
    const gameTitles = [
      'Fast Racing Highlight', 'Soccer Free-Kick Goal', 'Arcade Boss Battle',
      'Action Parkour Run', 'Strategy Tower Defense', 'Puzzle Combo Streak', 'Street Basketball Dunk'
    ];

    const allReels = Array.from({ length: 500 }, (_, i) => {
      const isBird = i % 2 === 0;
      const dur = 35 + (i % 6); // 35s to 40s
      const title = isBird
        ? birdTitles[i % birdTitles.length]
        : gameTitles[i % gameTitles.length];
      return {
        id: i + 1,
        category: isBird ? 'Birds' : 'Gaming',
        icon: isBird ? '🐦' : '🎮',
        title: `#${i + 1} ${title}`,
        duration: `${dur}s`
      };
    });

    let currentReelPage = 1;
    const reelsPerPage = 20;

    function renderReels(page) {
      currentReelPage = page;
      const filter = document.getElementById('reelFilter').value;
      const filtered = filter === 'all' ? allReels : allReels.filter(r => r.category === filter);
      const totalPages = Math.ceil(filtered.length / reelsPerPage);
      if (currentReelPage > totalPages) currentReelPage = 1;

      const start = (currentReelPage - 1) * reelsPerPage;
      const items = filtered.slice(start, start + reelsPerPage);

      const list = document.getElementById('reelList');
      list.innerHTML = items.map(r => `
        <div class="reel-item">
          <div class="reel-thumb">${r.icon}<span style="font-size:0.75rem; margin-top:6px;">${r.duration}</span></div>
          <div style="font-size:0.9rem; font-weight:600;">${r.title}</div>
          <button class="btn" style="padding:8px; font-size:0.85rem;" onclick="watchReel(${r.id})">▶ Watch Reel</button>
        </div>
      `).join('');

      document.getElementById('reelPageInfo').textContent = `Page ${currentReelPage} / ${totalPages}`;
    }

    function changeReelPage(dir) {
      const filter = document.getElementById('reelFilter').value;
      const filtered = filter === 'all' ? allReels : allReels.filter(r => r.category === filter);
      const totalPages = Math.ceil(filtered.length / reelsPerPage);
      currentReelPage += dir;
      if (currentReelPage < 1) currentReelPage = 1;
      if (currentReelPage > totalPages) currentReelPage = totalPages;
      renderReels(currentReelPage);
    }

    function watchReel(id) {
      const modal = document.getElementById('reelAdModal');
      const countEl = document.getElementById('modalAdCountdown');
      const closeBtn = document.getElementById('closeReelAdBtn');
      document.getElementById('modalReelTitle').textContent = `Video Ad after Reel #${id}`;
      modal.classList.add('open');
      closeBtn.disabled = true;
      closeBtn.textContent = 'Please wait...';

      let sec = 5;
      countEl.textContent = sec;
      const timer = setInterval(() => {
        sec--;
        countEl.textContent = sec;
        if (sec <= 0) {
          clearInterval(timer);
          state.reelsWatched++;
          if (isChallengeComplete()) state.balance += 0.03;
          saveState();
          closeBtn.disabled = false;
          closeBtn.textContent = 'Done & Continue';
        }
      }, 1000);
    }

    function closeReelAd() {
      document.getElementById('reelAdModal').classList.remove('open');
    }

    // ---------- 5 LIGHTWEIGHT GAMES ----------
    function updateGameLevelsSummary() {
      const gl = state.gameLevels;
      document.getElementById('gameLevelsSummary').innerHTML =
        `Levels → Ludo: <strong>${gl.ludo}</strong> | Whot: <strong>${gl.whot}</strong> | Tic-Tac-Toe: <strong>${gl.ttt}</strong> | Memory: <strong>${gl.memory}</strong> | Guess: <strong>${gl.guess}</strong>`;
    }

    function levelUp(gameKey) {
      state.gameLevels[gameKey]++;
      if (isChallengeComplete()) state.balance += 0.05;
      saveState();
      updateGameLevelsSummary();
    }

    function openGame(type) {
      const c = document.getElementById('gameContainer');
      if (type === 'ludo') {
        c.innerHTML = `
          <h3>🎲 Ludo Dice Race (Level ${state.gameLevels.ludo})</h3>
          <p>Roll a 4, 5, or 6 to advance and clear the level!</p>
          <button class="btn" onclick="playLudo()">Roll Dice</button>
          <div id="ludoOut" style="margin-top:10px; font-size:1.1rem;"></div>`;
      } else if (type === 'whot') {
        c.innerHTML = `
          <h3>🃏 Whot Card Match (Level ${state.gameLevels.whot})</h3>
          <p>Target Card: <strong>Circle 7</strong>. Pick the matching shape or number:</p>
          <div style="display:flex; gap:8px; flex-wrap:wrap; margin-top:10px;">
            <button class="btn btn-outline" onclick="playWhot(false)">Star 3</button>
            <button class="btn btn-outline" onclick="playWhot(true)">Circle 12</button>
            <button class="btn btn-outline" onclick="playWhot(false)">Triangle 5</button>
            <button class="btn btn-outline" onclick="playWhot(true)">Cross 7</button>
          </div>
          <div id="whotOut" style="margin-top:10px;"></div>`;
      } else if (type === 'ttt') {
        window.tttBoard = Array(9).fill('');
        c.innerHTML = `
          <h3>❌ Tic-Tac-Toe (Level ${state.gameLevels.ttt})</h3>
          <p>Beat the AI (get 3 X's in a row) to level up.</p>
          <div class="ttt-grid" id="tttGrid"></div>
          <div id="tttOut" style="text-align:center;"></div>`;
        renderTTT();
      } else if (type === 'memory') {
        const icons = ['🍎','🍎','⭐','⭐','🎮','🎮','🐦','🐦'].sort(() => Math.random() - 0.5);
        window.memState = { icons, flipped: [], matched: 0 };
        c.innerHTML = `
          <h3>🧠 Memory Match (Level ${state.gameLevels.memory})</h3>
          <p>Match all 4 pairs to level up!</p>
          <div class="memory-grid" id="memGrid"></div>`;
        const grid = document.getElementById('memGrid');
        icons.forEach((_, idx) => {
          const b = document.createElement('button');
          b.className = 'mem-card';
          b.textContent = '?';
          b.onclick = () => flipMem(idx, b);
          grid.appendChild(b);
        });
      } else if (type === 'guess') {
        window.secretNum = Math.floor(Math.random() * 5) + 1;
        c.innerHTML = `
          <h3>🔢 Number Guess (Level ${state.gameLevels.guess})</h3>
          <p>Guess the secret number between <strong>1 and 5</strong>:</p>
          <input type="number" id="guessInput" min="1" max="5" style="max-width:120px;" />
          <button class="btn" onclick="playGuess()">Guess</button>
          <div id="guessOut" style="margin-top:10px;"></div>`;
      }
    }

    function playLudo() {
      const roll = Math.floor(Math.random() * 6) + 1;
      const out = document.getElementById('ludoOut');
      if (roll >= 4) {
        levelUp('ludo');
        out.innerHTML = `🎲 You rolled <strong>${roll}</strong>! Level Up → Now Level ${state.gameLevels.ludo}`;
      } else {
        out.innerHTML = `🎲 You rolled <strong>${roll}</strong>. Roll again!`;
      }
    }

    function playWhot(win) {
      const out = document.getElementById('whotOut');
      if (win) {
        levelUp('whot');
        out.innerHTML = `✅ Correct match! Level Up → Now Level ${state.gameLevels.whot}`;
        setTimeout(() => openGame('whot'), 700);
      } else {
        out.innerHTML = '❌ Not a match. Try another card!';
      }
    }

    function renderTTT() {
      const grid = document.getElementById('tttGrid');
      grid.innerHTML = '';
      window.tttBoard.forEach((v, i) => {
        const btn = document.createElement('button');
        btn.className = 'ttt-cell';
        btn.textContent = v;
        btn.onclick = () => moveTTT(i);
        grid.appendChild(btn);
      });
    }

    function checkWin(b, p) {
      const wins = [[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
      return wins.some(w => w.every(i => b[i] === p));
    }

    function moveTTT(i) {
      if (window.tttBoard[i]) return;
      window.tttBoard[i] = 'X';
      if (checkWin(window.tttBoard, 'X')) {
        levelUp('ttt');
        renderTTT();
        document.getElementById('tttOut').textContent = `🎉 You won! Level ${state.gameLevels.ttt}`;
        return;
      }
      const empties = window.tttBoard.map((v, idx) => v === '' ? idx : -1).filter(v => v >= 0);
      if (empties.length) {
        const ai = empties[Math.floor(Math.random() * empties.length)];
        window.tttBoard[ai] = 'O';
        if (checkWin(window.tttBoard, 'O')) {
          renderTTT();
          document.getElementById('tttOut').textContent = 'AI won! Click Tic-Tac-Toe to retry.';
          return;
        }
      }
      renderTTT();
    }

    function flipMem(idx, btn) {
      const ms = window.memState;
      if (ms.flipped.length === 2 || btn.textContent !== '?') return;
      btn.textContent = ms.icons[idx];
      ms.flipped.push({ idx, btn });
      if (ms.flipped.length === 2) {
        const [a, b] = ms.flipped;
        if (ms.icons[a.idx] === ms.icons[b.idx]) {
          ms.matched++;
          ms.flipped = [];
          if (ms.matched === 4) {
            levelUp('memory');
            alert(`Memory cleared! Now Level ${state.gameLevels.memory}`);
            openGame('memory');
          }
        } else {
          setTimeout(() => {
            a.btn.textContent = '?';
            b.btn.textContent = '?';
            ms.flipped = [];
          }, 500);
        }
      }
    }

    function playGuess() {
      const val = parseInt(document.getElementById('guessInput').value, 10);
      const out = document.getElementById('guessOut');
      if (val === window.secretNum) {
        levelUp('guess');
        out.textContent = `🎉 Correct! Level ${state.gameLevels.guess}`;
        window.secretNum = Math.floor(Math.random() * 5) + 1;
      } else {
        out.textContent = `Nope! Try again.`;
      }
    }

    // ---------- CHALLENGE & DASHBOARD ----------
    function gamesAtLevel5() {
      return Object.values(state.gameLevels).filter(lvl => lvl >= 5).length;
    }

    function isChallengeComplete() {
      return state.videoAdsWatched >= 50 && state.reelsWatched >= 200 && gamesAtLevel5() >= 2;
    }

    function updateUI() {
      document.getElementById('videoAdStats').textContent = `Watched: ${state.videoAdsWatched} / 50 (Challenge)`;
      document.getElementById('reelStatsText').textContent = `Watched: ${state.reelsWatched} / 200 (Challenge)`;

      const g5 = gamesAtLevel5();
      document.getElementById('chVideoText').textContent = `${Math.min(state.videoAdsWatched, 50)} / 50`;
      document.getElementById('chVideoBar').style.width = `${Math.min(100, (state.videoAdsWatched / 50) * 100)}%`;

      document.getElementById('chReelText').textContent = `${Math.min(state.reelsWatched, 200)} / 200`;
      document.getElementById('chReelBar').style.width = `${Math.min(100, (state.reelsWatched / 200) * 100)}%`;

      document.getElementById('chGameText').textContent = `${Math.min(g5, 2)} / 2`;
      document.getElementById('chGameBar').style.width = `${Math.min(100, (g5 / 2) * 100)}%`;

      const unlocked = isChallengeComplete();
      const statusEl = document.getElementById('dashStatus');
      statusEl.textContent = unlocked ? '✅ Earning Unlocked' : '🔒 Challenge Locked';
      statusEl.style.color = unlocked ? 'var(--primary)' : 'var(--warning)';

      document.getElementById('dashBalance').textContent = `$${state.balance.toFixed(2)}`;
      document.getElementById('dashTotalAds').textContent = state.videoAdsWatched + state.reelsWatched;

      const refCode = state.user ? state.user.refCode : 'REGISTER-FIRST';
      document.getElementById('refLink').value = `${location.origin}${location.pathname}?ref=${refCode}`;
      document.getElementById('affCount').textContent = state.affiliateCount;
      document.getElementById('affEarn').textContent = `$${state.affiliateEarnings.toFixed(2)}`;
    }

    function requestCashout() {
      const msg = document.getElementById('cashoutMsg');
      const amt = parseFloat(document.getElementById('payoutAmount').value);
      if (!isChallengeComplete()) {
        msg.style.color = 'var(--danger)';
        msg.textContent = 'Complete the starter challenge (50 Video Ads, 200 Reels, 2 Games at Level 5) first.';
        return;
      }
      if (!amt || amt < 10 || amt > state.balance) {
        msg.style.color = 'var(--danger)';
        msg.textContent = 'Minimum withdrawal is $10.00 and must not exceed your balance.';
        return;
      }
      state.balance -= amt;
      saveState();
      msg.style.color = 'var(--primary)';
      msg.textContent = `✅ Cash-out request of $${amt.toFixed(2)} submitted!`;
    }

    function copyRefLink() {
      const input = document.getElementById('refLink');
      input.select();
      navigator.clipboard.writeText(input.value);
      alert('Referral link copied!');
    }

    // Init
    updateUI();
  </script>
</body>
</html>
```

