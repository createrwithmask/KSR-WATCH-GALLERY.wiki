<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KSR WATCH GALLERY | Haute Horlogerie</title>
  <!-- Supabase JS Library -->
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    /* ==========================================================================
       1. DESIGN SYSTEM & CSS VARIABLES
       ========================================================================== */
    :root {
      --bg-obsidian: #0b0c10;
      --bg-card: #12141a;
      --gold-primary: #d4af37;
      --gold-light: #f3e5ab;
      --gold-dark: #997a15;
      --text-main: #f4f4f4;
      --text-muted: #a0a5b5;
      --border-subtle: rgba(212, 175, 55, 0.2);
      --border-focus: rgba(212, 175, 55, 0.8);
      --font-serif: 'Playfair Display', Georgia, serif;
      --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      --transition: all 0.3s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background-color: var(--bg-obsidian);
      color: var(--text-main);
      font-family: var(--font-sans);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    a {
      color: var(--gold-primary);
      text-decoration: none;
      transition: var(--transition);
    }

    button {
      cursor: pointer;
      font-family: inherit;
      border: none;
      outline: none;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ==========================================================================
       2. HEADER
       ========================================================================== */
    header {
      padding: 20px 0;
      border-bottom: 1px solid var(--border-subtle);
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 100;
      background-color: rgba(11, 12, 16, 0.95);
    }

    .nav-wrapper {
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .brand-logo {
      font-family: var(--font-serif);
      font-size: 1.5rem;
      letter-spacing: 3px;
      color: var(--gold-primary);
      text-transform: uppercase;
      font-weight: 700;
    }

    .brand-subtitle {
      font-size: 0.6rem;
      letter-spacing: 2px;
      color: var(--text-muted);
      display: block;
      margin-top: -2px;
    }

    /* ==========================================================================
       3. HERO SECTION & MECHANICAL CANVAS
       ========================================================================== */
    .hero {
      padding: 50px 0;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 40px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .hero-content {
      flex: 1;
      max-width: 600px;
    }

    .hero-tag {
      color: var(--gold-primary);
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 3px;
      margin-bottom: 12px;
      display: inline-block;
    }

    .hero-title {
      font-family: var(--font-serif);
      font-size: 2.8rem;
      line-height: 1.15;
      margin-bottom: 20px;
      color: #ffffff;
    }

    .hero-description {
      color: var(--text-muted);
      font-size: 1rem;
      margin-bottom: 32px;
    }

    .hero-widget {
      flex: 1;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    #horologyCanvas {
      filter: drop-shadow(0 0 25px rgba(212, 175, 55, 0.15));
      max-width: 100%;
      height: auto;
    }

    @media (max-width: 900px) {
      .hero {
        flex-direction: column;
        text-align: center;
        padding: 40px 0;
      }
      .hero-title {
        font-size: 2rem;
      }
      .brand-logo {
        font-size: 1.2rem;
      }
    }

    /* ==========================================================================
       4. CATALOG GRID
       ========================================================================== */
    .catalog-section {
      padding: 60px 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 40px;
    }

    .section-title {
      font-family: var(--font-serif);
      font-size: 2rem;
      color: var(--gold-primary);
      letter-spacing: 1px;
    }

    .section-divider {
      width: 60px;
      height: 2px;
      background: var(--gold-primary);
      margin: 16px auto 0;
    }

    .product-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 28px;
    }

    .empty-catalog {
      text-align: center;
      padding: 60px 20px;
      border: 1px dashed var(--border-subtle);
      border-radius: 6px;
      color: var(--text-muted);
      grid-column: 1 / -1;
    }

    .empty-catalog h3 {
      font-family: var(--font-serif);
      color: var(--gold-primary);
      font-size: 1.4rem;
      margin-bottom: 8px;
    }

    .watch-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 4px;
      overflow: hidden;
      transition: var(--transition);
      display: flex;
      flex-direction: column;
    }

    .watch-card:hover {
      transform: translateY(-6px);
      border-color: var(--border-focus);
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.5);
    }

    .watch-image-wrapper {
      height: 260px;
      width: 100%;
      overflow: hidden;
      background: #000;
    }

    .watch-image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: var(--transition);
    }

    .watch-card:hover .watch-image {
      transform: scale(1.05);
    }

    .watch-details {
      padding: 20px;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
    }

    .watch-brand {
      font-size: 0.75rem;
      letter-spacing: 2px;
      color: var(--gold-primary);
      text-transform: uppercase;
      margin-bottom: 4px;
    }

    .watch-title {
      font-family: var(--font-serif);
      font-size: 1.2rem;
      margin-bottom: 6px;
      color: #fff;
    }

    .watch-ref {
      font-size: 0.75rem;
      color: var(--text-muted);
      margin-bottom: 12px;
    }

    .watch-price {
      font-size: 1.2rem;
      font-weight: 700;
      color: var(--gold-light);
      margin-top: auto;
      margin-bottom: 16px;
    }

    .btn-action {
      background: transparent;
      color: var(--gold-primary);
      border: 1px solid var(--gold-primary);
      padding: 10px 16px;
      font-size: 0.75rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      font-weight: 600;
      transition: var(--transition);
      width: 100%;
      text-align: center;
    }

    .btn-action:hover {
      background: var(--gold-primary);
      color: var(--bg-obsidian);
    }

    /* ==========================================================================
       5. BUYER LIGHTBOX MODAL
       ========================================================================== */
    .modal-overlay {
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      background: rgba(0, 0, 0, 0.85);
      backdrop-filter: blur(8px);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 1000;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.3s ease;
    }

    .modal-overlay.active {
      opacity: 1;
      pointer-events: all;
    }

    .modal-content {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      width: 90%;
      max-width: 700px;
      max-height: 90vh;
      overflow-y: auto;
      border-radius: 6px;
      position: relative;
      padding: 30px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.8);
    }

    .modal-close {
      position: absolute;
      top: 15px;
      right: 20px;
      background: transparent;
      color: var(--text-muted);
      font-size: 1.5rem;
    }

    .modal-close:hover {
      color: var(--gold-primary);
    }

    .lightbox-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }

    @media (max-width: 650px) {
      .lightbox-grid {
        grid-template-columns: 1fr;
      }
    }

    .lightbox-img {
      width: 100%;
      border-radius: 4px;
      border: 1px solid var(--border-subtle);
    }

    .spec-table {
      width: 100%;
      margin: 16px 0;
      border-collapse: collapse;
      font-size: 0.8rem;
    }

    .spec-table td {
      padding: 6px 0;
      border-bottom: 1px solid rgba(255, 255, 255, 0.05);
    }

    .spec-table td:first-child {
      color: var(--text-muted);
    }

    .spec-table td:last-child {
      text-align: right;
      color: #fff;
    }

    footer {
      border-top: 1px solid var(--border-subtle);
      padding: 30px 0;
      text-align: center;
      font-size: 0.8rem;
      color: var(--text-muted);
    }
  </style>
</head>
<body>

  <!-- HEADER -->
  <header>
    <div class="container nav-wrapper">
      <div class="brand-container">
        <a href="#" class="brand-logo">KSR WATCH GALLERY</a>
        <span class="brand-subtitle">Independent Haute Horlogerie</span>
      </div>
    </div>
  </header>

  <!-- HERO SECTION WITH CANVAS WATCH -->
  <section class="hero container">
    <div class="hero-content">
      <span class="hero-tag">Precision & Elegance</span>
      <h1 class="hero-title">Curated Haute Horlogerie</h1>
      <p class="hero-description">
        Welcome to KSR Watch Gallery. Discover extraordinary mechanical timepieces engineered with timeless perfection.
      </p>
      <a href="#catalog" class="btn-action" style="display: inline-block; width: auto; padding: 14px 28px;">View Gallery</a>
    </div>
    <div class="hero-widget">
      <canvas id="horologyCanvas" width="320" height="320"></canvas>
    </div>
  </section>

  <!-- GALLERY CATALOG -->
  <section id="catalog" class="catalog-section container">
    <div class="section-header">
      <h2 class="section-title">Gallery Collection</h2>
      <div class="section-divider"></div>
    </div>

    <div id="productGrid" class="product-grid">
      <div class="empty-catalog">
        <h3>Loading Timepieces...</h3>
      </div>
    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="container">
      <p>&copy; 2026 KSR WATCH GALLERY. All Rights Reserved.</p>
    </div>
  </footer>

  <!-- BUYER LIGHTBOX MODAL -->
  <div class="modal-overlay" id="buyerModal">
    <div class="modal-content">
      <button class="modal-close" onclick="closeModal('buyerModal')">&times;</button>
      <div class="lightbox-grid" id="buyerModalContent"></div>
    </div>
  </div>

  <script>
    /* ==========================================================================
       SUPABASE LIVE DATABASE CONNECTION
       ========================================================================== */
    const SUPABASE_URL = "https://qmtlhztzpftbnqrwhhmv.supabase.co";
    const SUPABASE_ANON_KEY = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6InFtdGxoenR6cGZ0Ym5xcndoaG12Iiwicm9sZSI6ImFub24iLCJpYXQiOjE3ODY3OTY1NDAsImV4cCI6MjEwMjM3MjU0MH0.ue0HaKmi082z31ZMSUxXDWcgjvmMEKrCHbWJevBWbbA";

    const supabaseClient = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
    let cachedWatches = [];

    function escapeHTML(str) {
      if (!str) return '';
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    async function loadWatchesFromDB() {
      const grid = document.getElementById('productGrid');

      try {
        const { data, error } = await supabaseClient
          .from('watches')
          .select('*')
          .order('created_at', { ascending: false });

        if (error) throw error;
        cachedWatches = data || [];
        renderCatalog();
      } catch (err) {
        console.error("Database fetch error:", err);
        grid.innerHTML = `
          <div class="empty-catalog">
            <h3>Gallery Currently Empty</h3>
            <p>No timepieces are currently listed in the vault.</p>
          </div>
        `;
      }
    }

    function renderCatalog() {
      const grid = document.getElementById('productGrid');
      grid.innerHTML = '';

      if (cachedWatches.length === 0) {
        grid.innerHTML = `
          <div class="empty-catalog">
            <h3>Gallery Currently Empty</h3>
            <p>No timepieces are currently listed in the vault.</p>
          </div>
        `;
        return;
      }

      cachedWatches.forEach(watch => {
        const card = document.createElement('div');
        card.className = 'watch-card';
        card.innerHTML = `
          <div class="watch-image-wrapper">
            <img class="watch-image" src="${escapeHTML(watch.image)}" alt="${escapeHTML(watch.title)}" loading="lazy" />
          </div>
          <div class="watch-details">
            <span class="watch-brand">${escapeHTML(watch.brand)}</span>
            <h3 class="watch-title">${escapeHTML(watch.title)}</h3>
            <div class="watch-ref">Ref. ${escapeHTML(watch.ref)}</div>
            <div class="watch-price">${escapeHTML(watch.price)}</div>
            <button class="btn-action" onclick="openBuyerModal('${watch.id}')">Inspect Timepiece</button>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    function openBuyerModal(id) {
      const watch = cachedWatches.find(w => w.id === id);
      if (!watch) return;

      const content = document.getElementById('buyerModalContent');
      const whatsappMsg = encodeURIComponent(`Hello KSR WATCH GALLERY, I am inquiring to purchase the ${watch.brand} ${watch.title} (Ref: ${watch.ref}) listed at ${watch.price}.`);
      const emailSubject = encodeURIComponent(`Acquisition Inquiry: ${watch.brand} ${watch.title}`);
      const emailBody = encodeURIComponent(`Interested in purchasing reference ${watch.ref}. Please advise availability.`);

      content.innerHTML = `
        <div>
          <img class="lightbox-img" src="${escapeHTML(watch.image)}" alt="${escapeHTML(watch.title)}" />
        </div>
        <div>
          <span class="watch-brand">${escapeHTML(watch.brand)}</span>
          <h2 class="watch-title" style="font-size: 1.6rem; margin-bottom: 4px;">${escapeHTML(watch.title)}</h2>
          <div class="watch-ref" style="margin-bottom: 12px;">Reference: ${escapeHTML(watch.ref)}</div>
          <div class="watch-price" style="font-size: 1.6rem; margin-bottom: 16px;">${escapeHTML(watch.price)}</div>
          <p style="font-size: 0.85rem; color: var(--text-muted); margin-bottom: 16px;">${escapeHTML(watch.description)}</p>

          <table class="spec-table">
            <tr><td>Movement</td><td>${escapeHTML(watch.movement)}</td></tr>
            <tr><td>Accuracy Rating</td><td>${escapeHTML(watch.accuracy)}</td></tr>
            <tr><td>Case & Dimensions</td><td>${escapeHTML(watch.case_spec)}</td></tr>
            <tr><td>Water Resistance</td><td>${escapeHTML(watch.water)}</td></tr>
          </table>

          <div style="display: flex; gap: 10px; margin-top: 20px; flex-wrap: wrap;">
            <a href="https://wa.me/?text=${whatsappMsg}" target="_blank" rel="noopener" class="btn-action" style="background: var(--gold-primary); color: var(--bg-obsidian); flex: 1;">WhatsApp Inquiry</a>
            <a href="mailto:concierge@ksrwatchgallery.com?subject=${emailSubject}&body=${emailBody}" class="btn-action" style="flex: 1;">Email Concierge</a>
          </div>
        </div>
      `;
      openModal('buyerModal');
    }

    function openModal(modalId) { document.getElementById(modalId).classList.add('active'); }
    function closeModal(modalId) { document.getElementById(modalId).classList.remove('active'); }

    /* REAL-TIME MECHANICAL WATCH CANVAS ENGINE */
    const canvas = document.getElementById('horologyCanvas');
    const ctx = canvas.getContext('2d');
    const cWidth = canvas.width, cHeight = canvas.height;
    const centerX = cWidth / 2, centerY = cHeight / 2, radius = 135;
    let balanceAngle = 0;

    function renderWatch() {
      ctx.clearRect(0, 0, cWidth, cHeight);
      const now = new Date();
      const hours = now.getHours(), minutes = now.getMinutes(), seconds = now.getSeconds(), millis = now.getMilliseconds();

      ctx.save();
      ctx.beginPath();
      ctx.arc(centerX, centerY, radius + 8, 0, Math.PI * 2);
      const caseGrad = ctx.createLinearGradient(0, 0, cWidth, cHeight);
      caseGrad.addColorStop(0, '#f3e5ab'); caseGrad.addColorStop(0.5, '#997a15'); caseGrad.addColorStop(1, '#d4af37');
      ctx.strokeStyle = caseGrad; ctx.lineWidth = 5; ctx.stroke();

      ctx.beginPath();
      ctx.arc(centerX, centerY, radius, 0, Math.PI * 2);
      const dialGrad = ctx.createRadialGradient(centerX, centerY, 10, centerX, centerY, radius);
      dialGrad.addColorStop(0, '#161922'); dialGrad.addColorStop(1, '#0b0c10');
      ctx.fillStyle = dialGrad; ctx.fill();
      ctx.strokeStyle = 'rgba(212, 175, 55, 0.4)'; ctx.lineWidth = 2; ctx.stroke();

      for (let i = 0; i < 60; i++) {
        const angle = (i * 6) * (Math.PI / 180);
        const isHour = i % 5 === 0;
        ctx.beginPath();
        ctx.moveTo(centerX + Math.cos(angle) * (isHour ? radius - 16 : radius - 8), centerY + Math.sin(angle) * (isHour ? radius - 16 : radius - 8));
        ctx.lineTo(centerX + Math.cos(angle) * (radius - 4), centerY + Math.sin(angle) * (radius - 4));
        ctx.strokeStyle = isHour ? '#d4af37' : 'rgba(244, 244, 244, 0.25)';
        ctx.lineWidth = isHour ? 2 : 1; ctx.stroke();
      }

      const tourbillonX = centerX, tourbillonY = centerY + 60, tourbillonR = 24;
      ctx.beginPath(); ctx.arc(tourbillonX, tourbillonY, tourbillonR, 0, Math.PI * 2);
      ctx.fillStyle = '#050507'; ctx.fill(); ctx.strokeStyle = '#d4af37'; ctx.lineWidth = 1.5; ctx.stroke();

      ctx.save();
      ctx.translate(tourbillonX, tourbillonY);
      balanceAngle += Math.sin(Date.now() / 120) * 0.15;
      ctx.rotate(balanceAngle);
      ctx.beginPath(); ctx.arc(0, 0, tourbillonR - 4, 0, Math.PI * 2); ctx.strokeStyle = '#d4af37'; ctx.lineWidth = 2; ctx.stroke();
      for (let s = 0; s < 3; s++) {
        ctx.beginPath(); ctx.moveTo(0, 0);
        ctx.lineTo(Math.cos(s * Math.PI * 2 / 3) * (tourbillonR - 4), Math.sin(s * Math.PI * 2 / 3) * (tourbillonR - 4));
        ctx.stroke();
      }
      ctx.beginPath(); ctx.arc(0, 0, 3, 0, Math.PI * 2); ctx.fillStyle = '#e63946'; ctx.fill();
      ctx.restore();

      ctx.font = '9px Georgia'; ctx.fillStyle = '#d4af37'; ctx.textAlign = 'center';
      ctx.fillText('KSR GALLERY', centerX, centerY - 40);

      const secRad = ((seconds + millis / 1000) * 6 - 90) * (Math.PI / 180);
      const minRad = ((minutes + seconds / 60) * 6 - 90) * (Math.PI / 180);
      const hourRad = (((hours % 12) + minutes / 60) * 30 - 90) * (Math.PI / 180);

      ctx.beginPath(); ctx.moveTo(centerX, centerY);
      ctx.lineTo(centerX + Math.cos(hourRad) * (radius - 55), centerY + Math.sin(hourRad) * (radius - 55));
      ctx.strokeStyle = '#f4f4f4'; ctx.lineWidth = 4; ctx.lineCap = 'round'; ctx.stroke();

      ctx.beginPath(); ctx.moveTo(centerX, centerY);
      ctx.lineTo(centerX + Math.cos(minRad) * (radius - 28), centerY + Math.sin(minRad) * (radius - 28));
      ctx.strokeStyle = '#d4af37'; ctx.lineWidth = 2.5; ctx.lineCap = 'round'; ctx.stroke();

      ctx.beginPath(); ctx.moveTo(centerX - Math.cos(secRad) * 12, centerY - Math.sin(secRad) * 12);
      ctx.lineTo(centerX + Math.cos(secRad) * (radius - 12), centerY + Math.sin(secRad) * (radius - 12));
      ctx.strokeStyle = '#e63946'; ctx.lineWidth = 1.2; ctx.stroke();

      ctx.beginPath(); ctx.arc(centerX, centerY, 4, 0, Math.PI * 2); ctx.fillStyle = '#d4af37'; ctx.fill();
      ctx.restore();
      requestAnimationFrame(renderWatch);
    }

    document.addEventListener('DOMContentLoaded', () => {
      requestAnimationFrame(renderWatch);
      loadWatchesFromDB();
    });
  </script>
</body>
</html>
