<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>峴港會安之旅</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts: M PLUS Rounded 1c (日系圓潤可愛字體) -->
    <link href="https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@400;500;700;800&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"M PLUS Rounded 1c"', 'sans-serif']
                    },
                    colors: {
                        paper: '#FFF9F0', // 手帳紙張底色
                        primary: '#FF9B9B', // 柔和珊瑚紅
                        secondary: '#A2C5AC', // 莫蘭迪綠
                        accent: '#F3D250', // 溫暖黃
                        ink: '#5A5A5A', // 深灰字體
                        border: '#E8DCC4'
                    },
                    boxShadow: {
                        'kawaii': '4px 4px 0px 0px rgba(162, 197, 172, 0.4)',
                        'kawaii-primary': '4px 4px 0px 0px rgba(255, 155, 155, 0.4)'
                    }
                }
            }
        }
    </script>
    <style>
        body { background-color: #f0f0f0; }
        #app-container {
            max-width: 480px;
            margin: 0 auto;
            background-color: #FFF9F0;
            min-height: 100vh;
            position: relative;
            box-shadow: 0 0 20px rgba(0,0,0,0.1);
            padding-bottom: 80px; /* For bottom nav */
            overflow-x: hidden;
        }
        /* 隱藏捲軸但可滾動 */
        ::-webkit-scrollbar { width: 0px; background: transparent; }
        
        .tab-content { display: none; animation: fadeIn 0.3s ease; }
        .tab-content.active { display: block; }
        
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .nav-btn { transition: all 0.2s; }
        .nav-btn.active { color: #FF9B9B; transform: translateY(-3px); }
        .nav-btn.active i { transform: scale(1.2); }

        .dashed-line {
            border-left: 2px dashed #A2C5AC;
            position: absolute;
            left: 23px;
            top: 40px;
            bottom: 0;
            z-index: 0;
        }
    </style>
</head>
<body class="text-ink antialiased">

<div id="app-container">
    
    <!-- 頂部 Header -->
    <header class="bg-white px-6 py-5 rounded-b-[2rem] shadow-kawaii-primary relative z-10 mb-6">
        <h1 class="text-2xl font-extrabold text-primary mb-1"><i class="fas fa-plane-departure mr-2"></i>峴港會安之旅</h1>
        <p class="text-sm text-gray-500 font-medium">10/25 - 10/30 ｜ 峴港 & 會安</p>
        <div class="mt-3 flex gap-2">
            <span class="bg-secondary text-white text-xs px-3 py-1 rounded-full font-bold shadow-sm">6天5夜</span>
            <span class="bg-accent text-white text-xs px-3 py-1 rounded-full font-bold shadow-sm">包車+放鬆</span>
        </div>
    </header>

    <!-- ==================== PLAN 分頁 ==================== -->
    <div id="tab-plan" class="tab-content active px-5">
        <div class="flex justify-between items-center mb-4">
            <h2 class="text-xl font-bold border-b-4 border-secondary inline-block pb-1">行程總覽</h2>
            <select id="day-selector" class="bg-white border-2 border-border rounded-xl px-3 py-1 text-sm font-bold shadow-sm outline-none" onchange="renderPlan()">
                <option value="1">Day 1 (10/25)</option>
                <option value="2">Day 2 (10/26)</option>
                <option value="3">Day 3 (10/27)</option>
                <option value="4">Day 4 (10/28)</option>
                <option value="5">Day 5 (10/29)</option>
                <option value="6">Day 6 (10/30)</option>
            </select>
        </div>
        <div id="timeline-container" class="relative">
            <!-- JS 動態生成時間軸 -->
        </div>
    </div>

    <!-- ==================== GUIDE 分頁 ==================== -->
    <div id="tab-guide" class="tab-content px-5">
        <h2 class="text-xl font-bold border-b-4 border-primary inline-block pb-1 mb-5">深度導覽與歷史</h2>
        
        <!-- 會安與美山 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-2"><i class="fas fa-lantern mr-2"></i>會安古鎮 & 美山聖地</h3>
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/c/c5/Hoi_An_Lanterns.jpg/640px-Hoi_An_Lanterns.jpg" class="w-full h-40 object-cover rounded-xl mb-3" alt="會安古鎮燈籠">
            <ul class="text-sm space-y-3 mb-3 text-gray-600 leading-relaxed">
                <li><b class="text-secondary">🏮 會安古鎮 (Hoi An)：</b>在 15 到 19 世紀期間，這裡是東南亞最重要的貿易港口之一。當時吸引了大量中國、日本及歐洲商船停泊，因此建築完美融合了中式木造商鋪、日式橋梁（如日本橋）與法式殖民建築，1999 年被列為世界文化遺產。每到夜晚，家家戶戶點亮手工燈籠，是會安最魔幻的時刻。</li>
                <li><b class="text-secondary">🏛️ 美山聖地 (My Son)：</b>建於西元 4 到 14 世紀，是古占婆王國的宗教與政治中心，被譽為「越南的小吳哥窟」。主要供奉印度教的濕婆神。占族人高超的紅磚建築工藝至今仍是個謎，他們在完全不使用黏著劑的情況下，將紅磚緊密堆砌並雕刻出精美的神像。</li>
                <li><b class="text-secondary">🎭 會安印象秀：</b>這是一場超過 500 名演員參與的越南最大戶外實景秀。以越南傳統織布機為主軸，帶出會安 400 年來的繁華歷史，包含建城、跨國聯姻與海上絲路的輝煌。</li>
            </ul>
        </div>

        <!-- 峴港市區 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-2"><i class="fas fa-church mr-2"></i>峴港市區與文化</h3>
            <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f6/Danang_Cathedral.jpg/640px-Danang_Cathedral.jpg" class="w-full h-40 object-cover rounded-xl mb-3" alt="粉紅教堂">
            <ul class="text-sm space-y-3 text-gray-600 leading-relaxed">
                <li><b class="text-secondary">⛪ 粉紅教堂 (Da Nang Cathedral)：</b>建於 1923 年的法國殖民時期，是峴港唯一的天主教堂。最特別的是塔頂有一隻用來測風向的合金公雞，因此當地人常稱它為「雞教堂」。</li>
                <li><b class="text-secondary">👗 越南國服 奧黛 (Ao Dai)：</b>奧黛的設計靈感融合了清朝旗袍的立體剪裁與法國服飾的優雅。最大的特色是兩側開高衩至腰部，裡面必須搭配寬鬆長褲。穿上奧黛能完美展現女性曲線，同時又便於活動。</li>
                <li><b class="text-secondary">🛒 漢市場 (Han Market)：</b>早在法屬時期，漢市場就是峴港最熱絡的交易中心，分為上下兩層。現在一樓主打乾貨、伴手禮（腰果、G7咖啡），二樓則是布料與訂做奧黛的大本營。</li>
            </ul>
        </div>

        <!-- 巴拿山與五行山 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-2"><i class="fas fa-mountain mr-2"></i>巴拿山 & 五行山</h3>
            <img src="https://images.unsplash.com/photo-1596423735880-5f2a689b903e?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80" class="w-full h-40 object-cover rounded-xl mb-3" alt="巴拿山黃金橋">
            <ul class="text-sm space-y-3 text-gray-600 leading-relaxed">
                <li><b class="text-secondary">🏰 巴拿山與法國村 (Ba Na Hills)：</b>1919 年法國殖民時期，法國人為了避暑，在海拔 1487 公尺的高山上興建了這座度假村。如今它擁有金氏世界紀錄「世界最長的單線纜車」。山頂的法國村完美復刻了中世紀的歐洲古鎮風情。
                    <br><span class="text-xs text-primary font-bold mt-1 inline-block">💡 纜車路線：先從山下搭到 Marseille 站 (看黃金佛手橋)，再轉搭短程纜車從 Bordeaux 站到 Louvre 站 (法國村)。</span>
                </li>
                <li><b class="text-secondary">⛰️ 五行山 (Marble Mountains)：</b>由金、木、水、火、土五座大理石山峰組成。這裡天然的石灰岩洞穴內供奉著許多佛教神像，在越戰時期，這些錯綜複雜的洞穴甚至曾是越共的藏身醫院與秘密基地。</li>
            </ul>
        </div>
        
        <!-- 廣南麵 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-2"><i class="fas fa-bowl-food mr-2"></i>會安必吃：廣南麵 Mì Quảng</h3>
            <p class="text-sm text-gray-600 leading-relaxed">
                廣南麵是越南中部最具代表性的美食！它跟一般湯河粉不同，是「乾拌麵」的形式。底層是少許濃郁的豬骨或雞骨薑黃湯底，上面鋪滿染黃的粗米麵條、蝦子、豬肉，最後一定要撒上花生與<b>烤芝麻米餅 (Bánh tráng)</b> 捏碎拌著吃。
            </p>
        </div>
    </div>

    <!-- ==================== TRANSLATE 分頁 ==================== -->
    <div id="tab-translate" class="tab-content px-5">
        <h2 class="text-xl font-bold border-b-4 border-primary inline-block pb-1 mb-5">隨身翻譯蒟蒻</h2>
        
        <div class="bg-white rounded-3xl p-5 border-2 border-border shadow-kawaii">
            <!-- 語系切換區 -->
            <div class="flex justify-between items-center bg-gray-50 rounded-xl p-2 mb-4 border border-gray-200">
                <span id="lang-source" class="font-bold text-primary w-1/3 text-center">中文</span>
                <button onclick="swapLanguage()" class="w-10 h-10 bg-white border border-gray-200 rounded-full shadow-sm flex items-center justify-center text-gray-500 active:scale-95 transition">
                    <i class="fas fa-exchange-alt"></i>
                </button>
                <span id="lang-target" class="font-bold text-secondary w-1/3 text-center">越文</span>
            </div>

            <!-- 輸入區與麥克風 -->
            <div class="relative mb-4">
                <textarea id="transInput" placeholder="請輸入文字，或點擊右下角麥克風用語音輸入..." class="w-full bg-[#FFF9F0] border border-border rounded-xl p-3 h-28 outline-none focus:border-primary resize-none text-sm pr-14 shadow-inner"></textarea>
                <button onclick="startVoiceInput()" id="micBtn" class="absolute bottom-3 right-3 w-10 h-10 bg-primary text-white rounded-full shadow-sm flex items-center justify-center active:bg-primary/80 transition transform">
                    <i class="fas fa-microphone"></i>
                </button>
            </div>

            <button onclick="executeTranslation()" class="w-full bg-secondary text-white font-bold py-3 rounded-xl shadow-kawaii active:translate-y-1 active:shadow-none transition-all mb-5">
                <i class="fas fa-language mr-2"></i>開始翻譯
            </button>

            <!-- 翻譯結果區 -->
            <div class="relative bg-gray-50 p-4 rounded-xl border border-gray-200 min-h-[100px]">
                <p class="text-xs text-gray-400 font-bold mb-2">翻譯結果：</p>
                <p id="transResult" class="text-lg font-bold text-ink mb-6">請先輸入文字</p>
                
                <!-- 語音朗讀按鈕 -->
                <button onclick="speakTranslation()" id="speakerBtn" class="absolute bottom-3 right-3 w-9 h-9 bg-accent text-white rounded-full shadow-sm flex items-center justify-center active:bg-accent/80 transition hidden">
                    <i class="fas fa-volume-up"></i>
                </button>
            </div>
            
            <p class="text-[10px] text-gray-400 mt-3 text-center">※ 語音辨識功能需在支援的瀏覽器 (如 Chrome / Safari) 下執行，並允許麥克風權限。</p>
        </div>
    </div>

    <!-- ==================== WALLET 分頁 ==================== -->
    <div id="tab-wallet" class="tab-content px-5">
        <h2 class="text-xl font-bold border-b-4 border-accent inline-block pb-1 mb-5">匯率換算</h2>
        
        <div class="bg-white p-6 rounded-3xl border-2 border-border shadow-kawaii">
            <div class="mb-4">
                <label class="block text-sm font-bold text-gray-500 mb-1">當前匯率設定 (TWD = VND)</label>
                <div class="flex items-center bg-gray-50 rounded-xl px-3 border border-gray-200">
                    <span class="text-gray-400 font-bold">1 TWD = </span>
                    <input type="number" id="exchangeRate" value="780" class="w-full bg-transparent px-2 py-2 outline-none font-bold text-primary text-right">
                    <span class="text-gray-400 font-bold ml-1">VND</span>
                </div>
            </div>

            <div class="mb-4">
                <label class="block text-sm font-bold text-gray-500 mb-1">輸入越南盾金額或算式 (例如 50000+15000*2)</label>
                <input type="text" id="calcInput" placeholder="輸入數字或算式" class="w-full border-2 border-secondary rounded-xl px-4 py-3 font-bold text-lg outline-none focus:ring-4 ring-secondary/30 transition-all">
            </div>

            <button onclick="calculateCurrency()" class="w-full bg-secondary text-white font-bold py-3 rounded-xl shadow-kawaii active:translate-y-1 active:shadow-none transition-all">
                <i class="fas fa-calculator mr-2"></i>計算並換算台幣
            </button>

            <div class="mt-6 bg-[#FFF9F0] p-4 rounded-xl border border-dashed border-secondary text-center">
                <p class="text-sm text-gray-500 mb-1">計算結果</p>
                <div id="calcResult" class="text-xl">
                    <span class="font-bold text-gray-400">請輸入金額</span>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== LISTS 分頁 ==================== -->
    <div id="tab-lists" class="tab-content px-5">
        <h2 class="text-xl font-bold border-b-4 border-secondary inline-block pb-1 mb-5">清單與備忘</h2>
        
        <!-- Checklist -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-3"><i class="fas fa-suitcase-rolling mr-2"></i>行前準備 CheckList</h3>
            <div id="checklist-container" class="space-y-3">
                <!-- JS 生成 -->
            </div>
        </div>

        <!-- Memo -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii">
            <h3 class="text-lg font-bold text-primary mb-3"><i class="fas fa-pen-nib mr-2"></i>個人備忘錄</h3>
            <textarea id="memoInput" onkeyup="saveMemo()" placeholder="在這裡輸入筆記、餐廳訂位代碼或網址..." class="w-full bg-gray-50 border border-gray-200 rounded-xl p-3 h-32 outline-none focus:border-secondary resize-none text-sm"></textarea>
            <div id="memoDisplay" class="mt-3 text-sm">
                <!-- 網址會自動轉成按鈕 -->
            </div>
        </div>
    </div>

    <!-- ==================== INFO 分頁 ==================== -->
    <div id="tab-info" class="tab-content px-5">
        <h2 class="text-xl font-bold border-b-4 border-primary inline-block pb-1 mb-5">實用資訊</h2>

        <!-- 星宇航班資訊卡片 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-3"><i class="fas fa-plane mr-2"></i>星宇航空 (STARLUX) 航班</h3>
            <div class="space-y-4">
                <div class="flex items-center">
                    <div class="bg-primary/10 text-primary font-bold px-3 py-2 rounded-xl text-sm mr-4 text-center leading-tight">去程<br><span class="text-xs">10/25</span></div>
                    <div class="text-sm text-gray-700">
                        <b class="text-base text-ink">桃園 (TPE) ➔ 峴港 (DAD)</b><br>
                        起飛 15:20 ｜ 抵達 17:15
                    </div>
                </div>
                <div class="w-full h-px bg-gray-100"></div>
                <div class="flex items-center">
                    <div class="bg-secondary/10 text-secondary font-bold px-3 py-2 rounded-xl text-sm mr-4 text-center leading-tight">回程<br><span class="text-xs">10/30</span></div>
                    <div class="text-sm text-gray-700">
                        <b class="text-base text-ink">峴港 (DAD) ➔ 桃園 (TPE)</b><br>
                        起飛 18:25 ｜ 抵達 22:10
                    </div>
                </div>
            </div>
        </div>

        <!-- 住宿資訊卡片 -->
        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii mb-6">
            <h3 class="text-lg font-bold text-primary mb-4"><i class="fas fa-bed mr-2"></i>住宿資訊</h3>
            <div class="space-y-4">
                <div class="flex items-start">
                    <div class="bg-secondary/10 text-secondary font-bold px-3 py-2 rounded-xl text-sm mr-3 text-center min-w-[75px] leading-tight">
                        Day 1-3<br><span class="text-xs font-medium text-gray-500">峴港市區</span>
                    </div>
                    <div class="text-sm text-gray-700 mt-0.5">
                        <b class="text-base text-ink block mb-1">半島酒店</b>
                        <span class="text-xs text-gray-500 block leading-relaxed">Peninsula Hotel Danang</span>
                        <div class="text-xs mt-1 bg-yellow-50 text-yellow-700 inline-block px-2 py-1 rounded-md border border-yellow-100">✨ 無敵海景房、過馬路即達美溪沙灘</div>
                    </div>
                </div>
                <div class="w-full h-px bg-gray-100"></div>
                
                <div class="flex items-start">
                    <div class="bg-accent/20 text-yellow-600 font-bold px-3 py-2 rounded-xl text-sm mr-3 text-center min-w-[75px] leading-tight">
                        Day 4<br><span class="text-xs font-medium text-gray-500">會安古鎮</span>
                    </div>
                    <div class="text-sm text-gray-700 mt-0.5">
                        <b class="text-base text-ink block mb-1">Soléa Boutique</b>
                        <span class="text-xs text-gray-500 block leading-relaxed">Soléa Boutique Hoi An</span>
                        <div class="text-xs mt-1 bg-yellow-50 text-yellow-700 inline-block px-2 py-1 rounded-md border border-yellow-100">✨ 全新精品飯店、散步即達古鎮</div>
                    </div>
                </div>
                <div class="w-full h-px bg-gray-100"></div>
                
                <div class="flex items-start">
                    <div class="bg-primary/10 text-primary font-bold px-3 py-2 rounded-xl text-sm mr-3 text-center min-w-[75px] leading-tight">
                        Day 5<br><span class="text-xs font-medium text-gray-500">峴港半島</span>
                    </div>
                    <div class="text-sm text-gray-700 mt-0.5">
                        <b class="text-base text-ink block mb-1">洲際度假酒店</b>
                        <span class="text-xs text-gray-500 block leading-relaxed">InterContinental Danang</span>
                        <div class="text-xs mt-1 bg-yellow-50 text-yellow-700 inline-block px-2 py-1 rounded-md border border-yellow-100">✨ 太后級奢華享受、斗笠包廂早餐</div>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="grid grid-cols-2 gap-3 mb-6">
            <div class="bg-white p-4 rounded-2xl border-2 border-border shadow-kawaii text-center">
                <i class="fas fa-sun text-accent text-3xl mb-2"></i>
                <h4 class="font-bold text-sm">峴港天氣</h4>
                <p class="text-xs text-gray-500">26°C - 32°C<br>晴時多雲</p>
            </div>
            <div class="bg-white p-4 rounded-2xl border-2 border-border shadow-kawaii text-center">
                <i class="fas fa-plug text-gray-400 text-3xl mb-2"></i>
                <h4 class="font-bold text-sm">電壓插座</h4>
                <p class="text-xs text-gray-500">220V 雙圓孔<br>大部分支援台規扁頭</p>
            </div>
        </div>

        <div class="bg-white rounded-2xl p-5 border-2 border-border shadow-kawaii">
            <h3 class="text-lg font-bold text-primary mb-3"><i class="fas fa-circle-exclamation mr-2"></i>注意事項</h3>
            <ul class="text-sm space-y-3 text-gray-600">
                <li class="flex items-start"><i class="fas fa-check text-secondary mt-1 mr-2"></i><span><b>防蚊防曬：</b>中部氣候炎熱且蚊蟲較多，務必隨身攜帶防蚊液。</span></li>
                <li class="flex items-start"><i class="fas fa-check text-secondary mt-1 mr-2"></i><span><b>腸胃藥品：</b>體驗道地小吃時，建議備妥腸胃藥以防水土不服。</span></li>
                <li class="flex items-start"><i class="fas fa-check text-secondary mt-1 mr-2"></i><span><b>Grab 叫車：</b>上車前務必核對車牌，不要理會路邊主動攬客的司機。</span></li>
                <li class="flex items-start"><i class="fas fa-check text-secondary mt-1 mr-2"></i><span><b>住宿與護照：</b>辦理入住時，飯店通常會要求抵押護照，退房時記得拿回。</span></li>
            </ul>
        </div>
    </div>

    <!-- 底部導航欄 (均分為 6 等分) -->
    <nav class="fixed bottom-0 left-0 right-0 max-w-[480px] mx-auto bg-white border-t border-gray-200 px-2 py-3 flex justify-between items-center z-50 rounded-t-3xl shadow-[0_-10px_20px_rgba(0,0,0,0.05)]">
        <button onclick="switchTab('plan')" class="nav-btn active flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="plan">
            <i class="fas fa-map text-xl mb-1"></i>
            <span class="text-[10px] font-bold">行程</span>
        </button>
        <button onclick="switchTab('guide')" class="nav-btn flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="guide">
            <i class="fas fa-book-open text-xl mb-1"></i>
            <span class="text-[10px] font-bold">導覽</span>
        </button>
        <button onclick="switchTab('translate')" class="nav-btn flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="translate">
            <i class="fas fa-language text-xl mb-1"></i>
            <span class="text-[10px] font-bold">翻譯</span>
        </button>
        <button onclick="switchTab('wallet')" class="nav-btn flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="wallet">
            <i class="fas fa-wallet text-xl mb-1"></i>
            <span class="text-[10px] font-bold">匯率</span>
        </button>
        <button onclick="switchTab('lists')" class="nav-btn flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="lists">
            <i class="fas fa-list-check text-xl mb-1"></i>
            <span class="text-[10px] font-bold">清單</span>
        </button>
        <button onclick="switchTab('info')" class="nav-btn flex flex-col items-center justify-center text-gray-400 flex-1" data-tab="info">
            <i class="fas fa-circle-info text-xl mb-1"></i>
            <span class="text-[10px] font-bold">資訊</span>
        </button>
    </nav>

</div>

<script>
    // ================= 行程資料 =================
    const itinerary = {
        1: [
            { time: "15:20", title: "星宇航空 ✈️ 飛往峴港", desc: "桃園機場起飛，出發！", icon: "fa-plane-departure", color: "bg-primary text-white p-2 rounded-lg", isImportant: true },
            { time: "17:15", title: "抵達峴港機場", desc: "順利出關！搭車直奔半島酒店 (Peninsula Hotel)<br>📍半島酒店 (Peninsula Hotel Danang)", icon: "fa-plane-arrival", color: "text-primary", transport: "車程約 15 分鐘", map: "Peninsula Hotel Danang" },
            { time: "18:30", title: "開箱無敵海景房", desc: "在陽台吹海風休息整理行李", icon: "fa-bed", color: "text-secondary", image: "https://images.unsplash.com/photo-1582719478250-c89cae4dc85b?w=600&q=80" },
            { time: "21:00", title: "龍橋噴火秀 (Cầu Rồng)", desc: "走到愛情橋側觀賞週末限定噴火秀", icon: "fa-fire", color: "text-accent", transport: "車程約 10 分鐘", map: "Dragon Bridge Danang" },
            { time: "21:15", title: "山茶夜市", desc: "買熱帶水果與海鮮串解饞", icon: "fa-store", color: "text-primary", map: "Chợ đêm Sơn Trà" }
        ],
        2: [
            { time: "09:00", title: "飯店無腦自助早餐", desc: "睡飽吃飽準備出門", icon: "fa-mug-hot", color: "text-secondary" },
            { time: "10:30", title: "漢市場 & 粉紅教堂", desc: "訂做專屬奧黛 ➔ 逛街 ➔ 粉紅教堂拍照 ➔ 拿奧黛", icon: "fa-church", color: "text-primary", transport: "車程約 10 分鐘", map: "Danang Cathedral" },
            { time: "12:00", title: "午餐：米其林捲餅", desc: "Bếp Cuốn Đà Nẵng", icon: "fa-utensils", color: "text-accent", image: "https://upload.wikimedia.org/wikipedia/commons/thumb/1/1a/Banh_xeo.jpg/640px-Banh_xeo.jpg", map: "Bếp Cuốn Đà Nẵng" },
            { time: "13:30", title: "打卡：Cửa Ngõ Cafe", desc: "摩洛哥風絕美咖啡廳拍大片", icon: "fa-camera", color: "text-secondary", map: "Cửa Ngõ Cafe Danang" },
            { time: "15:00", title: "美溪沙灘放電", desc: "踏浪 ＆ 海上拖曳傘", icon: "fa-umbrella-beach", color: "text-primary" },
            { time: "18:00", title: "晚餐：海鮮大排檔", desc: "Hải sản Bé Mặn，體驗道地庶民風情", icon: "fa-shrimp", color: "text-accent", map: "Hải sản Bé Mặn" },
            { time: "19:30", title: "Babylon Spa", desc: "絕美綠洲水池打卡，消除海風黏膩", icon: "fa-spa", color: "text-secondary", map: "Babylon Spa Danang" },
            { time: "21:00前", title: "微醺夜：Esco Beach", desc: "沙灘酒吧看火舞", icon: "fa-martini-glass", color: "text-primary", map: "Esco Beach Danang" }
        ],
        3: [
            { time: "早晨", title: "出發：包車接送", desc: "司機至酒店接人，車上吃外帶 Banh Mi AA", icon: "fa-van-shuttle", color: "bg-primary text-white p-2 rounded-lg", isImportant: true, transport: "車程約 45 分鐘", map: "Ba Na Hills" },
            { time: "09:00", title: "巴拿山 Ba Na Hills", desc: "搭全世界最長纜車、黃金佛手橋、法國村<br>午餐可選功夫麵或園區餐廳", icon: "fa-mountain-sun", color: "text-secondary", image: "https://images.unsplash.com/photo-1596423735880-5f2a689b903e?w=500&q=80" },
            { time: "16:30", title: "返回峴港市區", desc: "包車送回市區", icon: "fa-car", color: "text-gray-400" },
            { time: "18:00", title: "晚餐：海底撈", desc: "Vincom Plaza 冷氣房狂吃肉類海鮮", icon: "fa-utensils", color: "text-accent", map: "Vincom Plaza Danang" },
            { time: "19:30", title: "樂天超市掃貨", desc: "推大推車讓媽媽盡情掃貨", icon: "fa-cart-shopping", color: "text-primary", map: "Lotte Mart Danang" },
            { time: "21:00", title: "Cassia Spa", desc: "深層按摩拯救鐵腿", icon: "fa-spa", color: "text-secondary", map: "Cassia Spa Danang" }
        ],
        4: [
            { time: "早上", title: "包車出發", desc: "接行李與全家，前往五行山", icon: "fa-van-shuttle", color: "bg-secondary text-white p-2 rounded-lg", isImportant: true, transport: "車程約 20 分鐘" },
            { time: "09:30", title: "五行山探險", desc: "石灰岩洞穴探險", icon: "fa-gem", color: "text-primary", map: "Marble Mountains" },
            { time: "12:00", title: "午餐：會安廣南麵", desc: "在地名店品嚐濃郁黃麵條 (Mì Quảng)", icon: "fa-bowl-food", color: "text-accent", map: "Mì Quảng Hoi An" },
            { time: "14:00", title: "稻田咖啡廳", desc: "Roving Chillhouse 躺在木棧道沙發喝椰子水", icon: "fa-leaf", color: "text-secondary", image: "https://images.unsplash.com/photo-1500382017468-9049fed747ef?w=600&q=80", map: "Roving Chillhouse" },
            { time: "15:30", title: "入住會安飯店", desc: "Soléa Boutique Hoi An 放行李", icon: "fa-hotel", color: "text-primary", map: "Soléa Boutique Hoi An" },
            { time: "16:30", title: "迦南島竹籃船 ➔ 古鎮", desc: "錄影歡樂旋轉，之後逛古鎮買 Mót 涼茶與越南麵包", icon: "fa-ferry", color: "text-secondary", map: "Hoi An Ancient Town" },
            { time: "18:30", title: "燈籠船水燈", desc: "搭乘浪漫燈籠船看水燈漂流", icon: "fa-lightbulb", color: "text-accent" },
            { time: "20:00", title: "會安印象秀", desc: "世界級水上實景大秀", icon: "fa-masks-theater", color: "text-primary", map: "Hoi An Memories Show" }
        ],
        5: [
            { time: "08:00", title: "包車出發：美山聖地", desc: "接行李出發，晨間古蹟健行", icon: "fa-van-shuttle", color: "bg-accent text-white p-2 rounded-lg", isImportant: true, transport: "車程約 1 小時", map: "My Son Sanctuary" },
            { time: "11:30", title: "返回峴港市區", desc: "包車折返", icon: "fa-car", color: "text-gray-400" },
            { time: "12:15", title: "漢市場 (共市場)", desc: "快速掃貨買伴手禮 (腰果/咖啡/芒果乾)", icon: "fa-bag-shopping", color: "text-primary", map: "Han Market Danang" },
            { time: "13:15", title: "午餐：牛骨河粉", desc: "在地熱騰騰湯頭", icon: "fa-bowl-rice", color: "text-secondary" },
            { time: "14:15", title: "Son Tra Marina", desc: "藍白希臘風喝咖啡拍美照", icon: "fa-camera-retro", color: "text-accent", map: "Son Tra Marina" },
            { time: "15:30", title: "入住洲際酒店！", desc: "InterContinental Danang，太后級無腦度假開始", icon: "fa-crown", color: "text-primary", image: "https://images.unsplash.com/photo-1540541338287-41700207dee6?w=600&q=80", map: "InterContinental Danang Sun Peninsula Resort" },
            { time: "晚上", title: "晚餐：待定", desc: "還在思考要吃什麼，保留彈性", icon: "fa-wine-glass", color: "text-secondary" }
        ],
        6: [
            { time: "早晨", title: "Citron 頂級早餐", desc: "戶外斗笠包廂看海拍美照", icon: "fa-mug-hot", color: "text-secondary", map: "Citron Restaurant Danang" },
            { time: "11:00", title: "辦理退房", desc: "依依不捨離開度假村", icon: "fa-suitcase", color: "text-gray-500" },
            { time: "12:00", title: "午餐：All Seasons Buffet", desc: "豪華龍蝦與海鮮吃到飽！現點現做", icon: "fa-shrimp", color: "text-accent", map: "All Seasons Buffet Danang" },
            { time: "15:30", title: "專車前往機場", desc: "辦理報到手續與掛行李", icon: "fa-car", color: "text-gray-500", transport: "機場車程", map: "Da Nang International Airport" },
            { time: "18:25", title: "星宇航空 ✈️ 滿載而歸", desc: "峴港起飛 ➔ 22:10 抵達台灣桃園，帶著滿滿回憶回家！", icon: "fa-plane-departure", color: "bg-primary text-white p-2 rounded-lg", isImportant: true }
        ]
    };

    const checklistItems = [
        "護照 (確認效期>6個月)", 
        "越南簽證", 
        "越南上網網卡 (eSIM/實體卡)", 
        "腸胃藥、防蚊液", 
        "常備藥品 (長輩用藥)", 
        "雨衣 / 雨傘", 
        "防曬乳、墨鏡", 
        "薄外套 (巴拿山用)"
    ];

    // ================= 初始化與 UI 邏輯 =================
    
    function switchTab(tabId) {
        document.querySelectorAll('.tab-content').forEach(el => el.classList.remove('active'));
        document.querySelectorAll('.nav-btn').forEach(el => el.classList.remove('active'));
        
        document.getElementById(`tab-${tabId}`).classList.add('active');
        document.querySelector(`.nav-btn[data-tab="${tabId}"]`).classList.add('active');
        window.scrollTo(0,0);
    }

    function renderPlan() {
        const day = document.getElementById('day-selector').value;
        const container = document.getElementById('timeline-container');
        const data = itinerary[day];
        
        let html = '<div class="dashed-line"></div>';
        
        data.forEach(item => {
            const importanceClass = item.isImportant ? 'border-2 border-primary bg-primary/5' : 'border border-gray-100 bg-white';
            let mapBtn = item.map ? `<a href="https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(item.map)}" target="_blank" class="mt-3 inline-block bg-paper text-primary text-xs font-bold px-3 py-1.5 rounded-lg border border-primary/30 shadow-sm active:bg-primary active:text-white transition"><i class="fas fa-map-location-dot mr-1"></i>Google Maps</a>` : '';
            let transportBadge = item.transport ? `<span class="absolute right-3 top-3 text-[10px] bg-gray-100 text-gray-500 px-2 py-1 rounded-md"><i class="fas fa-car mr-1"></i>${item.transport}</span>` : '';
            let imgBlock = item.image ? `<img src="${item.image}" class="w-full h-32 object-cover rounded-xl mt-3 shadow-sm" loading="lazy">` : '';

            html += `
            <div class="relative pl-12 mb-6">
                <div class="absolute left-[13px] top-1 w-6 h-6 rounded-full bg-white border-[3px] border-secondary flex items-center justify-center z-10">
                    <div class="w-2 h-2 bg-secondary rounded-full"></div>
                </div>
                <div class="${importanceClass} rounded-2xl p-4 shadow-kawaii relative z-10">
                    ${transportBadge}
                    <div class="flex items-center mb-1">
                        <i class="fas ${item.icon} ${item.color} mr-2 ${item.isImportant ? '' : 'text-lg'}"></i>
                        <h3 class="font-bold text-lg text-ink">${item.time} ${item.title}</h3>
                    </div>
                    <p class="text-sm text-gray-500 mt-1 leading-relaxed">${item.desc}</p>
                    ${imgBlock}
                    ${mapBtn}
                </div>
            </div>`;
        });
        
        container.innerHTML = html;
    }

    // ================= 翻譯功能邏輯 =================
    let isZhToVi = true;

    function swapLanguage() {
        isZhToVi = !isZhToVi;
        document.getElementById('lang-source').innerText = isZhToVi ? '中文' : '越文';
        document.getElementById('lang-target').innerText = isZhToVi ? '越文' : '中文';
        document.getElementById('transInput').value = '';
        document.getElementById('transResult').innerText = '請先輸入文字';
        document.getElementById('speakerBtn').classList.add('hidden');
    }

    function startVoiceInput() {
        const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
        if (!SpeechRecognition) {
            alert('抱歉，您的瀏覽器目前不支援語音辨識功能。建議使用 Chrome 或 Safari，並確認麥克風權限已開啟。');
            return;
        }
        
        const recognition = new SpeechRecognition();
        recognition.lang = isZhToVi ? 'zh-TW' : 'vi-VN';
        recognition.interimResults = false;
        
        const micBtn = document.getElementById('micBtn');
        const transInput = document.getElementById('transInput');
        
        recognition.onstart = function() {
            micBtn.classList.add('bg-red-500', 'animate-pulse');
            transInput.placeholder = '聆聽中，請說話...';
        };
        
        recognition.onresult = function(event) {
            const transcript = event.results[0][0].transcript;
            transInput.value = transcript;
            executeTranslation();
        };
        
        recognition.onerror = function(event) {
            alert('語音辨識發生錯誤或未收音，請再試一次。');
        };
        
        recognition.onend = function() {
            micBtn.classList.remove('bg-red-500', 'animate-pulse');
            transInput.placeholder = '請輸入文字，或點擊右下角麥克風用語音輸入...';
        };
        
        recognition.start();
    }

    async function executeTranslation() {
        const text = document.getElementById('transInput').value.trim();
        const resultBox = document.getElementById('transResult');
        const speakerBtn = document.getElementById('speakerBtn');
        
        if (!text) {
            resultBox.innerText = '請先輸入文字';
            speakerBtn.classList.add('hidden');
            return;
        }
        
        resultBox.innerText = '翻譯中...';
        speakerBtn.classList.add('hidden');
        
        const sourceLang = isZhToVi ? 'zh-TW' : 'vi';
        const targetLang = isZhToVi ? 'vi' : 'zh-TW';
        
        try {
            // 使用 Google 翻譯非官方開放 API (輕量級前端實作用)
            const url = `https://translate.googleapis.com/translate_a/single?client=gtx&sl=${sourceLang}&tl=${targetLang}&dt=t&q=${encodeURIComponent(text)}`;
            const res = await fetch(url);
            const data = await res.json();
            
            let translatedText = '';
            data[0].forEach(item => {
                translatedText += item[0];
            });
            
            resultBox.innerText = translatedText;
            speakerBtn.classList.remove('hidden');
            
        } catch (e) {
            resultBox.innerText = '翻譯失敗，請檢查網路連線。';
        }
    }

    function speakTranslation() {
        const text = document.getElementById('transResult').innerText;
        if (!text || text === '請先輸入文字' || text === '翻譯中...') return;
        
        const lang = isZhToVi ? 'vi-VN' : 'zh-TW';
        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = lang;
        window.speechSynthesis.speak(utterance);
    }

    // ================= 匯率、清單、備忘錄邏輯 =================
    function calculateCurrency() {
        const input = document.getElementById('calcInput').value;
        const rate = parseFloat(document.getElementById('exchangeRate').value) || 780;
        const resultDiv = document.getElementById('calcResult');
        try {
            if (/^[0-9+\-*/().\s]+$/.test(input) && input.trim() !== '') {
                const vnd = eval(input);
                const twd = Math.round(vnd / rate);
                resultDiv.innerHTML = `總額: <b class="text-lg">${vnd.toLocaleString()}</b> VND <br> 折合台幣約: <b class="text-primary text-2xl">${twd.toLocaleString()}</b> TWD`;
            } else {
                resultDiv.innerHTML = `<span class="text-primary font-bold">請輸入正確的數字或算式</span>`;
            }
        } catch (e) {
            resultDiv.innerHTML = `<span class="text-primary font-bold">算式有誤，請重新輸入</span>`;
        }
    }

    function renderChecklist() {
        const container = document.getElementById('checklist-container');
        let savedState = JSON.parse(localStorage.getItem('travel_checklist')) || {};
        let html = '';
        checklistItems.forEach((item, index) => {
            const isChecked = savedState[index] ? 'checked' : '';
            const lineThrough = savedState[index] ? 'line-through text-gray-400' : 'text-ink';
            html += `
                <label class="flex items-center p-2 border-b border-dashed border-gray-200 cursor-pointer transition">
                    <input type="checkbox" class="w-5 h-5 rounded border-gray-300 text-secondary focus:ring-secondary mr-3" 
                           onchange="toggleCheck(${index}, this)" ${isChecked}>
                    <span class="text-sm font-medium select-none ${lineThrough}" id="check-text-${index}">${item}</span>
                </label>`;
        });
        container.innerHTML = html;
    }

    function toggleCheck(index, el) {
        let savedState = JSON.parse(localStorage.getItem('travel_checklist')) || {};
        savedState[index] = el.checked;
        localStorage.setItem('travel_checklist', JSON.stringify(savedState));
        const textSpan = document.getElementById(`check-text-${index}`);
        if (el.checked) {
            textSpan.classList.add('line-through', 'text-gray-400');
            textSpan.classList.remove('text-ink');
        } else {
            textSpan.classList.remove('line-through', 'text-gray-400');
            textSpan.classList.add('text-ink');
        }
    }

    function saveMemo() {
        const text = document.getElementById('memoInput').value;
        localStorage.setItem('travel_memo', text);
        processMemoLinks(text);
    }

    function processMemoLinks(text) {
        const urlRegex = /(https?:\/\/[^\s]+)/g;
        const display = document.getElementById('memoDisplay');
        if (urlRegex.test(text)) {
            let btns = text.match(urlRegex).map(url => {
                return `<a href="${url}" target="_blank" class="block w-full bg-secondary text-white text-center py-2 rounded-xl shadow-sm mb-2 active:bg-secondary/80">
                            <i class="fas fa-external-link-alt mr-2"></i>開啟連結
                        </a>`;
            }).join('');
            display.innerHTML = btns;
        } else {
            display.innerHTML = '';
        }
    }

    window.onload = () => {
        renderPlan();
        renderChecklist();
        const savedMemo = localStorage.getItem('travel_memo') || '';
        document.getElementById('memoInput').value = savedMemo;
        processMemoLinks(savedMemo);
    };
</script>

</body>
</html>
