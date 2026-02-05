<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>سيرفر حسن العالمي</title>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <style>
        :root { --bg: #313338; --side: #1e1f22; --accent: #5865f2; --text: #dbdee1; }
        body { margin: 0; background: var(--bg); color: var(--text); font-family: sans-serif; display: flex; height: 100vh; overflow: hidden; }
        .sidebar { width: 72px; background: var(--side); display: flex; flex-direction: column; align-items: center; padding: 12px 0; gap: 10px; }
        .s-btn { width: 48px; height: 48px; background: var(--bg); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; color: white; font-weight: bold; transition: 0.2s; }
        .s-btn:hover { border-radius: 30%; background: var(--accent); }
        .chat { flex: 1; display: flex; flex-direction: column; }
        header { height: 48px; padding: 0 16px; display: flex; align-items: center; border-bottom: 1px solid #222; font-weight: bold; background: var(--bg); }
        #messages { flex: 1; padding: 20px; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; }
        .msg { background: rgba(255,255,255,0.05); padding: 12px; border-radius: 8px; border-right: 4px solid var(--accent); animation: fadeIn 0.3s ease; }
        .u { font-weight: bold; color: #fff; display: block; margin-bottom: 4px; }
        .input-box { padding: 20px; }
        input { width: 100%; background: #383a40; border: none; padding: 15px; border-radius: 8px; color: white; outline: none; box-sizing: border-box; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; } }
    </style>
</head>
<body>
    <div class="sidebar"><div class="s-btn">H</div></div>
    <div class="chat">
        <header># السيرفر-العام-لحسن</header>
        <div id="messages"></div>
        <div class="input-box"><input type="text" id="in" placeholder="اكتب رسالة هنا..."></div>
    </div>
    <script>
        const gun = Gun(['https://gun-manhattan.herokuapp.com/gun']);
        const chat = gun.get('hassan_github_server_2026');
        const box = document.getElementById('messages');
        const input = document.getElementById('in');
        let name = localStorage.getItem('user') || prompt("ما اسمك؟") || "مستخدم";
        localStorage.setItem('user', name);
        input.onkeypress = (e) => {
            if (e.key === 'Enter' && input.value) {
                chat.set({ u: name, t: input.value });
                input.value = '';
            }
        };
        chat.map().once((d) => {
            if (d && d.t) {
                const div = document.createElement('div');
                div.className = 'msg';
                div.innerHTML = `<span class="u">${d.u}</span>${d.t}`;
                box.appendChild(div);
                box.scrollTop = box.scrollHeight;
            }
        });
    </script>
</body>
</html><!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>سيرفر حسن العالمي</title>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <style>
        :root { --bg: #313338; --side: #1e1f22; --accent: #5865f2; --text: #dbdee1; }
        body { margin: 0; background: var(--bg); color: var(--text); font-family: sans-serif; display: flex; height: 100vh; overflow: hidden; }
        .sidebar { width: 72px; background: var(--side); display: flex; flex-direction: column; align-items: center; padding: 12px 0; gap: 10px; }
        .s-btn { width: 48px; height: 48px; background: var(--bg); border-radius: 50%; display: flex; align-items: center; justify-content: center; cursor: pointer; color: white; font-weight: bold; transition: 0.2s; }
        .s-btn:hover { border-radius: 30%; background: var(--accent); }
        .chat { flex: 1; display: flex; flex-direction: column; }
        header { height: 48px; padding: 0 16px; display: flex; align-items: center; border-bottom: 1px solid #222; font-weight: bold; background: var(--bg); }
        #messages { flex: 1; padding: 20px; overflow-y: auto; display: flex; flex-direction: column; gap: 10px; }
        .msg { background: rgba(255,255,255,0.05); padding: 12px; border-radius: 8px; border-right: 4px solid var(--accent); animation: fadeIn 0.3s ease; }
        .u { font-weight: bold; color: #fff; display: block; margin-bottom: 4px; }
        .input-box { padding: 20px; }
        input { width: 100%; background: #383a40; border: none; padding: 15px; border-radius: 8px; color: white; outline: none; box-sizing: border-box; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; } }
    </style>
</head>
<body>
    <div class="sidebar"><div class="s-btn">H</div></div>
    <div class="chat">
        <header># السيرفر-العام-لحسن</header>
        <div id="messages"></div>
        <div class="input-box"><input type="text" id="in" placeholder="اكتب رسالة هنا..."></div>
    </div>
    <script>
        const gun = Gun(['https://gun-manhattan.herokuapp.com/gun']);
        const chat = gun.get('hassan_github_server_2026');
        const box = document.getElementById('messages');
        const input = document.getElementById('in');
        let name = localStorage.getItem('user') || prompt("ما اسمك؟") || "مستخدم";
        localStorage.setItem('user', name);
        input.onkeypress = (e) => {
            if (e.key === 'Enter' && input.value) {
                chat.set({ u: name, t: input.value });
                input.value = '';
            }
        };
        chat.map().once((d) => {
            if (d && d.t) {
                const div = document.createElement('div');
                div.className = 'msg';
                div.innerHTML = `<span class="u">${d.u}</span>${d.t}`;
                box.appendChild(div);
                box.scrollTop = box.scrollHeight;
            }
        });
    </script>
</body>
</html>
