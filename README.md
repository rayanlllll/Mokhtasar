# Mokhtasar
Smart health triage and
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>مُختصَر — المساعد التمريضي للفرز الذكي وتوجيه المسار العلاجي</title>
    
    <!-- الخطوط العربية: Cairo للعناوين و Tajawal للنصوص -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800;900&family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
    
    <!-- مكتبة Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- أيقونات Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Tajawal', 'sans-serif'],
                        heading: ['Cairo', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            50: '#f0fdfa',
                            100: '#ccfbf1',
                            500: '#14b8a6',
                            600: '#0d9488',
                            700: '#0f766e',
                            900: '#134e4a',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #f8fafc;
            -webkit-tap-highlight-color: transparent;
        }
        /* تخصيص شريط تمرير درجة الحرارة */
        input[type="range"] {
            -webkit-appearance: none;
            appearance: none;
            height: 12px;
            border-radius: 999px;
            background: linear-gradient(to left, #e11d48 0%, #f59e0b 50%, #10b981 100%);
            outline: none;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: #ffffff;
            border: 4px solid #0d9488;
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.22);
            cursor: pointer;
            transition: transform 0.15s ease;
        }
        input[type="range"]::-webkit-slider-thumb:active {
            transform: scale(1.15);
        }

        /* حركة انتقال الشاشات */
        .fade-slide {
            animation: fadeSlide 0.3s ease-out forwards;
        }
        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        /* وضع التكبير الكامل للطبيب على الآيباد */
        .doctor-fullscreen {
            position: fixed !important;
            inset: 0 !important;
            z-index: 60 !important;
            background-color: #ffffff !important;
            overflow-y: auto !important;
            padding: 1.5rem !important;
            display: flex !important;
            flex-direction: column !important;
            justify-content: center !important;
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- ===================================================================== -->
    <!-- الرأس العلوي وشريط التنقل بين الشاشات                                 -->
    <!-- ===================================================================== -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-40 shadow-sm">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- الشعار والاسم -->
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-teal-500 to-teal-700 text-white flex items-center justify-center shadow-md">
                    <i class="fa-solid fa-heart-pulse text-xl"></i>
                </div>
                <div>
                    <h1 class="font-heading font-black text-xl sm:text-2xl text-slate-900 leading-none">مُختصَر</h1>
                    <p class="text-[11px] sm:text-xs text-teal-700 font-bold mt-1">المساعد التمريضي للفرز الذكي وتوجيه المسار العلاجي</p>
                </div>
            </div>

            <!-- شريط الخطوات -->
            <nav class="flex items-center gap-1.5 bg-slate-100 p-1.5 rounded-2xl">
                <button onclick="navigateTo(1)" id="nav-step-1" class="px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-teal-600 text-white shadow-sm transition">
                    1. البيانات والأعراض
                </button>
                <button onclick="tryNavigateTo(2)" id="nav-step-2" class="px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-500 hover:text-slate-800 transition">
                    2. المسار والجرعة
                </button>
                <button onclick="tryNavigateTo(3)" id="nav-step-3" class="px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-500 hover:text-slate-800 transition">
                    3. ملخص الطبيب
                </button>
            </nav>
        </div>
    </header>

    <!-- ===================================================================== -->
    <!-- المحتوى الرئيسي                                                       -->
    <!-- ===================================================================== -->
    <main class="flex-grow max-w-5xl w-full mx-auto px-4 sm:px-6 py-5 space-y-6">

        <!-- شريط التجربة السريعة للهاكاثون (4 سيناريوهات متكاملة) -->
        <section class="bg-slate-900 text-white rounded-3xl p-4 shadow-md border border-slate-800">
            <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
                <div class="flex items-center gap-2.5">
                    <span class="px-2.5 py-1 rounded-xl bg-teal-500/20 text-teal-300 border border-teal-500/30 text-xs font-extrabold shrink-0">
                        <i class="fa-solid fa-wand-magic-sparkles ml-1"></i> عرض المحكّمين
                    </span>
                    <span class="text-xs sm:text-sm text-slate-300">اختر تجربة جاهزة لاستعراض دقة الحسابات والتوجيه الفوري:</span>
                </div>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-2">
                    <button onclick="loadPreset('adult_home')" class="px-3 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-500 active:scale-95 text-white text-xs font-bold transition text-center">
                        تجربة 1: منزل + جدول (بالغ)
                    </button>
                    <button onclick="loadPreset('child_home')" class="px-3 py-2 rounded-xl bg-teal-600 hover:bg-teal-500 active:scale-95 text-white text-xs font-bold transition text-center">
                        تجربة 2: منزل + جرعة طفل
                    </button>
                    <button onclick="loadPreset('clinic')" class="px-3 py-2 rounded-xl bg-amber-500 hover:bg-amber-400 active:scale-95 text-slate-950 text-xs font-extrabold transition text-center">
                        تجربة 3: مركز صحي + ملخص
                    </button>
                    <button onclick="loadPreset('emergency')" class="px-3 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 active:scale-95 text-white text-xs font-bold transition text-center">
                        تجربة 4: طوارئ عاجلة
                    </button>
                </div>
            </div>
        </section>

        <!-- ================================================================= -->
        <!-- الشاشة الأولى: شاشة البيانات والأعراض الموسعة                     -->
        <!-- ================================================================= -->
        <section id="screen-1" class="fade-slide space-y-6">

            <!-- 1. البطاقة الأولى: القياسات الجسدية والتاريخ الصحي -->
            <div class="bg-white rounded-3xl p-5 sm:p-6 border border-slate-200/90 shadow-sm space-y-5">
                <div class="border-b border-slate-100 pb-3">
                    <h2 class="font-heading font-extrabold text-lg sm:text-xl text-slate-900 flex items-center gap-2">
                        <i class="fa-solid fa-user-check text-teal-600"></i>
                        أولاً: القياسات الجسدية والتاريخ الصحي
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-500 mt-1">تُستخدم هذه البيانات لحساب الجرعة الدوائية المناسبة بدقة وتحديد مستوى الخطورة.</p>
                </div>

                <!-- حقول العمر والوزن والطول -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80 focus-within:border-teal-500 focus-within:bg-white transition">
                        <label for="input-age" class="block text-xs font-extrabold text-slate-700 mb-1.5">
                            العمر (بالسنوات) <span class="text-rose-600">*</span>
                        </label>
                        <div class="flex items-center gap-2">
                            <input type="number" id="input-age" min="0.5" max="120" step="0.5" placeholder="مثال: 28 أو 5" class="w-full bg-transparent font-heading font-bold text-lg text-slate-900 outline-none">
                            <span class="text-xs font-bold text-slate-400">سنة</span>
                        </div>
                        <span class="text-[11px] text-slate-400 block mt-1">للرضع أدخل كسراً مثل 0.5 (6 أشهر)</span>
                    </div>

                    <div class="bg-teal-50/50 p-3.5 rounded-2xl border-2 border-teal-200 focus-within:border-teal-600 focus-within:bg-white transition">
                        <label for="input-weight" class="block text-xs font-extrabold text-teal-900 mb-1.5">
                            الوزن (كجم) — أساسي للجرعة <span class="text-rose-600">*</span>
                        </label>
                        <div class="flex items-center gap-2">
                            <input type="number" id="input-weight" min="3" max="250" step="0.5" placeholder="مثال: 75 أو 18" class="w-full bg-transparent font-heading font-bold text-lg text-slate-900 outline-none">
                            <span class="text-xs font-bold text-teal-700">كجم</span>
                        </div>
                        <span class="text-[11px] text-teal-700 block mt-1">يُحدد بناءً عليه كمية الدواء بالملجم أو المل</span>
                    </div>

                    <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80 focus-within:border-teal-500 focus-within:bg-white transition">
                        <label for="input-height" class="block text-xs font-extrabold text-slate-700 mb-1.5">
                            الطول (سم) <span class="text-slate-400 font-normal">(اختياري)</span>
                        </label>
                        <div class="flex items-center gap-2">
                            <input type="number" id="input-height" min="45" max="230" step="1" placeholder="مثال: 175" class="w-full bg-transparent font-heading font-bold text-lg text-slate-900 outline-none">
                            <span class="text-xs font-bold text-slate-400">سم</span>
                        </div>
                        <span class="text-[11px] text-slate-400 block mt-1">يُضاف تلقائياً لبطاقة ملخص الطبيب</span>
                    </div>
                </div>

                <!-- الأمراض المزمنة وحساسية الأدوية -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-5 pt-2">
                    <div>
                        <label class="block text-xs font-extrabold text-slate-700 mb-2">
                            <i class="fa-solid fa-file-medical text-teal-600 ml-1"></i> الأمراض المزمنة:
                        </label>
                        <div id="chronic-container" class="flex flex-wrap gap-2"></div>
                    </div>

                    <div>
                        <label class="block text-xs font-extrabold text-slate-700 mb-2">
                            <i class="fa-solid fa-pills text-rose-500 ml-1"></i> حساسية من الأدوية:
                        </label>
                        <div id="allergy-container" class="flex flex-wrap gap-2"></div>
                    </div>
                </div>
            </div>

            <!-- 2. البطاقة الثانية: قائمة الأعراض الموسعة والمصنفة -->
            <div class="bg-white rounded-3xl p-5 sm:p-6 border border-slate-200/90 shadow-sm space-y-5">
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div>
                        <h2 class="font-heading font-extrabold text-lg sm:text-xl text-slate-900 flex items-center gap-2">
                            <i class="fa-solid fa-stethoscope text-teal-600"></i>
                            ثانياً: اختر الأعراض التي تشعر بها الآن
                        </h2>
                        <p class="text-xs sm:text-sm text-slate-500 mt-1">الأعراض المصنفة بدقة تضمن تقييماً سريرياً أدق وملخصاً أوضح للطبيب.</p>
                    </div>
                    <button type="button" onclick="clearAllSymptoms()" class="text-xs font-bold text-slate-400 hover:text-rose-600 px-3 py-1.5 rounded-xl bg-slate-50 hover:bg-rose-50 transition">
                        مسح الأعراض المختارة
                    </button>
                </div>

                <!-- حاوية مجموعات الأعراض -->
                <div id="categorized-symptoms-wrapper" class="space-y-6"></div>
            </div>

            <!-- 3. البطاقة الثالثة: درجة الحرارة ومدة الأعراض -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <!-- درجة الحرارة -->
                <div class="bg-white rounded-3xl p-5 sm:p-6 border border-slate-200/90 shadow-sm flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="font-heading font-extrabold text-base sm:text-lg text-slate-900 flex items-center gap-2">
                                <i class="fa-solid fa-temperature-three-quarters text-teal-600"></i>
                                درجة الحرارة الحالية
                            </h3>
                            <span id="temp-badge" class="px-3.5 py-1 rounded-xl font-heading font-black text-xl bg-teal-50 text-teal-800 border border-teal-200">
                                37.8 °C
                            </span>
                        </div>
                        <p id="temp-desc" class="text-xs font-bold text-teal-700 mb-5">ارتفاع طفيف في درجة الحرارة</p>
                    </div>

                    <div>
                        <input type="range" id="temp-slider" min="36.5" max="40.5" step="0.1" value="37.8" class="w-full mb-3" oninput="handleTempChange(this.value)">
                        <div class="flex justify-between text-[11px] font-bold text-slate-400">
                            <span>36.5° طبيعي</span>
                            <span>38.2° مرتفعة</span>
                            <span>39.5°+ خطرة</span>
                        </div>
                    </div>
                </div>

                <!-- مدة الأعراض وملاحظات إضافية -->
                <div class="bg-white rounded-3xl p-5 sm:p-6 border border-slate-200/90 shadow-sm space-y-4">
                    <div>
                        <h3 class="font-heading font-extrabold text-base sm:text-lg text-slate-900 mb-3 flex items-center gap-2">
                            <i class="fa-regular fa-clock text-teal-600"></i>
                            مدة استمرار الأعراض
                        </h3>
                        <div class="grid grid-cols-3 gap-2">
                            <button type="button" onclick="selectDuration(1, 'أقل من 24 ساعة')" id="dur-btn-1" class="p-3 rounded-2xl border-2 border-teal-600 bg-teal-50 text-teal-950 font-bold text-xs sm:text-sm text-center transition">
                                أقل من 24 ساعة
                            </button>
                            <button type="button" onclick="selectDuration(2, 'منذ يومين')" id="dur-btn-2" class="p-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm text-center transition">
                                منذ يومين
                            </button>
                            <button type="button" onclick="selectDuration(3, '3 أيام فأكثر')" id="dur-btn-3" class="p-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm text-center transition">
                                3 أيام فأكثر
                            </button>
                        </div>
                    </div>

                    <div>
                        <label for="input-notes" class="block text-xs font-extrabold text-slate-700 mb-1.5">ملاحظات إضافية (اختياري):</label>
                        <input type="text" id="input-notes" placeholder="مثال: أخذت مسكن قبل 3 ساعات، أو الأعراض تزيد ليلاً..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:border-teal-500 text-xs sm:text-sm outline-none transition">
                    </div>
                </div>
            </div>

            <!-- زر التقييم الرئيسي -->
            <div class="pt-1 pb-4">
                <button type="button" onclick="runTriageEvaluation()" class="w-full py-4 px-6 rounded-2xl bg-gradient-to-l from-teal-600 to-teal-700 hover:from-teal-500 hover:to-teal-600 active:scale-[0.99] text-white font-heading font-black text-lg sm:text-xl shadow-lg shadow-teal-600/25 flex items-center justify-center gap-3 transition">
                    <span>تقييم الحالة وتحديد المسار والجرعة</span>
                    <i class="fa-solid fa-arrow-left"></i>
                </button>
            </div>
        </section>


        <!-- ================================================================= -->
        <!-- الشاشة الثانية: المسار العلاجي، حساب الجرعة، والمنبّه الزمني       -->
        <!-- ================================================================= -->
        <section id="screen-2" class="hidden fade-slide space-y-6">
            
            <!-- شريط علوي للعودة -->
            <div class="flex items-center justify-between">
                <button type="button" onclick="navigateTo(1)" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border border-slate-200 text-slate-700 hover:text-teal-700 font-bold text-xs sm:text-sm shadow-sm transition">
                    <i class="fa-solid fa-arrow-right"></i>
                    <span>تعديل البيانات والأعراض</span>
                </button>
                <span class="text-xs font-bold text-slate-400">النتيجة التمريضية وخطة المتابعة</span>
            </div>

            <!-- بطاقة القرار الملونة (أخضر / أصفر / أحمر) -->
            <div id="decision-banner" class="rounded-3xl p-6 sm:p-7 border-2 shadow-md"></div>

            <!-- ============================================================= -->
            <!-- القسم الخاص بالحالة الخضراء: الدواء المحسوب + المنبه بالساعة  -->
            <!-- ============================================================= -->
            <div id="green-care-wrapper" class="hidden space-y-6">
                
                <!-- 1. بطاقة حساب الدواء والجرعة بالأسماء التجارية المعروفة -->
                <div id="medication-card" class="bg-white rounded-3xl p-6 border-2 border-teal-200 shadow-sm space-y-4">
                    <!-- يُملأ ديناميكياً حسب العمر والوزن والحساسية -->
                </div>

                <!-- 2. بطاقة جدول المتابعة بالساعة الفعلية + المنبه الصوتي + التصدير للتقويم -->
                <div class="bg-white rounded-3xl p-6 border border-slate-200 shadow-sm space-y-5">
                    <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
                        <div>
                            <h3 class="font-heading font-extrabold text-lg sm:text-xl text-slate-900 flex items-center gap-2">
                                <i class="fa-solid fa-bell text-amber-500"></i>
                                جدولك الزمني للمتابعة والمنبّه الصوتي
                            </h3>
                            <p class="text-xs sm:text-sm text-slate-500 mt-1">تمت جدولة المواعيد تلقائياً بناءً على ساعتك الحالية (<span id="current-clock-badge" class="font-bold text-teal-700"></span>) حتى لا تتعب في الحساب.</p>
                        </div>

                        <!-- زر اختبار صوت الجرس فوراً -->
                        <button type="button" onclick="playAlarmChime(true)" class="px-4 py-2.5 rounded-xl bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-300 font-bold text-xs sm:text-sm flex items-center justify-center gap-2 transition shrink-0">
                            <i class="fa-solid fa-volume-high text-amber-600"></i>
                            <span>تجربة صوت التنبيه</span>
                        </button>
                    </div>

                    <!-- مؤقت العد التنازلي التفاعلي داخل المتصفح -->
                    <div class="bg-slate-900 text-white rounded-2xl p-4 sm:p-5 flex flex-col sm:flex-row items-center justify-between gap-4">
                        <div class="flex items-center gap-3.5">
                            <div class="w-12 h-12 rounded-2xl bg-teal-500/20 border border-teal-400/30 text-teal-300 flex items-center justify-center text-xl shrink-0">
                                <i class="fa-solid fa-stopwatch"></i>
                            </div>
                            <div>
                                <div class="text-xs text-slate-300">الموعد القادم: <strong class="text-white">إعادة قياس درجة الحرارة</strong></div>
                                <div class="font-heading font-black text-2xl sm:text-3xl text-teal-300 tracking-wider mt-0.5" id="live-countdown">04:00:00</div>
                            </div>
                        </div>

                        <div class="flex flex-wrap items-center gap-2 w-full sm:w-auto">
                            <button type="button" onclick="simulateFastAlarm()" class="flex-1 sm:flex-none px-3.5 py-2.5 rounded-xl bg-slate-800 hover:bg-slate-700 border border-slate-700 text-xs font-bold text-slate-200 transition">
                                <i class="fa-solid fa-forward-fast ml-1 text-amber-400"></i> محاكاة رنين المنبه (5 ثوانٍ)
                            </button>
                            <button type="button" onclick="downloadCalendarICS()" class="flex-1 sm:flex-none px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-500 text-xs font-extrabold text-white shadow-md transition flex items-center justify-center gap-1.5">
                                <i class="fa-regular fa-calendar-plus"></i>
                                <span>إضافة لمنبه وتقويم الجهاز (.ics)</span>
                            </button>
                        </div>
                    </div>

                    <!-- الجدول الزمني بالساعات المحددة -->
                    <div id="exact-schedule-list" class="space-y-3"></div>
                </div>
            </div>

            <!-- ============================================================= -->
            <!-- القسم الخاص بالحالتين الصفراء والحمراء: الخرائط والوجهة الأقرب -->
            <!-- ============================================================= -->
            <div id="maps-wrapper" class="hidden bg-white rounded-3xl p-6 border border-slate-200 shadow-sm space-y-5">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
                    <div>
                        <h3 id="maps-heading" class="font-heading font-extrabold text-lg sm:text-xl text-slate-900 flex items-center gap-2"></h3>
                        <p id="maps-subtext" class="text-xs sm:text-sm text-slate-500 mt-1"></p>
                    </div>
                    <button type="button" onclick="detectUserGPS()" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-teal-50 text-slate-800 hover:text-teal-800 border border-slate-200 text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition">
                        <i class="fa-solid fa-location-crosshairs text-teal-600"></i>
                        <span id="gps-label">تحديد موقعي بدقة (GPS)</span>
                    </button>
                </div>

                <div id="gps-info-banner" class="bg-slate-50 rounded-2xl p-3.5 text-xs sm:text-sm text-slate-600 border border-slate-200/80 flex items-center gap-2.5">
                    <i class="fa-solid fa-circle-info text-teal-600"></i>
                    <span>الأزرار أدناه تفتح الخريطة وتوجهك مباشرة إلى أقرب منشأة صحية حول موقعك الحالي.</span>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                    <a id="btn-google-maps" href="#" target="_blank" rel="noopener noreferrer" class="p-4 rounded-2xl bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white flex items-center justify-between shadow-md transition">
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-xl bg-white/15 flex items-center justify-center text-xl">
                                <i class="fa-solid fa-map-location-dot"></i>
                            </div>
                            <div>
                                <div class="font-heading font-extrabold text-sm sm:text-base" id="gmaps-btn-title">فتح في خرائط جوجل</div>
                                <div class="text-xs text-blue-100">عرض المسار والوقت المتوقع للوصول</div>
                            </div>
                        </div>
                        <i class="fa-solid fa-arrow-up-left-from-square opacity-80"></i>
                    </a>

                    <a id="btn-apple-maps" href="#" target="_blank" rel="noopener noreferrer" class="p-4 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-[0.99] text-white flex items-center justify-between shadow-md transition">
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-xl bg-white/15 flex items-center justify-center text-xl">
                                <i class="fa-brands fa-apple"></i>
                            </div>
                            <div>
                                <div class="font-heading font-extrabold text-sm sm:text-base" id="amaps-btn-title">فتح في خرائط أبل</div>
                                <div class="text-xs text-slate-300">مُحسّن لأجهزة الآيباد والآيفون</div>
                            </div>
                        </div>
                        <i class="fa-solid fa-arrow-up-left-from-square opacity-80"></i>
                    </a>
                </div>

                <!-- أرقام الطوارئ والاستشارات في الحالة الحمراء -->
                <div id="er-contacts-box" class="hidden grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
                    <a href="tel:997" class="py-3.5 px-5 rounded-2xl bg-rose-600 hover:bg-rose-700 text-white font-heading font-extrabold text-base flex items-center justify-center gap-2.5 shadow-lg animate-pulse">
                        <i class="fa-solid fa-truck-medical"></i>
                        <span>اتصال عاجل بالإسعاف (997)</span>
                    </a>
                    <a href="tel:937" class="py-3.5 px-5 rounded-2xl bg-slate-800 hover:bg-slate-700 text-white font-heading font-bold text-base flex items-center justify-center gap-2.5">
                        <i class="fa-solid fa-headset text-teal-400"></i>
                        <span>استشارة طبية عاجلة (937)</span>
                    </a>
                </div>
            </div>

            <!-- زر الانتقال للشاشة الثالثة (ملخص الطبيب) -->
            <div class="pt-1 pb-4">
                <button type="button" onclick="navigateTo(3)" class="w-full py-4 px-6 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-[0.99] text-white font-heading font-black text-lg sm:text-xl shadow-lg flex items-center justify-center gap-3 transition">
                    <i class="fa-solid fa-clipboard-user text-teal-400"></i>
                    <span>عرض بطاقة الملخص الجاهزة للطبيب</span>
                    <i class="fa-solid fa-arrow-left"></i>
                </button>
            </div>
        </section>


        <!-- ================================================================= -->
        <!-- الشاشة الثالثة: بطاقة الملخص السريري للطبيب / ممرض الفرز           -->
        <!-- ================================================================= -->
        <section id="screen-3" class="hidden fade-slide space-y-6">
            
            <div class="flex flex-wrap items-center justify-between gap-3">
                <button type="button" onclick="navigateTo(2)" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border border-slate-200 text-slate-700 hover:text-teal-700 font-bold text-xs sm:text-sm shadow-sm transition">
                    <i class="fa-solid fa-arrow-right"></i>
                    <span>العودة للمسار العلاجي</span>
                </button>

                <button type="button" onclick="toggleDoctorFullscreen()" class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-xs sm:text-sm shadow-sm transition">
                    <i class="fa-solid fa-expand"></i>
                    <span>تكبير البطاقة لعرضها للطبيب</span>
                </button>
            </div>

            <!-- غلاف البطاقة القابل للتكبير الكامل -->
            <div id="doctor-card-wrapper">
                <div class="bg-white rounded-3xl border-2 border-slate-300 shadow-xl overflow-hidden max-w-3xl mx-auto">
                    
                    <!-- ترويسة البطاقة الطبية -->
                    <div class="bg-slate-900 text-white p-5 sm:p-6 flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-11 h-11 rounded-2xl bg-teal-500 text-slate-950 flex items-center justify-center text-xl font-black">
                                <i class="fa-solid fa-notes-medical"></i>
                            </div>
                            <div>
                                <h2 class="font-heading font-black text-lg sm:text-xl">مُختصَر — بطاقة ملخص الحالة السريرية</h2>
                                <p class="text-xs text-slate-300">ملخص فرز تمريضي منظم لتسريع التقييم الطبي</p>
                            </div>
                        </div>
                        <div id="doc-timestamp" class="text-left text-xs text-slate-300 font-mono"></div>
                    </div>

                    <!-- شريط الأولوية -->
                    <div id="doc-priority-bar" class="px-6 py-3.5 font-heading font-extrabold text-base sm:text-lg flex items-center justify-between border-b"></div>

                    <!-- محتوى الملخص الطبي -->
                    <div class="p-5 sm:p-6 space-y-5">
                        
                        <!-- القياسات الحيوية والجسدية -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 bg-slate-50 p-4 rounded-2xl border border-slate-200/80">
                            <div>
                                <span class="block text-[11px] font-bold text-slate-400">درجة الحرارة</span>
                                <span id="doc-temp" class="font-heading font-black text-xl text-slate-900">37.8 °C</span>
                            </div>
                            <div>
                                <span class="block text-[11px] font-bold text-slate-400">العمر والوزن</span>
                                <span id="doc-age-weight" class="font-heading font-extrabold text-base text-slate-900">28 سنة / 75 كجم</span>
                            </div>
                            <div>
                                <span class="block text-[11px] font-bold text-slate-400">الطول ومؤشر الكتلة</span>
                                <span id="doc-height-bmi" class="font-heading font-bold text-sm text-slate-800">175 سم (BMI 24.5)</span>
                            </div>
                            <div>
                                <span class="block text-[11px] font-bold text-slate-400">مدة الأعراض</span>
                                <span id="doc-duration" class="font-heading font-bold text-sm text-slate-900">أقل من 24 ساعة</span>
                            </div>
                        </div>

                        <!-- الأعراض المبلّغ عنها -->
                        <div>
                            <h4 class="text-xs font-extrabold text-slate-400 mb-2">الشكوى الرئيسية والأعراض المسجلة:</h4>
                            <div id="doc-symptoms-list" class="flex flex-wrap gap-2"></div>
                        </div>

                        <!-- الأمراض المزمنة والحساسية -->
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">
                                <span class="block text-[11px] font-extrabold text-slate-400 mb-1">الأمراض المزمنة:</span>
                                <span id="doc-chronic" class="font-bold text-sm text-slate-900">لا يوجد</span>
                            </div>
                            <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">
                                <span class="block text-[11px] font-extrabold text-slate-400 mb-1">حساسية الأدوية:</span>
                                <span id="doc-allergies" class="font-bold text-sm text-rose-700">لا يوجد</span>
                            </div>
                        </div>

                        <!-- الإجراء المنزلي / الملاحظات -->
                        <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200/70">
                            <span class="block text-[11px] font-extrabold text-slate-400 mb-1">ملاحظات المريض / الإجراء الأولي:</span>
                            <p id="doc-notes" class="text-sm text-slate-800 font-medium">لا توجد ملاحظات إضافية</p>
                        </div>

                        <!-- تنويه سريري -->
                        <div class="pt-2 border-t border-slate-100 text-[11px] text-slate-500 flex items-center gap-2">
                            <i class="fa-solid fa-shield-halved text-teal-600"></i>
                            <span>تم توليد هذه البطاقة لتسهيل التواصل السريري واختصار وقت الفرز، ولا تغني عن الفحص الطبي المباشر.</span>
                        </div>
                    </div>
                </div>

                <!-- زر الخروج من وضع التكبير -->
                <div id="exit-fullscreen-box" class="hidden mt-5 text-center">
                    <button type="button" onclick="toggleDoctorFullscreen()" class="px-6 py-3 rounded-2xl bg-slate-900 text-white font-bold text-sm shadow-lg">
                        <i class="fa-solid fa-compress ml-2"></i> إغلاق وضع التكبير
                    </button>
                </div>
            </div>

            <!-- أزرار النسخ وإعادة البدء -->
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5 max-w-3xl mx-auto pt-2 pb-6">
                <button type="button" onclick="copySummaryToClipboard()" class="py-3.5 px-5 rounded-2xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-base flex items-center justify-center gap-2 shadow-md transition">
                    <i class="fa-regular fa-copy"></i>
                    <span>نسخ الملخص الطبي كنص</span>
                </button>
                <button type="button" onclick="resetEntireApp()" class="py-3.5 px-5 rounded-2xl bg-white hover:bg-slate-100 border border-slate-300 text-slate-700 font-bold text-base flex items-center justify-center gap-2 transition">
                    <i class="fa-solid fa-rotate-right"></i>
                    <span>بدء تقييم لمريض جديد</span>
                </button>
            </div>
        </section>

    </main>

    <!-- إشعار منبثق (Toast) بديل لـ alert() -->
    <div id="toast-notification" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden">
        <div class="bg-slate-900 text-white px-5 py-3.5 rounded-2xl shadow-2xl border border-slate-700 flex items-center gap-3 text-sm font-bold">
            <i id="toast-icon" class="fa-solid fa-circle-check text-teal-400 text-lg"></i>
            <span id="toast-text">تم بنجاح</span>
        </div>
    </div>

    <!-- تذييل الصفحة -->
    <footer class="bg-white border-t border-slate-200 py-4 px-4 mt-auto">
        <div class="max-w-5xl mx-auto text-center text-xs text-slate-500">
            <strong class="text-teal-700">تنويه طبي:</strong> تطبيق "مُختصَر" أداة مساعدة للفرز الأولي والتثقيف الصحي، ولا يُعد بديلاً عن التشخيص الطبي أو استشارة الطبيب والصيدلي.
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- البرمجة والمنطق التمريضي وحساب الجرعات والصوت (JavaScript)            -->
    <!-- ===================================================================== -->
    <script>
        // 1. قائمة الأعراض الموسعة والمصنفة إلى 5 مجموعات سريرية
        const SYMPTOM_CATEGORIES = [
            {
                title: 'أعراض عامة وحرارية',
                icon: 'fa-temperature-high',
                items: [
                    { id: 'fever', label: 'ارتفاع الحرارة', redFlag: false },
                    { id: 'chills', label: 'قشعريرة أو تعرق', redFlag: false },
                    { id: 'fatigue', label: 'إرهاق وخمول عام', redFlag: false },
                    { id: 'body_aches', label: 'آلام الجسم والمفاصل', redFlag: false }
                ]
            },
            {
                title: 'أعراض تنفسية وحلق',
                icon: 'fa-lungs',
                items: [
                    { id: 'sore_throat', label: 'ألم أو احتقان الحلق', redFlag: false },
                    { id: 'dry_cough', label: 'كحة جافة', redFlag: false },
                    { id: 'wet_cough', label: 'كحة ببلغم', redFlag: false },
                    { id: 'runny_nose', label: 'سيلان أو احتقان الأنف', redFlag: false },
                    { id: 'dyspnea', label: 'ضيق أو صعوبة في التنفس', redFlag: true }
                ]
            },
            {
                title: 'أعراض عصبية ورأس',
                icon: 'fa-head-side-virus',
                items: [
                    { id: 'headache', label: 'صداع', redFlag: false },
                    { id: 'dizziness', label: 'دوخة أو دوران', redFlag: false },
                    { id: 'confusion', label: 'تشوش ذهني أو نعاس شديد', redFlag: true }
                ]
            },
            {
                title: 'أعراض هضمية',
                icon: 'fa-stomach',
                items: [
                    { id: 'nausea', label: 'غثيان', redFlag: false },
                    { id: 'vomiting', label: 'قيء مستمر', redFlag: false },
                    { id: 'diarrhea', label: 'إسهال', redFlag: false },
                    { id: 'abdominal_pain', label: 'ألم في البطن', redFlag: false },
                    { id: 'loss_appetite', label: 'فقدان الشهية', redFlag: false }
                ]
            },
            {
                title: 'أعراض صدرية وقلبية (علامات إنذار)',
                icon: 'fa-heart-crack',
                items: [
                    { id: 'chest_pain', label: 'ألم أو ضغط في الصدر', redFlag: true },
                    { id: 'palpitations', label: 'خفقان سريع أو غير منتظم', redFlag: true }
                ]
            }
        ];

        // 2. قائمة الأمراض المزمنة وحساسية الأدوية
        const CHRONIC_OPTIONS = [
            { id: 'none', label: 'لا يوجد' },
            { id: 'diabetes', label: 'السكري' },
            { id: 'hypertension', label: 'ارتفاع الضغط' },
            { id: 'asthma', label: 'الربو' },
            { id: 'heart', label: 'أمراض القلب' },
            { id: 'liver_kidney', label: 'أمراض الكلى أو الكبد' }
        ];

        const ALLERGY_OPTIONS = [
            { id: 'none', label: 'لا يوجد' },
            { id: 'paracetamol', label: 'حساسية من الباراسيتامول' },
            { id: 'nsaids', label: 'حساسية من المسكنات / البروفين' }
        ];

        // 3. حالة التطبيق (Application State)
        let state = {
            age: null,
            weight: null,
            height: null,
            chronic: ['none'],
            allergies: ['none'],
            symptoms: [],
            temperature: 37.8,
            durationDays: 1,
            durationText: 'أقل من 24 ساعة',
            notes: '',
            triageLevel: null, // 'green' | 'yellow' | 'red'
            triageReason: '',
            calculatedDoseInfo: null,
            scheduleItems: [],
            userCoords: null,
            countdownSeconds: 4 * 3600,
            countdownInterval: null
        };

        // تهيئة الواجهة عند التحميل
        window.onload = function() {
            renderChronicChips();
            renderAllergyChips();
            renderCategorizedSymptoms();
            handleTempChange(37.8);
        };

        // عرض الإشعارات اللطيفة بدلاً من alert
        function notify(message, type = 'success') {
            const box = document.getElementById('toast-notification');
            const text = document.getElementById('toast-text');
            const icon = document.getElementById('toast-icon');

            text.textContent = message;
            if (type === 'warning') {
                icon.className = 'fa-solid fa-triangle-exclamation text-amber-400 text-lg';
            } else if (type === 'alarm') {
                icon.className = 'fa-solid fa-bell text-amber-400 text-lg animate-bounce';
            } else {
                icon.className = 'fa-solid fa-circle-check text-teal-400 text-lg';
            }

            box.classList.remove('hidden');
            clearTimeout(window.toastTimeout);
            window.toastTimeout = setTimeout(() => box.classList.add('hidden'), 4000);
        }

        // رسم خيارات الأمراض المزمنة
        function renderChronicChips() {
            const container = document.getElementById('chronic-container');
            container.innerHTML = CHRONIC_OPTIONS.map(opt => {
                const active = state.chronic.includes(opt.id);
                const cls = active
                    ? 'px-3.5 py-2 rounded-xl border-2 border-teal-600 bg-teal-600 text-white font-bold text-xs transition cursor-pointer'
                    : 'px-3.5 py-2 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-white text-slate-700 font-medium text-xs transition cursor-pointer';
                return `<button type="button" onclick="toggleChip('chronic', '${opt.id}')" class="${cls}">${opt.label}</button>`;
            }).join('');
        }

        // رسم خيارات حساسية الأدوية
        function renderAllergyChips() {
            const container = document.getElementById('allergy-container');
            container.innerHTML = ALLERGY_OPTIONS.map(opt => {
                const active = state.allergies.includes(opt.id);
                const cls = active
                    ? 'px-3.5 py-2 rounded-xl border-2 border-rose-600 bg-rose-600 text-white font-bold text-xs transition cursor-pointer'
                    : 'px-3.5 py-2 rounded-xl border-2 border-slate-200 bg-slate-50 hover:bg-white text-slate-700 font-medium text-xs transition cursor-pointer';
                return `<button type="button" onclick="toggleChip('allergies', '${opt.id}')" class="${cls}">${opt.label}</button>`;
            }).join('');
        }

        function toggleChip(group, id) {
            if (id === 'none') {
                state[group] = ['none'];
            } else {
                state[group] = state[group].filter(x => x !== 'none');
                const idx = state[group].indexOf(id);
                if (idx > -1) state[group].splice(idx, 1);
                else state[group].push(id);
                if (state[group].length === 0) state[group] = ['none'];
            }
            if (group === 'chronic') renderChronicChips();
            else renderAllergyChips();
        }

        // رسم قائمة الأعراض الموسعة والمصنفة
        function renderCategorizedSymptoms() {
            const wrapper = document.getElementById('categorized-symptoms-wrapper');
            wrapper.innerHTML = SYMPTOM_CATEGORIES.map(cat => {
                const buttonsHTML = cat.items.map(item => {
                    const selected = state.symptoms.includes(item.id);
                    let cls = 'p-3.5 rounded-2xl border-2 text-right flex items-center justify-between gap-2 transition active:scale-95 cursor-pointer select-none ';
                    if (selected) {
                        cls += item.redFlag
                            ? 'border-rose-600 bg-rose-50 text-rose-950 font-extrabold shadow-sm'
                            : 'border-teal-600 bg-teal-50 text-teal-950 font-bold shadow-sm';
                    } else {
                        cls += 'border-slate-200 bg-white hover:border-slate-300 text-slate-700 font-medium';
                    }

                    return `
                        <div onclick="toggleSymptom('${item.id}')" class="${cls}">
                            <span class="text-xs sm:text-sm">${item.label}</span>
                            ${item.redFlag 
                                ? '<span class="px-2 py-0.5 rounded-lg bg-rose-100 text-rose-700 text-[10px] font-extrabold shrink-0">علامة خطورة</span>' 
                                : (selected ? '<i class="fa-solid fa-circle-check text-teal-600"></i>' : '')}
                        </div>
                    `;
                }).join('');

                return `
                    <div>
                        <h3 class="font-heading font-bold text-sm sm:text-base text-slate-800 mb-2.5 flex items-center gap-2">
                            <i class="fa-solid ${cat.icon} text-teal-600 w-5 text-center"></i>
                            <span>${cat.title}</span>
                        </h3>
                        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5">
                            ${buttonsHTML}
                        </div>
                    </div>
                `;
            }).join('');
        }

        function toggleSymptom(id) {
            const idx = state.symptoms.indexOf(id);
            if (idx > -1) state.symptoms.splice(idx, 1);
            else state.symptoms.push(id);
            renderCategorizedSymptoms();
        }

        function clearAllSymptoms() {
            state.symptoms = [];
            renderCategorizedSymptoms();
        }

        // تحديث درجة الحرارة
        function handleTempChange(val) {
            const t = parseFloat(val);
            state.temperature = t;
            const badge = document.getElementById('temp-badge');
            const desc = document.getElementById('temp-desc');

            badge.textContent = `${t.toFixed(1)} °C`;
            if (t >= 39.5) {
                badge.className = 'px-3.5 py-1 rounded-xl font-heading font-black text-xl bg-rose-100 text-rose-800 border border-rose-300';
                desc.textContent = 'ارتفاع شديد في الحرارة (تتطلب طوارئ عاجلة)';
                desc.className = 'text-xs font-extrabold text-rose-600 mb-5';
            } else if (t >= 38.2) {
                badge.className = 'px-3.5 py-1 rounded-xl font-heading font-black text-xl bg-amber-100 text-amber-900 border border-amber-300';
                desc.textContent = 'حرارة مرتفعة (يُنصح بمراجعة المركز الصحي)';
                desc.className = 'text-xs font-bold text-amber-700 mb-5';
            } else if (t >= 37.6) {
                badge.className = 'px-3.5 py-1 rounded-xl font-heading font-black text-xl bg-teal-50 text-teal-800 border border-teal-200';
                desc.textContent = 'ارتفاع طفيف في درجة الحرارة (مناسب للمتابعة المنزلية)';
                desc.className = 'text-xs font-bold text-teal-700 mb-5';
            } else {
                badge.className = 'px-3.5 py-1 rounded-xl font-heading font-black text-xl bg-emerald-50 text-emerald-700 border border-emerald-200';
                desc.textContent = 'درجة حرارة طبيعية';
                desc.className = 'text-xs font-medium text-slate-500 mb-5';
            }
        }

        function selectDuration(days, text) {
            state.durationDays = days;
            state.durationText = text;
            [1, 2, 3].forEach(d => {
                const btn = document.getElementById(`dur-btn-${d}`);
                btn.className = (d === days)
                    ? 'p-3 rounded-2xl border-2 border-teal-600 bg-teal-50 text-teal-950 font-bold text-xs sm:text-sm text-center transition'
                    : 'p-3 rounded-2xl border-2 border-slate-200 bg-white text-slate-700 font-bold text-xs sm:text-sm text-center transition';
            });
        }

        // تعبئة السيناريوهات الجاهزة للهاكاثون
        function loadPreset(presetName) {
            if (presetName === 'adult_home') {
                document.getElementById('input-age').value = 28;
                document.getElementById('input-weight').value = 75;
                document.getElementById('input-height').value = 175;
                state.chronic = ['none'];
                state.allergies = ['none'];
                state.symptoms = ['headache', 'fatigue', 'sore_throat'];
                document.getElementById('temp-slider').value = 37.9;
                handleTempChange(37.9);
                selectDuration(1, 'أقل من 24 ساعة');
                document.getElementById('input-notes').value = 'صداع خفيف وحرارة 37.9 منذ ساعتين.';
            } else if (presetName === 'child_home') {
                document.getElementById('input-age').value = 5;
                document.getElementById('input-weight').value = 18;
                document.getElementById('input-height').value = 110;
                state.chronic = ['none'];
                state.allergies = ['none'];
                state.symptoms = ['fever', 'sore_throat', 'runny_nose'];
                document.getElementById('temp-slider').value = 38.0;
                handleTempChange(38.0);
                selectDuration(1, 'أقل من 24 ساعة');
                document.getElementById('input-notes').value = 'طفل عمره 5 سنوات، نشاطه جيد ويشرب السوائل.';
            } else if (presetName === 'clinic') {
                document.getElementById('input-age').value = 45;
                document.getElementById('input-weight').value = 82;
                document.getElementById('input-height').value = 172;
                state.chronic = ['diabetes'];
                state.allergies = ['none'];
                state.symptoms = ['fever', 'wet_cough', 'body_aches'];
                document.getElementById('temp-slider').value = 38.8;
                handleTempChange(38.8);
                selectDuration(3, '3 أيام فأكثر');
                document.getElementById('input-notes').value = 'كحة مع بلغم وحرارة مستمرة منذ 3 أيام.';
            } else if (presetName === 'emergency') {
                document.getElementById('input-age').value = 62;
                document.getElementById('input-weight').value = 88;
                document.getElementById('input-height').value = 170;
                state.chronic = ['hypertension', 'heart'];
                state.allergies = ['none'];
                state.symptoms = ['chest_pain', 'dyspnea', 'dizziness'];
                document.getElementById('temp-slider').value = 39.6;
                handleTempChange(39.6);
                selectDuration(1, 'أقل من 24 ساعة');
                document.getElementById('input-notes').value = 'ألم ضاغط في الصدر مع ضيق تنفس مفاجئ.';
            }

            renderChronicChips();
            renderAllergyChips();
            renderCategorizedSymptoms();
            runTriageEvaluation();
        }

        // الحصول على بيانات العرض من المعرف
        function getSymptomObj(id) {
            for (const cat of SYMPTOM_CATEGORIES) {
                const found = cat.items.find(i => i.id === id);
                if (found) return found;
            }
            return null;
        }

        // =====================================================================
        // التقييم التمريضي وحساب الجرعات الدوائية (Triage + Dosage Engine)
        // =====================================================================
        function runTriageEvaluation() {
            const ageVal = parseFloat(document.getElementById('input-age').value);
            const weightVal = parseFloat(document.getElementById('input-weight').value);
            const heightVal = parseFloat(document.getElementById('input-height').value);

            if (isNaN(ageVal) || ageVal <= 0) {
                notify('يرجى إدخال العمر بشكل صحيح لحساب الجرعة وتقييم الحالة', 'warning');
                document.getElementById('input-age').focus();
                return;
            }
            if (isNaN(weightVal) || weightVal < 3) {
                notify('يرجى إدخال الوزن بالكيلوجرام لحساب الجرعة الدوائية بدقة', 'warning');
                document.getElementById('input-weight').focus();
                return;
            }
            if (state.symptoms.length === 0 && state.temperature < 37.6) {
                notify('يرجى اختيار عرض واحد على الأقل لتقييم الحالة', 'warning');
                return;
            }

            state.age = ageVal;
            state.weight = weightVal;
            state.height = isNaN(heightVal) ? null : heightVal;
            state.notes = document.getElementById('input-notes').value.trim();

            const redFlagSymptoms = state.symptoms.map(getSymptomObj).filter(s => s && s.redFlag);
            const hasChronic = !state.chronic.includes('none');

            // 1. قواعد الفرز اللوني
            if (redFlagSymptoms.length > 0) {
                state.triageLevel = 'red';
                const names = redFlagSymptoms.map(s => s.label).join('، ');
                state.triageReason = `تم رصد علامات خطورة سريرية (${names}) تستوجب التوجه الفوري إلى قسم الطوارئ دون تأخير.`;
            } else if (state.temperature >= 39.5 || (state.age < 1 && state.temperature >= 38.0)) {
                state.triageLevel = 'red';
                state.triageReason = `ارتفاع حرارة يستدعي تقييماً طبياً عاجلاً في الطوارئ (${state.temperature.toFixed(1)}°C لعمر ${state.age} سنة).`;
            } else if (state.temperature >= 38.2 || state.durationDays >= 3 || state.symptoms.includes('vomiting')) {
                state.triageLevel = 'yellow';
                state.triageReason = `الأعراض المسجلة أو درجة الحرارة (${state.temperature.toFixed(1)}°C) تستدعي فحصاً سريرياً في أقرب مركز رعاية صحية أولية لتجنب المضاعفات.`;
            } else if (hasChronic && state.symptoms.length >= 2) {
                state.triageLevel = 'yellow';
                state.triageReason = `وجود أمراض مزمنة مصاحبة للأعراض يستدعي مراجعة أقرب مركز صحي للاطمئنان.`;
            } else {
                state.triageLevel = 'green';
                state.triageReason = `الأعراض خفيفة ولا توجد علامات خطورة؛ يمكنك البدء بالعلاج المنزلي الآمن وتجنب عدوى المستشفيات.`;
            }

            // 2. حساب الجرعة الدوائية الاسترشادية (باراسيتامول / فيفادول / أدول)
            calculateMedicationDosage();

            // 3. بناء جدول المواعيد بالساعة الفعلية
            buildExactTimeSchedule();

            // 4. تحديث الشاشتين 2 و 3
            renderScreen2();
            renderScreen3();
            navigateTo(2);
        }

        // حساب الجرعة الدقيقة لـ الباراسيتامول (فيفادول / أدول / بنادول)
        function calculateMedicationDosage() {
            const hasParacetamolAllergy = state.allergies.includes('paracetamol');
            const hasLiverKidney = state.chronic.includes('liver_kidney');
            const needsFeverPainMed = state.temperature >= 37.6 || state.symptoms.some(s => ['headache', 'sore_throat', 'body_aches', 'fever'].includes(s));

            if (!needsFeverPainMed) {
                state.calculatedDoseInfo = {
                    status: 'not_needed',
                    title: 'لا حاجة لخافض حرارة أو مسكن حالياً',
                    message: 'درجة حرارتك طبيعية ولا توجد آلام تستدعي الدواء؛ يكفي الالتزام بالراحة والسوائل الدافئة.'
                };
                return;
            }

            if (hasParacetamolAllergy || hasLiverKidney) {
                state.calculatedDoseInfo = {
                    status: 'contraindicated',
                    title: 'تنبيه أمان دوائي: استشر الطبيب أو الصيدلي قبل تناول المسكن',
                    message: hasParacetamolAllergy
                        ? 'سجّلت وجود حساسية من الباراسيتامول (فيفادول/أدول)، لذا يمنع تناوله ويجب مراجعة الصيدلي لاختيار بديل آمن.'
                        : 'سجّلت وجود مشاكل في الكبد أو الكلى، مما يتطلب تحديد الجرعة بواسطة الطبيب أو الصيدلي.'
                };
                return;
            }

            // الحساب الطبي لجرعة الباراسيتامول: 15 ملجم لكل كجم للأطفال، و 500-1000 ملجم للبالغين (>= 50 كجم)
            if (state.age < 12 || state.weight < 45) {
                // جرعة الأطفال (15 mg/kg لكل جرعة، بحد أقصى 500 ملجم للجرعة الواحدة)
                const doseMg = Math.min(Math.round(state.weight * 15), 500);
                // حساب كمية الشراب بتركيز 120 ملجم / 5 مل (المعياري للأطفال)
                const ml120 = ((doseMg / 120) * 5).toFixed(1);
                // حساب كمية الشراب بتركيز 250 ملجم / 5 مل (للأطفال الأكبر)
                const ml250 = ((doseMg / 250) * 5).toFixed(1);

                state.calculatedDoseInfo = {
                    status: 'child_syrup',
                    genericName: 'باراسيتامول (Paracetamol)',
                    brands: 'فيفادول شراب (Fevadol) • أدول شراب (Adol) • بنادول للأطفال',
                    form: 'شراب (معلّق فموي للأطفال)',
                    doseMg: `${doseMg} ملجم في الجرعة الواحدة`,
                    practicalInstruction: state.weight >= 16
                        ? `أعطِ الطفل <strong>${ml120} مل</strong> من شراب تركيز (120 ملجم/5 مل) <strong>أو ${ml250} مل</strong> من شراب تركيز (250 ملجم/5 مل) باستخدام المعيار المدرّج.`
                        : `أعطِ الطفل <strong>${ml120} مل</strong> من شراب تركيز (120 ملجم/5 مل) باستخدام الإبرة المعيارية المرفقة مع الدواء.`,
                    frequency: 'تُكرر كل 6 ساعات عند ارتفاع الحرارة أو الألم (بحد أقصى 4 مرات خلال 24 ساعة).'
                };
            } else {
                // جرعة البالغين والمراهقين (>= 45 كجم)
                const isHeavyAdult = state.weight >= 65;
                const tabletCount = isHeavyAdult ? 'حبتين (1000 ملجم)' : 'حبة واحدة (500 ملجم)';

                state.calculatedDoseInfo = {
                    status: 'adult_tablets',
                    genericName: 'باراسيتامول (Paracetamol)',
                    brands: 'فيفادول (Fevadol 500mg) • أدول (Adol 500mg) • بنادول الأزرق (Panadol)',
                    form: 'حبوب / أقراص عيار 500 ملجم',
                    doseMg: tabletCount,
                    practicalInstruction: `تناول <strong>${tabletCount}</strong> مع كوب كامل من الماء بعد الأكل أو على معدة فارغة عند اللزوم.`,
                    frequency: 'تُكرر كل 6 ساعات عند استمرار الحرارة أو الصداع (بحد أقصى 8 حبات / 4000 ملجم خلال 24 ساعة).'
                };
            }
        }

        // تنسيق الوقت بصيغة عربية واضحة (مثلاً 4:00 م)
        function formatArabicTime(dateObj) {
            let hours = dateObj.getHours();
            const minutes = dateObj.getMinutes().toString().padStart(2, '0');
            const period = hours >= 12 ? 'م' : 'ص';
            hours = hours % 12;
            hours = hours ? hours : 12;
            return `${hours}:${minutes} ${period}`;
        }

        // توليد جدول المواعيد بالساعة الفعلية للمريض
        function buildExactTimeSchedule() {
            const now = new Date();
            const tPlus2h = new Date(now.getTime() + 2 * 60 * 60 * 1000);
            const tPlus4h = new Date(now.getTime() + 4 * 60 * 60 * 1000);
            const tPlus6h = new Date(now.getTime() + 6 * 60 * 60 * 1000);

            document.getElementById('current-clock-badge').textContent = formatArabicTime(now);

            const medShort = (state.calculatedDoseInfo && (state.calculatedDoseInfo.status === 'adult_tablets' || state.calculatedDoseInfo.status === 'child_syrup'))
                ? `تناول الجرعة الأولى من ${state.calculatedDoseInfo.brands.split('•')[0].trim()} (${state.calculatedDoseInfo.doseMg})`
                : 'البدء بالراحة التامة وشرب كوب كبير من الماء والسوائل الدافئة';

            state.scheduleItems = [
                {
                    timeObj: now,
                    timeStr: `الآن (${formatArabicTime(now)})`,
                    badge: 'الخطوة 1',
                    badgeColor: 'bg-teal-600 text-white',
                    title: medShort,
                    desc: 'مع تهوية الغرفة وارتداء ملابس خفيفة.'
                },
                {
                    timeObj: tPlus2h,
                    timeStr: `الساعة ${formatArabicTime(tPlus2h)}`,
                    badge: 'بعد ساعتين',
                    badgeColor: 'bg-sky-100 text-sky-900',
                    title: 'شرب سوائل دافئة أو ماء لتعويض الجسم',
                    desc: 'الترطيب المستمر يسرّع التعافي ويمنع الجفاف الناتج عن الحرارة.'
                },
                {
                    timeObj: tPlus4h,
                    timeStr: `الساعة ${formatArabicTime(tPlus4h)}`,
                    badge: 'موعد الفحص',
                    badgeColor: 'bg-amber-500 text-slate-950',
                    title: 'إعادة قياس درجة الحرارة وتقييم الأعراض',
                    desc: 'إذا ارتفعت الحرارة فوق 38.5°C أو زاد التعب، توجه لأقرب مركز صحي.'
                },
                {
                    timeObj: tPlus6h,
                    timeStr: `الساعة ${formatArabicTime(tPlus6h)}`,
                    badge: 'بعد 6 ساعات',
                    badgeColor: 'bg-slate-200 text-slate-800',
                    title: 'موعد الجرعة التالية من خافض الحرارة (عند اللزوم فقط)',
                    desc: 'لا تأخذ الجرعة إذا انخفضت الحرارة واختفى الألم.'
                }
            ];
        }

        // عرض محتوى الشاشة الثانية
        function renderScreen2() {
            const banner = document.getElementById('decision-banner');
            const greenWrap = document.getElementById('green-care-wrapper');
            const mapsWrap = document.getElementById('maps-wrapper');
            const erContacts = document.getElementById('er-contacts-box');

            // إيقاف أي عد تنازلي سابق
            clearInterval(state.countdownInterval);

            if (state.triageLevel === 'green') {
                banner.className = 'rounded-3xl p-6 sm:p-7 border-2 border-emerald-500 bg-gradient-to-br from-emerald-50 to-teal-50 shadow-md';
                banner.innerHTML = `
                    <div class="flex items-start gap-4">
                        <div class="w-14 h-14 rounded-2xl bg-emerald-600 text-white flex items-center justify-center text-2xl shrink-0 shadow-md">
                            <i class="fa-solid fa-house-medical-circle-check"></i>
                        </div>
                        <div>
                            <span class="inline-block px-3 py-1 rounded-full bg-emerald-600 text-white text-xs font-extrabold mb-2">حالة مستقرة — رعاية منزلية آمنة</span>
                            <h2 class="font-heading font-black text-xl sm:text-2xl text-emerald-950 mb-1.5">لا داعي للذهاب للمستشفى وتجنّب العدوى</h2>
                            <p class="text-sm sm:text-base text-emerald-900 leading-relaxed">${state.triageReason}</p>
                        </div>
                    </div>
                `;

                greenWrap.classList.remove('hidden');
                mapsWrap.classList.add('hidden');
                renderMedicationCard();
                renderExactSchedule();
                startCountdownTimer(4 * 3600);
            } 
            else if (state.triageLevel === 'yellow') {
                banner.className = 'rounded-3xl p-6 sm:p-7 border-2 border-amber-500 bg-gradient-to-br from-amber-50 to-orange-50 shadow-md';
                banner.innerHTML = `
                    <div class="flex items-start gap-4">
                        <div class="w-14 h-14 rounded-2xl bg-amber-500 text-slate-950 flex items-center justify-center text-2xl shrink-0 shadow-md">
                            <i class="fa-solid fa-hospital-user"></i>
                        </div>
                        <div>
                            <span class="inline-block px-3 py-1 rounded-full bg-amber-500 text-slate-950 text-xs font-extrabold mb-2">تقييم طبي مطلوب — مركز صحي</span>
                            <h2 class="font-heading font-black text-xl sm:text-2xl text-amber-950 mb-1.5">يُنصح بزيارة أقرب مركز رعاية صحية أولية</h2>
                            <p class="text-sm sm:text-base text-amber-900 leading-relaxed">${state.triageReason}</p>
                        </div>
                    </div>
                `;

                greenWrap.classList.add('hidden');
                mapsWrap.classList.remove('hidden');
                erContacts.classList.add('hidden');

                document.getElementById('maps-heading').innerHTML = `<i class="fa-solid fa-location-dot text-amber-600"></i> <span>أقرب مركز رعاية صحية أولية لموقعك</span>`;
                document.getElementById('maps-subtext').textContent = 'افتح الخريطة مباشرة للوصول إلى أقرب مركز صحي، وجهّز بطاقة ملخصك للطبيب.';
                document.getElementById('gmaps-btn-title').textContent = 'أقرب مركز صحي في خرائط جوجل';
                document.getElementById('amaps-btn-title').textContent = 'أقرب مركز صحي في خرائط أبل';
                updateMapURLs('مركز رعاية صحية أولية');
            } 
            else if (state.triageLevel === 'red') {
                banner.className = 'rounded-3xl p-6 sm:p-7 border-2 border-rose-600 bg-gradient-to-br from-rose-50 to-red-50 shadow-md';
                banner.innerHTML = `
                    <div class="flex items-start gap-4">
                        <div class="w-14 h-14 rounded-2xl bg-rose-600 text-white flex items-center justify-center text-2xl shrink-0 shadow-md animate-pulse">
                            <i class="fa-solid fa-truck-medical"></i>
                        </div>
                        <div>
                            <span class="inline-block px-3 py-1 rounded-full bg-rose-600 text-white text-xs font-extrabold mb-2">أولوية عاجلة — قسم الطوارئ</span>
                            <h2 class="font-heading font-black text-xl sm:text-2xl text-rose-950 mb-1.5">توجه فوراً إلى أقرب قسم طوارئ مستشفى</h2>
                            <p class="text-sm sm:text-base text-rose-900 leading-relaxed">${state.triageReason}</p>
                        </div>
                    </div>
                `;

                greenWrap.classList.add('hidden');
                mapsWrap.classList.remove('hidden');
                erContacts.classList.remove('hidden');

                document.getElementById('maps-heading').innerHTML = `<i class="fa-solid fa-truck-medical text-rose-600"></i> <span>أقرب قسم طوارئ مستشفى لموقعك</span>`;
                document.getElementById('maps-subtext').textContent = 'ملاحة مباشرة لأقرب طوارئ مستشفى مع بطاقة ملخص عاجلة لتسريع الفرز.';
                document.getElementById('gmaps-btn-title').textContent = 'أقرب طوارئ في خرائط جوجل';
                document.getElementById('amaps-btn-title').textContent = 'أقرب طوارئ في خرائط أبل';
                updateMapURLs('طوارئ مستشفى');
            }
        }

        // رسم بطاقة الدواء والجرعة المحسوبة بالأسماء التجارية
        function renderMedicationCard() {
            const card = document.getElementById('medication-card');
            const info = state.calculatedDoseInfo;

            if (info.status === 'not_needed' || info.status === 'contraindicated') {
                const bg = info.status === 'contraindicated' ? 'bg-rose-50 border-rose-300 text-rose-900' : 'bg-slate-50 border-slate-200 text-slate-800';
                card.className = `rounded-3xl p-6 border-2 ${bg} shadow-sm`;
                card.innerHTML = `
                    <h3 class="font-heading font-extrabold text-lg mb-2 flex items-center gap-2">
                        <i class="fa-solid fa-pills"></i>
                        <span>${info.title}</span>
                    </h3>
                    <p class="text-sm leading-relaxed">${info.message}</p>
                `;
                return;
            }

            card.className = 'bg-white rounded-3xl p-6 border-2 border-teal-500/40 shadow-sm space-y-4';
            card.innerHTML = `
                <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-100 pb-3">
                    <div>
                        <span class="px-2.5 py-1 rounded-lg bg-teal-50 text-teal-800 text-xs font-extrabold">خطة العلاج المنزلي المحسوبة (العمر: ${state.age} سنة • الوزن: ${state.weight} كجم)</span>
                        <h3 class="font-heading font-black text-xl text-slate-900 mt-2">${info.genericName}</h3>
                    </div>
                    <div class="px-4 py-2 rounded-2xl bg-teal-600 text-white font-heading font-black text-base sm:text-lg shadow-sm">
                        ${info.doseMg}
                    </div>
                </div>

                <!-- الأسماء التجارية المعروفة للمريض -->
                <div class="bg-teal-50/70 rounded-2xl p-4 border border-teal-200">
                    <div class="text-xs font-extrabold text-teal-800 mb-1">الأسماء التجارية المعروفة في الصيدلية:</div>
                    <div class="font-heading font-extrabold text-base sm:text-lg text-slate-900">${info.brands}</div>
                    <div class="text-xs font-bold text-teal-700 mt-1">الشكل الدوائي المناسب: ${info.form}</div>
                </div>

                <!-- طريقة الاستخدام المبسطة -->
                <div class="space-y-2 text-sm text-slate-800">
                    <div class="flex items-start gap-2.5">
                        <i class="fa-solid fa-check-circle text-teal-600 mt-1"></i>
                        <p>${info.practicalInstruction}</p>
                    </div>
                    <div class="flex items-start gap-2.5">
                        <i class="fa-regular fa-clock text-teal-600 mt-1"></i>
                        <p>${info.frequency}</p>
                    </div>
                </div>

                <div class="text-[11px] text-slate-500 bg-slate-50 p-3 rounded-xl border border-slate-200/70">
                    <i class="fa-solid fa-circle-info text-teal-600 ml-1"></i>
                    جرعة استرشادية محسوبة وفق الوزن والعمر؛ تأكد من عدم تناول أي دواء آخر يحتوي على الباراسيتامول في نفس الوقت، واستشر الصيدلي عند الحاجة.
                </div>
            `;
        }

        // رسم قائمة المواعيد بالساعة الفعلية
        function renderExactSchedule() {
            const list = document.getElementById('exact-schedule-list');
            list.innerHTML = state.scheduleItems.map(item => `
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200/80 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex items-start gap-3.5">
                        <div class="px-3 py-2 rounded-xl bg-white border border-slate-200 font-heading font-black text-sm text-slate-900 shrink-0 shadow-xs">
                            ${item.timeStr}
                        </div>
                        <div>
                            <div class="font-bold text-sm sm:text-base text-slate-900">${item.title}</div>
                            <div class="text-xs text-slate-500 mt-0.5">${item.desc}</div>
                        </div>
                    </div>
                    <span class="self-start sm:self-center px-3 py-1 rounded-full text-xs font-extrabold shrink-0 ${item.badgeColor}">
                        ${item.badge}
                    </span>
                </div>
            `).join('');
        }

        // =====================================================================
        // نظام المنبّه الصوتي (Web Audio API) وتصدير التقويم (.ics)
        // =====================================================================
        function playAlarmChime(isTest = false) {
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                const ctx = new AudioCtx();

                // عزف نغمة جرس طبي هادئ وواضح (3 نغمات متتالية)
                const notes = [587.33, 783.99, 1046.50]; // D5, G5, C6
                notes.forEach((freq, idx) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, ctx.currentTime + idx * 0.22);

                    gain.gain.setValueAtTime(0.001, ctx.currentTime + idx * 0.22);
                    gain.gain.exponentialRampToValueAtTime(0.35, ctx.currentTime + idx * 0.22 + 0.04);
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + idx * 0.22 + 0.65);

                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(ctx.currentTime + idx * 0.22);
                    osc.stop(ctx.currentTime + idx * 0.22 + 0.7);
                });

                if (isTest) {
                    notify('صوت التنبيه يعمل! سيصدر هذا الجرس تلقائياً عند حلول موعد الفحص.', 'alarm');
                } else {
                    notify('تنبيه مُختصَر: حان الآن موعد إعادة قياس درجة الحرارة!', 'alarm');
                }
            } catch (e) {
                notify('تنبيه: حان موعد إعادة قياس درجة الحرارة!', 'alarm');
            }
        }

        function startCountdownTimer(seconds) {
            clearInterval(state.countdownInterval);
            state.countdownSeconds = seconds;
            updateCountdownDisplay();

            state.countdownInterval = setInterval(() => {
                if (state.countdownSeconds > 0) {
                    state.countdownSeconds--;
                    updateCountdownDisplay();
                } else {
                    clearInterval(state.countdownInterval);
                    playAlarmChime(false);
                }
            }, 1000);
        }

        function updateCountdownDisplay() {
            const hrs = Math.floor(state.countdownSeconds / 3600).toString().padStart(2, '0');
            const mins = Math.floor((state.countdownSeconds % 3600) / 60).toString().padStart(2, '0');
            const secs = (state.countdownSeconds % 60).toString().padStart(2, '0');
            document.getElementById('live-countdown').textContent = `${hrs}:${mins}:${secs}`;
        }

        // زر محاكاة رنين المنبه بعد 5 ثوانٍ لعرضه أمام لجنة التحكيم
        function simulateFastAlarm() {
            notify('تم ضبط المحاكاة: سيرنّ جرس التنبيه بعد 5 ثوانٍ...', 'alarm');
            startCountdownTimer(5);
        }

        // تصدير الموعد إلى تطبيق التقويم والمنبه في الآيباد/الآيفون/الأندرويد (.ics)
        function downloadCalendarICS() {
            const checkTime = state.scheduleItems[2].timeObj; // موعد الفحص بعد 4 ساعات
            const endTime = new Date(checkTime.getTime() + 15 * 60 * 1000);

            const toICSDate = (d) => d.toISOString().replace(/[-:]/g, '').split('.')[0] + 'Z';

            const icsContent = [
                'BEGIN:VCALENDAR',
                'VERSION:2.0',
                'PRODID:-//Mokhtasar Health Assistant//AR',
                'BEGIN:VEVENT',
                `UID:mokhtasar-${Date.now()}@mokhtasar.health`,
                `DTSTAMP:${toICSDate(new Date())}`,
                `DTSTART:${toICSDate(checkTime)}`,
                `DTEND:${toICSDate(endTime)}`,
                'SUMMARY:مُختصَر: موعد إعادة قياس درجة الحرارة وتقييم الأعراض',
                'DESCRIPTION:تذكير من المساعد الصحي مُختصَر لإعادة قياس الحرارة ومراقبة الحالة.',
                'BEGIN:VALARM',
                'TRIGGER:-PT0M',
                'ACTION:AUDIO',
                'DESCRIPTION:تنبيه قياس الحرارة',
                'END:VALARM',
                'END:VEVENT',
                'END:VCALENDAR'
            ].join('\r\n');

            const blob = new Blob([icsContent], { type: 'text/calendar;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'mokhtasar-reminder.ics';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            notify('تم تنزيل ملف التذكير لإضافته مباشرة إلى تقويم ومنبّه جهازك');
        }

        // =====================================================================
        // ربط خرائط جوجل وأبل بدقة
        // =====================================================================
        function updateMapURLs(query) {
            const gBtn = document.getElementById('btn-google-maps');
            const aBtn = document.getElementById('btn-apple-maps');
            const q = encodeURIComponent(query);

            if (state.userCoords) {
                const { lat, lng } = state.userCoords;
                gBtn.href = `https://www.google.com/maps/search/${q}/@${lat},${lng},15z`;
                aBtn.href = `http://maps.apple.com/?q=${q}&sll=${lat},${lng}`;
            } else {
                gBtn.href = `https://www.google.com/maps/search/?api=1&query=${q}`;
                aBtn.href = `http://maps.apple.com/?q=${q}`;
            }
        }

        function detectUserGPS() {
            const label = document.getElementById('gps-label');
            const info = document.getElementById('gps-info-banner');

            if (!navigator.geolocation) {
                notify('المتصفح لا يدعم GPS، الروابط المباشرة ستعمل تلقائياً', 'warning');
                return;
            }

            label.textContent = 'جاري تحديد موقعك...';
            navigator.geolocation.getCurrentPosition(
                (pos) => {
                    state.userCoords = {
                        lat: pos.coords.latitude.toFixed(6),
                        lng: pos.coords.longitude.toFixed(6)
                    };
                    label.textContent = 'تم ربط موقعك بنجاح';
                    info.innerHTML = `<i class="fa-solid fa-circle-check text-teal-600"></i> <span><strong class="text-teal-800">تم التقاط موقعك بدقة:</strong> ستفتح الخريطة ممركزة على موقعك الحالي مباشرة.</span>`;
                    const q = state.triageLevel === 'red' ? 'طوارئ مستشفى' : 'مركز رعاية صحية أولية';
                    updateMapURLs(q);
                    notify('تم ربط موقعك الجغرافي بالخرائط بدقة');
                },
                () => {
                    label.textContent = 'تحديد موقعي بدقة (GPS)';
                    notify('استخدم أزرار الخرائط أدناه للبحث التلقائي حول موقعك', 'warning');
                },
                { enableHighAccuracy: true, timeout: 8000 }
            );
        }

        // =====================================================================
        // الشاشة الثالثة: بطاقة الملخص السريري للطبيب
        // =====================================================================
        function renderScreen3() {
            const now = new Date();
            document.getElementById('doc-timestamp').innerHTML = `${now.toLocaleDateString('ar-SA')}<br>${formatArabicTime(now)}`;

            const bar = document.getElementById('doc-priority-bar');
            if (state.triageLevel === 'red') {
                bar.className = 'px-6 py-3.5 font-heading font-extrabold text-base sm:text-lg flex items-center justify-between border-b border-rose-200 bg-rose-50 text-rose-800';
                bar.innerHTML = `<span>مستوى الأولوية: طوارئ عاجلة</span> <span class="px-3 py-0.5 rounded-lg bg-rose-600 text-white text-xs">عاجل جداً</span>`;
            } else if (state.triageLevel === 'yellow') {
                bar.className = 'px-6 py-3.5 font-heading font-extrabold text-base sm:text-lg flex items-center justify-between border-b border-amber-200 bg-amber-50 text-amber-900';
                bar.innerHTML = `<span>مستوى الأولوية: تقييم مركز رعاية أولية</span> <span class="px-3 py-0.5 rounded-lg bg-amber-500 text-slate-950 text-xs">متوسط</span>`;
            } else {
                bar.className = 'px-6 py-3.5 font-heading font-extrabold text-base sm:text-lg flex items-center justify-between border-b border-emerald-200 bg-emerald-50 text-emerald-900';
                bar.innerHTML = `<span>مستوى الأولوية: حالة مستقرة (رعاية منزلية)</span> <span class="px-3 py-0.5 rounded-lg bg-emerald-600 text-white text-xs">مستقر</span>`;
            }

            document.getElementById('doc-temp').textContent = `${state.temperature.toFixed(1)} °C`;
            document.getElementById('doc-age-weight').textContent = `${state.age} سنة / ${state.weight} كجم`;

            if (state.height) {
                const heightM = state.height / 100;
                const bmi = (state.weight / (heightM * heightM)).toFixed(1);
                document.getElementById('doc-height-bmi').textContent = `${state.height} سم (BMI ${bmi})`;
            } else {
                document.getElementById('doc-height-bmi').textContent = 'غير مسجل';
            }

            document.getElementById('doc-duration').textContent = state.durationText;

            // الأعراض
            const symList = document.getElementById('doc-symptoms-list');
            symList.innerHTML = state.symptoms.map(id => {
                const obj = getSymptomObj(id);
                if (!obj) return '';
                const cls = obj.redFlag
                    ? 'px-3 py-1.5 rounded-xl bg-rose-100 text-rose-950 border border-rose-300 font-extrabold text-xs sm:text-sm'
                    : 'px-3 py-1.5 rounded-xl bg-teal-50 text-teal-950 border border-teal-200 font-bold text-xs sm:text-sm';
                return `<span class="${cls}">${obj.label}</span>`;
            }).join('');

            // الأمراض المزمنة والحساسية
            const chronicLabels = state.chronic.map(id => CHRONIC_OPTIONS.find(c => c.id === id)?.label).filter(Boolean).join('، ');
            const allergyLabels = state.allergies.map(id => ALLERGY_OPTIONS.find(a => a.id === id)?.label).filter(Boolean).join('، ');
            document.getElementById('doc-chronic').textContent = chronicLabels || 'لا يوجد';
            document.getElementById('doc-allergies').textContent = allergyLabels || 'لا يوجد';

            // الملاحظات والخطة
            let noteSummary = state.notes ? state.notes : 'لا توجد ملاحظات إضافية.';
            if (state.triageLevel === 'green' && state.calculatedDoseInfo?.doseMg) {
                noteSummary += ` | التوجيه المنزلي: باراسيتامول (${state.calculatedDoseInfo.doseMg}).`;
            }
            document.getElementById('doc-notes').textContent = noteSummary;
        }

        function toggleDoctorFullscreen() {
            const wrapper = document.getElementById('doctor-card-wrapper');
            const exitBox = document.getElementById('exit-fullscreen-box');
            wrapper.classList.toggle('doctor-fullscreen');
            exitBox.classList.toggle('hidden');
        }

        function copySummaryToClipboard() {
            const symNames = state.symptoms.map(id => getSymptomObj(id)?.label).filter(Boolean).join('، ');
            const chronicNames = state.chronic.map(id => CHRONIC_OPTIONS.find(c => c.id === id)?.label).join('، ');
            const allergyNames = state.allergies.map(id => ALLERGY_OPTIONS.find(a => a.id === id)?.label).join('، ');
            const levelText = state.triageLevel === 'red' ? 'طوارئ عاجلة' : (state.triageLevel === 'yellow' ? 'زيارة مركز صحي' : 'رعاية منزلية');

            const text = 
`📋 بطاقة ملخص الحالة — تطبيق مُختصَر
• الأولوية: ${levelText}
• العمر / الوزن: ${state.age} سنة / ${state.weight} كجم
• درجة الحرارة: ${state.temperature.toFixed(1)} °C
• مدة الأعراض: ${state.durationText}
• الأعراض: ${symNames}
• الأمراض المزمنة: ${chronicNames}
• حساسية الأدوية: ${allergyNames}
• ملاحظات: ${state.notes || 'لا يوجد'}`;

            const ta = document.createElement('textarea');
            ta.value = text;
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                notify('تم نسخ الملخص السريري بنجاح');
            } catch (e) {
                notify('تعذر النسخ التلقائي، يمكنك تصوير الشاشة', 'warning');
            }
            document.body.removeChild(ta);
        }

        // التنقل بين الشاشات
        function navigateTo(step) {
            [1, 2, 3].forEach(s => {
                const sec = document.getElementById(`screen-${s}`);
                const btn = document.getElementById(`nav-step-${s}`);
                if (s === step) {
                    sec.classList.remove('hidden');
                    btn.className = 'px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-teal-600 text-white shadow-sm transition';
                } else {
                    sec.classList.add('hidden');
                    btn.className = 'px-3 sm:px-4 py-2 rounded-xl text-xs sm:text-sm font-bold text-slate-500 hover:text-slate-800 transition';
                }
            });
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function tryNavigateTo(step) {
            if (!state.triageLevel) {
                notify('يرجى إدخال البيانات والأعراض والضغط على "تقييم الحالة" أولاً', 'warning');
                return;
            }
            navigateTo(step);
        }

        function resetEntireApp() {
            clearInterval(state.countdownInterval);
            document.getElementById('input-age').value = '';
            document.getElementById('input-weight').value = '';
            document.getElementById('input-height').value = '';
            document.getElementById('input-notes').value = '';
            document.getElementById('temp-slider').value = 37.8;
            handleTempChange(37.8);
            selectDuration(1, 'أقل من 24 ساعة');

            state.age = null;
            state.weight = null;
            state.height = null;
            state.chronic = ['none'];
            state.allergies = ['none'];
            state.symptoms = [];
            state.triageLevel = null;

            renderChronicChips();
            renderAllergyChips();
            renderCategorizedSymptoms();
            navigateTo(1);
            notify('تم تصفير البيانات بنجاح');
        }
    </script>
</body>
</html>
