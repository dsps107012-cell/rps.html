<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>🎲 擲雙骰子終極大對決</title>
  <style>
    :root {
      --bg-color: #0b0f19;
      --card-bg: #151c2c;
      --border-color: #2a3655;
      --accent-pink: #ff007f;
      --accent-cyan: #00f0ff;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', 'Microsoft JhengHei', sans-serif;
    }

    body {
      background-color: var(--bg-color);
      background-image: radial-gradient(circle at 50% 0%, rgba(255, 0, 127, 0.12), transparent 50%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
    }

    .container {
      background: var(--card-bg);
      border: 1px solid var(--border-color);
      border-radius: 24px;
      padding: 2rem;
      width: 100%;
      max-width: 520px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
      text-align: center;
    }

    h1 {
      font-size: 1.8rem;
      margin-bottom: 0.5rem;
      background: linear-gradient(90deg, #ff007f, #00f0ff);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      color: var(--text-muted);
      font-size: 0.9rem;
      margin-bottom: 1.5rem;
    }

    /* 角色設定區 */
    .setup-box {
      display: flex;
      flex-direction: column;
      gap: 1rem;
      text-align: left;
    }

    label {
      font-size: 0.9rem;
      color: var(--accent-cyan);
      font-weight: 600;
    }

    input {
      width: 100%;
      padding: 0.8rem 1rem;
      margin-top: 0.35rem;
      border-radius: 12px;
      border: 1px solid var(--border-color);
      background: #0b0f19;
      color: #fff;
      font-size: 1rem;
      outline: none;
    }

    input:focus {
      border-color: var(--accent-pink);
    }

    .btn {
      width: 100%;
      padding: 0.95rem;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, #ff007f, #7928ca);
      color: #fff;
      font-size: 1.05rem;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.15s ease, opacity 0.2s ease;
      margin-top: 0.5rem;
    }

    .btn:hover:not(:disabled) {
      transform: scale(1.02);
      opacity: 0.95;
    }

    .btn:disabled {
      opacity: 0.5;
      cursor: not-allowed;
    }

    .btn-secondary {
      background: #232d45;
      margin-top: 0.75rem;
      text-decoration: none;
      display: inline-block;
    }

    /* 遊戲主畫面 */
    .hidden {
      display: none !important;
    }

    .player-banner {
      background: rgba(0, 240, 255, 0.08);
      border: 1px solid rgba(0, 240, 255, 0.25);
      border-radius: 12px;
      padding: 0.75rem;
      font-size: 0.9rem;
      margin-bottom: 1.25rem;
      line-height: 1.5;
    }

    .scoreboard {
      display: flex;
      justify-content: space-around;
      background: #0b0f19;
      padding: 1rem;
      border-radius: 16px;
      margin-bottom: 1.5rem;
      border: 1px solid var(--border-color);
    }

    .score-item span {
      display: block;
      font-size: 0.85rem;
      color: var(--text-muted);
    }

    .score-item strong {
      font-size: 1.6rem;
      color: var(--accent-cyan);
    }

    .score-item.cpu strong {
      color: var(--accent-pink);
    }

    .arena {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1rem;
      margin-bottom: 1.5rem;
    }

    .fighter-card {
      background: #0b0f19;
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 1.2rem 0.75rem;
    }

    .fighter-title {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin-bottom: 0.75rem;
    }

    .dice-pair {
      font-size: 3rem;
      display: flex;
      justify-content: center;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
    }

    .rolling {
      animation: shake 0.4s infinite;
    }

    @keyframes shake {
      0% { transform: rotate(0deg) scale(1.05); }
      25% { transform: rotate(-12deg) scale(1.1); }
      50% { transform: rotate(12deg) scale(1.05); }
      75% { transform: rotate(-8deg) scale(1.1); }
      100% { transform: rotate(0deg) scale(1); }
    }

    .total-points {
      font-size: 1.1rem;
      font-weight: 700;
      color: #fff;
    }

    .status-msg {
      min-height: 3rem;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.05rem;
      font-weight: 700;
      margin-bottom: 1rem;
      color: #ffd166;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>🎲 擲雙骰子終極大對決</h1>
    <p class="subtitle">規則：每回合各擲兩顆骰子比總點數，先奪下 3 勝者獲勝！</p>

    <!-- 階段一：冒險者設定（延續作業3世界觀） -->
    <div id="setup-screen" class="setup-box">
      <div>
        <label>請輸入你的冒險者名字：</label>
        <input type="text" id="player-name" placeholder="例如：王子" value="">
      </div>
      <div>
        <label>請選擇你的幸運裝備：</label>
        <input type="text" id="player-equip" placeholder="例如：黃金骰盅、幸運魔杖" value="">
      </div>
      <button class="btn" onclick="startGame()">🚀 裝備完成，進入骰子競技場！</button>
      <a href="index.html" class="btn btn-secondary">🏠 返回遊戲大廳</a>
    </div>

    <!-- 階段二：對決主畫面 -->
    <div id="game-screen" class="hidden">
      <div class="player-banner" id="banner-text"></div>

      <div class="scoreboard">
        <div class="score-item">
          <span id="p-label">你</span>
          <strong id="p-score">0 勝</strong>
        </div>
        <div class="score-item">
          <span>目前進度</span>
          <strong id="round-label" style="color:#fff;">第 1 回合</strong>
        </div>
        <div class="score-item cpu">
          <span>🤖 電腦魔王</span>
          <strong id="c-score">0 勝</strong>
        </div>
      </div>

      <div class="arena">
        <div class="fighter-card">
          <div class="fighter-title">冒險者擲骰</div>
          <div class="dice-pair" id="p-dice">🎲 🎲</div>
          <div class="total-points" id="p-total">總點數：-</div>
        </div>
        <div class="fighter-card">
          <div class="fighter-title">電腦魔王擲骰</div>
          <div class="dice-pair" id="c-dice">🎲 🎲</div>
          <div class="total-points" id="c-total">總點數：-</div>
        </div>
      </div>

      <div class="status-msg" id="status-msg">點擊下方按鈕，擲出你的雙骰！</div>

      <button class="btn" id="roll-btn" onclick="rollRound()">🎲 擲出雙骰！</button>
      <button class="btn hidden" id="restart-btn" onclick="resetGame()">🔄 再戰一局</button>
      <a href="index.html" class="btn btn-secondary">🏠 返回遊戲大廳</a>
    </div>
  </div>

  <script>
    const diceFaces = ['⚀', '⚁', '⚂', '⚃', '⚄', '⚅'];
    let playerName = '冒險者';
    let playerEquip = '幸運骰盅';
    let pWins = 0;
    let cWins = 0;
    let roundNum = 1;

    function startGame() {
      const nameInput = document.getElementById('player-name').value.trim();
      const equipInput = document.getElementById('player-equip').value.trim();
      playerName = nameInput || '無名冒險者';
      playerEquip = equipInput || '新手木骰';

      document.getElementById('banner-text').innerHTML = 
        `歡迎勇敢的冒險者【<b>${playerName}</b>】！<br>已裝備【<b>${playerEquip}</b>】，準備迎接第二關的擲雙骰挑戰！`;
      document.getElementById('p-label').textContent = `🧑 ${playerName}`;

      document.getElementById('setup-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.remove('hidden');
    }

    function rollRound() {
      const rollBtn = document.getElementById('roll-btn');
      const pDiceEl = document.getElementById('p-dice');
      const cDiceEl = document.getElementById('c-dice');
      const statusEl = document.getElementById('status-msg');

      rollBtn.disabled = true;
      pDiceEl.classList.add('rolling');
      cDiceEl.classList.add('rolling');
      statusEl.textContent = '🎲 骰子高速滾動中...';

      setTimeout(() => {
        pDiceEl.classList.remove('rolling');
        cDiceEl.classList.remove('rolling');

        const p1 = Math.floor(Math.random() * 6) + 1;
        const p2 = Math.floor(Math.random() * 6) + 1;
        const c1 = Math.floor(Math.random() * 6) + 1;
        const c2 = Math.floor(Math.random() * 6) + 1;

        const pSum = p1 + p2;
        const cSum = c1 + c2;

        pDiceEl.textContent = `${diceFaces[p1 - 1]} ${diceFaces[p2 - 1]}`;
        cDiceEl.textContent = `${diceFaces[c1 - 1]} ${diceFaces[c2 - 1]}`;
        document.getElementById('p-total').textContent = `總點數：${pSum} 點 (${p1}+${p2})`;
        document.getElementById('c-total').textContent = `總點數：${cSum} 點 (${c1}+${c2})`;

        if (pSum > cSum) {
          pWins++;
          statusEl.textContent = `🎉 ${pSum} 點大於 ${cSum} 點，這回合你贏了！`;
        } else if (cSum > pSum) {
          cWins++;
          statusEl.textContent = `💥 ${pSum} 點小於 ${cSum} 點，這回合電腦贏了！`;
        } else {
          statusEl.textContent = `🤝 雙方都是 ${pSum} 點，平手！沒有人得分。`;
        }

        document.getElementById('p-score').textContent = `${pWins} 勝`;
        document.getElementById('c-score').textContent = `${cWins} 勝`;

        if (pWins === 3 || cWins === 3) {
          endGame();
        } else {
          roundNum++;
          document.getElementById('round-label').textContent = `第 ${roundNum} 回合`;
          rollBtn.disabled = false;
        }
      }, 600);
    }

    function endGame() {
      const statusEl = document.getElementById('status-msg');
      document.getElementById('roll-btn').classList.add('hidden');
      document.getElementById('restart-btn').classList.remove('hidden');

      if (pWins === 3) {
        statusEl.textContent = `🏆 恭喜【${playerName}】以 ${pWins} : ${cWins} 擊敗電腦，成為雙骰大師！`;
      } else {
        statusEl.textContent = `💻 很可惜，電腦以 ${cWins} : ${pWins} 獲得最終勝利，下次再來挑戰吧！`;
      }
    }

    function resetGame() {
      pWins = 0;
      cWins = 0;
      roundNum = 1;
