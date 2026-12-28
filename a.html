<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>智慧雙層木櫃控制面板</title>
  <style>
    :root {
      --bg: #f4f1ea;
      --card: #ffffff;
      --ink: #231f1b;
      --muted: #6e655c;
      --wood-light: #d7b48a;
      --wood-mid: #b98a5a;
      --wood-dark: #8c6239;
      --gold: #d4af37;
      --accent: #2f6f5e;
      --accent-soft: #e6f2ee;
      --warn: #b45309;
      --warn-soft: #fef3c7;
      --danger: #b91c1c;
      --danger-soft: #fee2e2;
      --border: #e5dfd5;
      --shadow: 0 10px 28px rgba(35, 31, 27, 0.08);
      --radius: 18px;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "Noto Sans TC", sans-serif;
      background: linear-gradient(180deg, #ece6da 0%, var(--bg) 45%);
      color: var(--ink);
      display: flex;
      justify-content: center;
      min-height: 100vh;
      padding: 16px 12px 40px;
    }

    .phone-shell {
      width: 100%;
      max-width: 430px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .header {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px 18px;
      box-shadow: var(--shadow);
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .header h1 {
      margin: 0;
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    .header p {
      margin: 3px 0 0;
      font-size: 0.82rem;
      color: var(--muted);
    }

    .conn-pill {
      font-size: 0.75rem;
      font-weight: 600;
      padding: 6px 10px;
      border-radius: 999px;
      background: var(--accent-soft);
      color: var(--accent);
      white-space: nowrap;
      border: 1px solid rgba(47, 111, 94, 0.2);
    }

    .conn-pill.live {
      background: #dcfce7;
      color: #166534;
    }

    .cabinet-stage {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
    }

    .stage-title {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 12px;
    }

    .wood-cabinet {
      background: linear-gradient(145deg, var(--wood-light), var(--wood-mid));
      border: 3px solid var(--wood-dark);
      border-radius: 14px;
      padding: 10px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.25);
    }

    .door-panel {
      position: relative;
      background: linear-gradient(160deg, #dfb98e 0%, #c69664 100%);
      border: 2px solid var(--wood-dark);
      border-radius: 10px;
      padding: 14px 18px 14px 26px;
      cursor: pointer;
      transition: transform 0.15s ease, box-shadow 0.15s ease;
      min-height: 116px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .door-panel:active { transform: scale(0.985); }
    .door-panel.selected { box-shadow: 0 0 0 3px rgba(47, 111, 94, 0.45); }

    .hinge {
      position: absolute;
      left: 6px;
      top: 50%;
      transform: translateY(-50%);
      width: 8px;
      height: 36px;
      border-radius: 3px;
      background: linear-gradient(90deg, #9ca3af, #f3f4f6, #6b7280);
      border: 1px solid #4b5563;
    }

    .knob {
      position: absolute;
      right: 14px;
      top: 50%;
      transform: translateY(-50%);
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: radial-gradient(circle at 32% 30%, #fff4b8, var(--gold) 55%, #8a6914 100%);
      box-shadow: 0 3px 6px rgba(0, 0, 0, 0.35);
    }

    .door-top-row {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
      padding-right: 32px;
    }

    .door-name {
      font-weight: 700;
      font-size: 1rem;
      color: #2b1d10;
    }

    .badge {
      font-size: 0.72rem;
      font-weight: 700;
      padding: 3px 9px;
      border-radius: 999px;
    }

    .badge.free { background: #ecfdf5; color: #065f46; }
    .badge.busy { background: #fef3c7; color: #92400e; }
    .badge.item-yes { background: #dbeafe; color: #1e40af; }
    .badge.item-no { background: rgba(255, 255, 255, 0.65); color: #4b5563; }
    .badge.overdue { background: var(--danger-soft); color: var(--danger); }

    .door-meta {
      margin-top: 8px;
      padding-right: 32px;
      font-size: 0.8rem;
      color: #3a2716;
      display: flex;
      flex-direction: column;
      gap: 3px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
    }

    .card h2 {
      margin: 0 0 12px;
      font-size: 1rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .field { margin-bottom: 12px; }
    .field label {
      display: block;
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 6px;
      font-weight: 600;
    }

    .seg-group {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
    }

    .seg-btn {
      padding: 9px 4px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #faf8f5;
      color: var(--ink);
      font-weight: 700;
      font-size: 0.85rem;
      cursor: pointer;
    }

    .seg-btn.active {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }

    input[type="text"], select {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-size: 0.92rem;
      background: #fff;
      color: var(--ink);
    }

    .btn-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 10px;
    }

    button.action-btn {
      padding: 11px 12px;
      border-radius: 12px;
      border: none;
      font-weight: 700;
      font-size: 0.9rem;
      cursor: pointer;
    }

    .btn-primary { background: var(--accent); color: #fff; }
    .btn-secondary { background: #efeae0; color: var(--ink); }
    .btn-danger { background: var(--danger); color: #fff; }
    button:disabled { opacity: 0.45; cursor: not-allowed; }

    .detail-box {
      background: #faf8f5;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      font-size: 0.85rem;
      line-height: 1.6;
    }

    .alert-box {
      margin-top: 10px;
      padding: 10px 12px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 600;
      background: var(--warn-soft);
      color: var(--warn);
      border: 1px solid #fcd34d;
      display: none;
    }

    .alert-box.show { display: block; }

    .log-list {
      max-height: 170px;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 6px;
      font-size: 0.78rem;
    }

    .log-item {
      padding: 7px 10px;
      border-radius: 8px;
      background: #f7f4ee;
      border-left: 3px solid var(--accent);
      word-break: break-all;
    }

    .sim-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-top: 8px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.45);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-backdrop.open { display: flex; }

    .modal-card {
      width: 100%;
      max-width: 360px;
      background: #fff;
      border-radius: 16px;
      padding: 18px;
      box-shadow: var(--shadow);
    }

    .modal-card h3 { margin: 0 0 8px; font-size: 1rem; }
    .modal-card p { margin: 0 0 14px; font-size: 0.88rem; color: var(--muted); line-height: 1.5; }
  </style>
</head>
<body>
  <div class="phone-shell">
    <div class="header">
      <div>
        <h1>智慧雙層木櫃控制</h1>
        <p>ESP32 門鎖＋紅外線物品偵測＋時段租借</p>
      </div>
      <div id="connPill" class="conn-pill">模擬模式</div>
    </div>

    <div class="cabinet-stage">
      <div class="stage-title">
        <span>點選櫃門切換控制對象</span>
        <span id="clockNow">--:--:--</span>
      </div>
      <div class="wood-cabinet">
        <div id="doorA" class="door-panel selected" onclick="selectCabinet('A')">
          <div class="hinge"></div>
          <div class="knob"></div>
          <div class="door-top-row">
            <span class="door-name">上櫃 A</span>
            <span id="statusBadgeA" class="badge free">未使用</span>
            <span id="itemBadgeA" class="badge item-no">空櫃</span>
          </div>
          <div id="metaA" class="door-meta"></div>
        </div>

        <div id="doorB" class="door-panel" onclick="selectCabinet('B')">
          <div class="hinge"></div>
          <div class="knob"></div>
          <div class="door-top-row">
            <span class="door-name">下櫃 B</span>
            <span id="statusBadgeB" class="badge busy">使用中</span>
            <span id="itemBadgeB" class="badge item-yes">有物品</span>
          </div>
          <div id="metaB" class="door-meta"></div>
        </div>
      </div>
    </div>

    <div class="card">
      <h2>
        <span>選取櫃體：<span id="selectedLabel">上櫃 A</span></span>
        <span id="pinCodeTag" style="font-size:0.82rem;color:var(--accent);">解鎖碼：----</span>
      </h2>

      <div id="detailBox" class="detail-box"></div>
      <div id="warnBox" class="alert-box"></div>

      <div id="reserveForm" style="margin-top:12px;">
        <div class="field">
          <label for="userInput">使用者名稱</label>
          <input id="userInput" type="text" placeholder="例如：王同學" />
        </div>
        <div class="field">
          <label>租借時長（分段）</label>
          <div class="seg-group" id="durationGroup">
            <button type="button" class="seg-btn active" data-hours="1" onclick="setDuration(1)">1 小時</button>
            <button type="button" class="seg-btn" data-hours="2" onclick="setDuration(2)">2 小時</button>
            <button type="button" class="seg-btn" data-hours="4" onclick="setDuration(4)">4 小時</button>
            <button type="button" class="seg-btn" data-hours="8" onclick="setDuration(8)">8 小時</button>
          </div>
        </div>
      </div>

      <div class="btn-row">
        <button id="reserveBtn" class="action-btn btn-primary" onclick="reserveCabinet()">預約並解鎖</button>
        <button id="unlockBtn" class="action-btn btn-secondary" onclick="unlockCabinet()">遠端解鎖</button>
      </div>
      <div class="btn-row">
        <button id="returnBtn" class="action-btn btn-danger" onclick="requestReturn()">結束使用並歸還</button>
        <button class="action-btn btn-secondary" onclick="refreshStatus()">重新整理狀態</button>
      </div>
    </div>

    <div class="card">
      <h2><span>開發者設定與 IR 模擬</span></h2>
      <div class="field">
        <label for="espIp">ESP32 IP 位址（留空或維持模擬模式）</label>
        <input id="espIp" type="text" placeholder="例如：http://192.168.1.50" />
      </div>
      <div class="btn-row" style="margin-top:0;">
        <button class="action-btn btn-secondary" onclick="toggleMode()">切換真實／模擬連線</button>
        <button class="action-btn btn-secondary" onclick="clearLogs()">清除紀錄</button>
      </div>

      <div class="sim-grid">
        <button id="simIrA" class="action-btn btn-secondary" onclick="toggleIrSim('A')">A 櫃 IR 切換</button>
        <button id="simIrB" class="action-btn btn-secondary" onclick="toggleIrSim('B')">B 櫃 IR 切換</button>
      </div>
      <p id="irSimHint" style="margin:8px 0 0;font-size:0.76rem;color:var(--muted);">
        規則：僅「使用中」的櫃子可偵測有物品；未使用的櫃子強制為空櫃。
      </p>
    </div>

    <div class="card">
      <h2><span>操作與 API 紀錄</span></h2>
      <div id="logList" class="log-list"></div>
    </div>
  </div>

  <div id="returnModal" class="modal-backdrop">
    <div class="modal-card">
      <h3>歸還防呆提醒</h3>
      <p id="returnModalText">紅外線感測器仍偵測到櫃內有物品，確定要結束使用並歸還嗎？</p>
      <div class="btn-row">
        <button class="action-btn btn-secondary" onclick="closeReturnModal()">取消</button>
        <button class="action-btn btn-danger" onclick="confirmReturn()">確認歸還</button>
      </div>
    </div>
  </div>

  <script>
    const now = Date.now();
    const state = {
      selected: 'A',
      durationHours: 1,
      liveMode: false,
      espIp: '',
      cabinets: {
        A: {
          name: '上櫃 A',
          inUse: false,
          user: '',
          hasItem: false,
          durationHours: 1,
          startTime: null,
          endTime: null,
          pin: '1024'
        },
        B: {
          name: '下櫃 B',
          inUse: true,
          user: '陳同學',
          hasItem: true,
          durationHours: 2,
          startTime: now - 45 * 60 * 1000,
          endTime: now + 75 * 60 * 1000,
          pin: '8392'
        }
      },
      logs: []
    };

    function fmtTime(ts) {
      if (!ts) return '--:--';
      const d = new Date(ts);
      return d.toTimeString().slice(0, 5);
    }

    function fmtRemaining(ms) {
      if (ms <= 0) return '已逾時';
      const totalSec = Math.floor(ms / 1000);
      const h = Math.floor(totalSec / 3600);
      const m = Math.floor((totalSec % 3600) / 60);
      const s = totalSec % 60;
      return `${String(h).padStart(2, '0')}:${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`;
    }

    function addLog(text) {
      const time = new Date().toTimeString().slice(0, 8);
      state.logs.unshift(`[${time}] ${text}`);
      if (state.logs.length > 40) state.logs.pop();
      renderLogs();
    }

    function renderLogs() {
      const el = document.getElementById('logList');
      el.innerHTML = state.logs.length
        ? state.logs.map(l => `<div class="log-item">${l}</div>`).join('')
        : '<div class="log-item">尚無操作紀錄</div>';
    }

    function selectCabinet(id) {
      state.selected = id;
      render();
    }

    function setDuration(hours) {
      state.durationHours = hours;
      document.querySelectorAll('#durationGroup .seg-btn').forEach(btn => {
        btn.classList.toggle('active', Number(btn.dataset.hours) === hours);
      });
    }

    function toggleMode() {
      const ip = document.getElementById('espIp').value.trim();
      state.espIp = ip;
      if (!state.liveMode && !ip) {
        addLog('未填寫 ESP32 IP，維持模擬模式');
        return;
      }
      state.liveMode = !state.liveMode;
      addLog(state.liveMode ? `切換至真實連線：${state.espIp}` : '切換至模擬模式');
      render();
    }

    function clearLogs() {
      state.logs = [];
      renderLogs();
    }

    async function callEsp32(path) {
      const url = `${state.espIp.replace(/\/+$/, '')}${path}`;
      addLog(state.liveMode ? `API GET ${url}` : `SIM GET ${path}`);
      if (!state.liveMode) return { ok: true, simulated: true };
      try {
        const res = await fetch(url, { method: 'GET' });
        return { ok: res.ok };
      } catch (err) {
        addLog(`API 連線失敗：${err.message}`);
        return { ok: false };
      }
    }

    function toggleIrSim(id) {
      const cab = state.cabinets[id];
      if (!cab.inUse) {
        cab.hasItem = false;
        addLog(`${cab.name} 未在使用中，強制維持空櫃`);
        render();
        return;
      }
      cab.hasItem = !cab.hasItem;
      addLog(`${cab.name} IR 模擬：${cab.hasItem ? '偵測到物品' : '空櫃'}`);
      render();
    }

    async function reserveCabinet() {
      const cab = state.cabinets[state.selected];
      if (cab.inUse) return;
      const user = (document.getElementById('userInput').value || '一般使用者').trim();
      const hours = state.durationHours;
      const startTime = Date.now();
      const endTime = startTime + hours * 3600 * 1000;
      const pin = String(Math.floor(1000 + Math.random() * 9000));

      await callEsp32(`/unlock?cabinet=${state.selected}&duration_hours=${hours}`);

      cab.inUse = true;
      cab.user = user;
      cab.durationHours = hours;
      cab.startTime = startTime;
      cab.endTime = endTime;
      cab.pin = pin;
      cab.hasItem = true; // 租借後預設放入物品，可於開發者面板切換 IR 模擬

      document.getElementById('userInput').value = '';
      addLog(`${cab.name} 已由「${user}」預約（${hours}h），解鎖碼 ${pin}`);
      render();
    }

    async function unlockCabinet() {
      const cab = state.cabinets[state.selected];
      await callEsp32(`/unlock?cabinet=${state.selected}&duration_hours=${cab.durationHours}`);
      addLog(`已發送 ${cab.name} 遠端解鎖指令`);
    }

    function requestReturn() {
      const cab = state.cabinets[state.selected];
      if (!cab.inUse) return;
      if (cab.hasItem) {
        document.getElementById('returnModalText').textContent =
          `紅外線感測器仍偵測到 ${cab.name} 內有物品，確定要結束使用並歸還嗎？`;
        document.getElementById('returnModal').classList.add('open');
      } else {
        confirmReturn();
      }
    }

    function closeReturnModal() {
      document.getElementById('returnModal').classList.remove('open');
    }

    async function confirmReturn() {
      closeReturnModal();
      const cab = state.cabinets[state.selected];
      await callEsp32(`/return?cabinet=${state.selected}`);

      cab.inUse = false;
      cab.user = '';
      cab.hasItem = false;
      cab.startTime = null;
      cab.endTime = null;

      addLog(`${cab.name} 已結束使用並歸還，重設為空櫃`);
      render();
    }

    async function refreshStatus() {
      await callEsp32('/status');
      render();
    }

    function render() {
      const nowMs = Date.now();
      document.getElementById('clockNow').textContent = new Date(nowMs).toTimeString().slice(0, 8);

      const pill = document.getElementById('connPill');
      pill.textContent = state.liveMode ? '真實連線' : '模擬模式';
      pill.classList.toggle('live', state.liveMode);

      ['A', 'B'].forEach(id => {
        const cab = state.cabinets[id];
        if (!cab.inUse) cab.hasItem = false; // 嚴格規則：僅使用中可顯示有物品

        const door = document.getElementById(`door${id}`);
        const statusBadge = document.getElementById(`statusBadge${id}`);
        const itemBadge = document.getElementById(`itemBadge${id}`);
        const meta = document.getElementById(`meta${id}`);

        door.classList.toggle('selected', state.selected === id);

        if (cab.inUse) {
          const remaining = cab.endTime - nowMs;
          const isOverdue = remaining <= 0;
          statusBadge.textContent = isOverdue ? '已逾時' : '使用中';
          statusBadge.className = `badge ${isOverdue ? 'overdue' : 'busy'}`;
          itemBadge.textContent = cab.hasItem ? '有物品' : '空櫃';
          itemBadge.className = `badge ${cab.hasItem ? 'item-yes' : 'item-no'}`;
          meta.innerHTML = `
            <span>使用者：${cab.user}（${cab.durationHours} 小時）</span>
            <span>時段：${fmtTime(cab.startTime)} - ${fmtTime(cab.endTime)}｜剩餘 ${fmtRemaining(remaining)}</span>
          `;
        } else {
          statusBadge.textContent = '未使用';
          statusBadge.className = 'badge free';
          itemBadge.textContent = '空櫃';
          itemBadge.className = 'badge item-no';
          meta.innerHTML = `<span>可預約（支援 1 / 2 / 4 / 8 小時）</span>`;
        }

        const simBtn = document.getElementById(`simIr${id}`);
        simBtn.disabled = !cab.inUse;
        simBtn.textContent = cab.inUse
          ? `${id} 櫃 IR：${cab.hasItem ? '有物品' : '空櫃'}`
          : `${id} 櫃需先租用`;
      });

      const cur = state.cabinets[state.selected];
      document.getElementById('selectedLabel').textContent = cur.name;
      document.getElementById('pinCodeTag').textContent = `解鎖碼：${cur.inUse ? cur.pin : '----'}`;

      const warnBox = document.getElementById('warnBox');
      if (cur.inUse && !cur.hasItem) {
        warnBox.textContent = '⚠️ 櫃體目前為「使用中」，但紅外線尚未偵測到物品。';
        warnBox.classList.add('show');
      } else if (cur.inUse && (cur.endTime - nowMs) <= 15 * 60 * 1000) {
        warnBox.textContent = '⏰ 租借時間即將到期或已逾時，請留意歸還時間。';
        warnBox.classList.add('show');
      } else {
        warnBox.classList.remove('show');
      }

      document.getElementById('detailBox').innerHTML = cur.inUse
        ? `狀態：<strong>使用中</strong>｜物品偵測：<strong>${cur.hasItem ? '有物品' : '空櫃'}</strong><br>
           使用者：<strong>${cur.user}</strong>｜租借時長：<strong>${cur.durationHours} 小時</strong><br>
           開始：${fmtTime(cur.startTime)}｜到期：${fmtTime(cur.endTime)}｜倒數：<strong>${fmtRemaining(cur.endTime - nowMs)}</strong>`
        : `狀態：<strong>未使用</strong>｜物品偵測：<strong>空櫃</strong><br>目前可選擇 1 / 2 / 4 / 8 小時進行預約。`;

      document.getElementById('reserveForm').style.display = cur.inUse ? 'none' : 'block';
      document.getElementById('reserveBtn').disabled = cur.inUse;
      document.getElementById('unlockBtn').disabled = !cur.inUse;
      document.getElementById('returnBtn').disabled = !cur.inUse;
    }

    render();
    renderLogs();
    setInterval(render, 1000);
  </script>
</body>
</html>
