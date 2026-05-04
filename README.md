<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>狼人殺 - 發牌助手</title>
    <style>
        :root {
            --bg-color: #1a1a2e;
            --panel-bg: #16213e;
            --primary: #e94560;
            --text-main: #f1f1e6;
            --text-muted: #a1a1b5;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Helvetica Neue', Arial, '微軟正黑體', sans-serif;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        h1 {
            margin-bottom: 20px;
            color: var(--primary);
            text-align: center;
            letter-spacing: 2px;
        }

        .container {
            background-color: var(--panel-bg);
            width: 100%;
            max-width: 400px;
            padding: 25px;
            border-radius: 15px;
            box-shadow: 0 8px 16px rgba(0,0,0,0.5);
            display: none; /* Default hidden, controlled by JS */
        }

        .container.active {
            display: block;
            animation: fadeIn 0.4s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .setup-row {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 15px;
            padding-bottom: 15px;
            border-bottom: 1px solid #2a2a4a;
        }

        .setup-row label {
            font-size: 1.1rem;
        }

        .number-control {
            display: flex;
            align-items: center;
        }

        .btn-circle {
            width: 35px;
            height: 35px;
            border-radius: 50%;
            border: none;
            background-color: var(--primary);
            color: white;
            font-size: 1.2rem;
            cursor: pointer;
            outline: none;
        }

        .btn-circle:active { background-color: #c8324a; }

        .number-display {
            width: 40px;
            text-align: center;
            font-size: 1.2rem;
            font-weight: bold;
        }

        .btn-main {
            width: 100%;
            padding: 15px;
            border: none;
            border-radius: 8px;
            background-color: var(--primary);
            color: white;
            font-size: 1.2rem;
            font-weight: bold;
            cursor: pointer;
            margin-top: 20px;
            transition: 0.2s;
        }

        .btn-main:active { background-color: #c8324a; transform: scale(0.98); }
        .btn-secondary { background-color: #4a4a6a; }
        .btn-secondary:active { background-color: #3a3a5a; }

        .role-card {
            background-color: #0f172a;
            border: 2px dashed var(--primary);
            border-radius: 10px;
            padding: 40px 20px;
            text-align: center;
            margin: 20px 0;
            min-height: 200px;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .role-title { font-size: 2.5rem; color: #fff; margin-bottom: 10px; }
        .role-desc { color: var(--text-muted); font-size: 1rem; }
        .player-turn { font-size: 1.5rem; text-align: center; margin-bottom: 10px;}

        .god-list { list-style: none; margin-top: 15px; }
        .god-list li {
            padding: 10px 15px;
            background: #2a2a4a;
            margin-bottom: 8px;
            border-radius: 6px;
            display: flex;
            justify-content: space-between;
        }
        .god-list li .role { font-weight: bold; color: var(--primary); }

        .total-count { text-align: center; font-size: 1.1rem; color: var(--text-muted); margin-bottom: 20px; }
    </style>
</head>
<body>

    <h1>狼人殺 - 面殺助手</h1>

    <div id="setup-screen" class="container active">
        <div class="total-count">總人數: <span id="total-players-display">0</span> 人</div>
        
        <div id="roles-setup">
            </div>

        <button class="btn-main" onclick="startGame()">發布身分 / 開始洗牌</button>
    </div>

    <div id="pass-screen" class="container">
        <div class="player-turn">請將手機交給 <br><strong style="font-size: 2rem; color: var(--primary);">玩家 <span id="current-player-num">1</span></strong></div>
        
        <div class="role-card" id="role-card-hidden">
            <h2 style="color: var(--text-muted);">身分已隱藏</h2>
            <p style="margin-top:10px;">確認周圍無人偷看後，點擊下方按鈕查看。</p>
        </div>

        <div class="role-card" id="role-card-revealed" style="display: none;">
            <div class="role-title" id="reveal-role-name">狼人</div>
            <div class="role-desc" id="reveal-role-desc">每晚可以與同伴一起擊殺一名玩家。</div>
        </div>

        <button class="btn-main" id="btn-reveal" onclick="revealRole()">點擊查看身分</button>
        <button class="btn-main btn-secondary" id="btn-next" style="display: none;" onclick="nextPlayer()">我記住了，隱藏並換下一位</button>
    </div>

    <div id="god-screen" class="container">
        <h2 style="text-align: center; color: var(--primary); margin-bottom: 10px;">上帝（法官）視角</h2>
        <p style="text-align: center; font-size:0.9rem; color:var(--text-muted)">請法官保留此畫面以主持遊戲。</p>
        
        <ul class="god-list" id="god-player-list">
            </ul>

        <button class="btn-main" onclick="resetGame()" style="margin-top: 30px;">重新開始新局</button>
    </div>

    <script>
        // 角色資料庫
        const roleData = [
            { id: 'wolf', name: '狼人', desc: '每晚與狼同伴一起睜眼，選擇擊殺一名玩家。', defaultCount: 3 },
            { id: 'villager', name: '平民', desc: '沒有特殊能力，白天透過發言與邏輯找出狼人。', defaultCount: 3 },
            { id: 'seer', name: '預言家', desc: '每晚可以查驗一名玩家，知道他是好人還是狼人。', defaultCount: 1 },
            { id: 'witch', name: '女巫', desc: '擁有一瓶解藥與一瓶毒藥，不能同晚使用。', defaultCount: 1 },
            { id: 'hunter', name: '獵人', desc: '死後可開槍帶走一名玩家（被毒死除外）。', defaultCount: 1 },
            { id: 'guard', name: '守衛', desc: '每晚可守護一名玩家免於被狼殺（不能連續兩晚守同一人）。', defaultCount: 0 }
        ];

        let roleCounts = {};
        let deck = []; // 洗好的牌組
        let currentPlayerIndex = 0; // 目前拿到手機的玩家索引

        // 初始化設定介面
        function initSetup() {
            const setupDiv = document.getElementById('roles-setup');
            setupDiv.innerHTML = '';
            
            roleData.forEach(role => {
                roleCounts[role.id] = role.defaultCount;
                
                setupDiv.innerHTML += `
                    <div class="setup-row">
                        <label>${role.name}</label>
                        <div class="number-control">
                            <button class="btn-circle" onclick="changeCount('${role.id}', -1)">-</button>
                            <span class="number-display" id="count-${role.id}">${role.defaultCount}</span>
                            <button class="btn-circle" onclick="changeCount('${role.id}', 1)">+</button>
                        </div>
                    </div>
                `;
            });
            updateTotal();
        }

        // 增減角色數量
        function changeCount(roleId, change) {
            let newCount = roleCounts[roleId] + change;
            if (newCount < 0) newCount = 0;
            if (newCount > 15) newCount = 15; // 上限防呆
            
            roleCounts[roleId] = newCount;
            document.getElementById(`count-${roleId}`).innerText = newCount;
            updateTotal();
        }

        // 更新總人數
        function updateTotal() {
            let total = 0;
            for (let key in roleCounts) {
                total += roleCounts[key];
            }
            document.getElementById('total-players-display').innerText = total;
            return total;
        }

        // 顯示指定的畫面並隱藏其他
        function showScreen(screenId) {
            document.querySelectorAll('.container').forEach(el => el.classList.remove('active'));
            document.getElementById(screenId).classList.add('active');
        }

        // 開始遊戲，洗牌
        function startGame() {
            const totalPlayers = updateTotal();
            if (totalPlayers < 3) {
                alert('遊戲至少需要 3 名玩家！');
                return;
            }

            // 建立牌組
            deck = [];
            roleData.forEach(role => {
                const count = roleCounts[role.id];
                for (let i = 0; i < count; i++) {
                    deck.push({ name: role.name, desc: role.desc });
                }
            });

            // Fisher-Yates 洗牌演算法
            for (let i = deck.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [deck[i], deck[j]] = [deck[j], deck[i]];
            }

            currentPlayerIndex = 0;
            updatePassScreen();
            showScreen('pass-screen');
        }

        // 更新傳遞畫面的文字
        function updatePassScreen() {
            document.getElementById('current-player-num').innerText = currentPlayerIndex + 1;
            document.getElementById('role-card-hidden').style.display = 'flex';
            document.getElementById('role-card-revealed').style.display = 'none';
            document.getElementById('btn-reveal').style.display = 'block';
            document.getElementById('btn-next').style.display = 'none';
        }

        // 玩家點擊查看自己的角色
        function revealRole() {
            const role = deck[currentPlayerIndex];
            document.getElementById('reveal-role-name').innerText = role.name;
            document.getElementById('reveal-role-desc').innerText = role.desc;
            
            document.getElementById('role-card-hidden').style.display = 'none';
            document.getElementById('role-card-revealed').style.display = 'flex';
            document.getElementById('btn-reveal').style.display = 'none';
            document.getElementById('btn-next').style.display = 'block';
        }

        // 隱藏身分，換下一位玩家
        function nextPlayer() {
            currentPlayerIndex++;
            if (currentPlayerIndex >= deck.length) {
                // 所有人都看完牌了，進入法官視角
                buildGodScreen();
                showScreen('god-screen');
            } else {
                updatePassScreen();
            }
        }

        // 建立法官列表
        function buildGodScreen() {
            const list = document.getElementById('god-player-list');
            list.innerHTML = '';
            deck.forEach((role, index) => {
                list.innerHTML += `
                    <li>
                        <span>玩家 ${index + 1} 號</span>
                        <span class="role">${role.name}</span>
                    </li>
                `;
            });
        }

        // 重新開始
        function resetGame() {
            if(confirm('確定要結束當前遊戲並重新設定嗎？')) {
                showScreen('setup-screen');
            }
        }

        // 啟動初始化
        window.onload = initSetup;
    </script>
</body>
</html>
