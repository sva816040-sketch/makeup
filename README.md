
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sava · Makeup</title>
  <!-- Font & Ikon -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet" />
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" />
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: #faf7f5;
      color: #1e1e1e;
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* container utama */
    .app {
      max-width: 1200px;
      margin: 0 auto;
      padding: 1.5rem 2rem;
      width: 100%;
      flex: 1;
    }

    /* header / navbar */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 0.75rem 0 1.5rem 0;
      border-bottom: 1px solid rgba(0,0,0,0.04);
      flex-wrap: wrap;
      gap: 1rem;
    }

    .logo {
      font-size: 1.9rem;
      font-weight: 800;
      letter-spacing: -0.5px;
      color: #2c1810;
      display: flex;
      align-items: center;
      gap: 6px;
    }
    .logo i {
      color: #b85c4a;
      font-size: 1.8rem;
    }
    .logo span {
      background: #b85c4a;
      color: white;
      font-size: 0.7rem;
      font-weight: 600;
      padding: 0.2rem 0.7rem;
      border-radius: 20px;
      margin-left: 4px;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      font-weight: 500;
      color: #3a2a24;
    }
    .nav-links a {
      text-decoration: none;
      color: inherit;
      font-size: 0.95rem;
      transition: 0.2s;
      border-bottom: 2px solid transparent;
      padding-bottom: 4px;
    }
    .nav-links a:hover {
      border-bottom-color: #b85c4a;
      color: #b85c4a;
    }

    .login-btn {
      background: #2c1810;
      color: white;
      border: none;
      padding: 0.6rem 1.6rem;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.9rem;
      cursor: pointer;
      transition: 0.2s;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 4px 8px rgba(44,24,16,0.08);
    }
    .login-btn i {
      font-size: 0.9rem;
    }
    .login-btn:hover {
      background: #b85c4a;
      transform: scale(0.97);
    }

    /* hero / banner */
    .hero {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      margin: 2.5rem 0 3rem 0;
      gap: 2rem;
    }
    .hero-text {
      flex: 1 1 300px;
    }
    .hero-text h1 {
      font-size: 3.2rem;
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -1.5px;
      color: #1e0f0a;
    }
    .hero-text h1 i {
      color: #b85c4a;
    }
    .hero-text p {
      font-size: 1.1rem;
      color: #4d3c35;
      margin: 1.2rem 0 2rem 0;
      max-width: 450px;
      font-weight: 400;
    }
    .hero-btn {
      background: #b85c4a;
      border: none;
      color: white;
      padding: 0.9rem 2.4rem;
      border-radius: 60px;
      font-weight: 700;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.2s;
      box-shadow: 0 8px 18px rgba(184,92,74,0.25);
      display: inline-flex;
      align-items: center;
      gap: 10px;
    }
    .hero-btn i {
      font-size: 1rem;
    }
    .hero-btn:hover {
      background: #2c1810;
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(44,24,16,0.25);
    }

    .hero-image {
      flex: 1 1 300px;
      background: #e8ddd8;
      border-radius: 48px 48px 48px 12px;
      padding: 1.8rem 1.8rem 0.8rem 1.8rem;
      display: flex;
      justify-content: center;
      align-items: flex-end;
      min-height: 240px;
      background-image: radial-gradient(circle at 20% 30%, #f3e9e4, #dccbc2);
      box-shadow: 0 20px 30px -10px rgba(0,0,0,0.05);
    }
    .hero-image i {
      font-size: 7rem;
      color: #4d2f26;
      opacity: 0.6;
      transform: rotate(-8deg);
    }
    .hero-image span {
      font-size: 1.2rem;
      font-weight: 600;
      color: #2c1810;
      background: rgba(255,255,255,0.6);
      backdrop-filter: blur(4px);
      padding: 0.3rem 1rem;
      border-radius: 60px;
      margin-left: 10px;
      letter-spacing: 0.5px;
    }

    /* produk grid */
    .section-title {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin: 2rem 0 1.5rem 0;
      flex-wrap: wrap;
    }
    .section-title h2 {
      font-weight: 700;
      font-size: 1.8rem;
      color: #1e0f0a;
    }
    .section-title h2 i {
      color: #b85c4a;
      margin-right: 8px;
    }
    .section-title a {
      color: #b85c4a;
      font-weight: 600;
      text-decoration: none;
      font-size: 0.95rem;
      border-bottom: 1px solid transparent;
    }
    .section-title a:hover {
      border-bottom-color: #b85c4a;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
      gap: 2rem;
      margin-bottom: 3rem;
    }

    .product-card {
      background: white;
      border-radius: 28px;
      padding: 1.2rem 1rem 1.5rem 1rem;
      box-shadow: 0 6px 20px rgba(0,0,0,0.02);
      transition: 0.25s ease;
      text-align: center;
      border: 1px solid #f0e8e3;
    }
    .product-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 18px 30px -8px rgba(44,24,16,0.1);
      border-color: #dccbc2;
    }
    .product-card .icon {
      font-size: 3.5rem;
      color: #4d2f26;
      background: #f3ece8;
      width: 80px;
      height: 80px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-radius: 60px;
      margin: 0 auto 0.8rem auto;
    }
    .product-card h3 {
      font-weight: 700;
      font-size: 1.1rem;
      margin-bottom: 0.25rem;
      color: #1e0f0a;
    }
    .product-card .desc {
      font-size: 0.8rem;
      color: #6b574e;
      margin-bottom: 0.5rem;
    }
    .product-card .price {
      font-weight: 700;
      color: #b85c4a;
      font-size: 1.1rem;
      letter-spacing: -0.3px;
    }
    .product-card .price small {
      font-weight: 400;
      color: #88746a;
      font-size: 0.7rem;
      margin-left: 4px;
    }
    .product-card .add {
      margin-top: 0.8rem;
      background: #f2eae6;
      border: none;
      padding: 0.4rem 1.2rem;
      border-radius: 40px;
      font-weight: 600;
      font-size: 0.8rem;
      color: #2c1810;
      cursor: pointer;
      transition: 0.15s;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .product-card .add:hover {
      background: #b85c4a;
      color: white;
    }

    /* login modal */
    .modal-overlay {
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(20, 10, 8, 0.5);
      backdrop-filter: blur(6px);
      display: flex;
      align-items: center;
      justify-content: center;
      visibility: hidden;
      opacity: 0;
      transition: 0.2s;
      z-index: 999;
    }
    .modal-overlay.show {
      visibility: visible;
      opacity: 1;
    }
    .modal-box {
      background: white;
      padding: 2.8rem 2.5rem 2.5rem 2.5rem;
      border-radius: 48px;
      width: 100%;
      max-width: 380px;
      box-shadow: 0 40px 60px rgba(0,0,0,0.2);
      text-align: center;
      transform: scale(0.95);
      transition: 0.25s;
      position: relative;
    }
    .modal-overlay.show .modal-box {
      transform: scale(1);
    }
    .modal-box h2 {
      font-weight: 700;
      color: #1e0f0a;
      margin-bottom: 0.5rem;
      font-size: 1.8rem;
    }
    .modal-box h2 i {
      color: #b85c4a;
      margin-right: 6px;
    }
    .modal-box p {
      color: #6b574e;
      font-size: 0.9rem;
      margin-bottom: 1.8rem;
    }
    .modal-box input {
      width: 100%;
      padding: 0.9rem 1.2rem;
      border: 1px solid #e4d8d2;
      border-radius: 60px;
      font-size: 1rem;
      background: #faf7f5;
      outline: none;
      transition: 0.2s;
      margin-bottom: 1rem;
    }
    .modal-box input:focus {
      border-color: #b85c4a;
      background: white;
      box-shadow: 0 0 0 4px rgba(184,92,74,0.08);
    }
    .modal-box .login-submit {
      width: 100%;
      background: #2c1810;
      border: none;
      color: white;
      padding: 0.9rem;
      border-radius: 60px;
      font-weight: 700;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.2s;
      margin-top: 0.2rem;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
    }
    .modal-box .login-submit:hover {
      background: #b85c4a;
    }
    .modal-box .close-modal {
      position: absolute;
      top: 16px;
      right: 22px;
      font-size: 1.6rem;
      background: none;
      border: none;
      color: #88746a;
      cursor: pointer;
      transition: 0.2s;
      line-height: 1;
    }
    .modal-box .close-modal:hover {
      color: #1e0f0a;
      transform: rotate(90deg);
    }
    .modal-box .error-msg {
      color: #b85c4a;
      font-size: 0.85rem;
      margin: 0.5rem 0 0.2rem 0;
      min-height: 1.5rem;
      font-weight: 500;
    }
    .login-status-badge {
      background: #e8ddd8;
      padding: 0.3rem 1.2rem;
      border-radius: 60px;
      font-weight: 600;
      font-size: 0.8rem;
      color: #2c1810;
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }
    .login-status-badge i {
      color: #2c1810;
    }

    /* footer */
    .footer {
      margin-top: 3rem;
      border-top: 1px solid #e4d8d2;
      padding: 1.8rem 0 0.8rem 0;
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 1rem;
      font-size: 0.9rem;
      color: #6b574e;
    }
    .footer i {
      color: #b85c4a;
      margin: 0 4px;
    }

    /* responsif */
    @media (max-width: 700px) {
      .app { padding: 1rem 1.2rem; }
      .hero-text h1 { font-size: 2.4rem; }
      .nav-links { gap: 1rem; }
      .navbar { flex-direction: column; align-items: stretch; }
      .nav-links { justify-content: center; flex-wrap: wrap; }
      .login-btn { justify-content: center; }
      .hero { margin-top: 1rem; }
    }
  </style>
</head>
<body>
<div class="app">

  <!-- navbar -->
  <header class="navbar">
    <div class="logo">
      <i class="fas fa-paint-brush"></i> Sava <span>makeup</span>
    </div>
    <div class="nav-links">
      <a href="#">Produk</a>
      <a href="#">Tutorial</a>
      <a href="#">Tentang</a>
      <a href="#">Kontak</a>
    </div>
    <button class="login-btn" id="loginTrigger">
      <i class="fas fa-user-lock"></i> Masuk
    </button>
  </header>

  <!-- hero -->
  <section class="hero">
    <div class="hero-text">
      <h1>Glow <i>•</i> natural <br />by Sava</h1>
      <p>Rangkaian makeup berkualitas untuk tampilan flawless setiap hari. Temukan warna terbaik untukmu.</p>
      <button class="hero-btn"><i class="fas fa-sparkles"></i> Koleksi sekarang</button>
    </div>
    <div class="hero-image">
      <i class="fas fa-palette"></i>
      <span>#SavaGlow</span>
    </div>
  </section>

  <!-- produk -->
  <div class="section-title">
    <h2><i class="fas fa-star"></i> Best Seller</h2>
    <a href="#">Lihat semua <i class="fas fa-arrow-right"></i></a>
  </div>

  <div class="product-grid">
    <div class="product-card">
      <div class="icon"><i class="fas fa-tint"></i></div>
      <h3>Foundation Matte</h3>
      <div class="desc">24 jam, oil control</div>
      <div class="price">Rp189k <small>30ml</small></div>
      <button class="add"><i class="fas fa-plus"></i> Tambah</button>
    </div>
    <div class="product-card">
      <div class="icon"><i class="fas fa-eye"></i></div>
      <h3>Palette Mata</h3>
      <div class="desc">9 warna earthy</div>
      <div class="price">Rp145k <small>9g</small></div>
      <button class="add"><i class="fas fa-plus"></i> Tambah</button>
    </div>
    <div class="product-card">
      <div class="icon"><i class="fas fa-smile"></i></div>
      <h3>Lip Cream</h3>
      <div class="desc">velvet, tahan lama</div>
      <div class="price">Rp99k <small>4g</small></div>
      <button class="add"><i class="fas fa-plus"></i> Tambah</button>
    </div>
    <div class="product-card">
      <div class="icon"><i class="fas fa-spray-can"></i></div>
      <h3>Setting Spray</h3>
      <div class="desc">finish dewy</div>
      <div class="price">Rp135k <small>100ml</small></div>
      <button class="add"><i class="fas fa-plus"></i> Tambah</button>
    </div>
  </div>

  <!-- login status (contoh) -->
  <div style="display: flex; justify-content: flex-end; margin-top: -0.5rem; margin-bottom: 0.5rem;">
    <div id="loginStatus" class="login-status-badge" style="background: #e4d8d2;">
      <i class="fas fa-circle" style="color: #88746a; font-size: 0.5rem;"></i> Belum masuk
    </div>
  </div>

  <!-- footer -->
  <footer class="footer">
    <span>&copy; 2026 Sava · makeup studio</span>
    <span><i class="fab fa-instagram"></i> @sava.makeup  ·  <i class="fab fa-tiktok"></i> sava_beauty</span>
  </footer>
</div>

<!-- MODAL LOGIN -->
<div class="modal-overlay" id="loginModal">
  <div class="modal-box">
    <button class="close-modal" id="closeModalBtn"><i class="fas fa-times"></i></button>
    <h2><i class="fas fa-lock"></i> Masuk</h2>
    <p>Masukkan password untuk mengakses akun Sava.</p>
    <input type="password" id="passwordInput" placeholder="Password" autocomplete="current-password" />
    <button class="login-submit" id="loginSubmitBtn"><i class="fas fa-arrow-right-to-bracket"></i> Login</button>
    <div class="error-msg" id="loginError"></div>
    <div style="margin-top: 1rem; font-size: 0.75rem; color: #b8a69c;">* password: 1245</div>
  </div>
</div>

<script>
  (function() {
    const modal = document.getElementById('loginModal');
    const trigger = document.getElementById('loginTrigger');
    const closeBtn = document.getElementById('closeModalBtn');
    const passwordInput = document.getElementById('passwordInput');
    const loginSubmit = document.getElementById('loginSubmitBtn');
    const errorEl = document.getElementById('loginError');
    const loginStatus = document.getElementById('loginStatus');

    const CORRECT_PASSWORD = '1245';

    // update status badge
    function updateLoginStatus(isLoggedIn) {
      if (isLoggedIn) {
        loginStatus.innerHTML = `<i class="fas fa-circle" style="color: #2c9e5a; font-size: 0.5rem;"></i> Masuk sebagai Sava`;
        loginStatus.style.background = '#dde8e0';
      } else {
        loginStatus.innerHTML = `<i class="fas fa-circle" style="color: #88746a; font-size: 0.5rem;"></i> Belum masuk`;
        loginStatus.style.background = '#e4d8d2';
      }
    }

    // cek status login dari localStorage
    let isLoggedIn = localStorage.getItem('sava_logged') === 'true';
    updateLoginStatus(isLoggedIn);

    // buka modal
    function openModal() {
      modal.classList.add('show');
      passwordInput.value = '';
      errorEl.textContent = '';
      passwordInput.focus();
      document.body.style.overflow = 'hidden';
    }

    // tutup modal
    function closeModal() {
      modal.classList.remove('show');
      document.body.style.overflow = '';
      errorEl.textContent = '';
    }

    // proses login
    function attemptLogin() {
      const entered = passwordInput.value.trim();
      if (entered === CORRECT_PASSWORD) {
        // sukses
        isLoggedIn = true;
        localStorage.setItem('sava_logged', 'true');
        updateLoginStatus(true);
        closeModal();
        // feedback halus
        const btn = loginSubmit;
        btn.innerHTML = '<i class="fas fa-check"></i> Berhasil';
        setTimeout(() => {
          btn.innerHTML = '<i class="fas fa-arrow-right-to-bracket"></i> Login';
        }, 1000);
      } else {
        errorEl.textContent = '❌ Password salah. Coba lagi.';
        passwordInput.value = '';
        passwordInput.focus();
      }
    }

    // event listeners
    trigger.addEventListener('click', openModal);

    closeBtn.addEventListener('click', closeModal);

    // klik overlay (background) untuk tutup
    modal.addEventListener('click', function(e) {
      if (e.target === modal) closeModal();
    });

    // submit login
    loginSubmit.addEventListener('click', attemptLogin);

    // enter key pada input
    passwordInput.addEventListener('keydown', function(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        attemptLogin();
      }
    });

    // logout (klik status badge) -> logout sederhana
    loginStatus.addEventListener('click', function() {
      if (isLoggedIn) {
        if (confirm('Keluar dari akun Sava?')) {
          isLoggedIn = false;
          localStorage.removeItem('sava_logged');
          updateLoginStatus(false);
        }
      } else {
        openModal(); // jika belum login, buka modal
      }
    });

    // tambahan: jika modal terbuka dan tekan esc
    document.addEventListener('keydown', function(e) {
      if (e.key === 'Escape' && modal.classList.contains('show')) {
        closeModal();
      }
    });

  })();
</script>
</body>
</html>
