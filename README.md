# Solanaminer27-bot-
بوت تعدين سحابي على التلغرام 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>منصة المهام والمكافآت</title>
    <style>
        :root {
            --primary: #2563eb;
            --bg: #0f172a;
            --card: #1e293b;
            --text: #f8fafc;
            --muted: #94a3b8;
            --success: #10b981;
        }
        * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
        body {
            margin: 0;
            background-color: var(--bg);
            color: var(--text);
            padding-bottom: 80px;
        }
        /* الشريط العلوي */
        .header {
            background: var(--card);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #334155;
            position: sticky;
            top: 0;
            z-index: 10;
        }
        .balance-badge {
            background: rgba(16, 185, 129, 0.15);
            color: var(--success);
            padding: 6px 14px;
            border-radius: 20px;
            font-weight: bold;
            border: 1px solid var(--success);
        }
        /* حاوية الصفحات */
        .container { padding: 20px; max-width: 500px; margin: auto; }
        .page { display: none; animation: fadeIn 0.3s ease; }
        .page.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; transform: translateY(5px); } to { opacity: 1; transform: translateY(0); } }

        /* البطاقات */
        .card {
            background: var(--card);
            border-radius: 12px;
            padding: 16px;
            margin-bottom: 12px;
            border: 1px solid #334155;
        }
        .task-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .task-info h4 { margin: 0 0 5px 0; font-size: 16px; }
        .task-info span { color: var(--success); font-size: 13px; font-weight: bold; }
        
        /* الأزرار والمدخلات */
        button {
            background: var(--primary);
            color: white;
            border: none;
            padding: 8px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        button:hover { opacity: 0.9; }
        button:disabled { background: #475569; cursor: not-allowed; }
        input {
            width: 100%;
            padding: 12px;
            margin: 10px 0;
            border-radius: 8px;
            border: 1px solid #475569;
            background: #0f172a;
            color: white;
        }

        /* شريط التنقل السفلي */
        .bottom-nav {
            position: fixed;
            bottom: 0;
            width: 100%;
            background: var(--card);
            display: flex;
            justify-content: space-around;
            padding: 10px 0;
            border-top: 1px solid #334155;
        }
        .nav-item {
            color: var(--muted);
            text-align: center;
            font-size: 12px;
            cursor: pointer;
            flex: 1;
        }
        .nav-item.active { color: var(--primary); font-weight: bold; }
        .nav-icon { font-size: 20px; display: block; margin-bottom: 3px; }
    </style>
</head>
<body>

    <!-- الهيدر -->
    <div class="header">
        <strong>🚀 تطبيق المكافآت</strong>
        <div class="balance-badge">الرصيد: <span id="userBalance">0</span> نقطة</div>
    </div>

    <div class="container">
        
        <!-- 1. خانة المهام اليومية -->
        <div id="tasks" class="page active">
            <h3>📋 المهام اليومية</h3>
            
            <div class="card task-item">
                <div class="task-info">
                    <h4>📺 مشاهدة إعلان (15 ثانية)</h4>
                    <span>+50 نقطة</span>
                </div>
                <button onclick="completeTask(this, 50, '#')">مشاهدة</button>
            </div>

            <div class="card task-item">
                <div class="task-info">
                    <h4>▶️ الاشتراك في قناة يوتيوب</h4>
                    <span>+100 نقطة</span>
                </div>
                <button onclick="completeTask(this, 100, 'https://youtube.com')">انضمام</button>
            </div>

            <div class="card task-item">
                <div class="task-info">
                    <h4>✈️ الانضمام لقناة تيليجرام</h4>
                    <span>+80 نقطة</span>
                </div>
                <button onclick="completeTask(this, 80, 'https://t.me')">انضمام</button>
            </div>

            <div class="card task-item">
                <div class="task-info">
                    <h4>🤖 تشغيل والانضمام للبوت</h4>
                    <span>+120 نقطة</span>
                </div>
                <button onclick="completeTask(this, 120, 'https://t.me')">تشغيل</button>
            </div>
        </div>

        <!-- 2. خانة المحفظة -->
        <div id="wallet" class="page">
            <h3>💰 المحفظة والسحب</h3>
            <div class="card" style="text-align: center;">
                <p style="color: var(--muted); margin: 0;">رصيدك القابل للسحب</p>
                <h1 style="color: var(--success); margin: 10px 0;"><span id="walletBalance">0</span> نقطة</h1>
                <p style="font-size: 13px; color: var(--muted);">الحد الأدنى للسحب: 500 نقطة</p>
                <button style="width: 100%; margin-top: 10px;" onclick="withdraw()">طلب سحب الأرباح</button>
            </div>
            <div class="card">
                <h4>سجل المعاملات</h4>
                <p id="history" style="color: var(--muted); font-size: 14px;">لا توجد عمليات سحب سابقة.</p>
            </div>
        </div>

        <!-- 3. خانة ربط المحفظة -->
        <div id="connect" class="page">
            <h3>🔗 ربط المحفظة الرقمية</h3>
            <div class="card">
                <p style="font-size: 14px; color: var(--muted);">أدخل عنوان محفظتك (TON / USDT BEP20) لاستلام الأرباح:</p>
                <input type="text" id="walletAddress" placeholder="مثال: UQD... أو 0x...">
                <button style="width: 100%;" onclick="saveWallet()">حفظ وربط المحفظة</button>
                <p id="walletStatus" style="color: var(--success); font-size: 13px; margin-top: 10px;"></p>
            </div>
        </div>

        <!-- 4. خانة الملف الشخصي -->
        <div id="profile" class="page">
            <h3>👤 الملف الشخصي</h3>
            <div class="card">
                <p><strong>الاسم:</strong> مستخدم تجريبي</p>
                <p><strong>المعرف (ID):</strong> #849201</p>
                <p><strong>المهام المنجزة:</strong> <span id="tasksCount">0</span></p>
                <p><strong>المحفظة المرتبطة:</strong> <span id="profileWallet" style="color: var(--muted);">غير مرتبطة</span></p>
            </div>
        </div>

    </div>

    <!-- شريط التنقل السفلي -->
    <div class="bottom-nav">
        <div class="nav-item active" onclick="switchPage('tasks', this)">
            <span class="nav-icon">📋</span>المهام
        </div>
        <div class="nav-item" onclick="switchPage('wallet', this)">
            <span class="nav-icon">💰</span>المحفظة
        </div>
        <div class="nav-item" onclick="switchPage('connect', this)">
            <span class="nav-icon">🔗</span>ربط المحفظة
        </div>
        <div class="nav-item" onclick="switchPage('profile', this)">
            <span class="nav-icon">👤</span>حسابي
        </div>
    </div>

    <script>
        let balance = 0;
        let completedTasks = 0;
        let savedAddress = "";

        // التنقل بين الخانات
        function switchPage(pageId, element) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            document.getElementById(pageId).classList.add('active');
            element.classList.add('active');
        }

        // تنفيذ المهام وإضافة النقاط
        function completeTask(btn, reward, url) {
            if (url !== '#') window.open(url, '_blank');
            btn.disabled = true;
            btn.innerText = "جاري التحقق...";
            
            setTimeout(() => {
                balance += reward;
                completedTasks++;
                updateUI();
                btn.innerText = "مكتملة ✓";
                btn.style.background = "#10b981";
            }, 3000); // محاكاة 3 ثوانٍ للتحقق من المهمة
        }

        // ربط وحفظ المحفظة
        function saveWallet() {
            const addr = document.getElementById('walletAddress').value.trim();
            if (addr.length < 10) {
                alert("يرجى إدخال عنوان محفظة صحيح!");
                return;
            }
            savedAddress = addr;
            document.getElementById('walletStatus').innerText = "✅ تم ربط المحفظة بنجاح!";
            document.getElementById('profileWallet').innerText = addr.substring(0, 8) + "..." + addr.slice(-4);
        }

        // طلب السحب
        function withdraw() {
            if (!savedAddress) {
                alert("يرجى ربط محفظتك أولاً من خانة 'ربط المحفظة'!");
                return;
            }
            if (balance < 500) {
                alert("عذراً، الحد الأدنى للسحب هو 500 نقطة.");
                return;
            }
            document.getElementById('history').innerText = `تم طلب سحب ${balance} نقطة إلى المحفظة (${savedAddress.substring(0,6)}...) - قيد المراجعة.`;
            balance = 0;
            updateUI();
            alert("تم إرسال طلب السحب بنجاح!");
        }

        // تحديث الأرقام في الواجهة
        function updateUI() {
            document.getElementById('userBalance').innerText = balance;
            document.getElementById('walletBalance').innerText = balance;
            document.getElementById('tasksCount').innerText = completedTasks;
        }
    </script>
</body>
</html>
