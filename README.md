<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ReliefHarvest MY – Humanitarian Food Bank (Conflict Aid)</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Inter', 'sans-serif'] },
          colors: {
            brand: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
              900: '#134e4a',
            }
          }
        }
      }
    }
  </script>
  <style>
    body { font-family: 'Inter', sans-serif; background-color: #f8fafc; }
    .screen { display: none; }
    .screen.active { display: block; animation: fadeIn 0.2s ease-in-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }
    .nav-btn.active { background-color: #134e4a; color: #ffffff; }
    .nav-btn { background-color: #f1f5f9; color: #334155; }
    .nav-btn:hover:not(.active) { background-color: #e2e8f0; }
  </style>
</head>
<body class="text-slate-800 min-h-screen flex flex-col">

  <!-- Header & Navigation -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 py-3">
      <div class="flex flex-wrap items-center justify-between gap-3 mb-3">
        <!-- Brand Logo -->
        <button onclick="showScreen('home')" class="flex items-center gap-3 text-left focus:outline-none">
          <div class="w-11 h-11 rounded-xl bg-brand-900 text-white flex items-center justify-center shadow-sm">
            <i class="fa-solid fa-hand-holding-heart text-xl"></i>
          </div>
          <div>
            <h1 class="text-xl font-extrabold text-slate-900 leading-tight">ReliefHarvest MY</h1>
            <p class="text-xs font-medium text-brand-700" data-i18n="tagline">Humanitarian Food Bank (Conflict Aid)</p>
          </div>
        </button>

        <!-- Right Controls: Language & Emergency -->
        <div class="flex items-center gap-2">
          <div class="bg-slate-100 p-1 rounded-lg flex text-xs font-bold">
            <button id="lang-en" onclick="setLanguage('en')" class="px-2.5 py-1 rounded-md bg-white shadow-sm text-brand-900">EN</button>
            <button id="lang-my" onclick="setLanguage('my')" class="px-2.5 py-1 rounded-md text-slate-600">MY</button>
          </div>
          <a href="tel:999" class="hidden sm:inline-flex items-center gap-1.5 bg-red-600 hover:bg-red-700 text-white text-xs font-bold px-3 py-2 rounded-lg transition">
            <i class="fa-solid fa-phone"></i> <span data-i18n="emergency">Emergency: 999</span>
          </a>
        </div>
      </div>

      <!-- Navigation Pills -->
      <nav class="flex flex-wrap gap-2">
        <button onclick="showScreen('home')" id="nav-home" class="nav-btn active px-4 py-2 rounded-full text-sm font-semibold inline-flex items-center gap-2 transition">
          <i class="fa-solid fa-house"></i> <span data-i18n="navHome">Home</span>
        </button>
        <button onclick="showScreen('request')" id="nav-request" class="nav-btn px-4 py-2 rounded-full text-sm font-semibold inline-flex items-center gap-2 transition">
          <i class="fa-solid fa-basket-shopping"></i> <span data-i18n="navRequest">Request Aid</span>
        </button>
        <button onclick="showScreen('donor')" id="nav-donor" class="nav-btn px-4 py-2 rounded-full text-sm font-semibold inline-flex items-center gap-2 transition">
          <i class="fa-solid fa-heart"></i> <span data-i18n="navDonor">Urgent Needs (Donor)</span>
        </button>
        <button onclick="showScreen('track')" id="nav-track" class="nav-btn px-4 py-2 rounded-full text-sm font-semibold inline-flex items-center gap-2 transition">
          <i class="fa-solid fa-location-crosshairs"></i> <span data-i18n="navTrack">Track Status</span>
        </button>
        <button onclick="showScreen('volunteer')" id="nav-volunteer" class="nav-btn px-4 py-2 rounded-full text-sm font-semibold inline-flex items-center gap-2 transition">
          <i class="fa-solid fa-user-shield"></i> <span data-i18n="navVolunteer">Volunteer Login</span>
        </button>
      </nav>
    </div>
  </header>

  <!-- Main Content -->
  <main class="max-w-6xl mx-auto px-4 py-8 flex-grow w-full">

    <!-- SCREEN 1: HOME -->
    <section id="screen-home" class="screen active">
      <div class="bg-gradient-to-br from-brand-900 to-brand-700 text-white rounded-3xl p-8 md:p-12 shadow-lg mb-8">
        <span class="inline-block bg-white/15 text-brand-50 text-xs font-bold px-3 py-1 rounded-full mb-4" data-i18n="heroBadge">
          Rapid Conflict & Disaster Food Relief
        </span>
        <h2 class="text-3xl md:text-4xl font-extrabold mb-3 max-w-2xl leading-tight" data-i18n="heroTitle">
          Coordinating Food Aid for Displaced & Affected Communities in Malaysia
        </h2>
        <p class="text-brand-100 max-w-xl mb-8 text-base" data-i18n="heroDesc">
          Connecting families in urgent need with verified donors, NGOs, and field volunteers quickly, safely, and with dignity.
        </p>

        <div class="flex flex-wrap gap-3">
          <button onclick="showScreen('request')" class="bg-white text-brand-900 hover:bg-brand-50 font-bold px-6 py-3.5 rounded-xl shadow transition inline-flex items-center gap-2">
            <i class="fa-solid fa-basket-shopping"></i> <span data-i18n="btnNeedAid">I Need Food Aid</span>
          </button>
          <button onclick="showScreen('donor')" class="bg-brand-800 hover:bg-brand-900 border border-white/25 text-white font-bold px-6 py-3.5 rounded-xl transition inline-flex items-center gap-2">
            <i class="fa-solid fa-hand-holding-heart"></i> <span data-i18n="btnDonate">I Want to Donate</span>
          </button>
        </div>
      </div>

      <!-- Quick Stats -->
      <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-8">
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-teal-50 text-brand-700 flex items-center justify-center text-xl">
            <i class="fa-solid fa-map-location-dot"></i>
          </div>
          <div>
            <p class="text-2xl font-extrabold text-slate-900">4</p>
            <p class="text-xs font-medium text-slate-500" data-i18n="statSites">Active Support Sites</p>
          </div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center text-xl">
            <i class="fa-solid fa-box-open"></i>
          </div>
          <div>
            <p class="text-2xl font-extrabold text-slate-900" id="stat-packs">1,240+</p>
            <p class="text-xs font-medium text-slate-500" data-i18n="statPacks">Food Packs Distributed</p>
          </div>
        </div>
        <div class="bg-white p-5 rounded-2xl border border-slate-200 shadow-sm flex items-center gap-4">
          <div class="w-12 h-12 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center text-xl">
            <i class="fa-solid fa-truck-fast"></i>
          </div>
          <div>
            <p class="text-2xl font-extrabold text-slate-900" id="stat-requests">1</p>
            <p class="text-xs font-medium text-slate-500" data-i18n="statActive">Active Requests Today</p>
          </div>
        </div>
      </div>

      <!-- How It Works -->
      <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm">
        <h3 class="text-lg font-bold text-slate-900 mb-4" data-i18n="howTitle">How ReliefHarvest MY Works</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
          <div class="flex gap-3">
            <span class="w-8 h-8 rounded-full bg-brand-900 text-white font-bold flex items-center justify-center shrink-0">1</span>
            <div>
              <h4 class="font-bold text-sm text-slate-900" data-i18n="step1Title">Request Confidentially</h4>
              <p class="text-xs text-slate-600 mt-1" data-i18n="step1Desc">Families submit basic location, size, and dietary needs with minimal personal data.</p>
            </div>
          </div>
          <div class="flex gap-3">
            <span class="w-8 h-8 rounded-full bg-brand-900 text-white font-bold flex items-center justify-center shrink-0">2</span>
            <div>
              <h4 class="font-bold text-sm text-slate-900" data-i18n="step2Title">Live Needs Matching</h4>
              <p class="text-xs text-slate-600 mt-1" data-i18n="step2Desc">Donors view critical items needed per site to prevent waste or over-supply.</p>
            </div>
          </div>
          <div class="flex gap-3">
            <span class="w-8 h-8 rounded-full bg-brand-900 text-white font-bold flex items-center justify-center shrink-0">3</span>
            <div>
              <h4 class="font-bold text-sm text-slate-900" data-i18n="step3Title">Track Delivery Live</h4>
              <p class="text-xs text-slate-600 mt-1" data-i18n="step3Desc">Volunteers update dispatch progress from verification to final handover.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SCREEN 2: REQUEST AID FORM -->
    <section id="screen-request" class="screen">
      <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 md:p-8">
        <div class="mb-6">
          <h2 class="text-2xl font-extrabold text-slate-900" data-i18n="reqTitle">Food Aid Request Form</h2>
          <p class="text-sm text-slate-500 mt-1" data-i18n="reqSubtitle">Confidential request — only essential information is collected for your safety.</p>
        </div>

        <form id="aid-form" onsubmit="submitRequest(event)" class="space-y-5">
          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1" data-i18n="lblName">Name / Nickname</label>
            <input type="text" id="req-name" required placeholder="e.g., Amina" class="w-full border border-slate-300 rounded-xl px-4 py-2.5 text-sm focus:ring-2 focus:ring-brand-600 focus:outline-none" />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-sm font-semibold text-slate-700 mb-1" data-i18n="lblLocation">Location / Support Site</label>
              <select id="req-location" required class="w-full border border-slate-300 rounded-xl px-4 py-2.5 text-sm bg-white focus:ring-2 focus:ring-brand-600 focus:outline-none">
                <option value="Lembah Klang Support Site">Lembah Klang Support Site</option>
                <option value="Northern Community Hub (Kedah/Penang)">Northern Community Hub (Kedah/Penang)</option>
                <option value="East Coast Relief Center (Kelantan)">East Coast Relief Center (Kelantan)</option>
                <option value="Southern Aid Station (Johor)">Southern Aid Station (Johor)</option>
              </select>
            </div>
            <div>
              <label class="block text-sm font-semibold text-slate-700 mb-1" data-i18n="lblSize">Family Size</label>
              <div class="flex items-center border border-slate-300 rounded-xl overflow-hidden">
                <button type="button" onclick="adjustFamily(-1)" class="px-4 py-2.5 bg-slate-100 hover:bg-slate-200 font-bold text-slate-700">-</button>
                <input type="number" id="req-size" value="4" min="1" max="20" class="w-full text-center py-2.5 text-sm font-bold focus:outline-none" readonly />
                <button type="button" onclick="adjustFamily(1)" class="px-4 py-2.5 bg-slate-100 hover:bg-slate-200 font-bold text-slate-700">+</button>
              </div>
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-2" data-i18n="lblNeeds">Food Requirements (Select all that apply)</label>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
              <label class="flex items-center gap-2.5 p-3 border border-slate-200 rounded-xl cursor-pointer hover:bg-slate-50">
                <input type="checkbox" name="needs" value="Halal Basic Grains & Rice" checked class="w-4 h-4 accent-brand-700" />
                <span class="text-sm">Halal Basic Grains & Rice</span>
              </label>
              <label class="flex items-center gap-2.5 p-3 border border-slate-200 rounded-xl cursor-pointer hover:bg-slate-50">
                <input type="checkbox" name="needs" value="Baby Formula & Child Food" class="w-4 h-4 accent-brand-700" />
                <span class="text-sm">Baby Formula & Child Food</span>
              </label>
              <label class="flex items-center gap-2.5 p-3 border border-slate-200 rounded-xl cursor-pointer hover:bg-slate-50">
                <input type="checkbox" name="needs" value="Clean Drinking Water" class="w-4 h-4 accent-brand-700" />
                <span class="text-sm">Clean Drinking Water</span>
              </label>
              <label class="flex items-center gap-2.5 p-3 border border-slate-200 rounded-xl cursor-pointer hover:bg-slate-50">
                <input type="checkbox" name="needs" value="Allergy / Dietary Needs" class="w-4 h-4 accent-brand-700" />
                <span class="text-sm">Allergy / Dietary Needs</span>
              </label>
            </div>
          </div>

          <div>
            <label class="block text-sm font-semibold text-slate-700 mb-1" data-i18n="lblNotes">Additional Notes (Optional)</label>
            <textarea id="req-notes" rows="2" placeholder="e.g., No red meat / need infant bottles" class="w-full border border-slate-300 rounded-xl px-4 py-2.5 text-sm focus:ring-2 focus:ring-brand-600 focus:outline-none"></textarea>
          </div>

          <button type="submit" class="w-full bg-brand-900 hover:bg-brand-800 text-white font-bold py-3.5 rounded-xl shadow transition" data-i18n="btnSubmitReq">
            Submit Aid Request
          </button>
        </form>

        <!-- Success Modal / Banner -->
        <div id="req-success" class="hidden mt-6 p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900">
          <p class="font-bold text-sm"><i class="fa-solid fa-circle-check mr-1"></i> Request Submitted Successfully!</p>
          <p class="text-xs mt-1">Your Tracking ID is: <strong id="new-track-id" class="text-brand-900 font-mono text-sm"></strong></p>
          <button onclick="showScreen('track')" class="mt-3 text-xs font-bold underline text-brand-900">Track Request Status &rarr;</button>
        </div>
      </div>
    </section>

    <!-- SCREEN 3: URGENT NEEDS (DONOR VIEW) -->
    <section id="screen-donor" class="screen">
      <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
        <div>
          <h2 class="text-2xl font-extrabold text-slate-900" data-i18n="donorTitle">Urgent Needs (Live Wish List)</h2>
          <p class="text-sm text-slate-500" data-i18n="donorSubtitle">Real-time supply shortages across active distribution sites in Malaysia.</p>
        </div>
        <select id="filter-status" onchange="renderNeeds()" class="border border-slate-300 rounded-xl px-4 py-2 text-sm bg-white font-medium">
          <option value="ALL">All Statuses</option>
          <option value="CRITICAL">Critical Only</option>
          <option value="MODERATE">Moderate Only</option>
        </select>
      </div>

      <div id="needs-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- SCREEN 4: TRACK STATUS -->
    <section id="screen-track" class="screen">
      <div class="max-w-2xl mx-auto bg-white rounded-2xl border border-slate-200 shadow-sm p-6 md:p-8">
        <h2 class="text-2xl font-extrabold text-slate-900 mb-2" data-i18n="trackTitle">Track Request Status</h2>
        <p class="text-sm text-slate-500 mb-5" data-i18n="trackSubtitle">Enter your Tracking ID (try <span class="font-mono font-bold text-slate-800">RH-2049</span>) to view live progress.</p>

        <div class="flex gap-2 mb-6">
          <input type="text" id="track-input" value="RH-2049" placeholder="e.g., RH-2049" class="flex-grow border border-slate-300 rounded-xl px-4 py-2.5 text-sm font-mono uppercase focus:ring-2 focus:ring-brand-600 focus:outline-none" />
          <button onclick="lookupRequest()" class="bg-brand-900 hover:bg-brand-800 text-white font-bold px-6 py-2.5 rounded-xl text-sm transition">
            Track
          </button>
        </div>

        <div id="track-result" class="border border-slate-200 rounded-2xl p-5 bg-slate-50"></div>
      </div>
    </section>

    <!-- SCREEN 5: VOLUNTEER DASHBOARD -->
    <section id="screen-volunteer" class="screen">
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-6 md:p-8">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
          <div>
            <h2 class="text-2xl font-extrabold text-slate-900" data-i18n="volTitle">Volunteer Distribution Dashboard</h2>
            <p class="text-sm text-slate-500" data-i18n="volSubtitle">Update aid request delivery stages in real time.</p>
          </div>
          <span class="bg-teal-100 text-brand-900 text-xs font-bold px-3 py-1.5 rounded-full">
            <i class="fa-solid fa-shield-halved mr-1"></i> Coordinator Mode (Demo)
          </span>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="border-b border-slate-200 text-xs uppercase text-slate-500">
                <th class="py-3 px-3">ID</th>
                <th class="py-3 px-3">Recipient</th>
                <th class="py-3 px-3">Location</th>
                <th class="py-3 px-3">Family</th>
                <th class="py-3 px-3">Status</th>
                <th class="py-3 px-3 text-right">Action</th>
              </tr>
            </thead>
            <tbody id="volunteer-table" class="text-sm divide-y divide-slate-100"></tbody>
          </table>
        </div>
      </div>
    </section>

  </main>

  <!-- Footer -->
  <footer class="bg-white border-t border-slate-200 py-5 mt-12">
    <div class="max-w-6xl mx-auto px-4 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
      <p>&copy; 2026 <strong>ReliefHarvest MY</strong> — Humanitarian Food Bank Prototype (STTHK1013).</p>
      <p>Designed for conflict & disaster-affected communities in Malaysia.</p>
    </div>
  </footer>

  <!-- Toast Notification -->
  <div id="toast" class="fixed bottom-5 right-5 bg-slate-900 text-white text-xs font-semibold px-4 py-3 rounded-xl shadow-lg hidden z-50"></div>

  <script>
    // --- Demo Data ---
    const urgentNeeds = [
      { id: 1, site: 'Lembah Klang Support Site', status: 'CRITICAL', items: '30 Rice Packs (5kg), 60 Water Boxes, 25 Baby Milk Tins', updated: '15 mins ago' },
      { id: 2, site: 'Northern Community Hub (Kedah/Penang)', status: 'MODERATE', items: '20 Infant Formula Tins, 40 Biscuit Packs', updated: '1 hour ago' },
      { id: 3, site: 'East Coast Relief Center (Kelantan)', status: 'CRITICAL', items: '50 Hygiene Kits, 80 Ready-to-Eat Halal Meals', updated: '30 mins ago' },
      { id: 4, site: 'Southern Aid Station (Johor)', status: 'MODERATE', items: '25 Cooking Oil Bottles, 30 Canned Food Packs', updated: '2 hours ago' }
    ];

    const stages = ['Received', 'Verified', 'In Transit', 'Delivered'];

    let requests = [
      {
        id: 'RH-2049',
        name: 'Amina K.',
        location: 'Lembah Klang Support Site',
        size: 4,
        needs: ['Halal Basic Grains & Rice', 'Baby Formula & Child Food'],
        statusIndex: 2,
        updated: '27 Dec, 4:45 PM'
      }
    ];

    // --- Translations ---
    const i18n = {
      en: {
        tagline: 'Humanitarian Food Bank (Conflict Aid)',
        emergency: 'Emergency: 999',
        navHome: 'Home',
        navRequest: 'Request Aid',
        navDonor: 'Urgent Needs (Donor)',
        navTrack: 'Track Status',
        navVolunteer: 'Volunteer Login',
        heroBadge: 'Rapid Conflict & Disaster Food Relief',
        heroTitle: 'Coordinating Food Aid for Displaced & Affected Communities in Malaysia',
        heroDesc: 'Connecting families in urgent need with verified donors, NGOs, and field volunteers quickly, safely, and with dignity.',
        btnNeedAid: 'I Need Food Aid',
        btnDonate: 'I Want to Donate',
        statSites: 'Active Support Sites',
        statPacks: 'Food Packs Distributed',
        statActive: 'Active Requests Today',
        howTitle: 'How ReliefHarvest MY Works'
      },
      my: {
        tagline: 'Bank Makanan Kemanusiaan (Bantuan Konflik)',
        emergency: 'Kecemasan: 999',
        navHome: 'Utama',
        navRequest: 'Mohon Bantuan',
        navDonor: 'Keperluan Mendesak',
        navTrack: 'Semak Status',
        navVolunteer: 'Log Masuk Sukarelawan',
        heroBadge: 'Bantuan Makanan Konflik & Bencana Pantas',
        heroTitle: 'Menyelaras Bantuan Makanan Untuk Komuniti Terjejas di Malaysia',
        heroDesc: 'Menghubungkan keluarga yang memerlukan dengan penderma, NGO, dan sukarelawan secara pantas, selamat, dan bermaruah.',
        btnNeedAid: 'Saya Perlukan Bantuan',
        btnDonate: 'Saya Ingin Menyumbang',
        statSites: 'Lokasi Aktif',
        statPacks: 'Pek Makanan Diagihkan',
        statActive: 'Permohonan Aktif Hari Ini',
        howTitle: 'Cara ReliefHarvest MY Berfungsi'
      }
    };

    function setLanguage(lang) {
      document.getElementById('lang-en').className = lang === 'en' ? 'px-2.5 py-1 rounded-md bg-white shadow-sm text-brand-900' : 'px-2.5 py-1 rounded-md text-slate-600';
      document.getElementById('lang-my').className = lang === 'my' ? 'px-2.5 py-1 rounded-md bg-white shadow-sm text-brand-900' : 'px-2.5 py-1 rounded-md text-slate-600';
      document.querySelectorAll('[data-i18n]').forEach(el => {
        const key = el.getAttribute('data-i18n');
        if (i18n[lang][key]) el.textContent = i18n[lang][key];
      });
    }

    function showScreen(name) {
      document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
      document.getElementById('screen-' + name).classList.add('active');
      document.getElementById('nav-' + name).classList.add('active');
      if (name === 'donor') renderNeeds();
      if (name === 'track') lookupRequest();
      if (name === 'volunteer') renderVolunteerTable();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function adjustFamily(delta) {
      const el = document.getElementById('req-size');
      const next = Math.min(20, Math.max(1, parseInt(el.value || 1) + delta));
      el.value = next;
    }

    function showToast(msg) {
      const t = document.getElementById('toast');
      t.textContent = msg;
      t.classList.remove('hidden');
      setTimeout(() => t.classList.add('hidden'), 3000);
    }

    function submitRequest(e) {
      e.preventDefault();
      const name = document.getElementById('req-name').value.trim();
      const location = document.getElementById('req-location').value;
      const size = parseInt(document.getElementById('req-size').value);
      const needs = Array.from(document.querySelectorAll('input[name="needs"]:checked')).map(c => c.value);
      const newId = 'RH-' + Math.floor(2050 + Math.random() * 7900);

      requests.unshift({
        id: newId,
        name,
        location,
        size,
        needs: needs.length ? needs : ['Basic Food Pack'],
        statusIndex: 0,
        updated: 'Just now'
      });

      document.getElementById('stat-requests').textContent = requests.length;
      document.getElementById('new-track-id').textContent = newId;
      document.getElementById('track-input').value = newId;
      document.getElementById('req-success').classList.remove('hidden');
      e.target.reset();
      document.getElementById('req-size').value = 4;
      showToast('Aid request ' + newId + ' submitted!');
    }

    function renderNeeds() {
      const filter = document.getElementById('filter-status').value;
      const container = document.getElementById('needs-list');
      const filtered = urgentNeeds.filter(n => filter === 'ALL' || n.status === filter);
      container.innerHTML = filtered.map(n => `
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="text-xs font-extrabold px-2.5 py-1 rounded-full ${n.status === 'CRITICAL' ? 'bg-red-100 text-red-700' : 'bg-amber-100 text-amber-800'}">
                ${n.status}
              </span>
              <span class="text-xs text-slate-400">Updated ${n.updated}</span>
            </div>
            <h3 class="font-bold text-slate-900 mb-1">${n.site}</h3>
            <p class="text-sm text-slate-600 mb-4"><strong>Needed:</strong> ${n.items}</p>
          </div>
          <button onclick="pledgeDonation('${n.site}')" class="w-full bg-brand-900 hover:bg-brand-800 text-white text-sm font-bold py-2.5 rounded-xl transition">
            Donate to This Site
          </button>
        </div>
      `).join('');
    }

    function pledgeDonation(site) {
      showToast('Thank you! Donation pledge logged for ' + site + '.');
    }

    function lookupRequest() {
      const id = document.getElementById('track-input').value.trim().toUpperCase();
      const req = requests.find(r => r.id === id);
      const box = document.getElementById('track-result');
      if (!req) {
        box.innerHTML = `<p class="text-sm text-red-600 font-semibold">No request found for ID "${id}". Try RH-2049.</p>`;
        return;
      }
      box.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-3 border-b border-slate-200">
          <div>
            <h3 class="font-extrabold text-slate-900">${req.id} — ${req.name}</h3>
            <p class="text-xs text-slate-500">${req.location} &bull; Family of ${req.size}</p>
          </div>
          <span class="bg-brand-100 text-brand-900 text-xs font-bold px-3 py-1 rounded-full">${stages[req.statusIndex]}</span>
        </div>
        <div class="space-y-3">
          ${stages.map((st, idx) => {
            const done = idx <= req.statusIndex;
            return `
              <div class="flex items-center gap-3">
                <div class="w-7 h-7 rounded-full flex items-center justify-center text-xs font-bold ${done ? 'bg-brand-900 text-white' : 'bg-slate-200 text-slate-500'}">
                  ${done ? '<i class="fa-solid fa-check"></i>' : idx + 1}
                </div>
                <span class="text-sm font-semibold ${done ? 'text-slate-900' : 'text-slate-400'}">${st}</span>
              </div>
            `;
          }).join('')}
        </div>
      `;
    }

    function renderVolunteerTable() {
      const tbody = document.getElementById('volunteer-table');
      tbody.innerHTML = requests.map(r => `
        <tr>
          <td class="py-3 px-3 font-mono font-bold text-brand-900">${r.id}</td>
          <td class="py-3 px-3">${r.name}</td>
          <td class="py-3 px-3">${r.location}</td>
          <td class="py-3 px-3">${r.size}</td>
          <td class="py-3 px-3">
            <span class="bg-slate-100 text-slate-800 text-xs font-bold px-2.5 py-1 rounded-full">${stages[r.statusIndex]}</span>
          </td>
          <td class="py-3 px-3 text-right">
            ${r.statusIndex < 3
              ? `<button onclick="advanceStatus('${r.id}')" class="bg-brand-900 hover:bg-brand-800 text-white text-xs font-bold px-3 py-1.5 rounded-lg">Next Stage</button>`
              : `<span class="text-xs font-bold text-emerald-700"><i class="fa-solid fa-check-double"></i> Completed</span>`
            }
          </td>
        </tr>
      `).join('');
    }

    function advanceStatus(id) {
      const req = requests.find(r => r.id === id);
      if (req && req.statusIndex < 3) {
        req.statusIndex++;
        renderVolunteerTable();
        showToast(id + ' updated to ' + stages[req.statusIndex]);
      }
    }

    // Initial render
    renderNeeds();
    lookupRequest();
    renderVolunteerTable();
  </script>
</body>
</html>
