# Ruang-Arabic-
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ruang Arabic — Prototipe Maharah Qira'ah</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #F7F6F2;
      --surface: #FFFFFF;
      --teal: #0F6E6E;
      --teal-dark: #0A4E4E;
      --amber: #D97706;
      --amber-soft: #FEF3C7;
      --text: #1A2424;
      --muted: #526060;
      --border: #D9E2E2;
      --ok-bg: #ECFDF5;
      --ok-fg: #065F46;
      --err-bg: #FEF2F2;
      --err-fg: #991B1B;
      --ar-size: 28px;
      --ui-size: 15px;
      --ar-lh: 2.15;
    }

    body.high-contrast {
      --bg: #FFFFFF;
      --surface: #FFFFFF;
      --teal: #083D3D;
      --teal-dark: #052929;
      --amber: #9A3412;
      --amber-soft: #FFEDD5;
      --text: #000000;
      --muted: #1F2937;
      --border: #000000;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
      font-size: var(--ui-size);
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    .topbar {
      position: sticky;
      top: 0;
      z-index: 20;
      background: var(--teal-dark);
      color: #FFFFFF;
      padding: 12px 18px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
      border-bottom: 3px solid var(--amber);
    }

    .brand-meta strong { font-size: 1.05rem; letter-spacing: 0.2px; }
    .brand-meta span { display: block; font-size: 0.8rem; opacity: 0.9; }

    .screen-switcher {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .screen-switcher button {
      min-height: 36px;
      padding: 6px 10px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,0.35);
      background: transparent;
      color: #FFFFFF;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .screen-switcher button[aria-selected="true"] {
      background: var(--amber);
      color: #FFFFFF;
      border-color: var(--amber);
    }

    .stage {
      min-height: calc(100vh - 66px);
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 24px 14px 48px;
    }

    .phone {
      width: 100%;
      max-width: 410px;
      min-height: 760px;
      background: var(--bg);
      border: 2px solid var(--border);
      border-radius: 28px;
      overflow: hidden;
      box-shadow: 0 18px 40px rgba(10, 78, 78, 0.14);
      display: flex;
      flex-direction: column;
    }

    .phone-header {
      background: var(--teal);
      color: #FFFFFF;
      padding: 16px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .phone-header h1 {
      margin: 0;
      font-size: 1.05rem;
      font-weight: 700;
    }

    .phone-content {
      flex: 1;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .card {
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: 16px;
      padding: 14px;
    }

    .rtl {
      direction: rtl;
      text-align: right;
      font-family: 'Amiri', serif;
      font-size: var(--ar-size);
      line-height: var(--ar-lh);
    }

    .word-btn {
      display: inline;
      padding: 2px 5px;
      margin: 0 1px;
      border-radius: 6px;
      border: none;
      background: transparent;
      color: inherit;
      font: inherit;
      cursor: pointer;
    }

    .word-btn:hover, .word-btn.active {
      background: var(--amber-soft);
      outline: 2px solid var(--amber);
    }

    .btn {
      min-height: 48px;
      width: 100%;
      padding: 12px 16px;
      border-radius: 12px;
      border: 2px solid var(--teal);
      background: var(--teal);
      color: #FFFFFF;
      font-size: 0.95rem;
      font-weight: 700;
      cursor: pointer;
    }

    .btn.secondary {
      background: var(--surface);
      color: var(--teal-dark);
    }

    .btn.amber {
      background: var(--amber);
      border-color: var(--amber);
      color: #FFFFFF;
    }

    .level-grid, .quick-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      border: 1px solid currentColor;
    }

    .pill.running { background: var(--amber-soft); color: var(--amber); }
    .pill.open { background: var(--ok-bg); color: var(--ok-fg); }
    .pill.locked { background: #F1F5F9; color: var(--muted); }

    .topic-item {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      width: 100%;
      text-align: left;
      background: var(--surface);
      border: 1.5px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      cursor: pointer;
    }

    .topic-item:disabled { opacity: 0.65; cursor: not-allowed; }

    .chips {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      direction: rtl;
    }

    .tile {
      min-height: 46px;
      padding: 8px 14px;
      border-radius: 10px;
      border: 1.5px solid var(--teal);
      background: var(--surface);
      color: var(--text);
      font-family: 'Amiri', serif;
      font-size: 1.25rem;
      cursor: pointer;
    }

    .tile.selected {
      background: var(--teal);
      color: #FFFFFF;
    }

    .feedback-box {
      border-radius: 14px;
      padding: 14px;
      border: 1.5px solid var(--border);
    }

    .feedback-box.ok { background: var(--ok-bg); color: var(--ok-fg); }
    .feedback-box.err { background: var(--err-bg); color: var(--err-fg); }

    .control-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin: 10px 0;
    }

    .bottom-nav {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      background: var(--surface);
      border-top: 1.5px solid var(--border);
    }

    .bottom-nav button {
      min-height: 54px;
      border: none;
      background: transparent;
      color: var(--muted);
      font-size: 0.78rem;
      font-weight: 700;
      cursor: pointer;
    }

    .bottom-nav button.active {
      color: var(--teal-dark);
      border-top: 3px solid var(--teal);
    }

    .hidden { display: none !important; }
    .muted { color: var(--muted); font-size: 0.88rem; }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="brand-meta">
      <strong>Ruang Arabic — Prototipe Maharah Qira'ah</strong>
      <span>Nursahid (2481020059) • 8 Layar Interaktif RTL</span>
    </div>
    <nav class="screen-switcher" aria-label="Pilih Layar Prototipe" id="switcher"></nav>
  </header>

  <main class="stage">
    <section class="phone" aria-label="Pratinjau Layar Aplikasi">
      <div class="phone-header">
        <h1 id="headerTitle">1. Onboarding</h1>
        <span class="pill open" id="levelBadge">Pemula</span>
      </div>

      <div class="phone-content">
        <!-- 1. Onboarding -->
        <div id="screen-1" class="screen">
          <div class="card" style="text-align:center;">
            <div class="rtl" style="font-size:1.85rem; color:var(--teal-dark); font-weight:700;">
              أَهْلًا بِكُمْ فِي رُوَانْغْ عَرَبِيّ
            </div>
            <p class="muted">Latihan membaca pemahaman teks Arab pendek berharakat secara bertahap dengan dukungan aksesibilitas.</p>
          </div>
          <div class="card">
            <strong>Pilih Level Awal</strong>
            <div class="level-grid" style="margin-top:10px;">
              <button class="btn secondary level-btn" data-level="Pemula">Pemula</button>
              <button class="btn secondary level-btn" data-level="Menengah">Menengah</button>
            </div>
            <p class="muted" style="margin-top:10px;">Privasi lokal: progres tersimpan di peramban tanpa akun atau pelacakan iklan.</p>
          </div>
          <button class="btn amber" onclick="goScreen(2)">Mulai Membaca →</button>
        </div>

        <!-- 2. Beranda -->
        <div id="screen-2" class="screen hidden">
          <div class="card">
            <div class="muted">Assalamu'alaikum,</div>
            <strong style="font-size:1.15rem;">Nursahid • NIM 2481020059</strong>
            <div class="control-row" style="margin-top:10px;">
              <span>Target Harian: <strong>10 menit</strong></span>
              <span class="pill open">✓ Akurasi 88%</span>
            </div>
            <div class="muted">Streak belajar: 3 hari berturut-turut</div>
          </div>
          <div class="card" style="background:var(--teal-dark); color:#fff;">
            <div style="font-size:0.8rem; opacity:0.85;">LANJUTKAN BACAAN</div>
            <div class="rtl" style="font-size:1.45rem; margin:6px 0;">الرِّيَاضَةُ فِي الْمَدْرَسَةِ</div>
            <button class="btn amber" onclick="goScreen(4)">Buka Halaman Materi</button>
          </div>
          <div class="quick-grid">
            <button class="btn secondary" onclick="goScreen(3)">Menu Materi</button>
            <button class="btn secondary" onclick="goScreen(5)">Aktivitas</button>
            <button class="btn secondary" onclick="goScreen(7)">Profil & Progres</button>
            <button class="btn secondary" onclick="goScreen(8)">Aksesibilitas</button>
          </div>
        </div>

        <!-- 3. Menu Materi -->
        <div id="screen-3" class="screen hidden">
          <button class="topic-item" onclick="goScreen(4)">
            <div>
              <strong>1. الرِّيَاضَةُ فِي الْمَدْرَسَةِ</strong>
              <div class="muted">Level Pemula • 3 menit</div>
            </div>
            <span class="pill running">Berjalan</span>
          </button>
          <button class="topic-item" onclick="goScreen(4)">
            <div>
              <strong>2. فِي الْمَكْتَبَةِ</strong>
              <div class="muted">Level Menengah • 5 menit</div>
            </div>
            <span class="pill open">Tersedia</span>
          </button>
          <button class="topic-item" disabled>
            <div>
              <strong>3. رِحْلَةٌ عِلْمِيَّةٌ</strong>
              <div class="muted">Terbuka setelah unit 2</div>
            </div>
            <span class="pill locked">Terkunci</span>
          </button>
        </div>

        <!-- 4. Halaman Materi -->
        <div id="screen-4" class="screen hidden">
          <div class="card">
            <div class="control-row">
              <strong>Teks Bacaan (RTL)</strong>
              <button class="btn secondary" style="width:auto; min-height:38px; padding:6px 12px;" id="harakatToggle" onclick="toggleHarakat()">
                Harakat: Aktif
              </button>
            </div>
            <div class="rtl" id="passageBox"></div>
          </div>
          <div class="card" id="glossaryCard">
            <div class="muted">Glosarium Ketuk-Kata</div>
            <strong id="glossWord">الرِّيَاضَةُ</strong> — <span id="glossMeaning">olahraga (akar: ر-ي-ض)</span>
          </div>
          <button class="btn" onclick="goScreen(5)">Lanjut ke Latihan Pemahaman →</button>
        </div>

        <!-- 5. Aktivitas Interaktif -->
        <div id="screen-5" class="screen hidden">
          <div class="card">
            <strong>Soal 1 — Pemahaman Bacaan</strong>
            <div class="rtl" style="font-size:1.35rem; margin:6px 0;">مَاذَا تُفِيدُ الرِّيَاضَةُ فِي الْمَدْرَسَةِ؟</div>
            <div style="display:flex; flex-direction:column; gap:8px;">
              <label><input type="radio" name="mcq" value="ok" checked /> <span class="rtl" style="font-size:1.15rem;">تُقَوِّي الْجِسْمَ وَالْعَقْلَ</span></label>
              <label><input type="radio" name="mcq" value="err" /> <span class="rtl" style="font-size:1.15rem;">تُضْعِفُ النَّشَاطَ</span></label>
            </div>
          </div>
          <div class="card">
            <strong>Soal 2 — Susun Kalimat RTL</strong>
            <p class="muted">Ketuk potongan kata untuk menyusun kalimat:</p>
            <div class="chips" id="tileBank"></div>
            <div class="muted" style="margin-top:8px;">Susunan Anda: <strong id="builtSentence" class="rtl" style="font-size:1.15rem;">—</strong></div>
          </div>
          <button class="btn amber" onclick="submitQuiz()">Periksa Jawaban</button>
        </div>

        <!-- 6. Umpan Balik -->
        <div id="screen-6" class="screen hidden">
          <div class="feedback-box ok" id="feedbackBox">
            <strong id="feedbackTitle">✓ Skor 100/100 — Pemahaman Tepat</strong>
            <p id="feedbackEvidence" style="margin:8px 0 0;">Bukti teks: «الرِّيَاضَةُ تُقَوِّي الْجِسْمَ وَالْعَقْلَ».</p>
          </div>
          <div class="card">
            <strong>Penjelasan Singkat</strong>
            <p class="muted" id="feedbackExplain">Jawaban selaras dengan kalimat utama paragraf dan susunan subjek-predikat RTL.</p>
          </div>
          <button class="btn secondary" onclick="goScreen(5)">Ulangi Latihan</button>
          <button class="btn" onclick="goScreen(7)">Lihat Profil & Progres</button>
        </div>

        <!-- 7. Profil & Progres -->
        <div id="screen-7" class="screen hidden">
          <div class="card">
            <strong>Nursahid</strong>
            <div class="muted">NIM 2481020059 • Pendidikan Bahasa Arab</div>
            <div class="level-grid" style="margin-top:12px;">
              <div class="card" style="padding:10px; text-align:center;">
                <strong style="font-size:1.35rem; color:var(--teal);">6</strong>
                <div class="muted">Bacaan Selesai</div>
              </div>
              <div class="card" style="padding:10px; text-align:center;">
                <strong style="font-size:1.35rem; color:var(--amber);">90%</strong>
                <div class="muted">Akurasi Terakhir</div>
              </div>
            </div>
          </div>
          <div class="card">
            <strong>Penguasaan Topik</strong>
            <p class="muted">1. الرِّيَاضَةُ فِي الْمَدْرَسَةِ — 92%</p>
            <p class="muted">2. فِي الْمَكْتَبَةِ — 80%</p>
          </div>
        </div>

        <!-- 8. Pengaturan Aksesibilitas -->
        <div id="screen-8" class="screen hidden">
          <div class="card">
            <strong>Kenyamanan Visual & Aksesibilitas</strong>
            <div class="control-row">
              <label for="arRange">Ukuran Huruf Arab</label>
              <input id="arRange" type="range" min="22" max="42" value="28" oninput="updateFontSizes()" />
            </div>
            <div class="control-row">
              <label for="uiRange">Ukuran Teks UI</label>
              <input id="uiRange" type="range" min="13" max="19" value="15" oninput="updateFontSizes()" />
            </div>
            <div class="control-row">
              <label for="contrastChk">Mode Kontras Tinggi</label>
              <input id="contrastChk" type="checkbox" onchange="document.body.classList.toggle('high-contrast', this.checked)" />
            </div>
            <div class="control-row">
              <label for="spacingChk">Spasi Baris Longgar</label>
              <input id="spacingChk" type="checkbox" onchange="document.documentElement.style.setProperty('--ar-lh', this.checked ? '2.65' : '2.15')" />
            </div>
          </div>
          <div class="card">
            <strong>Privasi & Penyimpanan</strong>
            <p class="muted">Seluruh preferensi dan catatan progres disimpan secara lokal di perangkat tanpa mengirim data ke server eksternal.</p>
          </div>
        </div>
      </div>

      <nav class="bottom-nav" aria-label="Navigasi Utama">
        <button data-nav="2" onclick="goScreen(2)">Beranda</button>
        <button data-nav="3" onclick="goScreen(3)">Materi</button>
        <button data-nav="5" onclick="goScreen(5)">Aktivitas</button>
        <button data-nav="7" onclick="goScreen(7)">Profil</button>
      </nav>
    </section>
  </main>

  <script>
    const SCREENS = [
      '1. Onboarding', '2. Beranda', '3. Menu Materi', '4. Halaman Materi',
      '5. Aktivitas', '6. Umpan Balik', '7. Profil', '8. Aksesibilitas'
    ];

    const WORDS = [
      { v: 'الرِّيَاضَةُ', u: 'الرياضة', m: 'olahraga (akar: ر-ي-ض)' },
      { v: 'فِي', u: 'في', m: 'di / di dalam (huruf jar)' },
      { v: 'الْمَدْرَسَةِ', u: 'المدرسة', m: 'sekolah (akar: د-ر-س)' },
      { v: 'تُقَوِّي', u: 'تقوي', m: 'menguatkan (akar: ق-و-ي)' },
      { v: 'الْجِسْمَ', u: 'الجسم', m: 'tubuh / badan (akar: ج-س-م)' },
      { v: 'وَالْعَقْلَ.', u: 'والعقل.', m: 'dan akal (akar: ع-ق-ل)' }
    ];

    const TILES = ['الرِّيَاضَةُ', 'تُقَوِّي', 'الْجِسْمَ', 'فِي الْمَدْرَسَةِ'];
    let selectedTiles = [];
    let showHarakat = true;

    const switcher = document.getElementById('switcher');
    SCREENS.forEach((label, idx) => {
      const btn = document.createElement('button');
      btn.textContent = label;
      btn.dataset.idx = idx + 1;
      btn.onclick = () => goScreen(idx + 1);
      switcher.appendChild(btn);
    });

    function goScreen(n) {
      document.querySelectorAll('.screen').forEach((el, i) => {
        el.classList.toggle('hidden', i + 1 !== n);
      });
      document.getElementById('headerTitle').textContent = SCREENS[n - 1];
      switcher.querySelectorAll('button').forEach((b) => {
        b.setAttribute('aria-selected', String(Number(b.dataset.idx) === n));
      });
      document.querySelectorAll('.bottom-nav button').forEach((b) => {
        b.classList.toggle('active', Number(b.dataset.nav) === n);
      });
    }

    function renderPassage() {
      const box = document.getElementById('passageBox');
      box.innerHTML = '';
      WORDS.forEach((w, idx) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'word-btn' + (idx === 0 ? ' active' : '');
        btn.textContent = showHarakat ? w.v : w.u;
        btn.onclick = () => {
          box.querySelectorAll('.word-btn').forEach(x => x.classList.remove('active'));
          btn.classList.add('active');
          document.getElementById('glossWord').textContent = showHarakat ? w.v : w.u;
          document.getElementById('glossMeaning').textContent = w.m;
        };
        box.appendChild(btn);
        box.appendChild(document.createTextNode(' '));
      });
    }

    function toggleHarakat() {
      showHarakat = !showHarakat;
      document.getElementById('harakatToggle').textContent = 'Harakat: ' + (showHarakat ? 'Aktif' : 'Sembunyi');
      renderPassage();
    }

    function renderTiles() {
      const bank = document.getElementById('tileBank');
      bank.innerHTML = '';
      TILES.forEach((t) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.className = 'tile' + (selectedTiles.includes(t) ? ' selected' : '');
        btn.textContent = t;
        btn.onclick = () => {
          if (selectedTiles.includes(t)) {
            selectedTiles = selectedTiles.filter(x => x !== t);
          } else {
            selectedTiles.push(t);
          }
          document.getElementById('builtSentence').textContent = selectedTiles.join(' ') || '—';
          renderTiles();
        };
        bank.appendChild(btn);
      });
    }

    function submitQuiz() {
      const mcq = document.querySelector('input[name="mcq"]:checked')?.value;
      const expected = ['الرِّيَاضَةُ', 'تُقَوِّي', 'الْجِسْمَ', 'فِي الْمَدْرَسَةِ'];
      const orderOk = JSON.stringify(selectedTiles) === JSON.stringify(expected);
      const score = (mcq === 'ok' ? 50 : 0) + (orderOk ? 50 : 0);

      const box = document.getElementById('feedbackBox');
      box.className = 'feedback-box ' + (score >= 50 ? 'ok' : 'err');
      document.getElementById('feedbackTitle').textContent =
        (score === 100 ? '✓ ' : '• ') + `Skor ${score}/100`;
      document.getElementById('feedbackEvidence').textContent =
        `Pilihan ganda: ${mcq === 'ok' ? 'Benar' : 'Perlu ditinjau'} • Susun kalimat: ${orderOk ? 'Tepat' : 'Coba urutkan kembali'}.`;
      goScreen(6);
    }

    function updateFontSizes() {
      document.documentElement.style.setProperty('--ar-size', document.getElementById('arRange').value + 'px');
      document.documentElement.style.setProperty('--ui-size', document.getElementById('uiRange').value + 'px');
    }

    document.querySelectorAll('.level-btn').forEach((btn) => {
      btn.onclick = () => {
        document.getElementById('levelBadge').textContent = btn.dataset.level;
        document.querySelectorAll('.level-btn').forEach(b => b.classList.remove('amber'));
        btn.classList.add('amber');
      };
    });

    renderPassage();
    renderTiles();
    goScreen(1);
  </script>
</body>
</html>
