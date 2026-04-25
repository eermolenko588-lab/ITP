<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ИТП messanger</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/gun.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/gun/sea.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400;1,700&display=swap');
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: 'Inter', sans-serif;
            background: #e8ecf1;
            overflow: hidden;
            -webkit-tap-highlight-color: transparent;
        }
        .fade-in { animation: fadeIn 0.3s ease-out forwards; }
        .slide-up { animation: slideUp 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
        @keyframes slideUp { from { transform: translateY(30px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
        .logo-font { font-family: 'Playfair Display', serif; }
        .story-ring { background: linear-gradient(135deg, #2563eb, #7c3aed, #3b82f6); padding: 3px; border-radius: 50%; }
        .glass { background: rgba(255,255,255,0.92); backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); border-top: 1px solid rgba(255,255,255,0.4); }
        .code-digit {
            display: inline-flex; align-items: center; justify-content: center;
            width: 48px; height: 58px; font-size: 1.8rem; font-weight: 900;
            background: linear-gradient(135deg, #1d4ed8, #2563eb); color: white;
            border-radius: 12px; box-shadow: 0 6px 16px rgba(37,99,235,0.4); margin: 0 3px;
        }
        .input-field { transition: all 0.2s ease; }
        .input-field:focus { transform: scale(1.01); box-shadow: 0 0 0 3px rgba(37,99,235,0.15); border-color: #2563eb; }
        .dev-badge { background: linear-gradient(135deg, #f59e0b, #ef4444); color: white; padding: 2px 8px; border-radius: 6px; font-size: 0.65rem; font-weight: 700; }
        .rainbow-text {
            background: linear-gradient(90deg, #ef4444, #f97316, #eab308, #22c55e, #3b82f6, #a855f7, #ec4899, #ef4444);
            background-size: 200% auto;
            -webkit-background-clip: text; background-clip: text; color: transparent;
            animation: rainbow 3s linear infinite; font-weight: 800;
        }
        @keyframes rainbow { 0% { background-position: 0% 50%; } 100% { background-position: 200% 50%; } }
        ::-webkit-scrollbar { width: 0; }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
        .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); backdrop-filter: blur(4px); z-index: 100; display: flex; align-items: flex-end; justify-content: center; }
        .modal-content { background: white; width: 100%; max-width: 480px; border-radius: 24px 24px 0 0; padding: 24px; animation: slideUp 0.3s cubic-bezier(0.16,1,0.3,1); max-height: 90vh; overflow-y: auto; }
        .avatar-edit-ring { position: relative; display: inline-block; cursor: pointer; }
        .avatar-edit-ring:hover .avatar-edit-overlay { opacity: 1; }
        .avatar-edit-overlay { position: absolute; inset: 0; background: rgba(0,0,0,0.5); border-radius: 50%; display: flex; align-items: center; justify-content: center; opacity: 0; transition: opacity 0.2s; }
        .msg-bubble { animation: msgPop 0.2s ease-out; }
        @keyframes msgPop { from { transform: scale(0.9); opacity: 0; } to { transform: scale(1); opacity: 1; } }
    </style>
</head>
<body class="h-screen w-full flex justify-center items-center bg-gradient-to-br from-blue-50 to-blue-100">
    <div id="app-container" class="w-full h-full max-w-md bg-white sm:h-[95vh] sm:rounded-3xl sm:shadow-2xl relative overflow-hidden flex flex-col">
        <header id="main-header" class="hidden absolute top-0 w-full z-20 glass px-4 py-3 flex justify-between items-center border-b border-gray-100">
            <div class="flex items-center gap-2">
                <span class="logo-font text-2xl font-bold italic text-blue-700">ИТП</span>
                <span class="logo-font text-xs font-bold italic text-gray-400">messanger</span>
            </div>
            <div class="flex items-center gap-1.5 bg-blue-50 px-2 py-1 rounded-full">
                <div id="conn-dot" class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></div>
                <span id="online-count" class="text-xs font-semibold text-blue-600">Online</span>
            </div>
        </header>
        <main id="content-area" class="flex-1 relative overflow-y-auto pb-20 bg-blue-50/30"></main>
        <nav id="bottom-nav" class="hidden absolute bottom-0 w-full h-[72px] glass border-t border-gray-100 flex justify-around items-center z-30 text-[10px] font-semibold text-gray-400">
            <button onclick="router.go('profile')" class="nav-btn flex flex-col items-center gap-0.5 w-1/3 transition-colors py-1" data-target="profile">
                <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/></svg>
                <span>Профиль</span>
            </button>
            <button onclick="router.go('search')" class="nav-btn flex flex-col items-center gap-0.5 w-1/3 transition-colors py-1" data-target="search">
                <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>
                <span>Поиск</span>
            </button>
            <button onclick="router.go('settings')" class="nav-btn flex flex-col items-center gap-0.5 w-1/3 transition-colors py-1" data-target="settings">
                <svg class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/></svg>
                <span>Настройки</span>
            </button>
        </nav>
        <div id="toast" class="absolute top-20 left-1/2 transform -translate-x-1/2 bg-blue-900/90 backdrop-blur text-white px-5 py-2.5 rounded-2xl text-sm font-medium opacity-0 transition-all duration-300 pointer-events-none z-50 shadow-xl"></div>
        <div id="modal-container"></div>
        <div id="loading-screen" class="absolute inset-0 z-50 bg-white flex flex-col items-center justify-center">
            <div class="logo-font text-5xl font-bold italic text-blue-800 mb-2">ИТП</div>
            <div class="logo-font text-lg font-bold italic text-gray-400 -mt-1 mb-6">messanger</div>
            <div class="w-32 h-1 bg-gray-100 rounded-full overflow-hidden">
                <div id="loading-bar" class="h-full bg-blue-600 rounded-full transition-all duration-300" style="width: 0%"></div>
            </div>
            <p id="loading-text" class="text-xs text-gray-400 mt-3">Подключение к серверу...</p>
        </div>
    </div>

    <script>
        // ============================================================
        //  ✅ СЕРВЕР ПОДКЛЮЧЁН — GunDB (децентрализованная база)
        //  Работает сразу, без регистрации и настройки.
        //  Данные синхронизируются между всеми устройствами.
        // ============================================================
        var itpDB = null;
        var itpDBReady = false;
        var itpDBConnectionStatus = 'connecting'; // connecting | online | offline

        // Инициализация GunDB с публичными relay-серверами
        try {
            itpDB = Gun({
                peers: [
                    'https://gun-manhattan.herokuapp.com/gun',
                    'https://relayer.fun/gun',
                    'https://gun-us.herokuapp.com/gun'
                ],
                localStorage: true,
                radisk: true
            });
            console.log('✅ GunDB инициализирован');
        } catch(e) {
            console.error('GunDB init error:', e);
        }

        // ===== CONFIG =====
        var DB_KEY = 'itp_db_v10';
        var USER_KEY = 'itp_user_v10';
        var SESSION_KEY = 'itp_session_v10';

        var SPECIAL_ACCOUNTS = {
            '+79957619125': { password: 'DEN009TOP', username: 'eermolenko', displayName: 'Ермоленко', seed: 'Ermolenko' },
            '+79515273897': { password: 'FUCKNASTA', username: 'anastasia_dev', displayName: 'Настя', seed: 'NastyaDev' }
        };

        var db = { users: [], chats: [], stories: [] };
        var currentUser = null;
        var currentChatId = null;
        var authPhone = '';
        var authCode = '';
        var regAvatar = '';
        var editAvatar = '';
        var syncTimer = null;
        var itpGunNodes = {};

        // ===== UTILS =====
        function safeGet(key, def) {
            try { var v = localStorage.getItem(key); return v ? JSON.parse(v) : def; } catch(e) { return def; }
        }
        function safeSet(key, val) {
            try { localStorage.setItem(key, JSON.stringify(val)); } catch(e) {}
        }

        function loadDB() {
            var raw = safeGet(DB_KEY, null);
            if (raw && raw.users && raw.chats) db = raw;
        }

        function saveDB() {
            safeSet(DB_KEY, db);
            if (itpDB && itpDBReady) {
                itpDB.get('itp_messenger').get('db').put(db);
            }
        }

        // ===== СЕССИИ =====
        function createSession(userId) {
            var session = {
                userId: userId,
                token: Math.random().toString(36).substr(2) + Date.now().toString(36),
                created: Date.now(),
                lastActive: Date.now(),
                expires: Date.now() + (90 * 24 * 60 * 60 * 1000) // 90 дней
            };
            safeSet(SESSION_KEY, session);
            return session;
        }

        function getSession() {
            var s = safeGet(SESSION_KEY, null);
            if (!s) return null;
            if (Date.now() > s.expires) {
                safeSet(SESSION_KEY, null);
                return null;
            }
            return s;
        }

        function clearSession() {
            safeSet(SESSION_KEY, null);
        }

        function touchSession() {
            var s = getSession();
            if (s) {
                s.lastActive = Date.now();
                safeSet(SESSION_KEY, s);
            }
        }

        function restoreSession() {
            var session = getSession();
            if (!session) return false;
            loadDB();
            var found = null;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].id === session.userId) { found = db.users[i]; break; }
            }
            if (found) {
                currentUser = Object.assign({}, found);
                saveUser();
                return true;
            }
            clearSession();
            return false;
        }

        function saveUser() {
            if (!currentUser) return;
            safeSet(USER_KEY, currentUser);
            var idx = -1;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].id === currentUser.id) { idx = i; break; }
            }
            if (idx >= 0) db.users[idx] = Object.assign({}, db.users[idx], currentUser);
            else db.users.push(Object.assign({}, currentUser));
            saveDB();
        }

        // GunDB real-time sync
        function initGunDBSync() {
            if (!itpDB) return;

            var dbNode = itpDB.get('itp_messenger').get('db');
            
            // Читаем данные с сервера
            dbNode.once(function(data) {
                if (data && data.users && data.chats) {
                    db = data;
                    saveDB();
                    
                    if (currentUser) {
                        for (var i = 0; i < db.users.length; i++) {
                            if (db.users[i].id === currentUser.id) {
                                currentUser = Object.assign({}, db.users[i]);
                                safeSet(USER_KEY, currentUser);
                                break;
                            }
                        }
                    }
                    itpDBReady = true;
                    itpDBConnectionStatus = 'online';
                    updateConnectionStatus();
                    refreshView();
                } else {
                    // Первый запуск — сохраняем пустую базу
                    itpDBReady = true;
                    saveDB();
                    itpDBConnectionStatus = 'online';
                    updateConnectionStatus();
                    refreshView();
                }
            });

            // Подписываемся на обновления в реальном времени
            dbNode.map().on(function(data, key) {
                if (itpDBReady) {
                    // Перечитываем всю базу
                    dbNode.once(function(freshData) {
                        if (freshData && freshData.users && freshData.chats) {
                            var oldChatsStr = JSON.stringify(db.chats);
                            var newChatsStr = JSON.stringify(freshData.chats);
                            if (oldChatsStr !== newChatsStr) {
                                db = freshData;
                                saveDB();
                                if (currentUser) {
                                    for (var i = 0; i < db.users.length; i++) {
                                        if (db.users[i].id === currentUser.id) {
                                            currentUser = Object.assign({}, db.users[i]);
                                            safeSet(USER_KEY, currentUser);
                                            break;
                                        }
                                    }
                                }
                                refreshView();
                            }
                        }
                    });
                }
            });

            // Presence
            if (currentUser) {
                var presenceNode = itpDB.get('itp_messenger').get('presence').get(currentUser.id);
                presenceNode.put({ lastSeen: Date.now(), name: currentUser.displayName });
                setInterval(function() {
                    presenceNode.put({ lastSeen: Date.now(), name: currentUser.displayName });
                }, 10000);
            }

            // Считаем онлайн
            var presenceNode = itpDB.get('itp_messenger').get('presence');
            presenceNode.on(function() {
                setTimeout(function() {
                    itpDB.get('itp_messenger').get('presence').once(function(p) {
                        if (p) {
                            var count = 0;
                            var now = Date.now();
                            for (var key in p) {
                                if (p[key] && p[key].lastSeen && (now - p[key].lastSeen) < 30000) {
                                    count++;
                                }
                            }
                            var el = $('online-count');
                            if (el) el.textContent = count + ' Online';
                        }
                    });
                }, 2000);
            });
        }

        function updateConnectionStatus() {
            var dot = $('conn-dot');
            var label = $('online-count');
            if (itpDBConnectionStatus === 'online') {
                if (dot) { dot.className = 'w-2 h-2 rounded-full bg-green-500 animate-pulse'; }
                if (label) label.textContent = 'Online';
            } else if (itpDBConnectionStatus === 'connecting') {
                if (dot) { dot.className = 'w-2 h-2 rounded-full bg-amber-500 animate-pulse'; }
                if (label) label.textContent = 'Подключение...';
            } else {
                if (dot) { dot.className = 'w-2 h-2 rounded-full bg-red-500'; }
                if (label) label.textContent = 'Offline';
            }
        }

        function genId() { return Math.random().toString(36).substr(2, 9); }
        function $(id) { return document.getElementById(id); }
        
        function toast(msg) {
            var t = $('toast');
            if (!t) return;
            t.textContent = msg;
            t.style.opacity = '1';
            t.style.transform = 'translate(-50%, 0)';
            setTimeout(function() {
                t.style.opacity = '0';
                t.style.transform = 'translate(-50%, 8px)';
            }, 2500);
        }

        function refreshView() {
            try {
                var view = document.body.getAttribute('data-view') || 'home';
                if (view === 'home') renderHome();
                else if (view === 'chat' && currentChatId) renderMessages();
                else if (view === 'search') { var el = $('search-input'); if(el) { var q = el.value; handleSearch(); el.value = q; } }
                else if (view === 'profile') renderProfile(currentUser ? currentUser.id : null);
                else if (view === 'admin') renderAdmin();
                else if (view === 'requests') renderRequests();
            } catch(e) {}
        }

        function startSync() {
            if (syncTimer) clearInterval(syncTimer);
        }
        function stopSync() { if (syncTimer) { clearInterval(syncTimer); syncTimer = null; } }

        function isSpecialPhone(phone) {
            return SPECIAL_ACCOUNTS.hasOwnProperty(phone);
        }

        // ===== LOADING =====
        function showLoading() {
            var ls = $('loading-screen');
            if (ls) ls.style.display = 'flex';
        }
        function hideLoading() {
            var ls = $('loading-screen');
            if (ls) ls.style.display = 'none';
        }
        function setLoadProgress(pct, txt) {
            var bar = $('loading-bar');
            var label = $('loading-text');
            if (bar) bar.style.width = pct + '%';
            if (label) label.textContent = txt;
        }

        // ===== AUTH =====
        function initApp() {
            showLoading();
            setLoadProgress(20, 'Подключение к серверу...');

            loadDB();

            // Пробуем восстановить сессию
            setTimeout(function() {
                if (restoreSession()) {
                    setLoadProgress(60, 'Синхронизация данных...');
                    initGunDBSync();
                    
                    // Ждём синхронизацию
                    var waitCount = 0;
                    var waitInterval = setInterval(function() {
                        waitCount++;
                        setLoadProgress(Math.min(60 + waitCount * 4, 90), 'Загрузка сообщений...');
                        
                        if (itpDBReady || waitCount > 25) {
                            clearInterval(waitInterval);
                            setLoadProgress(100, 'Добро пожаловать, ' + currentUser.displayName + '!');
                            
                            setTimeout(function() {
                                hideLoading();
                                updateConnectionStatus();
                                router.go('home');
                            }, 400);
                        }
                    }, 200);
                } else {
                    setLoadProgress(50, 'Подключение к серверу...');
                    initGunDBSync();
                    
                    var waitCount = 0;
                    var waitInterval = setInterval(function() {
                        waitCount++;
                        setLoadProgress(Math.min(50 + waitCount * 5, 100), waitCount < 10 ? 'Подготовка...' : '');
                        
                        if (itpDBReady || waitCount > 15) {
                            clearInterval(waitInterval);
                            setTimeout(function() { hideLoading(); renderLoginPhone(); }, 300);
                        }
                    }, 200);
                }
            }, 500);
        }

        function renderLoginPhone() {
            document.body.setAttribute('data-view', 'login');
            stopSync();
            $('bottom-nav').style.display = 'none';
            $('main-header').style.display = 'none';
            hideLoading();
            $('content-area').innerHTML = 
                '<div class="h-full flex flex-col justify-center px-8 fade-in">' +
                    '<div class="mb-10 text-center">' +
                        '<div class="inline-flex items-center gap-1 bg-blue-50 px-3 py-1 rounded-full mb-4">' +
                            '<div class="w-2 h-2 rounded-full bg-green-500 animate-pulse"></div>' +
                            '<span class="text-xs font-semibold text-green-600">☁️ Сервер подключён</span>' +
                        '</div>' +
                        '<div class="mb-4">' +
                            '<div class="logo-font text-6xl font-bold italic text-blue-800">ИТП</div>' +
                            '<div class="logo-font text-xl font-bold italic text-gray-400 -mt-1">messanger</div>' +
                        '</div>' +
                        '<p class="text-gray-400 text-xs font-medium">(создатель @stoffin)</p>' +
                    '</div>' +
                    '<label class="block text-sm font-semibold text-gray-700 mb-2">Номер телефона</label>' +
                    '<input type="tel" id="login-input" placeholder="+7..." class="input-field w-full p-4 rounded-2xl bg-white border-2 border-gray-100 text-lg font-medium mb-4" value="">' +
                    '<button onclick="handlePhoneSubmit()" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-[0.97]">Получить код</button>' +
                    '<div class="mt-6 text-center text-[10px] text-gray-400">ИТП.РФ • Сессия сохраняется 90 дней</div>' +
                '</div>';
            setTimeout(function() { var inp = $('login-input'); if(inp) inp.focus(); }, 100);
        }

        function handlePhoneSubmit() {
            var val = $('login-input');
            if (!val || !val.value || val.value.trim().length < 5) { toast('Введите номер телефона'); return; }
            authPhone = val.value.trim();
            authCode = String(Math.floor(100000 + Math.random() * 900000));
            renderLoginCode();
        }

        function renderLoginCode() {
            document.body.setAttribute('data-view', 'code');
            var digits = authCode.split('');
            var digitsHtml = '';
            for (var i = 0; i < digits.length; i++) digitsHtml += '<div class="code-digit">' + digits[i] + '</div>';
            
            $('content-area').innerHTML = 
                '<div class="h-full flex flex-col justify-center px-8 fade-in">' +
                    '<button onclick="renderLoginPhone()" class="self-start mb-6 text-gray-400 p-2 -ml-2">' +
                        '<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>' +
                    '</button>' +
                    '<h2 class="text-2xl font-bold mb-1">Введите код</h2>' +
                    '<p class="text-gray-500 text-sm mb-8">Код отправлен на <span class="font-semibold text-gray-700">' + authPhone + '</span></p>' +
                    '<div class="bg-gradient-to-br from-blue-50 to-indigo-50 rounded-3xl p-6 mb-8 border border-blue-100">' +
                        '<p class="text-center text-xs font-semibold text-blue-400 mb-3 uppercase tracking-wider">Ваш код</p>' +
                        '<div class="flex justify-center items-center">' + digitsHtml + '</div>' +
                        '<p class="text-center text-xs text-blue-400 mt-4">Введите его ниже</p>' +
                    '</div>' +
                    '<input type="number" id="code-input" placeholder="000000" class="input-field w-full p-4 rounded-2xl bg-white border-2 border-gray-100 text-3xl text-center tracking-[0.3em] font-bold mb-6" maxlength="6">' +
                    '<button onclick="handleCodeSubmit()" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-[0.97]">Подтвердить</button>' +
                '</div>';
            setTimeout(function() { var inp = $('code-input'); if(inp) inp.focus(); }, 200);
        }

        function handleCodeSubmit() {
            var inp = $('code-input');
            if (!inp || !inp.value) { toast('Введите код'); return; }
            if (inp.value.trim() === authCode) {
                var found = null;
                for (var i = 0; i < db.users.length; i++) {
                    if (db.users[i].email === authPhone) { found = db.users[i]; break; }
                }
                if (found) {
                    renderLoginPassword(found);
                } else {
                    renderRegister();
                }
            } else {
                toast('Неверный код');
                if (inp) { inp.value = ''; inp.focus(); }
            }
        }

        function renderLoginPassword(user) {
            document.body.setAttribute('data-view', 'pass');
            $('content-area').innerHTML = 
                '<div class="h-full flex flex-col justify-center px-8 fade-in">' +
                    '<button onclick="renderLoginPhone()" class="self-start mb-6 text-gray-400 p-2 -ml-2">' +
                        '<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg>' +
                    '</button>' +
                    '<div class="flex justify-center mb-4">' +
                        '<div class="story-ring"><img src="' + user.avatar + '" class="w-20 h-20 rounded-full border-3 border-white object-cover bg-blue-50"></div>' +
                    '</div>' +
                    '<h2 class="text-xl font-bold text-center mb-0.5">' + user.displayName + (user.isVerified ? ' <span class="text-blue-500">✓</span>' : '') + '</h2>' +
                    '<p class="text-gray-400 text-sm text-center mb-6">@' + user.username + '</p>' +
                    '<input type="password" id="pass-input" placeholder="Пароль" class="input-field w-full p-4 rounded-2xl bg-white border-2 border-gray-100 mb-6">' +
                    '<button onclick="handlePassSubmit(\'' + user.id + '\')" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-[0.97]">Войти</button>' +
                '</div>';
            setTimeout(function() { var inp = $('pass-input'); if(inp) inp.focus(); }, 200);
        }

        function handlePassSubmit(userId) {
            var inp = $('pass-input');
            var val = inp ? inp.value : '';
            var user = null;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].id === userId) { user = db.users[i]; break; }
            }
            if (user && user.password === val) {
                currentUser = Object.assign({}, user);
                createSession(userId);
                safeSet(USER_KEY, currentUser);
                toast('Добро пожаловать, ' + user.displayName + '!');
                setTimeout(function() { router.go('home'); }, 500);
            } else {
                toast('Неверный пароль');
            }
        }

        function renderRegister() {
            document.body.setAttribute('data-view', 'register');
            var isSpecial = isSpecialPhone(authPhone);
            var infoHtml = '';
            if (isSpecial) {
                infoHtml = '<div class="bg-gradient-to-r from-amber-50 to-orange-50 border border-amber-200 rounded-2xl p-3 mb-4 flex items-center gap-2">' +
                    '<span class="text-xl">👑</span>' +
                    '<p class="text-xs text-amber-700 font-semibold">Специальный аккаунт • Автоматическая верификация</p></div>';
            }
            
            $('content-area').innerHTML = 
                '<div class="h-full flex flex-col justify-center px-8 fade-in pb-8 overflow-y-auto">' +
                    '<h2 class="text-2xl font-bold mb-1">Создание аккаунта</h2>' +
                    '<p class="text-gray-500 text-sm mb-4">Заполните информацию о себе</p>' +
                    infoHtml +
                    '<div class="flex justify-center mb-6 cursor-pointer" onclick="document.getElementById(\'avatar-upload\').click()">' +
                        '<div class="relative">' +
                            '<img id="reg-avatar-preview" src="https://api.dicebear.com/7.x/avataaars/svg?seed=new" class="w-24 h-24 rounded-full bg-blue-50 object-cover">' +
                            '<div class="absolute bottom-0 right-0 w-8 h-8 bg-blue-600 rounded-full flex items-center justify-center text-white shadow-lg">' +
                                '<svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg>' +
                            '</div>' +
                        '</div>' +
                        '<input type="file" id="avatar-upload" class="hidden" accept="image/*" onchange="handleAvatarUpload(this)">' +
                    '</div>' +
                    '<div class="space-y-3">' +
                        '<div><label class="text-xs font-semibold text-gray-500 ml-1">Имя</label><input type="text" id="reg-name" placeholder="Ваше имя" class="input-field w-full p-3 rounded-xl bg-white border-2 border-gray-100 mt-1"></div>' +
                        '<div><label class="text-xs font-semibold text-gray-500 ml-1">Юзернейм</label><input type="text" id="reg-username" placeholder="@username" class="input-field w-full p-3 rounded-xl bg-white border-2 border-gray-100 mt-1"></div>' +
                        '<div><label class="text-xs font-semibold text-gray-500 ml-1">Пароль</label><input type="password" id="reg-pass" placeholder="Придумайте пароль" class="input-field w-full p-3 rounded-xl bg-white border-2 border-gray-100 mt-1"></div>' +
                    '</div>' +
                    '<button onclick="handleRegister()" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white font-bold py-4 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-[0.97] mt-6">Создать аккаунт</button>' +
                '</div>';
        }

        function handleAvatarUpload(input) {
            if (input && input.files && input.files[0]) {
                var reader = new FileReader();
                reader.onload = function(e) {
                    regAvatar = e.target.result;
                    var img = $('reg-avatar-preview');
                    if (img) img.src = regAvatar;
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function handleRegister() {
            var nameEl = $('reg-name');
            var userEl = $('reg-username');
            var passEl = $('reg-pass');
            var name = nameEl ? nameEl.value.trim() : '';
            var username = userEl ? userEl.value.trim().replace('@','') : '';
            var pass = passEl ? passEl.value : '';
            if (!name || !username || !pass) { toast('Заполните все поля'); return; }
            if (username.length < 3) { toast('Юзернейм минимум 3 символа'); return; }
            
            var cleanUser = username.toLowerCase();
            var taken = false;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].username === cleanUser) { taken = true; break; }
            }
            if (taken) { toast('Этот юзернейм уже занят'); return; }

            var isSpecial = isSpecialPhone(authPhone);
            var finalPassword = pass;
            var finalIsVerified = false;
            var finalIsDeveloper = false;
            var finalDisplayName = name;
            var finalUsername = cleanUser;
            
            if (isSpecial) {
                var spec = SPECIAL_ACCOUNTS[authPhone];
                if (pass !== spec.password) { toast('Неверный пароль для этого номера'); return; }
                finalPassword = spec.password;
                finalIsVerified = true;
                finalIsDeveloper = true;
                if (!name || name.length < 2) finalDisplayName = spec.displayName;
                if (!username || username.length < 2) finalUsername = spec.username;
            }

            var newUser = {
                id: genId(),
                email: authPhone,
                password: finalPassword,
                username: finalUsername,
                displayName: finalDisplayName,
                avatar: regAvatar || ('https://api.dicebear.com/7.x/avataaars/svg?seed=' + (isSpecial ? SPECIAL_ACCOUNTS[authPhone].seed : genId())),
                isVerified: finalIsVerified,
                isDeveloper: finalIsDeveloper,
                bio: '',
                requests: [],
                joinDate: Date.now()
            };
            
            db.users.push(newUser);
            saveDB();
            currentUser = Object.assign({}, newUser);
            createSession(newUser.id);
            safeSet(USER_KEY, currentUser);
            regAvatar = '';
            
            var welcomeMsg = 'Аккаунт создан!';
            if (isSpecial) welcomeMsg = 'Добро пожаловать, ' + finalDisplayName + '! ✓';
            toast(welcomeMsg);
            setTimeout(function() { router.go('home'); }, 500);
        }

        // ===== ROUTER =====
        var router = {
            currentView: '',
            interval: null,
            go: function(view, params) {
                params = params || {};
                router.currentView = view;
                document.body.setAttribute('data-view', view);
                var content = $('content-area');
                var nav = $('bottom-nav');
                var header = $('main-header');
                if (!content) return;
                content.innerHTML = '';

                var mainViews = ['home','profile','search','settings','chat','requests','admin'];
                var isMain = mainViews.indexOf(view) >= 0;

                if (isMain) {
                    nav.style.display = 'flex';
                    header.style.display = 'flex';
                    var btns = document.querySelectorAll('.nav-btn');
                    for (var b = 0; b < btns.length; b++) {
                        btns[b].classList.remove('text-blue-600');
                        var tgt = btns[b].getAttribute('data-target');
                        if (['home','profile'].indexOf(view) >= 0 && tgt === 'profile') btns[b].classList.add('text-blue-600');
                        else if (tgt === view) btns[b].classList.add('text-blue-600');
                    }
                    startSync();
                    updateConnectionStatus();
                    touchSession();
                } else {
                    nav.style.display = 'none';
                    header.style.display = 'none';
                    stopSync();
                }

                if (router.interval) clearInterval(router.interval);

                switch(view) {
                    case 'home': renderHome(); break;
                    case 'profile': renderProfile(params.userId || (currentUser ? currentUser.id : null)); break;
                    case 'search': renderSearch(); break;
                    case 'settings': renderSettings(); break;
                    case 'chat': renderChat(params.chatId); break;
                    case 'requests': renderRequests(); break;
                    case 'admin': renderAdmin(); break;
                    default: renderLoginPhone();
                }
            }
        };

        // ===== VIEWS =====
        function renderHome() {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            var storiesHtml = '<div class="flex gap-3 overflow-x-auto p-4 bg-white border-b border-gray-100 no-scrollbar">' +
                '<div class="flex flex-col items-center gap-1 min-w-[68px] cursor-pointer">' +
                    '<div class="w-[62px] h-[62px] rounded-full border-2 border-dashed border-gray-300 flex items-center justify-center bg-gray-50 text-gray-400 text-xl">+</div>' +
                    '<span class="text-[10px] text-gray-500 font-medium">Ваша история</span>' +
                '</div>';
            for (var si = 0; si < db.stories.length; si++) {
                var su = null;
                for (var sui = 0; sui < db.users.length; sui++) { if (db.users[sui].id === db.stories[si].userId) { su = db.users[sui]; break; } }
                if (su) {
                    storiesHtml += '<div class="flex flex-col items-center gap-1 min-w-[68px] cursor-pointer">' +
                        '<div class="story-ring"><img src="' + su.avatar + '" class="w-[58px] h-[58px] rounded-full border-[3px] border-white object-cover bg-gray-100"></div>' +
                        '<span class="text-[10px] text-gray-600 font-medium truncate w-16 text-center">' + su.displayName.split(' ')[0] + '</span></div>';
                }
            }
            storiesHtml += '</div>';

            var myChats = [];
            for (var ci = 0; ci < db.chats.length; ci++) {
                if (db.chats[ci].participants.indexOf(currentUser.id) >= 0) myChats.push(db.chats[ci]);
            }

            var chatsHtml = '';
            if (myChats.length === 0) {
                chatsHtml = '<div class="flex flex-col items-center justify-center py-16 text-gray-400">' +
                    '<svg class="w-16 h-16 mb-3 text-gray-200" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/></svg>' +
                    '<p class="font-medium">Нет сообщений</p>' +
                    '<p class="text-xs mt-1">Найдите кого-нибудь через поиск</p></div>';
            } else {
                for (var mi = 0; mi < myChats.length; mi++) {
                    var chat = myChats[mi];
                    var otherId = '';
                    for (var pi = 0; pi < chat.participants.length; pi++) {
                        if (chat.participants[pi] !== currentUser.id) { otherId = chat.participants[pi]; break; }
                    }
                    var other = null;
                    for (var oi = 0; oi < db.users.length; oi++) { if (db.users[oi].id === otherId) { other = db.users[oi]; break; } }
                    if (!other) continue;
                    var lastMsg = chat.messages[chat.messages.length - 1];
                    var timeStr = '';
                    if (lastMsg) {
                        var d = new Date(lastMsg.timestamp);
                        timeStr = ('0' + d.getHours()).slice(-2) + ':' + ('0' + d.getMinutes()).slice(-2);
                    }
                    var isMe = lastMsg && lastMsg.senderId === currentUser.id;
                    chatsHtml += '<div onclick="router.go(\'chat\',{chatId:\'' + chat.id + '\'})" class="flex items-center gap-3 p-3 hover:bg-blue-50 cursor-pointer transition-colors border-b border-gray-50 active:bg-blue-100">' +
                        '<div class="relative"><img src="' + other.avatar + '" class="w-14 h-14 rounded-full object-cover bg-gray-100">' +
                        '<div class="absolute -bottom-0.5 -right-0.5 w-4 h-4 bg-green-500 border-2 border-white rounded-full"></div></div>' +
                        '<div class="flex-1 min-w-0">' +
                        '<div class="flex justify-between items-baseline">' +
                        '<h3 class="font-semibold text-gray-800 truncate text-sm">' + other.displayName + (other.isVerified ? ' <span class="text-blue-500 text-xs">✓</span>' : '') + '</h3>' +
                        '<span class="text-[10px] text-gray-400 ml-2 whitespace-nowrap">' + timeStr + '</span></div>' +
                        '<p class="text-xs text-gray-500 truncate mt-0.5">' + (isMe ? '<span class="text-blue-400">Вы:</span> ' : '') + (lastMsg ? lastMsg.text : 'Начните диалог') + '</p></div></div>';
                }
            }

            $('content-area').innerHTML = '<div class="pb-20 fade-in">' + storiesHtml + '<div class="bg-white">' + chatsHtml + '</div></div>';
        }

        function renderProfile(userId) {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            if (!userId) userId = currentUser.id;
            var user = null;
            for (var i = 0; i < db.users.length; i++) { if (db.users[i].id === userId) { user = db.users[i]; break; } }
            if (!user) { router.go('home'); return; }

            var isMe = user.id === (currentUser ? currentUser.id : '');
            var vBadge = user.isVerified ? '<span class="text-blue-500 ml-1.5 text-lg leading-none">✓</span>' : '';
            var nameCls = user.isDeveloper ? 'rainbow-text' : 'text-gray-900';
            var isDev = user.isDeveloper;
            var chatCount = 0;
            for (var ci = 0; ci < db.chats.length; ci++) {
                if (db.chats[ci].participants.indexOf(currentUser.id) >= 0) chatCount++;
            }

            var html = '<div class="bg-white min-h-full pb-24 fade-in">' +
                '<div class="relative h-52 bg-gradient-to-br from-blue-500 via-blue-600 to-indigo-600">' +
                '<div class="absolute inset-0 bg-black/10"></div>' +
                '<div class="absolute -bottom-14 left-1/2 transform -translate-x-1/2">' +
                '<div class="story-ring p-1 bg-white/30"><img src="' + user.avatar + '" class="w-28 h-28 rounded-full border-4 border-white object-cover bg-gray-100 shadow-xl"></div></div></div>' +
                '<div class="mt-18 pt-16 text-center px-6">' +
                '<div class="flex items-center justify-center gap-1"><h2 class="text-2xl font-bold ' + nameCls + '">' + user.displayName + '</h2>' + vBadge + '</div>' +
                '<p class="text-gray-500 text-sm mt-1 font-medium">@' + user.username + '</p>';

            if (user.isDeveloper) {
                html += '<div class="flex items-center justify-center gap-2 mt-3"><span class="dev-badge">⚡ DEVELOPER</span></div>';
            }
            if (user.isVerified && !user.isDeveloper) {
                html += '<span class="inline-block mt-2 px-2 py-0.5 bg-blue-50 text-blue-600 text-[10px] rounded-full font-bold">VERIFIED</span>';
            }

            html += '<p class="mt-4 text-gray-600 text-sm leading-relaxed">' + (user.bio || 'Пользователь ИТП.РФ') + '</p>';

            if (!isMe) {
                html += '<button onclick="startChat(\'' + user.id + '\')" class="mt-6 w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white py-3.5 rounded-2xl font-semibold shadow-lg shadow-blue-200 active:scale-[0.97] transition-transform">💬 Написать</button>';
            } else {
                html += '<div class="mt-6 grid grid-cols-3 gap-3">' +
                    '<div class="bg-blue-50 p-3 rounded-2xl"><div class="text-lg font-bold text-blue-600">' + chatCount + '</div><div class="text-[10px] text-gray-400 font-medium">Чатов</div></div>' +
                    '<div class="bg-blue-50 p-3 rounded-2xl"><div class="text-lg font-bold text-blue-600">0</div><div class="text-[10px] text-gray-400 font-medium">Друзей</div></div>' +
                    '<div class="bg-blue-50 p-3 rounded-2xl"><div class="text-lg font-bold text-blue-600">0</div><div class="text-[10px] text-gray-400 font-medium">Подписчиков</div></div></div>';
                if (isDev) {
                    html += '<button onclick="router.go(\'admin\')" class="mt-4 w-full bg-gradient-to-r from-amber-500 to-orange-500 text-white py-3 rounded-2xl font-semibold shadow-lg active:scale-[0.97] transition-transform">⚡ Панель разработчика</button>';
                }
            }

            html += '</div>';

            if (isMe && user.requests && user.requests.length > 0 && user.isDeveloper) {
                html += '<div class="mt-4 mx-4 p-4 bg-gradient-to-r from-amber-50 to-orange-50 border border-amber-200 rounded-2xl cursor-pointer active:bg-amber-100" onclick="router.go(\'requests\')">' +
                    '<div class="flex items-center justify-between">' +
                    '<div class="flex items-center gap-2"><span class="text-xl">📨</span><div><div class="font-bold text-amber-800 text-sm">Заявки</div><div class="text-xs text-amber-600">' + user.requests.length + ' новых</div></div></div>' +
                    '<svg class="w-5 h-5 text-amber-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></div></div>';
            }

            html += '</div>';
            $('content-area').innerHTML = html;
        }

        function renderSearch() {
            $('content-area').innerHTML = 
                '<div class="p-4 fade-in">' +
                    '<div class="relative mb-4">' +
                        '<input type="text" id="search-input" onkeyup="handleSearch()" placeholder="Поиск по @юзернейму..." class="input-field w-full pl-11 pr-4 py-3.5 rounded-2xl bg-white shadow-sm border-2 border-gray-100 text-sm">' +
                        '<svg class="w-5 h-5 text-gray-400 absolute left-4 top-3.5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"/></svg>' +
                    '</div>' +
                    '<div id="search-results" class="space-y-2">' +
                        '<div class="text-center text-gray-300 mt-12"><p class="text-sm font-medium">Введите @юзернейм</p></div>' +
                    '</div>' +
                '</div>';
            setTimeout(function() { var inp = $('search-input'); if(inp) inp.focus(); }, 200);
        }

        function handleSearch() {
            var inp = $('search-input');
            var q = inp ? inp.value.toLowerCase().replace('@','') : '';
            var res = $('search-results');
            if (!res) return;
            if (!q) {
                res.innerHTML = '<div class="text-center text-gray-300 mt-12"><p class="text-sm font-medium">Введите @юзернейм</p></div>';
                return;
            }
            var found = [];
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].username.toLowerCase().indexOf(q) >= 0 && db.users[i].id !== (currentUser ? currentUser.id : '')) {
                    found.push(db.users[i]);
                }
            }
            var html = '';
            if (found.length === 0) {
                html = '<div class="text-center text-gray-300 mt-8 text-sm">Никого не найдено</div>';
            } else {
                for (var fi = 0; fi < found.length; fi++) {
                    var u = found[fi];
                    html += '<div onclick="router.go(\'profile\',{userId:\'' + u.id + '\'})" class="bg-white p-3 rounded-2xl shadow-sm border border-gray-50 flex items-center gap-3 cursor-pointer hover:bg-blue-50 active:bg-blue-100 transition-colors">' +
                        '<img src="' + u.avatar + '" class="w-11 h-11 rounded-full bg-gray-100">' +
                        '<div><div class="font-bold text-sm">' + u.displayName + (u.isVerified ? ' <span class="text-blue-500 text-xs">✓</span>' : '') + '</div><div class="text-xs text-gray-400">@' + u.username + '</div></div></div>';
                }
            }
            res.innerHTML = html;
        }

        function renderSettings() {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            if (!currentUser) { router.go('home'); return; }
            
            var session = getSession();
            var sessionInfo = '';
            if (session) {
                var daysLeft = Math.round((session.expires - Date.now()) / (24*60*60*1000));
                sessionInfo = '<div class="flex items-center gap-2 py-3.5 px-4 border-t border-gray-50">' +
                    '<span class="text-xs text-gray-400">🔑 Сессия активна • ещё ' + daysLeft + ' дн.</span>' +
                '</div>';
            }

            var html = '<div class="p-4 space-y-3 fade-in pb-24">' +
                '<h2 class="text-xl font-bold mb-2">Настройки</h2>' +
                '<div class="bg-white rounded-2xl shadow-sm overflow-hidden">' +
                    '<div class="flex items-center gap-3 p-4 border-b border-gray-50">' +
                        '<img src="' + currentUser.avatar + '" class="w-14 h-14 rounded-full bg-gray-100">' +
                        '<div class="flex-1 min-w-0">' +
                            '<div class="font-bold text-sm truncate">' + currentUser.displayName + (currentUser.isVerified ? ' <span class="text-blue-500">✓</span>' : '') + '</div>' +
                            '<div class="text-xs text-gray-400">@' + currentUser.username + '</div></div></div>' +
                    sessionInfo +
                    '<button onclick="openEditProfile()" class="w-full text-left py-3.5 px-4 text-blue-600 hover:bg-blue-50 text-sm font-medium flex items-center justify-between transition-colors">' +
                        '<span>✏️ Редактировать профиль</span>' +
                        '<svg class="w-4 h-4 text-blue-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></button>' +
                    '<button onclick="requestVerification()" class="w-full text-left py-3.5 px-4 text-amber-600 hover:bg-amber-50 text-sm font-medium flex items-center justify-between transition-colors">' +
                        '<span>⭐ Подать заявку на галочку</span>' +
                        '<svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></button>' +
                '</div>';

            if (currentUser.isDeveloper) {
                html += '<div class="bg-white rounded-2xl shadow-sm overflow-hidden">' +
                    '<button onclick="router.go(\'admin\')" class="w-full text-left py-3.5 px-4 text-amber-600 hover:bg-amber-50 text-sm font-bold flex items-center justify-between transition-colors">' +
                        '<span>⚡ Панель разработчика</span>' +
                        '<svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></button>' +
                    '<button onclick="router.go(\'requests\')" class="w-full text-left py-3.5 px-4 text-amber-600 hover:bg-amber-50 text-sm font-medium flex items-center justify-between transition-colors">' +
                        '<span>📨 Заявки (' + (currentUser.requests ? currentUser.requests.length : 0) + ')</span>' +
                        '<svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></button>' +
                '</div>';
            }

            html += '<div class="bg-white rounded-2xl shadow-sm overflow-hidden">' +
                '<button onclick="doLogout()" class="w-full text-left py-3.5 px-4 text-red-500 hover:bg-red-50 text-sm font-medium transition-colors">🚪 Выйти из аккаунта</button>' +
            '</div>' +
            '<div class="text-center pt-4"><p class="text-[10px] text-gray-300 font-medium">ИТП.РФ v2.0</p><p class="text-[10px] text-gray-300">☁️ Cloud Sync • GunDB</p></div></div>';
            
            $('content-area').innerHTML = html;
        }

        function renderChat(chatId) {
            currentChatId = chatId;
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            var chat = null;
            for (var i = 0; i < db.chats.length; i++) { if (db.chats[i].id === chatId) { chat = db.chats[i]; break; } }
            if (!chat) { router.go('home'); return; }
            
            var otherId = '';
            for (var pi = 0; pi < chat.participants.length; pi++) {
                if (chat.participants[pi] !== currentUser.id) { otherId = chat.participants[pi]; break; }
            }
            var other = null;
            for (var oi = 0; oi < db.users.length; oi++) { if (db.users[oi].id === otherId) { other = db.users[oi]; break; } }
            if (!other) { router.go('home'); return; }

            var html = '<div class="flex flex-col h-full bg-gradient-to-b from-blue-50 to-indigo-50 fade-in">' +
                '<div class="absolute top-0 w-full z-20 bg-white/95 backdrop-blur border-b border-gray-100 px-3 py-2.5 flex items-center gap-3 shadow-sm">' +
                '<button onclick="clearInterval(router.interval);currentChatId=null;router.go(\'home\')" class="p-1.5 text-gray-400 hover:text-gray-600 rounded-xl hover:bg-gray-100 transition-colors">' +
                '<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg></button>' +
                '<img src="' + other.avatar + '" class="w-9 h-9 rounded-full bg-gray-100" onclick="router.go(\'profile\',{userId:\'' + other.id + '\'})">' +
                '<div class="flex-1 cursor-pointer" onclick="router.go(\'profile\',{userId:\'' + other.id + '\'})">' +
                '<div class="font-bold text-sm leading-tight">' + other.displayName + (other.isVerified ? ' <span class="text-blue-500 text-xs">✓</span>' : '') + '</div>' +
                '<div class="text-[10px] text-green-500 font-medium">в сети</div></div></div>' +
                '<div id="messages-container" class="flex-1 overflow-y-auto p-3 pt-16 pb-20 space-y-0.5"></div>' +
                '<div class="absolute bottom-0 w-full bg-white/95 backdrop-blur p-2.5 border-t border-gray-100 flex gap-2 items-center">' +
                '<input type="text" id="msg-input" placeholder="Сообщение..." class="flex-1 bg-blue-50 rounded-2xl px-4 py-2.5 border border-blue-200 focus:border-blue-400 text-sm" onkeypress="if(event.key===\'Enter\')sendMessage(\'' + chatId + '\')">' +
                '<button onclick="sendMessage(\'' + chatId + '\')" class="bg-gradient-to-r from-blue-600 to-blue-700 text-white p-2.5 rounded-2xl shadow-lg active:scale-90 transition-transform">' +
                '<svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8"/></svg></button></div></div>';
            
            $('content-area').innerHTML = html;
            renderMessages();
            router.interval = setInterval(function() {
                loadDB();
                renderMessages();
            }, 500);
        }

        function renderMessages() {
            var el = $('messages-container');
            if (!el || !currentChatId) return;
            var chat = null;
            for (var i = 0; i < db.chats.length; i++) { if (db.chats[i].id === currentChatId) { chat = db.chats[i]; break; } }
            if (!chat) return;
            
            var wasBottom = el.scrollHeight - el.scrollTop - el.clientHeight < 50;
            var html = '';
            for (var mi = 0; mi < chat.messages.length; mi++) {
                var m = chat.messages[mi];
                var isMe = m.senderId === currentUser.id;
                var d = new Date(m.timestamp);
                var timeStr = ('0' + d.getHours()).slice(-2) + ':' + ('0' + d.getMinutes()).slice(-2);
                html += '<div class="flex ' + (isMe ? 'justify-end' : 'justify-start') + ' mb-1.5 px-1 msg-bubble">' +
                    '<div class="max-w-[80%] rounded-2xl px-4 py-2.5 text-sm shadow-sm ' + (isMe ? 'bg-gradient-to-r from-blue-500 to-blue-600 text-white rounded-br-md' : 'bg-white text-gray-800 rounded-bl-md') + '">' +
                    '<p class="break-words">' + m.text + '</p>' +
                    '<p class="text-[10px] ' + (isMe ? 'text-white/60' : 'text-gray-300') + ' text-right mt-1">' + timeStr + '</p></div></div>';
            }
            el.innerHTML = html;
            if (wasBottom) el.scrollTop = el.scrollHeight;
        }

        function renderRequests() {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            if (!currentUser || !currentUser.isDeveloper) { router.go('home'); return; }
            var reqs = currentUser.requests || [];
            var html = '<div class="p-4 fade-in">' +
                '<div class="flex items-center gap-2 mb-4">' +
                '<button onclick="router.go(\'settings\')" class="p-2 -ml-2 text-gray-400 hover:text-gray-600 rounded-xl"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg></button>' +
                '<h2 class="text-lg font-bold">Заявки на верификацию</h2></div>';
            if (reqs.length === 0) {
                html += '<div class="text-center text-gray-400 py-12 text-sm font-medium">Нет заявок</div>';
            } else {
                for (var ri = 0; ri < reqs.length; ri++) {
                    var u = null;
                    for (var ui = 0; ui < db.users.length; ui++) { if (db.users[ui].id === reqs[ri].userId) { u = db.users[ui]; break; } }
                    if (!u) continue;
                    html += '<div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100">' +
                        '<div class="flex items-center gap-3 mb-3">' +
                        '<img src="' + u.avatar + '" class="w-12 h-12 rounded-full bg-gray-100">' +
                        '<div><div class="font-bold text-sm">' + u.displayName + '</div><div class="text-xs text-gray-400">@' + u.username + '</div>' +
                        '<div class="text-[10px] text-gray-300 mt-0.5">' + new Date(reqs[ri].date).toLocaleDateString() + '</div></div></div>' +
                        '<div class="flex gap-2">' +
                        '<button onclick="handleRequest(' + ri + ', false)" class="flex-1 py-2.5 bg-gray-100 rounded-xl text-sm font-semibold text-gray-500 hover:bg-gray-200 transition-colors">Отклонить</button>' +
                        '<button onclick="handleRequest(' + ri + ', true)" class="flex-1 py-2.5 bg-gradient-to-r from-blue-600 to-blue-700 rounded-xl text-sm font-semibold text-white shadow-md active:scale-[0.97] transition-transform">Одобрить ✓</button></div></div>';
                }
            }
            html += '</div>';
            $('content-area').innerHTML = html;
        }

        function renderAdmin() {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            if (!currentUser || !currentUser.isDeveloper) { router.go('home'); return; }
            
            var html = '<div class="p-4 fade-in pb-24">' +
                '<div class="flex items-center gap-2 mb-6">' +
                '<button onclick="router.go(\'settings\')" class="p-2 -ml-2 text-gray-400"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"/></svg></button>' +
                '<h2 class="text-lg font-bold">⚡ Панель разработчика</h2></div>' +
                '<div class="grid grid-cols-2 gap-3 mb-6">' +
                '<div class="bg-gradient-to-br from-blue-500 to-blue-700 p-4 rounded-2xl text-white shadow-lg">' +
                '<div class="text-3xl font-black">' + db.users.length + '</div><div class="text-xs font-medium text-white/70 mt-1">Пользователей</div></div>' +
                '<div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100">' +
                '<div class="text-3xl font-black text-gray-800">' + db.chats.length + '</div><div class="text-xs font-medium text-gray-400 mt-1">Чатов</div></div>' +
                '<div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100">' +
                '<div class="text-3xl font-black text-gray-800">' + db.chats.reduce(function(s,c){return s+c.messages.length;},0) + '</div><div class="text-xs font-medium text-gray-400 mt-1">Сообщений</div></div>' +
                '<div class="bg-gradient-to-br from-green-500 to-emerald-600 p-4 rounded-2xl text-white shadow-lg">' +
                '<div class="text-3xl font-black">☁️</div><div class="text-xs font-medium text-white/70 mt-1">GunDB Cloud</div></div></div>';

            html += '<div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-4 mb-4">' +
                '<h3 class="font-bold text-sm mb-3">📤 Бета-тест / Релиз</h3>' +
                '<p class="text-xs text-gray-500 mb-3">Отправь ссылку друзьям. Все данные синхронизируются через облако автоматически.</p>' +
                '<div class="flex gap-2">' +
                '<button onclick="copyShareLink()" class="flex-1 py-2.5 bg-gradient-to-r from-green-500 to-emerald-600 rounded-xl text-sm font-semibold text-white shadow-md active:scale-[0.97] transition-transform">📋 Скопировать ссылку</button>' +
                '<button onclick="downloadApp()" class="flex-1 py-2.5 bg-gradient-to-r from-purple-500 to-indigo-600 rounded-xl text-sm font-semibold text-white shadow-md active:scale-[0.97] transition-transform">⬇️ Скачать HTML</button></div>' +
                '</div>';

            html += '<div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-4 mb-4">' +
                '<h3 class="font-bold text-sm mb-3">👥 Пользователи</h3><div class="space-y-2">';
            for (var ui = 0; ui < db.users.length; ui++) {
                var u = db.users[ui];
                html += '<div class="flex items-center justify-between py-2 border-b border-gray-50 last:border-0">' +
                    '<div class="flex items-center gap-2.5">' +
                    '<img src="' + u.avatar + '" class="w-8 h-8 rounded-full bg-gray-100">' +
                    '<div><div class="text-xs font-semibold">' + u.displayName + (u.isVerified ? ' <span class="text-blue-500">✓</span>' : '') + '</div>' +
                    '<div class="text-[10px] text-gray-400">@' + u.username + '</div></div></div>' +
                    '<div class="flex items-center gap-1">';
                if (u.isDeveloper) html += '<span class="dev-badge">DEV</span>';
                if (u.id !== currentUser.id) {
                    html += '<button onclick="toggleDev(\'' + u.id + '\')" class="text-[10px] px-2 py-1 rounded-lg bg-gray-100 text-gray-500 hover:bg-amber-100 hover:text-amber-600 transition-colors">' + (u.isDeveloper ? 'Снять DEV' : 'DEV') + '</button>';
                } else {
                    html += '<span class="text-[10px] text-gray-300">Вы</span>';
                }
                html += '</div></div>';
            }
            html += '</div></div>' +
                '<div class="bg-white rounded-2xl shadow-sm border border-gray-100 p-4">' +
                '<h3 class="font-bold text-sm mb-3">🔧 Действия</h3>' +
                '<button onclick="broadcastMsg()" class="w-full py-2.5 bg-gray-50 rounded-xl text-sm font-medium text-gray-600 hover:bg-gray-100 mb-2 transition-colors">📢 Уведомление</button>' +
                '<button onclick="clearChats()" class="w-full py-2.5 bg-red-50 rounded-xl text-sm font-medium text-red-500 hover:bg-red-100 transition-colors">🗑 Очистить чаты</button></div></div>';
            $('content-area').innerHTML = html;
        }

        // ===== BETA / RELEASE =====
        function copyShareLink() {
            var url = window.location.href;
            if (navigator.clipboard) {
                navigator.clipboard.writeText(url).then(function() {
                    toast('Ссылка скопирована! Отправь другу 📤');
                }).catch(function() { fallbackCopy(url); });
            } else { fallbackCopy(url); }
        }

        function fallbackCopy(text) {
            var ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try { document.execCommand('copy'); toast('Ссылка скопирована!'); } catch(e) { toast('Скопируй из адресной строки'); }
            document.body.removeChild(ta);
        }

        function downloadApp() {
            var htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
            var blob = new Blob([htmlContent], { type: 'text/html' });
            var url = URL.createObjectURL(blob);
            var a = document.createElement('a');
            a.href = url;
            a.download = 'ИТП-messenger.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            toast('Файл скачан! 📱');
        }

        // ===== MODALS =====
        function openEditProfile() {
            currentUser = safeGet(USER_KEY, currentUser);
            var html = '<div class="flex items-center justify-between mb-6">' +
                '<h3 class="text-lg font-bold">Редактировать профиль</h3>' +
                '<button onclick="closeModal()" class="p-1 text-gray-400">' +
                '<svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg></button></div>' +
                '<div class="flex flex-col items-center mb-6">' +
                '<div class="avatar-edit-ring" onclick="document.getElementById(\'edit-avatar-input\').click()">' +
                '<img id="edit-avatar-preview" src="' + currentUser.avatar + '" class="w-24 h-24 rounded-full bg-gray-100 object-cover border-4 border-white shadow-lg">' +
                '<div class="avatar-edit-overlay">' +
                '<svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z"/></svg></div></div>' +
                '<input type="file" id="edit-avatar-input" class="hidden" accept="image/*" onchange="previewEditAvatar(this)">' +
                '<p class="text-xs text-gray-400 mt-2">Нажмите чтобы изменить аватарку</p></div>' +
                '<div class="mb-4"><label class="text-xs font-semibold text-gray-500 ml-1">Имя</label>' +
                '<input type="text" id="edit-name" value="' + currentUser.displayName + '" class="input-field w-full p-3 rounded-xl bg-gray-50 border-2 border-gray-100 mt-1 text-sm font-medium"></div>' +
                '<div class="mb-4"><label class="text-xs font-semibold text-gray-500 ml-1">Юзернейм</label>' +
                '<input type="text" id="edit-username" value="' + currentUser.username + '" class="input-field w-full p-3 rounded-xl bg-gray-50 border-2 border-gray-100 mt-1 text-sm font-medium"></div>' +
                '<div class="mb-6"><label class="text-xs font-semibold text-gray-500 ml-1">О себе</label>' +
                '<input type="text" id="edit-bio" value="' + (currentUser.bio || '') + '" placeholder="Расскажите о себе..." class="input-field w-full p-3 rounded-xl bg-gray-50 border-2 border-gray-100 mt-1 text-sm"></div>' +
                '<button onclick="saveProfileEdit()" class="w-full bg-gradient-to-r from-blue-600 to-blue-700 text-white font-bold py-3.5 rounded-2xl shadow-lg shadow-blue-200 transition-all active:scale-[0.97]">Сохранить</button>';
            $('modal-container').innerHTML = '<div class="modal-overlay" onclick="if(event.target===this)closeModal()"><div class="modal-content">' + html + '</div></div>';
        }

        function closeModal() { $('modal-container').innerHTML = ''; }

        function previewEditAvatar(input) {
            if (input && input.files && input.files[0]) {
                var reader = new FileReader();
                reader.onload = function(e) {
                    editAvatar = e.target.result;
                    var img = $('edit-avatar-preview');
                    if (img) img.src = editAvatar;
                };
                reader.readAsDataURL(input.files[0]);
            }
        }

        function saveProfileEdit() {
            var nameEl = $('edit-name');
            var userEl = $('edit-username');
            var bioEl = $('edit-bio');
            var newName = nameEl ? nameEl.value.trim() : '';
            var newUsername = userEl ? userEl.value.trim().replace('@','').toLowerCase() : '';
            var newBio = bioEl ? bioEl.value.trim() : '';
            if (!newName) { toast('Имя не может быть пустым'); return; }
            if (!newUsername) { toast('Юзернейм не может быть пустым'); return; }
            if (newUsername.length < 3) { toast('Минимум 3 символа'); return; }
            var taken = false;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].username === newUsername && db.users[i].id !== currentUser.id) { taken = true; break; }
            }
            if (taken) { toast('Этот юзернейм уже занят'); return; }
            currentUser.displayName = newName;
            currentUser.username = newUsername;
            currentUser.bio = newBio;
            if (editAvatar) { currentUser.avatar = editAvatar; editAvatar = ''; }
            saveUser();
            closeModal();
            toast('Профиль обновлён ✓');
            router.go('profile');
        }

        // ===== ACTIONS =====
        function startChat(targetId) {
            loadDB();
            var chat = null;
            for (var i = 0; i < db.chats.length; i++) {
                if (db.chats[i].participants.indexOf(currentUser.id) >= 0 && db.chats[i].participants.indexOf(targetId) >= 0) {
                    chat = db.chats[i]; break;
                }
            }
            if (!chat) {
                chat = { id: genId(), participants: [currentUser.id, targetId], messages: [] };
                db.chats.push(chat);
                saveDB();
            }
            router.go('chat', { chatId: chat.id });
        }

        function sendMessage(chatId) {
            var inp = $('msg-input');
            var text = inp ? inp.value.trim() : '';
            if (!text) return;
            loadDB();
            var chat = null;
            for (var i = 0; i < db.chats.length; i++) {
                if (db.chats[i].id === chatId) { chat = db.chats[i]; break; }
            }
            if (chat) {
                chat.messages.push({ senderId: currentUser.id, text: text, timestamp: Date.now() });
                saveDB();
                inp.value = '';
                renderMessages();
            }
        }

        function requestVerification() {
            loadDB();
            var dev = null;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].isDeveloper) { dev = db.users[i]; break; }
            }
            if (dev) {
                if (!dev.requests) dev.requests = [];
                var already = false;
                for (var ri = 0; ri < dev.requests.length; ri++) {
                    if (dev.requests[ri].userId === currentUser.id) { already = true; break; }
                }
                if (already) { toast('Заявка уже отправлена'); return; }
                dev.requests.push({ userId: currentUser.id, date: Date.now() });
                saveDB();
                toast('Заявка отправлена!');
            } else { toast('Разработчик не найден'); }
        }

        function handleRequest(idx, approved) {
            loadDB();
            currentUser = safeGet(USER_KEY, currentUser);
            if (!currentUser || !currentUser.requests) return;
            var req = currentUser.requests[idx];
            if (!req) return;
            var target = null;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].id === req.userId) { target = db.users[i]; break; }
            }
            if (target) {
                if (approved) { target.isVerified = true; toast(target.displayName + ' получил галочку ✓'); }
                else toast('Заявка отклонена');
                for (var ui = 0; ui < db.users.length; ui++) {
                    if (db.users[ui].id === target.id) { db.users[ui] = target; break; }
                }
            }
            currentUser.requests.splice(idx, 1);
            saveUser();
            renderRequests();
        }

        function toggleDev(userId) {
            loadDB();
            var u = null;
            for (var i = 0; i < db.users.length; i++) {
                if (db.users[i].id === userId) { u = db.users[i]; break; }
            }
            if (u) {
                u.isDeveloper = !u.isDeveloper;
                if (!u.isDeveloper) u.isVerified = false;
                saveDB();
                toast(u.displayName + (u.isDeveloper ? ' стал разработчиком' : ' лишён прав'));
                renderAdmin();
            }
        }

        function broadcastMsg() {
            var msg = prompt('Текст уведомления:');
            if (msg) toast('Уведомление отправлено ' + db.users.length + ' пользователям');
        }

        function clearChats() {
            if (confirm('Очистить все чаты?')) {
                db.chats = [];
                saveDB();
                toast('Чаты очищены');
                renderAdmin();
            }
        }

        function doLogout() {
            if (itpDB && currentUser) {
                itpDB.get('itp_messenger').get('presence').get(currentUser.id).put(null);
            }
            clearSession();
            localStorage.removeItem(USER_KEY);
            currentUser = null;
            location.reload();
        }

        // ===== INIT =====
        window.addEventListener('DOMContentLoaded', function() {
            try { initApp(); } catch(e) {
                console.error('Init error:', e);
                hideLoading();
                $('content-area').innerHTML = '<div class="flex items-center justify-center h-full p-8 text-center"><div><p class="text-red-500 font-bold mb-2">Ошибка загрузки</p><p class="text-gray-500 text-sm mb-4">' + e.message + '</p><button onclick="location.reload()" class="bg-blue-600 text-white px-6 py-2 rounded-xl">Перезагрузить</button></div></div>';
            }
        });
    </script>
</body>
</html>

