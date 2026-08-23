<!DOCTYPE html>
<html lang="vi" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NIAOULI TRACE - Hộ chiếu Sinh thái & Giao dịch Phụ phẩm Tràm Năm Gân</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,500;0,700;1,400&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        serif: ['"Playfair Display"', 'serif'],
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        gold: { 400: '#FACC15', 500: '#EAB308', 600: '#CA8A04' },
                        neonblue: { 400: '#38BDF8', 500: '#0EA5E9', 600: '#0284C7' }
                    }
                }
            }
        }
    </script>
    <style>
        @keyframes gradientMove {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }
        .animated-bg {
            background: linear-gradient(135deg, #020617, #032d42, #171003, #020617);
            background-size: 300% 300%;
            animation: gradientMove 15s ease infinite;
        }
        .glass-panel {
            background: rgba(15, 23, 42, 0.85);
            backdrop-filter: blur(16px);
            border: 1px solid rgba(56, 189, 248, 0.2);
        }
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #020617; }
        ::-webkit-scrollbar-thumb { background: #0ea5e9; border-radius: 4px; }
    </style>
</head>
<body class="h-full animated-bg text-gray-200 font-sans flex flex-col min-h-screen overflow-x-hidden">

    <!-- Responsive Header Bar -->
    <header class="w-full bg-slate-950/90 border-b border-slate-800 backdrop-blur-md sticky top-0 z-40 px-4 lg:px-8 py-3 flex items-center justify-between">
        <div class="flex items-center space-x-3">
            <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-neonblue-500 to-gold-500 flex items-center justify-center text-slate-950 font-bold shadow-lg">
                <i class="fa-solid fa-seedling text-lg"></i>
            </div>
            <div>
                <h1 class="font-serif text-lg lg:text-xl text-neonblue-400 font-bold tracking-wide">NIAOULI TRACE</h1>
                <p class="text-[10px] lg:text-xs text-slate-300 italic">Hộ chiếu Sinh thái & Giao dịch Phụ phẩm Tràm Năm Gân • Tây Ninh</p>
            </div>
        </div>

        <!-- Desktop Navigation & Mobile Notification Icon -->
        <div class="flex items-center space-x-4">
            <div class="hidden md:flex items-center space-x-1 lg:space-x-2 bg-slate-900/80 p-1 rounded-xl border border-slate-800">
                <button onclick="switchTab('map')" id="desktop-nav-map" class="desktop-nav-btn px-3 lg:px-4 py-2 rounded-lg text-xs font-semibold text-neonblue-400 bg-neonblue-500/20 transition-all flex items-center">
                    <i class="fa-solid fa-map-location-dot mr-1.5"></i> Bản đồ dòng chảy
                </button>
                <button onclick="switchTab('chemotype')" id="desktop-nav-chemotype" class="desktop-nav-btn px-3 lg:px-4 py-2 rounded-lg text-xs font-semibold text-slate-400 hover:text-white transition-all flex items-center">
                    <i class="fa-solid fa-certificate mr-1.5"></i> Hồ sơ Chemotype
                </button>
                <button onclick="switchTab('matchmaker')" id="desktop-nav-matchmaker" class="desktop-nav-btn px-3 lg:px-4 py-2 rounded-lg text-xs font-semibold text-slate-400 hover:text-white transition-all flex items-center relative">
                    <span class="absolute top-1.5 right-2 w-2 h-2 bg-gold-400 rounded-full animate-ping"></span>
                    <i class="fa-solid fa-handshake mr-1.5"></i> AI Matchmaker
                </button>
                <button onclick="switchTab('rewards')" id="desktop-nav-rewards" class="desktop-nav-btn px-3 lg:px-4 py-2 rounded-lg text-xs font-semibold text-slate-400 hover:text-white transition-all flex items-center">
                    <i class="fa-solid fa-award mr-1.5"></i> Quỹ Xanh
                </button>
                <button onclick="switchTab('profile')" id="desktop-nav-profile" class="desktop-nav-btn px-3 lg:px-4 py-2 rounded-lg text-xs font-semibold text-slate-400 hover:text-white transition-all flex items-center">
                    <i class="fa-solid fa-user-shield mr-1.5"></i> Doanh nghiệp
                </button>
            </div>

            <button onclick="openNotificationModal()" class="w-10 h-10 rounded-full glass-panel flex items-center justify-center text-gold-400 hover:bg-slate-800 transition relative">
                <i class="fa-solid fa-bell text-sm"></i>
                <span class="absolute top-1 right-1 w-2.5 h-2.5 bg-gold-500 rounded-full animate-ping"></span>
            </button>
        </div>
    </header>

    <!-- Main Content Viewport -->
    <main class="flex-1 w-full max-w-7xl mx-auto p-4 lg:p-8 pb-24 md:pb-10">
        <div id="main-content" class="space-y-6">
            <!-- Dynamic tab contents will be injected here -->
        </div>
    </main>

    <!-- Mobile Bottom Navigation (Only visible on mobile screens) -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 h-16 bg-slate-950/95 border-t border-slate-800 backdrop-blur-lg px-2 flex justify-around items-center z-40">
        <button onclick="switchTab('map')" id="mobile-nav-map" class="mobile-nav-btn flex flex-col items-center justify-center w-16 h-full text-neonblue-400 transition-all">
            <i class="fa-solid fa-map-location-dot text-base mb-0.5"></i>
            <span class="text-[9px] font-medium">Bản đồ</span>
        </button>
        <button onclick="switchTab('chemotype')" id="mobile-nav-chemotype" class="mobile-nav-btn flex flex-col items-center justify-center w-16 h-full text-slate-400 transition-all">
            <i class="fa-solid fa-certificate text-base mb-0.5"></i>
            <span class="text-[9px] font-medium">Hồ sơ</span>
        </button>
        <button onclick="switchTab('matchmaker')" id="mobile-nav-matchmaker" class="mobile-nav-btn flex flex-col items-center justify-center w-16 h-full text-slate-400 transition-all relative">
            <span class="absolute top-2 right-4 w-1.5 h-1.5 bg-gold-400 rounded-full"></span>
            <i class="fa-solid fa-handshake text-base mb-0.5"></i>
            <span class="text-[9px] font-medium">Mai mối</span>
        </button>
        <button onclick="switchTab('rewards')" id="mobile-nav-rewards" class="mobile-nav-btn flex flex-col items-center justify-center w-16 h-full text-slate-400 transition-all">
            <i class="fa-solid fa-award text-base mb-0.5"></i>
            <span class="text-[9px] font-medium">Quỹ Xanh</span>
        </button>
        <button onclick="switchTab('profile')" id="mobile-nav-profile" class="mobile-nav-btn flex flex-col items-center justify-center w-16 h-full text-slate-400 transition-all">
            <i class="fa-solid fa-user-shield text-base mb-0.5"></i>
            <span class="text-[9px] font-medium">Doanh nghiệp</span>
        </button>
    </nav>

    <!-- Custom Modal / Dialog -->
    <div id="custom-modal" class="hidden fixed inset-0 bg-slate-950/80 backdrop-blur-md z-50 flex items-center justify-center p-4">
        <div class="glass-panel w-full max-w-md rounded-2xl p-6 border border-gold-400/40 shadow-2xl space-y-4 animate-fadeIn">
            <div class="flex items-center justify-between">
                <h3 id="modal-title" class="font-serif text-lg text-gold-400 font-bold">Thông Báo Hệ Thống</h3>
                <button onclick="closeModal()" class="text-slate-400 hover:text-white p-1"><i class="fa-solid fa-xmark text-lg"></i></button>
            </div>
            <p id="modal-desc" class="text-sm text-slate-300 leading-relaxed">Nội dung thông tin chi tiết.</p>
            <div class="pt-3 flex justify-end">
                <button onclick="closeModal()" class="px-5 py-2.5 bg-gradient-to-r from-neonblue-600 to-neonblue-500 text-white text-xs font-semibold rounded-xl shadow-lg hover:brightness-110 transition">Đã hiểu</button>
            </div>
        </div>
    </div>

    <script>
        const STORAGE_KEY = 'niaouli_trace_desktop_v1';
        
        let appState = {
            currentTab: 'map',
            totalProcessedKg: 148500,
            co2ReducedTons: 42.5,
            landfillSavedTons: 148.5,
            userPoints: 2450,
            businessName: 'EcoTâyNinh Organic Co.',
            batches: [
                { id: 'LOT-TN-2026-01', location: 'Nhà máy chưng cất Gò Dầu, Tây Ninh', chemotype: '1,8-Cineole (68.4%) - Độ ẩm: 12.5%', status: 'Sẵn sàng kết nối', rec: 'Tối ưu làm giá thể trồng nấm bào ngư', kg: 1200, date: '2026-06-20' },
                { id: 'LOT-TN-2026-02', location: 'Xưởng chiết xuất Tràm Trảng Bàng', chemotype: 'Viridiflorol (22.1%) - Độ ẩm: 15.0%', status: 'Đã khớp lệnh', rec: 'Tối ưu ủ phân vi sinh hữu cơ cao cấp', kg: 2500, date: '2026-06-22' },
                { id: 'LOT-TN-2026-03', location: 'Hợp tác xã Nông nghiệp Tân Biên', chemotype: '1,8-Cineole (65.2%) - Độ ẩm: 11.0%', status: 'Đã khớp lệnh', rec: 'Tối ưu làm giá thể trồng nấm & lót chuồng sinh học', kg: 1800, date: '2026-06-24' }
            ],
            leaderboard: [
                { rank: 1, name: 'Công ty Nấm Xanh Tây Ninh', points: 5200, trees: 104, badge: 'Hạng Vàng' },
                { rank: 2, name: 'EcoTâyNinh Organic Co.', points: 2450, trees: 49, badge: 'Hạng Bạc' },
                { rank: 3, name: 'Phân bón Hữu cơ Mekong Green', points: 1900, trees: 38, badge: 'Hạng Bạc' },
                { rank: 4, name: 'Trang trại Sinh thái Dương Minh Châu', points: 1200, trees: 24, badge: 'Hạng Đồng' }
            ],
            matches: [
                { id: 'm1', title: 'Khớp lệnh thành công Lô LOT-TN-2026-02', desc: 'Đã chuyển 2,500kg bã tràm giàu Viridiflorol đến Xưởng phân vi sinh Trảng Bàng.', time: '2 giờ trước' },
                { id: 'm2', title: 'AI Matchmaker đề xuất mới', desc: 'Phát hiện 1,200kg bã tràm mới từ Gò Dầu. Đã gửi đề xuất đến Trang trại Nấm Sạch.', time: '5 giờ trước' }
            ]
        };

        function loadState() {
            const saved = localStorage.getItem(STORAGE_KEY);
            if (saved) {
                try { appState = JSON.parse(saved); } catch(e) { console.error(e); }
            }
        }

        function saveState() {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
        }

        function switchTab(tabName) {
            appState.currentTab = tabName;
            
            // Update desktop navigation active states
            document.querySelectorAll('.desktop-nav-btn').forEach(btn => {
                btn.classList.remove('text-neonblue-400', 'bg-neonblue-500/20');
                btn.classList.add('text-slate-400');
            });
            const deskActive = document.getElementById('desktop-nav-' + tabName);
            if(deskActive) {
                deskActive.classList.remove('text-slate-400');
                deskActive.classList.add('text-neonblue-400', 'bg-neonblue-500/20');
            }

            // Update mobile navigation active states
            document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
                btn.classList.remove('text-neonblue-400');
                btn.classList.add('text-slate-400');
            });
            const mobActive = document.getElementById('mobile-nav-' + tabName);
            if(mobActive) {
                mobActive.classList.remove('text-slate-400');
                mobActive.classList.add('text-neonblue-400');
            }

            renderContent();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderContent() {
            const container = document.getElementById('main-content');
            container.innerHTML = '';

            if (appState.currentTab === 'map') {
                container.innerHTML = getMapViewHTML();
            } else if (appState.currentTab === 'chemotype') {
                container.innerHTML = getChemotypeViewHTML();
            } else if (appState.currentTab === 'matchmaker') {
                container.innerHTML = getMatchmakerViewHTML();
            } else if (appState.currentTab === 'rewards') {
                container.innerHTML = getRewardsViewHTML();
            } else if (appState.currentTab === 'profile') {
                container.innerHTML = getProfileViewHTML();
            }
        }

        function getMapViewHTML() {
            return `
                <div class="space-y-6 animate-fadeIn">
                    <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
                        <div>
                            <span class="text-xs uppercase font-semibold text-gold-400 tracking-wider">Hệ thống Điều phối Vùng nguyên liệu</span>
                            <h2 class="font-serif text-2xl lg:text-3xl text-neonblue-400 font-bold mt-1">Bản đồ Dấu chân Sinh khối Tây Ninh</h2>
                            <p class="text-sm text-slate-300 mt-1">Giám sát chuỗi cung ứng khép kín bã tràm năm gân từ nhà máy chưng cất tinh dầu đến các trung tâm tái chế địa phương.</p>
                        </div>
                        <button onclick="simulateNewBatch()" class="px-4 py-2.5 bg-gradient-to-r from-gold-600 to-gold-500 text-slate-950 text-xs lg:text-sm font-bold rounded-xl shadow-lg hover:brightness-110 transition flex items-center justify-center shrink-0">
                            <i class="fa-solid fa-plus mr-2"></i> Mô phỏng lô bã tràm mới
                        </button>
                    </div>

                    <!-- Metrics Grid -->
                    <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                        <div class="glass-panel p-5 rounded-2xl border border-neonblue-500/30 flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-neonblue-500/20 flex items-center justify-center text-neonblue-400 text-xl">
                                <i class="fa-solid fa-weight-scale"></i>
                            </div>
                            <div>
                                <div class="text-xl lg:text-2xl font-bold text-white font-mono">${(appState.totalProcessedKg / 1000).toFixed(1)} tấn</div>
                                <div class="text-xs text-slate-400">Tổng bã tràm tuần hoàn</div>
                            </div>
                        </div>
                        <div class="glass-panel p-5 rounded-2xl border border-gold-500/30 flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-gold-500/20 flex items-center justify-center text-gold-400 text-xl">
                                <i class="fa-solid fa-seedling"></i>
                            </div>
                            <div>
                                <div class="text-xl lg:text-2xl font-bold text-white font-mono">${appState.landfillSavedTons} tấn</div>
                                <div class="text-xs text-slate-400">Giảm rác thải bãi rác</div>
                            </div>
                        </div>
                        <div class="glass-panel p-5 rounded-2xl border border-emerald-500/30 flex items-center space-x-4">
                            <div class="w-12 h-12 rounded-xl bg-emerald-500/20 flex items-center justify-center text-emerald-400 text-xl">
                                <i class="fa-solid fa-cloud-arrow-down"></i>
                            </div>
                            <div>
                                <div class="text-xl lg:text-2xl font-bold text-white font-mono">${appState.co2ReducedTons} tấn</div>
                                <div class="text-xs text-slate-400">Giảm phát thải CO2 tương đương</div>
                            </div>
                        </div>
                    </div>

                    <!-- Interactive Network Map Section -->
                    <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                        <div class="lg:col-span-2 glass-panel rounded-3xl p-6 border border-slate-700/80 shadow-2xl relative overflow-hidden flex flex-col justify-between">
                            <div class="flex justify-between items-center mb-4">
                                <span class="text-xs font-semibold text-white flex items-center"><i class="fa-solid fa-radar text-neonblue-400 mr-2 animate-spin"></i>Mạng lưới Tây Ninh Hub (Realtime)</span>
                                <span class="text-xs bg-emerald-500/20 text-emerald-300 px-3 py-1 rounded-full font-medium flex items-center"><span class="w-2 h-2 rounded-full bg-emerald-400 mr-1.5 animate-pulse"></span> Hoạt động ổn định</span>
                            </div>

                            <div class="relative w-full h-72 lg:h-80 bg-slate-900/90 rounded-2xl p-4 flex flex-col justify-between overflow-hidden border border-slate-800">
                                <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#38bdf8_1.5px,transparent_1.5px)] [background-size:20px_20px]"></div>
                                
                                <div class="flex justify-between items-center z-10 bg-slate-950/90 p-3.5 rounded-xl border border-neonblue-500/40 shadow">
                                    <div class="flex items-center space-x-3">
                                        <div class="w-10 h-10 rounded-xl bg-neonblue-500/20 flex items-center justify-center text-neonblue-400 text-sm">
                                            <i class="fa-solid fa-industry"></i>
                                        </div>
                                        <div>
                                            <h4 class="text-xs lg:text-sm font-semibold text-white">Nhà máy Chưng cất Gò Dầu</h4>
                                            <p class="text-[10px] text-slate-400">Nguồn phát sinh: Bã tràm tươi liên tục</p>
                                        </div>
                                    </div>
                                    <span class="text-xs lg:text-sm font-bold text-gold-400">+3,500 kg/ngày</span>
                                </div>

                                <div class="flex justify-center my-2 z-10">
                                    <div class="flex items-center space-x-2 text-neonblue-400 animate-pulse text-xs bg-slate-950/60 px-3 py-1 rounded-full border border-slate-800">
                                        <i class="fa-solid fa-arrow-down-long"></i>
                                        <span class="text-[10px] text-slate-300 font-mono">Dòng chảy sinh khối phân phối tự động</span>
                                    </div>
                                </div>

                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 z-10">
                                    <div class="bg-slate-950/90 p-3.5 rounded-xl border border-gold-500/30">
                                        <div class="flex items-center space-x-2.5 mb-1">
                                            <div class="w-7 h-7 rounded-lg bg-gold-500/20 flex items-center justify-center text-gold-400">
                                                <i class="fa-solid fa-flask text-xs"></i>
                                            </div>
                                            <span class="text-xs lg:text-sm font-semibold text-white">Xưởng Ủ Phân Trảng Bàng</span>
                                        </div>
                                        <p class="text-[10px] text-slate-400">Tiếp nhận 60% bã tràm làm phân hữu cơ</p>
                                    </div>
                                    <div class="bg-slate-950/90 p-3.5 rounded-xl border border-emerald-500/30">
                                        <div class="flex items-center space-x-2.5 mb-1">
                                            <div class="w-7 h-7 rounded-lg bg-emerald-500/20 flex items-center justify-center text-emerald-400">
                                                <i class="fa-solid fa-seedling text-xs"></i>
                                            </div>
                                            <span class="text-xs lg:text-sm font-semibold text-white">Vườn Trồng Nấm Tân Biên</span>
                                        </div>
                                        <p class="text-[10px] text-slate-400">Tiếp nhận 40% bã tràm làm giá thể nấm</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- Active Batches Panel -->
                        <div class="glass-panel rounded-3xl p-6 border border-slate-700/80 shadow-2xl flex flex-col">
                            <h3 class="font-serif text-base text-white font-semibold mb-4 flex items-center justify-between">
                                <span>Lô bã tràm cần xử lý</span>
                                <span class="text-xs font-mono text-neonblue-400">${appState.batches.length} lô active</span>
                            </h3>
                            <div class="space-y-3 flex-1 overflow-y-auto max-h-[340px] pr-1">
                                ${appState.batches.map(b => `
                                    <div class="glass-panel p-3.5 rounded-2xl flex flex-col space-y-2 border border-slate-800 hover:border-neonblue-500/40 transition">
                                        <div class="flex justify-between items-center">
                                            <span class="text-xs font-bold text-neonblue-400 font-mono">${b.id}</span>
                                            <span class="text-[10px] bg-slate-900 px-2.5 py-0.5 rounded-full text-slate-300 font-medium">${b.kg} kg</span>
                                        </div>
                                        <p class="text-[11px] text-slate-300">${b.location}</p>
                                        <div class="flex justify-between items-center pt-1 border-t border-slate-800/80">
                                            <span class="text-[10px] text-gold-400 font-medium">${b.status}</span>
                                            <button onclick="switchTab('matchmaker')" class="text-[10px] text-neonblue-400 hover:underline">Khớp lệnh &rarr;</button>
                                        </div>
                                    </div>
                                `).join('')}
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }

        function getChemotypeViewHTML() {
            return `
                <div class="space-y-6 animate-fadeIn max-w-4xl mx-auto">
                    <div>
                        <span class="text-xs uppercase font-semibold text-gold-400 tracking-wider">Hồ sơ Sinh hóa & Kiểm định</span>
                        <h2 class="font-serif text-2xl lg:text-3xl text-neonblue-400 font-bold mt-1">Truy xuất Chemotype & Hộ chiếu Sinh thái</h2>
                        <p class="text-sm text-slate-300 mt-1">Tra cứu thành phần hóa học đặc thù (1,8-Cineole, Viridiflorol) để định hướng tái chế phụ phẩm chính xác.</p>
                    </div>

                    <div class="glass-panel p-6 rounded-3xl border border-gold-500/30 space-y-4">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                            <span class="text-sm font-semibold text-white flex items-center"><i class="fa-solid fa-qrcode text-gold-400 mr-2 text-lg"></i>Mã định danh lô bã tràm</span>
                            <button onclick="scanQRModal()" class="px-4 py-2 bg-neonblue-600/30 text-neonblue-400 border border-neonblue-500/40 text-xs font-semibold rounded-xl hover:bg-neonblue-600/50 transition flex items-center justify-center">
                                <i class="fa-solid fa-camera mr-2"></i> Quét nhanh mã QR
                            </button>
                        </div>
                        <div class="flex space-x-3">
                            <input type="text" id="batch-input" placeholder="Nhập mã lô (VD: LOT-TN-2026-01)..." class="flex-1 bg-slate-900 border border-slate-700 rounded-xl px-4 py-3 text-sm text-white focus:outline-none focus:border-neonblue-500 font-mono">
                            <button onclick="lookupBatch()" class="px-6 py-3 bg-gradient-to-r from-neonblue-600 to-neonblue-500 text-white text-sm font-bold rounded-xl shadow-lg hover:brightness-110 transition shrink-0">Tra cứu thông số</button>
                        </div>
                    </div>

                    <div class="glass-panel p-6 rounded-3xl border border-neonblue-500/40 space-y-6 shadow-2xl">
                        <div class="flex flex-col sm:flex-row justify-between items-start sm:items-center border-b border-slate-800 pb-4 gap-2">
                            <div>
                                <span class="text-xs bg-neonblue-500/20 text-neonblue-300 px-3 py-1 rounded-full font-mono font-bold">LOT-TN-2026-01</span>
                                <h3 class="font-serif text-lg lg:text-xl text-white font-bold mt-2">Bã tràm năm gân Gò Dầu</h3>
                                <p class="text-xs text-slate-400 mt-0.5">Xuất xứ: Hợp tác xã Tràm Tây Ninh • Ngày thu hoạch: 20/06/2026</p>
                            </div>
                            <span class="text-xs font-bold text-emerald-400 bg-emerald-500/10 px-3 py-1.5 rounded-xl border border-emerald-500/20"><i class="fa-solid fa-shield-check mr-1.5 text-sm"></i>Đạt chuẩn Kiểm định Xanh</span>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="bg-slate-900/90 p-5 rounded-2xl border border-slate-800">
                                <div class="text-xs text-slate-400">Hàm lượng hoạt chất 1,8-Cineole</div>
                                <div class="text-2xl font-bold text-gold-400 font-mono mt-1">68.4%</div>
                                <div class="text-xs text-emerald-400 mt-2 flex items-center"><i class="fa-solid fa-arrow-up mr-1"></i> Tối ưu cho kháng khuẩn & nấm sinh học</div>
                            </div>
                            <div class="bg-slate-900/90 p-5 rounded-2xl border border-slate-800">
                                <div class="text-xs text-slate-400">Độ ẩm & Tạp chất tồn dư</div>
                                <div class="text-2xl font-bold text-neonblue-400 font-mono mt-1">12.5%</div>
                                <div class="text-xs text-slate-300 mt-2">Độ ẩm lý tưởng để chế biến giá thể hoặc ủ phân</div>
                            </div>
                        </div>

                        <div class="bg-gradient-to-r from-slate-900 via-slate-900/95 to-slate-900 p-5 rounded-2xl border border-gold-500/40 relative overflow-hidden">
                            <div class="absolute top-0 right-0 w-32 h-32 bg-gold-500/5 rounded-full blur-2xl pointer-events-none"></div>
                            <div class="flex items-center space-x-2.5 mb-2">
                                <i class="fa-solid fa-wand-magic-sparkles text-gold-400 text-base"></i>
                                <h4 class="text-sm font-serif font-bold text-gold-400">AI Đề xuất tối ưu hóa giá trị tuần hoàn</h4>
                            </div>
                            <p class="text-xs lg:text-sm text-slate-200 leading-relaxed font-sans">
                                "Mẻ bã tràm này duy trì nồng độ 1,8-Cineole và độ ẩm tiêu chuẩn, phù hợp nhất để <strong class="text-neonblue-400">làm giá thể trồng nấm bào ngư sạch</strong> hoặc <strong class="text-gold-400">sản xuất phân vi sinh nông nghiệp cao cấp</strong> tại khu vực Tây Ninh."
                            </p>
                            <div class="mt-4 flex justify-end">
                                <button onclick="switchTab('matchmaker')" class="px-5 py-2.5 bg-gradient-to-r from-gold-600 to-gold-500 text-slate-950 text-xs lg:text-sm font-bold rounded-xl shadow hover:brightness-110 transition flex items-center">
                                    <i class="fa-solid fa-handshake mr-2"></i> Kết nối đơn vị thu mua ngay
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            `;
        }

        function getMatchmakerViewHTML() {
            return `
                <div class="space-y-6 animate-fadeIn max-w-5xl mx-auto">
                    <div>
                        <span class="text-xs uppercase font-semibold text-gold-400 tracking-wider">Trợ lý AI Giao dịch B2B</span>
                        <h2 class="font-serif text-2xl lg:text-3xl text-neonblue-400 font-bold mt-1">Trợ lý Điều phối Tuần hoàn (AI Matchmaker)</h2>
                        <p class="text-sm text-slate-300 mt-1">Hệ thống mai mối tự động kết nối bã tràm mới ra lò với các trang trại nấm & xưởng sản xuất phân bón hữu cơ.</p>
                    </div>

                    <div class="glass-panel p-6 rounded-3xl border border-neonblue-500/40 flex flex-col md:flex-row items-center justify-between gap-4">
                        <div class="flex items-center space-x-4">
                            <div class="w-14 h-14 rounded-2xl bg-neonblue-500/20 border border-neonblue-500/30 flex items-center justify-center text-neonblue-400 shrink-0 text-2xl">
                                <i class="fa-solid fa-brain animate-pulse"></i>
                            </div>
                            <div>
                                <div class="text-sm lg:text-base font-bold text-white flex items-center">
                                    AI Đang quét toàn bộ radar Tây Ninh 
                                    <span class="ml-2 w-2.5 h-2.5 rounded-full bg-emerald-400 animate-ping"></span>
                                </div>
                                <p class="text-xs text-slate-300 mt-1">Phát hiện 2 cơ hội khớp lệnh tối ưu cho lô bã tràm <strong>LOT-TN-2026-01 (1,200kg)</strong>.</p>
                            </div>
                        </div>
                        <button onclick="simulateNewBatch()" class="px-4 py-2 bg-slate-900 text-neonblue-400 border border-neonblue-500/40 text-xs font-semibold rounded-xl hover:bg-slate-800 transition">
                            <i class="fa-solid fa-rotate mr-1"></i> Làm mới radar AI
                        </button>
                    </div>

                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                        <!-- Match Option 1 -->
                        <div class="glass-panel p-6 rounded-3xl border border-slate-700/80 space-y-4 hover:border-gold-500/50 transition flex flex-col justify-between">
                            <div class="space-y-2">
                                <div class="flex justify-between items-start">
                                    <span class="text-xs bg-emerald-500/20 text-emerald-300 px-3 py-1 rounded-full font-medium">Khớp 98% (Nấm Bào Ngư)</span>
                                    <span class="text-sm font-bold text-gold-400 font-mono">+120 Điểm Xanh</span>
                                </div>
                                <h4 class="font-serif text-lg text-white font-bold">Trang trại Nấm Sạch Tân Biên</h4>
                                <p class="text-xs text-slate-400"><i class="fa-solid fa-location-dot mr-1.5 text-neonblue-400"></i> Cách nhà máy 12km • Nhu cầu tiếp nhận: 1,500 kg/tuần</p>
                                <p class="text-xs text-slate-300 pt-1">Đơn vị chuyên nuôi trồng nấm hữu cơ bằng giá thể bã tràm chưng cất, đạt chứng nhận xuất khẩu.</p>
                            </div>
                            <div class="flex space-x-3 pt-3 border-t border-slate-800">
                                <button onclick="triggerMatchAction('Trang trại Nấm Sạch Tân Biên')" class="flex-1 py-3 bg-gradient-to-r from-gold-600 to-gold-500 text-slate-950 text-xs font-bold rounded-xl shadow-lg hover:brightness-110 transition flex items-center justify-center">
                                    <i class="fa-solid fa-handshake mr-2"></i> Khớp lệnh giao dịch ngay
                                </button>
                                <button onclick="showDetailModal('Trang trại Nấm Sạch Tân Biên')" class="px-4 py-3 bg-slate-800 text-slate-300 hover:text-white text-xs rounded-xl border border-slate-700 transition">
                                    <i class="fa-solid fa-eye text-sm"></i>
                                </button>
                            </div>
                        </div>

                        <!-- Match Option 2 -->
                        <div class="glass-panel p-6 rounded-3xl border border-slate-700/80 space-y-4 hover:border-neonblue-500/50 transition flex flex-col justify-between">
                            <div class="space-y-2">
                                <div class="flex justify-between items-start">
                                    <span class="text-xs bg-neonblue-500/20 text-neonblue-300 px-3 py-1 rounded-full font-medium">Khớp 92% (Phân vi sinh)</span>
                                    <span class="text-sm font-bold text-gold-400 font-mono">+250 Điểm Xanh</span>
                                </div>
                                <h4 class="font-serif text-lg text-white font-bold">Xưởng Phân Hữu cơ Mekong Green</h4>
                                <p class="text-xs text-slate-400"><i class="fa-solid fa-location-dot mr-1.5 text-neonblue-400"></i> Cách nhà máy 18km • Nhu cầu tiếp nhận: 3,000 kg/tuần</p>
                                <p class="text-xs text-slate-300 pt-1">Chuyên ủ phân bón vi sinh cao cấp phục vụ vùng canh tác mã sâm và lúa hữu cơ Tây Ninh.</p>
                            </div>
                            <div class="flex space-x-3 pt-3 border-t border-slate-800">
                                <button onclick="triggerMatchAction('Xưởng Phân Hữu cơ Mekong Green')" class="flex-1 py-3 bg-gradient-to-r from-neonblue-600 to-neonblue-500 text-white text-xs font-bold rounded-xl shadow-lg hover:brightness-110 transition flex items-center justify-center">
                                    <i class="fa-solid fa-handshake mr-2"></i> Khớp lệnh giao dịch ngay
                                </button>
                                <button onclick="showDetailModal('Xưởng Phân Hữu cơ Mekong Green')" class="px-4 py-3 bg-slate-800 text-slate-300 hover:text-white text-xs rounded-xl border border-slate-700 transition">
                                    <i class="fa-solid fa-eye text-sm"></i>
                                </button>
                            </div>
                        </div>
                    </div>

                    <!-- Match History Table -->
                    <div class="glass-panel p-6 rounded-3xl border border-slate-800 space-y-4">
                        <h3 class="font-serif text-base text-white font-semibold">Nhật ký Khớp lệnh B2B gần đây</h3>
                        <div class="space-y-3">
                            ${appState.matches.map(m => `
                                <div class="p-4 bg-slate-900/80 rounded-2xl border border-slate-800 flex flex-col sm:flex-row sm:items-center justify-between gap-2">
                                    <div>
                                        <h5 class="text-xs lg:text-sm font-semibold text-neonblue-400">${m.title}</h5>
                                        <p class="text-xs text-slate-300 mt-0.5">${m.desc}</p>
                                    </div>
                                    <span class="text-xs text-slate-400 shrink-0 font-mono bg-slate-950 px-3 py-1 rounded-lg border border-slate-800">${m.time}</span>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                </div>
            `;
        }

        function getRewardsViewHTML() {
            return `
                <div class="space-y-6 animate-fadeIn max-w-4xl mx-auto">
                    <div>
                        <span class="text-xs uppercase font-semibold text-gold-400 tracking-wider">Hệ sinh thái Tích điểm & Trồng rừng</span>
                        <h2 class="font-serif text-2xl lg:text-3xl text-neonblue-400 font-bold mt-1">Quỹ Đổi mới Sinh thái Tây Ninh</h2>
                        <p class="text-sm text-slate-300 mt-1">Tích lũy "Điểm Tuần Hoàn" qua mỗi giao dịch bã tràm để đổi mã ưu đãi hoặc quy đổi tài trợ trồng cây tràm con.</p>
                    </div>

                    <div class="glass-panel p-6 lg:p-8 rounded-3xl border border-gold-500/40 relative overflow-hidden bg-gradient-to-br from-slate-900 via-slate-950 to-slate-900 shadow-2xl flex flex-col md:flex-row items-center justify-between gap-6">
                        <div class="absolute -right-10 -bottom-10 w-48 h-48 bg-gold-500/10 rounded-full blur-3xl pointer-events-none"></div>
                        <div class="space-y-1">
                            <span class="text-xs text-slate-400 uppercase tracking-widest font-medium">Doanh nghiệp liên kết</span>
                            <h3 class="font-serif text-xl lg:text-2xl text-white font-bold">${appState.businessName}</h3>
                            <p class="text-xs text-slate-300">Thành viên tích cực trong Mạng lưới Xanh Tây Ninh</p>
                        </div>
                        <div class="flex flex-col items-center md:items-end bg-slate-950/80 p-5 rounded-2xl border border-slate-800">
                            <span class="text-3xl lg:text-4xl font-bold text-gold-400 font-mono">${appState.userPoints}</span>
                            <div class="text-xs text-gold-300 font-semibold mt-0.5">Điểm Tuần Hoàn Khả Dụng</div>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div class="glass-panel p-6 rounded-3xl border border-slate-800 space-y-3 flex flex-col justify-between">
                            <div>
                                <div class="w-10 h-10 rounded-xl bg-gold-500/20 flex items-center justify-center text-gold-400 mb-3 text-lg">
                                    <i class="fa-solid fa-ticket"></i>
                                </div>
                                <h4 class="font-serif text-base text-white font-bold">Đổi chiết khấu vận chuyển</h4>
                                <p class="text-xs text-slate-300 mt-1">Sử dụng 500 điểm để đổi voucher giảm 10% chi phí logistic vận chuyển lô bã tràm tiếp theo.</p>
                            </div>
                            <button onclick="redeemDiscount()" class="w-full py-3 bg-gradient-to-r from-gold-600 to-gold-500 text-slate-950 text-xs font-bold rounded-xl shadow hover:brightness-110 transition flex items-center justify-center">
                                <i class="fa-solid fa-ticket mr-2"></i> Đổi mã ngay (500 điểm)
                            </button>
                        </div>

                        <div class="glass-panel p-6 rounded-3xl border border-slate-800 space-y-3 flex flex-col justify-between">
                            <div>
                                <div class="w-10 h-10 rounded-xl bg-emerald-500/20 flex items-center justify-center text-emerald-400 mb-3 text-lg">
                                    <i class="fa-solid fa-tree"></i>
                                </div>
                                <h4 class="font-serif text-base text-white font-bold">Trồng cây tràm con phục hồi rừng</h4>
                                <p class="text-xs text-slate-300 mt-1">Sử dụng 1000 điểm để tài trợ trồng 20 cây tràm năm gân con tại VQG Lò Gò - Xa Mát, Tây Ninh.</p>
                            </div>
                            <button onclick="redeemTrees()" class="w-full py-3 bg-gradient-to-r from-emerald-600 to-emerald-500 text-white text-xs font-bold rounded-xl shadow hover:brightness-110 transition flex items-center justify-center">
                                <i class="fa-solid fa-seedling mr-2"></i> Trồng rừng ngay (1000 điểm)
                            </button>
                        </div>
                    </div>

                    <!-- Leaderboard Table -->
                    <div class="glass-panel p-6 rounded-3xl border border-slate-800 space-y-4">
                        <div class="flex justify-between items-center">
                            <h3 class="font-serif text-base text-white font-semibold">Bảng vàng Đóng góp Xanh Tây Ninh</h3>
                            <span class="text-xs text-gold-400 font-medium"><i class="fa-solid fa-trophy mr-1.5"></i>Realtime Ranking</span>
                        </div>
                        <div class="overflow-x-auto">
                            <table class="w-full text-left text-xs">
                                <thead class="bg-slate-900 text-slate-400 uppercase font-mono text-[10px]">
                                    <tr>
                                        <th class="p-3 rounded-l-xl">Hạng</th>
                                        <th class="p-3">Doanh nghiệp / Cơ sở</th>
                                        <th class="p-3">Cây tràm tài trợ</th>
                                        <th class="p-3 text-right rounded-r-xl">Điểm tuần hoàn</th>
                                    </tr>
                                </thead>
                                <tbody class="divide-y divide-slate-800/80">
                                    ${appState.leaderboard.map((item, idx) => `
                                        <tr class="hover:bg-slate-900/40 transition">
                                            <td class="p-3 font-bold">
                                                <span class="w-6 h-6 rounded-full inline-flex items-center justify-center text-xs ${idx === 0 ? 'bg-gold-500 text-slate-950 shadow' : idx === 1 ? 'bg-slate-300 text-slate-950' : idx === 2 ? 'bg-amber-700 text-white' : 'bg-slate-800 text-slate-400'}">
                                                    ${item.rank}
                                                </span>
                                            </td>
                                            <td class="p-3 font-semibold text-white">${item.name}</td>
                                            <td class="p-3 text-slate-300">${item.trees} cây con</td>
                                            <td class="p-3 text-right font-mono font-bold text-neonblue-400">${item.points} pts</td>
                                        </tr>
                                    `).join('')}
                                </tbody>
                            </table>
                        </div>
                    </div>
                </div>
            `;
        }

        function getProfileViewHTML() {
            return `
                <div class="space-y-6 animate-fadeIn max-w-3xl mx-auto">
                    <div>
                        <span class="text-xs uppercase font-semibold text-gold-400 tracking-wider">Hồ sơ Doanh nghiệp</span>
                        <h2 class="font-serif text-2xl lg:text-3xl text-neonblue-400 font-bold mt-1">Quản trị Nền tảng Niaouli Trace</h2>
                        <p class="text-sm text-slate-300 mt-1">Quản lý thông tin doanh nghiệp thành viên, xuất báo cáo hộ chiếu sinh thái ESG chuẩn hóa.</p>
                    </div>

                    <div class="glass-panel p-6 lg:p-8 rounded-3xl border border-slate-800 space-y-6 shadow-2xl">
                        <div class="flex items-center space-x-4 pb-6 border-b border-slate-800">
                            <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-neonblue-500 to-gold-500 flex items-center justify-center text-slate-950 font-bold text-2xl shadow-xl">
                                <i class="fa-solid fa-industry"></i>
                            </div>
                            <div>
                                <h3 class="text-lg lg:text-xl font-bold text-white">${appState.businessName}</h3>
                                <p class="text-xs text-slate-400 mt-0.5">Thành viên Verified • Tây Ninh Hub • Hộ chiếu Sinh thái số</p>
                            </div>
                        </div>

                        <div class="space-y-3 text-xs lg:text-sm">
                            <div class="flex justify-between py-2 border-b border-slate-800/80">
                                <span class="text-slate-400">Mã số thuế doanh nghiệp:</span>
                                <span class="text-white font-mono">39018294xx-TN</span>
                            </div>
                            <div class="flex justify-between py-2 border-b border-slate-800/80">
                                <span class="text-slate-400">Vùng nguyên liệu liên kết:</span>
                                <span class="text-neonblue-400 font-medium">Tràm Năm Gân Gò Dầu & Trảng Bàng, Tây Ninh</span>
                            </div>
                            <div class="flex justify-between py-2 border-b border-slate-800/80">
                                <span class="text-slate-400">Trạng thái Kiểm định Hộ chiếu:</span>
                                <span class="text-emerald-400 font-semibold"><i class="fa-solid fa-circle-check mr-1.5"></i>Đang hoạt động & Xác thực</span>
                            </div>
                        </div>

                        <div class="pt-2 flex flex-col sm:flex-row gap-3">
                            <button onclick="exportEcoReport()" class="flex-1 py-3 bg-gradient-to-r from-neonblue-600 to-neonblue-500 text-white text-xs lg:text-sm font-bold rounded-xl shadow-lg hover:brightness-110 transition flex items-center justify-center">
                                <i class="fa-solid fa-file-arrow-down mr-2"></i> Xuất Báo cáo Hộ chiếu & ESG (PDF)
                            </button>
                            <button onclick="resetDataStorage()" class="px-5 py-3 bg-slate-800 text-red-400 hover:bg-slate-700 text-xs lg:text-sm font-semibold rounded-xl border border-slate-700 transition flex items-center justify-center">
                                <i class="fa-solid fa-rotate-left mr-2"></i> Khôi phục dữ liệu gốc
                            </button>
                        </div>
                    </div>
                </div>
            `;
        }

        function showModal(title, desc) {
            document.getElementById('modal-title').innerText = title;
            document.getElementById('modal-desc').innerText = desc;
            document.getElementById('custom-modal').classList.remove('hidden');
        }

        function closeModal() {
            document.getElementById('custom-modal').classList.add('hidden');
        }

        function openNotificationModal() {
            showModal("Hệ thống Cảnh báo Tuần hoàn", "AI Matchmaker đã ghi nhận 2 mẻ bã tràm mới từ Gò Dầu. Đã sẵn sàng kết nối phân phối đến các đơn vị nông nghiệp tại Tây Ninh.");
        }

        function simulateNewBatch() {
            const newId = 'LOT-TN-2026-0' + (appState.batches.length + 1);
            const newBatch = {
                id: newId,
                location: 'Nhà máy Tràm Tân Châu, Tây Ninh',
                chemotype: '1,8-Cineole (71.2%) - Độ ẩm: 11.8%',
                status: 'Sẵn sàng kết nối',
                rec: 'Tối ưu làm giá thể trồng nấm hoặc ủ phân',
                kg: 1500,
                date: new Date().toISOString().split('T')[0]
            };
            appState.batches.unshift(newBatch);
            appState.totalProcessedKg += 1500;
            appState.landfillSavedTons = (appState.totalProcessedKg / 1000).toFixed(1);
            appState.co2ReducedTons = (appState.totalProcessedKg * 0.000285).toFixed(1);
            appState.userPoints += 150;
            saveState();
            renderContent();
            showModal("Thành công!", `Đã khởi tạo thành công hộ chiếu sinh thái cho lô mới: ${newId} (+1,500 kg bã tràm tuần hoàn).`);
        }

        function lookupBatch() {
            const val = document.getElementById('batch-input').value.trim();
            if(!val) {
                showModal("Lưu ý", "Vui lòng nhập mã lô bã tràm (VD: LOT-TN-2026-01) để tra cứu chỉ số.");
                return;
            }
            showModal("Tra cứu Thành công", `Đã trích xuất dữ liệu xác thực cho lô ${val} từ hệ thống kiểm định Tây Ninh. Thông số hoạt chất đạt tiêu chuẩn.`);
        }

        function scanQRModal() {
            showModal("Máy quét QR Hộ chiếu Sinh thái", "Đang kết nối camera thiết bị quét mã QR lô bã tràm... (Giả lập: Nhận diện thành công mã LOT-TN-2026-01).");
        }

        function triggerMatchAction(partnerName) {
            appState.userPoints += 200;
            appState.matches.unshift({
                id: 'm-' + Date.now(),
                title: 'Khớp lệnh B2B thành công',
                desc: `Đã kết nối giao dịch thành công với ${partnerName}.`,
                time: 'Vừa xong'
            });
            saveState();
            renderContent();
            showModal("Khớp lệnh Thành công!", `AI đã hoàn tất kết nối giao dịch với ${partnerName}! Doanh nghiệp nhận thêm +200 Điểm Tuần Hoàn.`);
        }

        function showDetailModal(partnerName) {
            showModal("Thông tin Đối tác B2B", `Chi tiết cơ sở ${partnerName}: Chuyên tiếp nhận và xử lý phụ phẩm tràm năm gân tại tỉnh Tây Ninh với công suất vận hành 50 tấn/tháng.`);
        }

        function redeemDiscount() {
            if(appState.userPoints < 500) {
                showModal("Không đủ điểm", "Bạn cần ít nhất 500 Điểm Tuần Hoàn để đổi mã ưu đãi chiết khấu này.");
                return;
            }
            appState.userPoints -= 500;
            saveState();
            renderContent();
            showModal("Đổi Mã Thành công!", "Bạn đã đổi thành công mã giảm giá 10% cho đơn hàng logistic bã tràm tiếp theo!");
        }

        function redeemTrees() {
            if(appState.userPoints < 1000) {
                showModal("Không đủ điểm", "Bạn cần ít nhất 1000 Điểm Tuần Hoàn để quy đổi tài trợ trồng cây tràm con.");
                return;
            }
            appState.userPoints -= 1000;
            saveState();
            renderContent();
            showModal("Trồng Tràm Thành công! 🌳", "Tuyệt vời! Điểm tuần hoàn của bạn đã được quy đổi thành 20 cây tràm năm gân con tài trợ cho Vườn quốc gia Lò Gò - Xa Mát, Tây Ninh.");
        }

        function exportEcoReport() {
            showModal("Xuất Báo cáo ESG", "Báo cáo hộ chiếu sinh thái và bảng cân đối sinh khối đã được biên soạn định dạng PDF sẵn sàng tải về.");
        }

        function resetDataStorage() {
            localStorage.removeItem(STORAGE_KEY);
            location.reload();
        }

        window.onload = function() {
            loadState();
            switchTab('map');
        };
    </script>
</body>
</html>
