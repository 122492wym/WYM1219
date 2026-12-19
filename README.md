couple-mood/
├── package.json{
  "name": "couple-mood-box",
  "version": "1.1.0",
  "description": "情侣情绪传递小站-密码版",
  "main": "server.js",
  "dependencies": {
    "express": "^4.19.2",
    "cors": "^2.8.5",
    "better-sqlite3": "^11.0.0"
  }
}

├── server.jsconst express = require('express');
const cors = require('cors');
const Database = require('better-sqlite3');
const path = require('path');
const fs = require('fs');

// 初始化服务
const app = express();
const PORT = process.env.PORT || 3000;
// 从环境变量读取访问密码，默认值仅用于本地测试
const ACCESS_PASSWORD = process.env.PASSWORD || 'couple123456';

// 中间件
app.use(cors());
app.use(express.json());
app.use(express.static(path.join(__dirname, 'public')));

// 密码校验中间件
function verifyPassword(req, res, next) {
  const reqPassword = req.headers['x-password'];
  if (!reqPassword || reqPassword !== ACCESS_PASSWORD) {
    return res.json({ code: 401, msg: '访问密码错误' });
  }
  next();
}

// 确保数据目录存在
const dataDir = path.join(__dirname, 'data');
if (!fs.existsSync(dataDir)) {
  fs.mkdirSync(dataDir, { recursive: true });
}

// 初始化数据库
const db = new Database(path.join(dataDir, 'mood.db'));
db.exec(`
  CREATE TABLE IF NOT EXISTS moods (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nickname TEXT NOT NULL,
    mood TEXT NOT NULL,
    content TEXT,
    create_time DATETIME DEFAULT CURRENT_TIMESTAMP
  )
`);

// 接口1：提交心情（需密码）
app.post('/api/mood', verifyPassword, (req, res) => {
  const { nickname, mood, content } = req.body;
  
  if (!nickname || !mood) {
    return res.json({ code: 400, msg: '昵称和心情不能为空' });
  }

  const stmt = db.prepare('INSERT INTO moods (nickname, mood, content) VALUES (?, ?, ?)');
  const result = stmt.run(nickname, mood, content || '');
  
  res.json({
    code: 200,
    msg: '发送成功',
    data: { id: result.lastInsertRowid }
  });
});

// 接口2：获取全部心情记录（需密码）
app.get('/api/moods', verifyPassword, (req, res) => {
  const list = db.prepare('SELECT * FROM moods ORDER BY create_time DESC LIMIT 100').all();
  res.json({
    code: 200,
    data: list
  });
});

// 启动服务
app.listen(PORT, () => {
  console.log('💑 情侣情绪小站已启动');
  console.log(`📱 本地访问地址：http://localhost:${PORT}`);
  console.log(`🔐 当前访问密码：${ACCESS_PASSWORD}`);
});

└── public/<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>我们的情绪小盒</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
      background: #fff5f8;
      color: #333;
      padding: 20px;
      min-height: 100vh;
    }
    .container {
      max-width: 600px;
      margin: 0 auto;
    }
    .title {
      font-size: 22px;
      text-align: center;
      color: #d6487e;
      margin-bottom: 20px;
      font-weight: 600;
    }
    .nickname-box {
      margin-bottom: 20px;
    }
    .nickname-input {
      width: 100%;
      padding: 12px 16px;
      border: 1px solid #ffd6e2;
      border-radius: 12px;
      font-size: 15px;
      background: #fff;
      outline: none;
    }
    .mood-group {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      margin-bottom: 20px;
    }
    .mood-item {
      padding: 10px 18px;
      background: #fff;
      border: 1px solid #ffc8d8;
      border-radius: 999px;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s;
    }
    .mood-item.active {
      background: #ff8fab;
      color: #fff;
      border-color: #ff8fab;
    }
    .content-input {
      width: 100%;
      height: 100px;
      padding: 12px 16px;
      border: 1px solid #ffd6e2;
      border-radius: 12px;
      font-size: 15px;
      background: #fff;
      outline: none;
      resize: none;
      margin-bottom: 16px;
      font-family: inherit;
    }
    .send-btn {
      width: 100%;
      padding: 14px;
      background: #ff6b9e;
      color: #fff;
      border: none;
      border-radius: 12px;
      font-size: 16px;
      font-weight: 500;
      cursor: pointer;
      margin-bottom: 30px;
    }
    .send-btn:disabled {
      background: #ffb6c1;
      cursor: not-allowed;
    }
    .divider {
      height: 1px;
      background: #ffd6e2;
      margin-bottom: 20px;
    }
    .sub-title {
      font-size: 18px;
      color: #b8426b;
      margin-bottom: 16px;
      font-weight: 500;
    }
    .record-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .record-item {
      background: #fff;
      padding: 16px;
      border-radius: 12px;
      box-shadow: 0 2px 8px rgba(255, 107, 158, 0.06);
    }
    .record-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 8px;
    }
    .record-nick {
      font-weight: 500;
      color: #d6487e;
      font-size: 15px;
    }
    .record-time {
      font-size: 12px;
      color: #999;
    }
    .record-mood {
      font-size: 14px;
      color: #333;
      margin-bottom: 6px;
    }
    .record-content {
      font-size: 14px;
      color: #666;
      line-height: 1.5;
    }
    .empty-tip {
      text-align: center;
      color: #aaa;
      padding: 40px 0;
      font-size: 14px;
    }

    /* 密码弹窗样式 */
    .password-mask {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: rgba(255, 245, 248, 0.95);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 999;
      padding: 20px;
    }
    .password-box {
      background: #fff;
      padding: 30px 24px;
      border-radius: 16px;
      width: 100%;
      max-width: 360px;
      box-shadow: 0 4px 20px rgba(255, 107, 158, 0.15);
    }
    .password-title {
      font-size: 20px;
      color: #d6487e;
      text-align: center;
      margin-bottom: 20px;
      font-weight: 600;
    }
    .password-input {
      width: 100%;
      padding: 12px 16px;
      border: 1px solid #ffd6e2;
      border-radius: 12px;
      font-size: 15px;
      outline: none;
      margin-bottom: 16px;
    }
    .password-btn {
      width: 100%;
      padding: 12px;
      background: #ff6b9e;
      color: #fff;
      border: none;
      border-radius: 12px;
      font-size: 15px;
      cursor: pointer;
    }
    .hidden {
      display: none !important;
    }
  </style>
</head>
<body>
  <!-- 密码弹窗 -->
  <div class="password-mask" id="passwordMask">
    <div class="password-box">
      <div class="password-title">🔐 请输入访问密码</div>
      <input class="password-input" id="passwordInput" type="password" placeholder="输入我们的专属密码">
      <button class="password-btn" id="passwordBtn">进入小盒</button>
    </div>
  </div>

  <!-- 主内容 -->
  <div class="container hidden" id="mainContent">
    <div class="title">💌 给TA传递此刻心情</div>

    <div class="nickname-box">
      <input class="nickname-input" id="nickname" placeholder="输入你的昵称（比如：宝宝）">
    </div>

    <div class="mood-group" id="moodGroup">
      <div class="mood-item" data-mood="😊开心">😊开心</div>
      <div class="mood-item" data-mood="🥺委屈">🥺委屈</div>
      <div class="mood-item" data-mood="😔疲惫">😔疲惫</div>
      <div class="mood-item" data-mood="🥰想你">🥰想你</div>
      <div class="mood-item" data-mood="😤有点生气">😤有点生气</div>
      <div class="mood-item" data-mood="☁️平平淡淡">☁️平平淡淡</div>
    </div>

    <textarea class="content-input" id="content" placeholder="写下想告诉TA的悄悄话（可选）"></textarea>

    <button class="send-btn" id="sendBtn" disabled>发送心情</button>

    <div class="divider"></div>
    <div class="sub-title">📖 心情记录</div>

    <div class="record-list" id="recordList">
      <div class="empty-tip">加载中...</div>
    </div>
  </div>

  <script>
    const passwordMask = document.getElementById('passwordMask');
    const passwordInput = document.getElementById('passwordInput');
    const passwordBtn = document.getElementById('passwordBtn');
    const mainContent = document.getElementById('mainContent');
    
    const moodGroup = document.getElementById('moodGroup');
    const nicknameInput = document.getElementById('nickname');
    const contentInput = document.getElementById('content');
    const sendBtn = document.getElementById('sendBtn');
    const recordList = document.getElementById('recordList');
    
    let selectedMood = '';
    let currentPassword = '';

    // ========== 密码验证逻辑 ==========
    // 读取本地保存的密码
    const savedPassword = localStorage.getItem('couple_password');
    if (savedPassword) {
      currentPassword = savedPassword;
      verifyPassword(savedPassword);
    }

    // 点击验证密码
    passwordBtn.addEventListener('click', () => {
      const pwd = passwordInput.value.trim();
      if (!pwd) {
        alert('请输入密码');
        return;
      }
      verifyPassword(pwd);
    });

    // 回车验证
    passwordInput.addEventListener('keydown', e => {
      if (e.key === 'Enter') passwordBtn.click();
    });

    // 验证密码
    async function verifyPassword(pwd) {
      try {
        const res = await fetch('/api/moods', {
          headers: { 'X-Password': pwd }
        });
        const result = await res.json();
        
        if (result.code === 200) {
          currentPassword = pwd;
          localStorage.setItem('couple_password', pwd);
          passwordMask.classList.add('hidden');
          mainContent.classList.remove('hidden');
          initApp();
        } else {
          alert('密码错误，请重试');
          passwordInput.value = '';
        }
      } catch (err) {
        alert('验证失败，请检查网络');
        console.error(err);
      }
    }

    // ========== 主功能逻辑 ==========
    function initApp() {
      // 读取本地保存的昵称
      const savedNick = localStorage.getItem('couple_nickname');
      if (savedNick) nicknameInput.value = savedNick;

      // 选择心情
      moodGroup.addEventListener('click', e => {
        if (e.target.classList.contains('mood-item')) {
          document.querySelectorAll('.mood-item').forEach(item => item.classList.remove('active'));
          e.target.classList.add('active');
          selectedMood = e.target.dataset.mood;
          checkSendable();
        }
      });

      // 检查是否可以发送
      function checkSendable() {
        sendBtn.disabled = !(selectedMood && nicknameInput.value.trim());
      }

      nicknameInput.addEventListener('input', checkSendable);

      // 发送心情
      sendBtn.addEventListener('click', async () => {
        const nickname = nicknameInput.value.trim();
        const content = contentInput.value.trim();
        
        if (!nickname || !selectedMood) return;

        // 保存昵称到本地
        localStorage.setItem('couple_nickname', nickname);

        try {
          const res = await fetch('/api/mood', {
            method: 'POST',
            headers: {
              'Content-Type': 'application/json',
              'X-Password': currentPassword
            },
            body: JSON.stringify({ nickname, mood: selectedMood, content })
          });
          const result = await res.json();
          
          if (result.code === 200) {
            // 重置输入
            selectedMood = '';
            contentInput.value = '';
            document.querySelectorAll('.mood-item').forEach(item => item.classList.remove('active'));
            sendBtn.disabled = true;
            
            // 刷新列表
            await loadMoods();
            alert('发送成功 ✨');
          } else {
            alert(result.msg);
          }
        } catch (err) {
          alert('发送失败，请检查网络');
          console.error(err);
        }
      });

      // 初始化 + 定时刷新
      loadMoods();
      setInterval(loadMoods, 5000); // 每5秒自动刷新
    }

    // 加载心情记录
    async function loadMoods() {
      try {
        const res = await fetch('/api/moods', {
          headers: { 'X-Password': currentPassword }
        });
        const result = await res.json();
        
        if (result.code === 200) {
          renderList(result.data);
        }
      } catch (err) {
        recordList.innerHTML = '<div class="empty-tip">加载失败，请刷新页面</div>';
      }
    }

    // 渲染列表
    function renderList(list) {
      if (!list || list.length === 0) {
        recordList.innerHTML = '<div class="empty-tip">还没有心情记录，发送第一条吧～</div>';
        return;
      }

      recordList.innerHTML = list.map(item => {
        const time = new Date(item.create_time);
        const timeStr = `${time.getMonth()+1}月${time.getDate()}日 ${String(time.getHours()).padStart(2,'0')}:${String(time.getMinutes()).padStart(2,'0')}`;
        
        return `
          <div class="record-item">
            <div class="record-header">
              <span class="record-nick">${item.nickname}</span>
              <span class="record-time">${timeStr}</span>
            </div>
            <div class="record-mood">${item.mood}</div>
            ${item.content ? `<div class="record-content">${item.content}</div>` : ''}
          </div>
        `;
      }).join('');
    }
  </script>
</body>
</html>

    └── index.html
