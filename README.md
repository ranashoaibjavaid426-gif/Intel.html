# Intel.html<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KNRL ریفائنری | جاوید کنسٹرکشن کمپنی اینڈ تارکول ڈیلر</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Nastaliq+Urdu:wght@400;600;700&family=Plus+Jakarta+Sans:wght@500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Plus Jakarta Sans', 'Noto Nastaliq Urdu', sans-serif;
      background-color: #f4f5f7;
    }
    .urdu-text {
      font-family: 'Noto Nastaliq Urdu', serif;
      line-height: 2.1;
    }
    .urdu-title {
      font-family: 'Noto Nastaliq Urdu', serif;
      line-height: 1.9;
    }
    @media print {
      .no-print { display: none !important; }
      body { background: white !important; }
      #quotation-slip { box-shadow: none !important; border: 1px solid #cbd5e1 !important; }
    }
  </style>
</head>
<body class="text-slate-800 antialiased pb-16">

  <!-- Top Utility Bar -->
  <div class="bg-slate-950 text-amber-400 text-xs py-2 px-4 border-b border-slate-800 no-print">
    <div class="max-w-6xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="inline-block w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
        <span class="font-semibold">KNRL ریفائنری آفیشل ریٹ لسٹ • آج کے تازہ ریٹس اپڈیٹ ہیں</span>
      </div>
      <div class="flex items-center gap-3">
        <a href="tel:03235589426" class="text-white hover:text-amber-300 font-bold" dir="ltr">📞 0323-5589426</a>
        <button onclick="toggleAdminModal()" class="bg-slate-800 hover:bg-slate-700 text-amber-300 px-2.5 py-1 rounded border border-slate-700 transition text-xs font-semibold">
          ⚙️ ریٹ / وزن اپڈیٹ کریں
        </button>
      </div>
    </div>
  </div>

  <!-- Main Header -->
  <header class="bg-gradient-to-l from-slate-900 via-slate-800 to-slate-900 text-white shadow-lg no-print">
    <div class="max-w-6xl mx-auto px-4 py-6 md:py-8">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-6">
        <div>
          <div class="inline-flex items-center gap-2 bg-amber-500/20 border border-amber-400/40 text-amber-300 px-3 py-1 rounded-full text-xs font-bold mb-2">
            <span>🏭 KNRL ریفائنری • ہول سیل اور سپلائی</span>
          </div>
          <h1 class="text-2xl md:text-3xl font-extrabold text-white urdu-title">
            جاوید کنسٹرکشن کمپنی اینڈ تارکول ڈیلر
          </h1>
          <p class="text-slate-300 text-sm mt-1">
            📍 مکہ ٹاؤن، کھڈیاں خاص، ضلع قصور | سڑکوں کی تعمیر، واٹر پروفنگ اور بلک تارکول سپلائی
          </p>
        </div>

        <div class="flex flex-wrap gap-3">
          <a href="#calculator-section" class="bg-amber-500 hover:bg-amber-400 text-slate-950 font-extrabold px-5 py-3 rounded-xl shadow-md transition flex items-center gap-2 text-sm">
            <span>🧮 تارکول کیلکولیٹر</span>
          </a>
          <a href="#order-section" class="bg-emerald-600 hover:bg-emerald-500 text-white font-bold px-5 py-3 rounded-xl shadow-md transition flex items-center gap-2 text-sm">
            <span>📦 فوری آرڈر / کوٹیشن</span>
          </a>
        </div>
      </div>
    </div>
  </header>

  <main class="max-w-6xl mx-auto px-4 mt-8 space-y-10">

    <!-- Section 1: KNRL Refinery Rate List & Product Catalog -->
    <section class="no-print">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-5">
        <div>
          <h2 class="text-xl md:text-2xl font-bold text-slate-900 urdu-title">
            ریٹ لسٹ - KNRL ریفائنری (KNRL Refinery Rate List)
          </h2>
          <p class="text-sm text-slate-500">تمام گریڈز معیاری وزن اور گارنٹی شدہ کوالٹی کے ساتھ دستیاب ہیں</p>
        </div>
        <span id="last-updated-badge" class="text-xs bg-amber-100 text-amber-900 font-bold px-3 py-1.5 rounded-lg border border-amber-300">
          KNRL Refinery • Rates Active
        </span>
      </div>

      <div id="product-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        <!-- Populated dynamically by JS -->
      </div>
    </section>

    <!-- Section 2: Smart Bitumen Calculator -->
    <section id="calculator-section" class="bg-white rounded-2xl shadow-md border border-slate-200 overflow-hidden no-print">
      <div class="bg-slate-900 text-white px-6 py-4 flex flex-wrap items-center justify-between gap-2">
        <div>
          <h2 class="text-lg md:text-xl font-bold urdu-title text-amber-400">
            سمارٹ تارکول کیلکولیٹر (Bitumen Calculator)
          </h2>
          <p class="text-xs text-slate-300">سڑک یا چھت کا سائز درج کریں — ڈرموں کی تعداد اور تخمینہ خودکار معلوم کریں</p>
        </div>
        <span id="calc-drum-badge" class="text-xs bg-slate-800 border border-slate-700 px-3 py-1 rounded-full text-amber-300 font-bold">
          ڈرم وزن: 212 کلوگرام
        </span>
      </div>

      <div class="p-6 grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <!-- Inputs -->
        <div class="lg:col-span-7 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">کام کی نوعیت منتخب کریں</label>
              <select id="calc-work-type" onchange="updateCalculatorPresets()" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none">
                <option value="road_carpet">سڑک کی کارپٹنگ (Asphalt / Premix - ~4.5 kg/m²)</option>
                <option value="road_tack">سڑک پر پرائم / ٹیک کوٹ (Tack Coat - ~1.0 kg/m²)</option>
                <option value="roof_waterproof">چھت کی واٹر پروفنگ (Roof Waterproofing - ~1.5 kg/m²)</option>
                <option value="custom">اپنی مرضی کی شرح (Custom kg/m²)</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">KNRL تارکول گریڈ</label>
              <select id="calc-grade" onchange="calculateBitumen()" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none">
                <!-- Populated dynamically -->
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">پیمائش کی اکائی (Unit)</label>
              <select id="calc-unit" onchange="toggleAreaInputs()" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none">
                <option value="feet">فٹ (Length × Width in Feet)</option>
                <option value="meters">میٹر (Length × Width in Meters)</option>
                <option value="sqft">کل مربع فٹ (Total Sq. Ft)</option>
                <option value="marla">مرلہ (Marla - 272.25 Sq.Ft)</option>
              </select>
            </div>

            <div id="dim-length-wrap">
              <label class="block text-xs font-bold text-slate-700 mb-1.5">لمبائی (Length)</label>
              <input type="number" id="calc-length" value="500" min="1" oninput="calculateBitumen()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
            </div>

            <div id="dim-width-wrap">
              <label class="block text-xs font-bold text-slate-700 mb-1.5">چوڑائی (Width)</label>
              <input type="number" id="calc-width" value="12" min="1" oninput="calculateBitumen()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
            </div>

            <div id="dim-total-wrap" class="hidden sm:col-span-2">
              <label id="dim-total-label" class="block text-xs font-bold text-slate-700 mb-1.5">کل رقبہ (Total Area)</label>
              <input type="number" id="calc-total-area" value="2000" min="1" oninput="calculateBitumen()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">فی مربع میٹر مقدار (kg/m²)</label>
              <input type="number" id="calc-rate-sqm" value="4.5" step="0.1" min="0.1" oninput="calculateBitumen()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-700 mb-1.5">اضافی مارجن / ویسٹیج (%)</label>
              <input type="number" id="calc-wastage" value="5" min="0" max="50" oninput="calculateBitumen()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
            </div>
          </div>
        </div>

        <!-- Results Card -->
        <div class="lg:col-span-5 bg-gradient-to-br from-amber-50 to-orange-50 border-2 border-amber-300 rounded-2xl p-5 space-y-4">
          <div class="flex items-center justify-between border-b border-amber-200 pb-3">
            <span class="text-sm font-extrabold text-amber-950">تخمینی ضرورت (Estimated Requirement)</span>
            <span id="res-area-sqm" class="text-xs font-bold bg-white px-2.5 py-1 rounded-lg text-slate-700 border border-amber-200">0 m²</span>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div class="bg-white p-3.5 rounded-xl border border-amber-200 shadow-sm">
              <div class="text-xs text-slate-500 font-semibold">کل درکار وزن</div>
              <div id="res-total-kg" class="text-xl font-extrabold text-slate-900 mt-0.5">0 kg</div>
              <div id="res-total-tons" class="text-xs text-slate-500 font-semibold mt-0.5">0.00 Tons</div>
            </div>

            <div class="bg-slate-900 text-white p-3.5 rounded-xl shadow-sm">
              <div class="text-xs text-amber-300 font-semibold">درکار ڈرموں کی تعداد</div>
              <div id="res-drums" class="text-2xl font-extrabold text-amber-400 mt-0.5">0 ڈرم</div>
              <div id="res-drum-weight-note" class="text-[11px] text-slate-300 mt-0.5">فی ڈرم 212 کلوگرام</div>
            </div>
          </div>

          <div class="bg-white p-3.5 rounded-xl border border-amber-200 flex items-center justify-between">
            <div>
              <div class="text-xs text-slate-500 font-semibold">تخمینی لاگت (KNRL ریفائنری ریٹ)</div>
              <div id="res-cost" class="text-xl font-extrabold text-emerald-700">Rs. 0</div>
            </div>
            <button onclick="transferCalcToOrder()" class="bg-slate-900 hover:bg-slate-800 text-amber-400 font-bold text-xs px-4 py-2.5 rounded-xl transition shadow">
              آرڈر میں شامل کریں ⬅️
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Section 3: Order Form & Printable Quotation Slip -->
    <section id="order-section" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
      
      <!-- Order Form -->
      <div class="lg:col-span-6 bg-white rounded-2xl shadow-md border border-slate-200 p-6 space-y-4 no-print">
        <div>
          <h2 class="text-xl font-bold text-slate-900 urdu-title">
            فوری آرڈر اور کوٹیشن فارم
          </h2>
          <p class="text-xs text-slate-500">تفصیلات درج کر کے براہِ راست واٹس ایپ پر آرڈر بھیجیں یا کوٹیشن سلپ پرنٹ کریں</p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">گاہک / ٹھیکیدار کا نام *</label>
            <input type="text" id="order-name" placeholder="مثلاً: حاجی محمد اسلم" oninput="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">موبائل / واٹس ایپ نمبر *</label>
            <input type="tel" id="order-phone" placeholder="0300-1234567" dir="ltr" oninput="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-semibold text-right focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">KNRL پروڈکٹ منتخب کریں</label>
            <select id="order-product" onchange="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none">
              <!-- Populated dynamically -->
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">مقدار (ڈرم یا ٹن)</label>
            <input type="number" id="order-qty" value="10" min="1" oninput="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-bold focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">ڈیلیوری کا طریقہ</label>
            <select id="order-delivery" onchange="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 bg-slate-50 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none">
              <option value="سائٹ پر ڈیلیوری درکار ہے">سائٹ پر ڈیلیوری درکار ہے (Delivery)</option>
              <option value="خود پک اپ کریں گے (کھڈیاں خاص)">خود پک اپ کریں گے (Self Pickup)</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold text-slate-700 mb-1">سائٹ / شہر کا پتہ</label>
            <input type="text" id="order-location" placeholder="مثلاً: قصور / لاہور / پتوکی" oninput="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm font-semibold focus:border-amber-500 focus:outline-none" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-slate-700 mb-1">مزید ہدایات (اختیاری)</label>
          <input type="text" id="order-notes" placeholder="مثلاً: صبح 9 بجے لوڈنگ درکار ہے" oninput="updateQuotationSlip()" class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:border-amber-500 focus:outline-none" />
        </div>

        <div class="pt-2 flex flex-wrap gap-3">
          <button onclick="sendWhatsAppOrder()" class="flex-1 bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold py-3.5 px-5 rounded-xl shadow-md transition flex items-center justify-center gap-2 text-sm">
            <span>📲 واٹس ایپ پر آرڈر بھیجیں</span>
          </button>
          <button onclick="window.print()" class="bg-slate-800 hover:bg-slate-700 text-white font-bold py-3.5 px-5 rounded-xl shadow transition text-sm">
            🖨️ کوٹیشن پرنٹ / PDF
          </button>
        </div>
      </div>

      <!-- Live Quotation Slip Preview -->
      <div id="quotation-slip" class="lg:col-span-6 bg-white rounded-2xl shadow-md border-2 border-slate-200 p-6 space-y-4">
        <div class="flex items-start justify-between border-b-2 border-slate-900 pb-4">
          <div>
            <span class="inline-block bg-amber-500 text-slate-950 text-[11px] font-extrabold px-2.5 py-0.5 rounded mb-1">
              KNRL REFINERY OFFICIAL SUPPLY
            </span>
            <h3 class="text-lg font-extrabold text-slate-900 urdu-title">
              جاوید کنسٹرکشن کمپنی اینڈ تارکول ڈیلر
            </h3>
            <p class="text-xs text-slate-600">مکہ ٹاؤن، کھڈیاں خاص، قصور | واٹس ایپ: <span dir="ltr" class="font-bold">0323-5589426</span></p>
          </div>
          <div class="text-left">
            <div class="text-xs font-extrabold text-slate-500 uppercase">Quotation Slip</div>
            <div id="slip-date" class="text-xs font-bold text-slate-800 mt-1"></div>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3 bg-slate-50 p-3.5 rounded-xl text-xs border border-slate-200">
          <div>
            <span class="text-slate-500">گاہک کا نام:</span>
            <div id="slip-customer" class="font-bold text-slate-900 mt-0.5">—</div>
          </div>
          <div>
            <span class="text-slate-500">رابطہ نمبر:</span>
            <div id="slip-phone" class="font-bold text-slate-900 mt-0.5" dir="ltr">—</div>
          </div>
          <div>
            <span class="text-slate-500">ڈیلیوری / لوکیشن:</span>
            <div id="slip-location" class="font-bold text-slate-900 mt-0.5">—</div>
          </div>
          <div>
            <span class="text-slate-500">ریفائنری سورس:</span>
            <div class="font-bold text-amber-800 mt-0.5">KNRL ریفائنری</div>
          </div>
        </div>

        <div class="border border-slate-200 rounded-xl overflow-hidden">
          <table class="w-full text-xs text-right">
            <thead class="bg-slate-900 text-white">
              <tr>
                <th class="py-2.5 px-3">تفصیل (KNRL گریڈ)</th>
                <th class="py-2.5 px-3">مقدار</th>
                <th class="py-2.5 px-3">ریٹ</th>
                <th class="py-2.5 px-3">کل رقم</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200">
              <tr>
                <td class="py-3 px-3">
                  <div id="slip-item-name" class="font-bold text-slate-900">—</div>
                  <div id="slip-item-weight" class="text-[11px] text-slate-500">—</div>
                </td>
                <td id="slip-item-qty" class="py-3 px-3 font-bold">0</td>
                <td id="slip-item-rate" class="py-3 px-3 font-semibold">Rs. 0</td>
                <td id="slip-item-total" class="py-3 px-3 font-extrabold text-emerald-700">Rs. 0</td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="flex items-center justify-between bg-amber-50 border
