<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>เอลฟ์จิ๋วคู่ใจ — Find Your Little Home Elf</title>

  <!-- Google Fonts: โทนลายมืออบอุ่นอ่านง่าย -->
  <link rel="preconnect" href="https:// fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Mali:wght@400;600;700&family=Prompt:wght@300;400;500;600&display=swap" rel="stylesheet" />

  <!-- html2canvas สำหรับปุ่มเซฟการ์ดผลลัพธ์เป็นรูปภาพ -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js" defer></script>

  <style>
    /* =========================================
       1. ตั้งค่าสีและธีมหลัก (แก้ไขสีง่ายๆ ตรงนี้)
       ========================================= */
    :root {
      --bg-outer: #233329;
      --bg-paper: #fdf8ee;
      --bg-card: #ffffff;
      --primary: #c04a3b;        /* สีแดงคริสต์มาสอบอุ่น */
      --primary-dark: #993528;
      --secondary: #2e5a44;      /* สีเขียวสน */
      --accent: #e5a93c;         /* สีทองดาว */
      --text-main: #3d2f28;
      --text-muted: #7a685d;
      --border-soft: #eadcc8;
      --shadow-soft: 0 14px 35px rgba(24, 34, 27, 0.28);
      --radius-lg: 24px;
      --radius-md: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: "Prompt", sans-serif;
      background: radial-gradient(circle at top, #314b3c 0%, var(--bg-outer) 100%);
      color: var(--text-main);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
      overflow-x: hidden;
    }

    h1, h2, h3, .hand-font {
      font-family: "Mali", cursive;
    }

    /* แคนวาสหิมะตกด้านหลัง */
    #snow-canvas {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }

    /* =========================================
       2. กรอบแอปแบบ Mobile-First (ทรงหนังสือนิทาน)
       ========================================= */
    .app-frame {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 430px;
      min-height: 740px;
      background-color: var(--bg-paper);
      background-image: radial-gradient(#e9dcc7 1px, transparent 1px);
      background-size: 20px 20px;
      border-radius: 30px;
      border: 6px solid #f4ead6;
      box-shadow: var(--shadow-soft);
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    /* แถบด้านบน (ปุ่มเสียง + Progress) */
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px 20px 8px;
      min-height: 54px;
    }

    .icon-btn {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      border: 1.5px solid var(--border-soft);
      background: rgba(255, 255, 255, 0.85);
      color: var(--text-main);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 16px;
      transition: transform 0.2s, background 0.2s;
    }

    .icon-btn:hover {
      background: #fff;
      transform: scale(1.06);
    }

    .icon-btn.hidden {
      visibility: hidden;
      pointer-events: none;
    }

    .progress-wrap {
      flex: 1;
      margin: 0 14px;
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .progress-wrap.visible {
      opacity: 1;
    }

    .progress-text {
      text-align: center;
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 5px;
      font-weight: 500;
    }

    .progress-track {
      width: 100%;
      height: 8px;
      background: #eadcc8;
      border-radius: 99px;
      overflow: hidden;
    }

    .progress-fill {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--primary));
      border-radius: 99px;
      transition: width 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }

    /* =========================================
       3. ระบบเปลี่ยนหน้าจอ (Screens)
       ========================================= */
    .screen {
      display: none;
      flex: 1;
      flex-direction: column;
      padding: 12px 24px 28px;
      animation: fadeSlideUp 0.45s ease forwards;
    }

    .screen.active {
      display: flex;
    }

    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(16px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }

    /* =========================================
       4. หน้าปก (Landing Screen)
       ========================================= */
    .badge-pill {
      display: inline-block;
      margin: 0 auto 12px;
      padding: 6px 14px;
      background: #fff3d6;
      color: #a66c11;
      border: 1px solid #f0d79c;
      border-radius: 99px;
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.4px;
    }

    .hero-illustration {
      width: 100%;
      max-width: 260px;
      margin: 8px auto 16px;
      animation: floatSlow 3.6s ease-in-out infinite;
    }

    .title-main {
      text-align: center;
      font-size: 28px;
      line-height: 1.3;
      color: var(--secondary);
      margin-bottom: 10px;
    }

    .title-main span {
      color: var(--primary);
    }

    .subtitle {
      text-align: center;
      font-size: 14px;
      line-height: 1.7;
      color: var(--text-muted);
      margin-bottom: 26px;
    }

    /* ปุ่มหลัก */
    .btn-primary {
      width: 100%;
      padding: 15px 20px;
      border: none;
      border-radius: 99px;
      background: linear-gradient(180deg, var(--primary) 0%, var(--primary-dark) 100%);
      color: #fff;
      font-family: "Prompt", sans-serif;
      font-size: 16px;
      font-weight: 600;
      cursor: pointer;
      box-shadow: 0 8px 18px rgba(192, 74, 59, 0.32);
      transition: transform 0.18s ease, box-shadow 0.18s ease;
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 10px 22px rgba(192, 74, 59, 0.4);
    }

    .btn-primary:active {
      transform: translateY(1px);
    }

    .btn-secondary {
      width: 100%;
      padding: 13px 18px;
      border: 2px solid var(--secondary);
      border-radius: 99px;
      background: transparent;
      color: var(--secondary);
      font-family: "Prompt", sans-serif;
      font-size: 15px;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s, color 0.2s;
    }

    .btn-secondary:hover {
      background: var(--secondary);
      color: #fff;
    }

    /* =========================================
       5. หน้าใส่ชื่อ (Name Input Screen)
       ========================================= */
    .story-box {
      background: var(--bg-card);
      border: 2px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 22px 20px;
      text-align: center;
      box-shadow: 0 6px 16px rgba(61, 47, 40, 0.06);
      margin-bottom: 22px;
    }

    .input-name {
      width: 100%;
      margin-top: 16px;
      padding: 14px 18px;
      border-radius: var(--radius-md);
      border: 2px solid var(--border-soft);
      background: #fcfaf5;
      font-family: "Prompt", sans-serif;
      font-size: 16px;
      text-align: center;
      color: var(--text-main);
      outline: none;
      transition: border-color 0.2s;
    }

    .input-name:focus {
      border-color: var(--secondary);
      background: #fff;
    }

    /* =========================================
       6. หน้าคำถาม (Quiz Screen)
       ========================================= */
    .scene-card {
      background: #fff;
      border: 2px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 18px;
      margin-bottom: 18px;
      text-align: center;
      box-shadow: 0 6px 16px rgba(61, 47, 40, 0.05);
    }

    .scene-art {
      width: 140px;
      height: 110px;
      margin: 0 auto 12px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .question-chapter {
      font-size: 12px;
      font-weight: 600;
      color: var(--primary);
      text-transform: uppercase;
      letter-spacing: 0.6px;
      margin-bottom: 6px;
    }

    .question-text {
      font-family: "Mali", cursive;
      font-size: 18px;
      line-height: 1.5;
      color: var(--text-main);
      font-weight: 700;
    }

    .choices-list {
      display: flex;
      flex-direction: column;
      gap: 11px;
    }

    .choice-btn {
      width: 100%;
      text-align: left;
      padding: 14px 16px;
      background: #fff;
      border: 2px solid var(--border-soft);
      border-radius: var(--radius-md);
      font-family: "Prompt", sans-serif;
      font-size: 14px;
      line-height: 1.5;
      color: var(--text-main);
      cursor: pointer;
      display: flex;
      align-items: center;
      gap: 12px;
      transition: all 0.2s ease;
    }

    .choice-btn:hover {
      border-color: var(--primary);
      background: #fff9f5;
      transform: translateX(4px);
    }

    .choice-dot {
      flex-shrink: 0;
      width: 26px;
      height: 26px;
      border-radius: 50%;
      background: #f6ede0;
      color: var(--secondary);
      font-weight: 600;
      font-size: 12px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .choice-btn:hover .choice-dot {
      background: var(--primary);
      color: #fff;
    }

    /* =========================================
       7. หน้าโหลดผลลัพธ์ (Loading Screen)
       ========================================= */
    .loading-center {
      flex: 1;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      gap: 16px;
    }

    .magic-orb {
      width: 84px;
      height: 84px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #ffe699, var(--accent), var(--primary));
      box-shadow: 0 0 30px rgba(229, 169, 60, 0.65);
      animation: pulseOrb 1.2s ease-in-out infinite;
    }

    @keyframes pulseOrb {
      0%, 100% { transform: scale(0.92); opacity: 0.85; }
      50% { transform: scale(1.1); opacity: 1; }
    }

    /* =========================================
       8. หน้าการ์ดผลลัพธ์ (Result Screen)
       ========================================= */
    .result-card {
      background: linear-gradient(180deg, #fffdf8 0%, #f8efe0 100%);
      border: 2.5px solid #e2cfa9;
      border-radius: 22px;
      padding: 20px 18px;
      text-align: center;
      position: relative;
      margin-bottom: 16px;
    }

    .result-owner {
      font-size: 12px;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .result-elf-name {
      font-size: 23px;
      color: var(--primary);
      margin-bottom: 2px;
    }

    .result-elf-en {
      font-size: 12px;
      letter-spacing: 1px;
      color: var(--secondary);
      font-weight: 600;
      margin-bottom: 14px;
    }

    .result-avatar {
      width: 150px;
      height: 150px;
      margin: 0 auto 14px;
      background: #fff;
      border-radius: 50%;
      border: 4px solid #f0dfc0;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 8px 20px rgba(61, 47, 40, 0.08);
    }

    .trait-tags {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 7px;
      margin-bottom: 14px;
    }

    .trait-tag {
      padding: 4px 12px;
      border-radius: 99px;
      background: #e9f2ec;
      color: var(--secondary);
      font-size: 12px;
      font-weight: 500;
    }

    .result-desc {
      font-size: 13.5px;
      line-height: 1.7;
      color: var(--text-main);
      margin-bottom: 16px;
      text-align: left;
      background: rgba(255, 255, 255, 0.75);
      padding: 13px 14px;
      border-radius: 14px;
      border: 1px solid #efe3cf;
    }

    .meta-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      text-align: left;
    }

    .meta-box {
      background: #fff;
      border: 1px solid #efe3cf;
      border-radius: 12px;
      padding: 10px 12px;
    }

    .meta-label {
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 3px;
    }

    .meta-value {
      font-size: 13px;
      font-weight: 600;
      color: var(--secondary);
    }

    /* กล่องโค้ดส่วนลด / ของขวัญ */
    .coupon-box {
      background: #fff6e5;
      border: 2px dashed var(--accent);
      border-radius: 16px;
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 16px;
    }

    .coupon-info {
      text-align: left;
    }

    .coupon-title {
      font-size: 11px;
      color: #9b6a12;
      font-weight: 600;
    }

    .coupon-code {
      font-family: "Mali", cursive;
      font-size: 18px;
      font-weight: 700;
      color: var(--primary);
      letter-spacing: 1px;
    }

    .btn-copy {
      padding: 8px 14px;
      border: none;
      border-radius: 10px;
      background: var(--secondary);
      color: #fff;
      font-family: "Prompt", sans-serif;
      font-size: 12px;
      font-weight: 500;
      cursor: pointer;
      white-space: nowrap;
    }

    .btn-copy:hover {
      opacity: 0.9;
    }

    .result-actions {
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .footer-credit {
      margin-top: auto;
      padding-top: 16px;
      text-align: center;
      font-size: 11px;
      color: #a69586;
    }

    /* รองรับหน้าจอมือถือเล็ก */
    @media (max-width: 460px) {
      body {
        padding: 0;
        background: var(--bg-paper);
      }
      .app-frame {
        border: none;
        border-radius: 0;
        min-height: 100vh;
        box-shadow: none;
      }
    }
  </style>
</head>
<body>

  <!-- หิมะตกด้านหลัง -->
  <canvas id="snow-canvas"></canvas>

  <main class="app-frame">
    <!-- แถบควบคุมด้านบน -->
    <header class="top-bar">
      <button id="btn-back" class="icon-btn hidden" title="ย้อนกลับ" aria-label="ย้อนกลับ">←</button>

      <div id="progress-wrap" class="progress-wrap">
        <div id="progress-text" class="progress-text">ภารกิจที่ 1 / 6</div>
        <div class="progress-track">
          <div id="progress-fill" class="progress-fill"></div>
        </div>
      </div>

      <button id="btn-sound" class="icon-btn" title="เปิด/ปิดเสียง" aria-label="เปิดหรือปิดเสียง">🔊</button>
    </header>

    <!-- =====================================
         SCREEN 1: หน้าแรก (Landing Page)
         ===================================== -->
    <section id="screen-landing" class="screen active">
      <div class="badge-pill">✨ Interactive Personality Quiz</div>

      <!-- ภาพประกอบบ้านอบอุ่น (สามารถเปลี่ยนเป็น <img src="..."> ของคุณเองได้) -->
      <div class="hero-illustration">
        <svg viewBox="0 0 260 210" fill="none" xmlns="http://www.w3.org/2000/svg">
          <circle cx="130" cy="110" r="92" fill="#F4E5CA"/>
          <!-- ต้นคริสต์มาสด้านหลัง -->
          <polygon points="56,160 76,105 96,160" fill="#2E5A44"/>
          <polygon points="170,160 192,98 214,160" fill="#3B6E54"/>
          <!-- ตัวบ้าน -->
          <rect x="78" y="102" width="104" height="66" rx="8" fill="#FFFDF7" stroke="#3D2F28" stroke-width="3"/>
          <!-- หลังคา -->
          <path d="M66 108L130 56L194 108H66Z" fill="#C04A3B" stroke="#3D2F28" stroke-width="3" stroke-linejoin="round"/>
          <!-- หิมะบนหลังคา -->
          <path d="M74 102L130 58L186 102" stroke="#FFFFFF" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/>
          <!-- ปล่องไฟ -->
          <rect x="155" y="62" width="16" height="24" rx="2" fill="#A63A2C" stroke="#3D2F28" stroke-width="2.5"/>
          <circle cx="166" cy="48" r="6" fill="#FFFFFF" opacity="0.8"/>
          <circle cx="176" cy="36" r="8" fill="#FFFFFF" opacity="0.65"/>
          <!-- ประตู + หน้าต่างอุ่นๆ -->
          <path d="M118 168V132C118 125 123 120 130 120C137 120 142 125 142 132V168H118Z" fill="#8C583A" stroke="#3D2F28" stroke-width="2.5"/>
          <circle cx="136" cy="146" r="2.2" fill="#F5D076"/>
          <rect x="89" y="122" width="20" height="20" rx="4" fill="#FFE082" stroke="#3D2F28" stroke-width="2.5"/>
          <rect x="151" y="122" width="20" height="20" rx="4" fill="#FFE082" stroke="#3D2F28" stroke-width="2.5"/>
          <!-- ดาววิบวับ -->
          <path d="M52 62L55 70L63 73L55 76L52 84L49 76L41 73L49 70L52 62Z" fill="#E5A93C"/>
          <path d="M210 52L212 58L218 60L212 62L210 68L208 62L202 60L208 58L210 52Z" fill="#E5A93C"/>
        </svg>
      </div>

      <h1 class="title-main">
        ตามหา <span>เอลฟ์จิ๋วคู่ใจ</span><br />ประจำบ้านของคุณ
      </h1>

      <p class="subtitle">
        คืนวันคริสต์มาสอันแสนอบอุ่น มีเอลฟ์ฝึกหัดแอบมาเคาะประตูบ้าน!<br />
        มาร่วมทำภารกิจจัดบ้านสุดป่วน แล้วค้นหาว่าเอลฟ์จิ๋วตนไหนที่เกิดมาคู่กับตัวตนของคุณ
      </p>

      <button id="btn-start" class="btn-primary">เปิดประตูต้อนรับเอลฟ์ ✨</button>

      <div class="footer-credit">ใช้เวลาเล่นประมาณ 1-2 นาที • มีทั้งหมด 6 คำถาม</div>
    </section>

    <!-- =====================================
         SCREEN 2: หน้าใส่ชื่อผู้เล่น
         ===================================== -->
    <section id="screen-name" class="screen">
      <div style="margin: auto 0;">
        <div class="story-box">
          <div style="font-size: 42px; margin-bottom: 10px;">🕯️✉️</div>
          <h2 class="hand-font" style="font-size: 21px; color: var(--secondary); margin-bottom: 8px;">
            ก่อนเริ่มภารกิจ...
          </h2>
          <p style="font-size: 14px; color: var(--text-muted); line-height: 1.65;">
            เอลฟ์จิ๋วอยากรู้จักเจ้าของบ้านแสนอบอุ่นหลังนี้<br />
            ให้เราเรียกคุณว่าอะไรดี?
          </p>
          <input
            id="player-name-input"
            type="text"
            class="input-name"
            placeholder="พิมพ์ชื่อเล่นของคุณ..."
            maxlength="24"
          />
        </div>

        <button id="btn-go-quiz" class="btn-primary">เริ่มออกผจญภัยในบ้าน →</button>
      </div>
    </section>

    <!-- =====================================
         SCREEN 3: หน้าคำถาม (Quiz)
         ===================================== -->
    <section id="screen-quiz" class="screen">
      <div class="scene-card">
        <div id="scene-art" class="scene-art"></div>
        <div id="question-chapter" class="question-chapter">CHAPTER 1</div>
        <h2 id="question-text" class="question-text"></h2>
      </div>

      <div id="choices-list" class="choices-list"></div>
    </section>

    <!-- =====================================
         SCREEN 4: หน้าคำนวณผลลัพธ์ (Loading)
         ===================================== -->
    <section id="screen-loading" class="screen">
      <div class="loading-center">
        <div class="magic-orb"></div>
        <h2 class="hand-font" style="font-size: 22px; color: var(--secondary);">
          กำลังร่ายเวทมนตร์...
        </h2>
        <p style="font-size: 14px; color: var(--text-muted);">
          เอลฟ์จิ๋วกำลังส่องลูกแก้วหาคู่หูที่ใช่สำหรับคุณ
        </p>
      </div>
    </section>

    <!-- =====================================
         SCREEN 5: หน้าผลลัพธ์ (Result Card)
         ===================================== -->
    <section id="screen-result" class="screen">
      <!-- ส่วนที่จะถูกจับภาพตอนกด "บันทึกการ์ด" -->
      <div id="result-card-capture" class="result-card">
        <div id="result-owner" class="result-owner">เอลฟ์จิ๋วคู่ใจของคุณคือ...</div>
        <h2 id="result-elf-name" class="result-elf-name"></h2>
        <div id="result-elf-en" class="result-elf-en"></div>

        <div id="result-avatar" class="result-avatar"></div>

        <div id="trait-tags" class="trait-tags"></div>
        <p id="result-desc" class="result-desc"></p>

        <div class="meta-grid">
          <div class="meta-box">
            <div class="meta-label">🛋️ มุมโปรดในบ้าน</div>
            <div id="result-corner" class="meta-value"></div>
          </div>
          <div class="meta-box">
            <div class="meta-label">💫 เอลฟ์คู่ซี้</div>
            <div id="result-match" class="meta-value"></div>
          </div>
        </div>
      </div>

      <!-- กล่องโค้ดของขวัญ (สามารถลบหรือแก้โค้ดได้ตามต้องการ) -->
      <div class="coupon-box">
        <div class="coupon-info">
          <div class="coupon-title">🎁 ของขวัญจากเอลฟ์จิ๋ว (ลดพิเศษ 15%)</div>
          <div id="coupon-code" class="coupon-code">HOMEELF15</div>
        </div>
        <button id="btn-copy-code" class="btn-copy">คัดลอกโค้ด</button>
      </div>

      <div class="result-actions">
        <button id="btn-save-card" class="btn-primary">📸 บันทึกการ์ดผลลัพธ์ไว้แชร์</button>
        <button id="btn-restart" class="btn-secondary">เล่นใหม่อีกครั้ง</button>
      </div>
    </section>
  </main>

  <script>
    /* =====================================================================
       1. ข้อมูลคำถาม (สามารถเพิ่ม-ลดคำถาม หรือเปลี่ยนข้อความได้ง่ายๆ ตรงนี้)
          ประเภทบุคลิกทั้ง 4 แบบ:
          - cozy  : เอลฟ์สายชิลล์ห่มผ้า
          - tidy  : เอลฟ์นักจัดระเบียบ
          - craft : เอลฟ์ช่างฝันสายอาร์ต
          - party : เอลฟ์จอมป่วนสายปาร์ตี้
       ===================================================================== */
    const QUESTIONS = [
      {
        chapter: "CHAPTER 1 • เสียงเคาะประตู",
        emoji: "🚪❄️",
        text: "ก๊อก ก๊อก! คืนลมหนาวพัดผ่าน {name} เปิดประตูเจอเอลฟ์จิ๋วตัวเลอะหิมะยืนถือกล่องของขวัญอยู่ คุณจะทำอย่างไรเป็นอย่างแรก?",
        choices: [
          { label: "รีบชวนเข้ามาผิงไฟ พร้อมชงโกโก้ร้อนๆ ให้ดื่มก่อนเลย", type: "cozy" },
          { label: "หยิบผ้ามาเช็ดหิมะให้เรียบร้อย แล้วจัดรองเท้าเข้าชั้นให้เป๊ะ", type: "tidy" },
          { label: "ตาเป็นประกาย! รีบถามว่าในกล่องมีของตกแต่งอะไรบ้าง", type: "craft" },
          { label: "ต้อนรับสุดเสียง! เปิดเพลงคริสต์มาสสร้างบรรยากาศทันที", type: "party" }
        ]
      },
      {
        chapter: "CHAPTER 2 • ห้องนั่งเล่นสุดป่วน",
        emoji: "🛋️🎄",
        text: "เอลฟ์จิ๋วเผลอเสกของแต่งบ้านกระจัดกระจายเต็มห้องนั่งเล่น! {name} จะรับมือกับสถานการณ์นี้ยังไง?",
        choices: [
          { label: "แยกหมวดหมู่ของทุกชิ้นใส่กล่องทีละโซน เดี๋ยวเดียวก็เรียบร้อย", type: "tidy" },
          { label: "นั่งพักบนโซฟาแป๊บหนึ่ง แล้วค่อยๆ เก็บแบบชิลล์ๆ ไม่ต้องรีบ", type: "cozy" },
          { label: "หยิบของที่หล่นมาลองจับคู่จัดมุมถ่ายรูปใหม่ให้สวยกว่าเดิม", type: "craft" },
          { label: "ชวนเอลฟ์แข่งกันเก็บของจับเวลา ใครแพ้ต้องเลี้ยงคุกกี้!", type: "party" }
        ]
      },
      {
        chapter: "CHAPTER 3 • ต้นคริสต์มาสในฝัน",
        emoji: "✨🎁",
        text: "ได้เวลาตกแต่งต้นคริสต์มาสประจำบ้านแล้ว ถ้าเลือกของประดับชิ้นเอกได้ 1 อย่าง {name} จะเลือกอะไร?",
        choices: [
          { label: "ไฟเส้นสีวอร์มไวท์นวลๆ ที่เปิดแล้วทำให้ห้องอบอุ่นชวนง่วง", type: "cozy" },
          { label: "ลูกบอลสีคุมโทนเรียงไล่ระดับอย่างสมมาตรและดูมินิมอล", type: "tidy" },
          { label: "ของทำมือชิ้นเดียวในโลกที่เพิ่งลงมือเพนต์สีเองกับมือ", type: "craft" },
          { label: "ดาวใหญ่มีไฟกะพริบพร้อมเสียงดนตรี เห็นปุ๊บรู้เลยว่ามีปาร์ตี้", type: "party" }
        ]
      },
      {
        chapter: "CHAPTER 4 • เมนูลับมื้อค่ำ",
        emoji: "🍪☕",
        text: "ทำงานเหนื่อยมาทั้งวัน เอลฟ์จิ๋วอาสาช่วยทำของว่างยามดึก {name} อยากกินเมนูไหนที่สุด?",
        choices: [
          { label: "ซุปฟักทองอุ่นๆ กับขนมปังปิ้งกรอบนอกนุ่มใน กินไปดูหนังไป", type: "cozy" },
          { label: "เซ็ตของว่างจัดจานสวยงาม สัดส่วนพอดีคำ ไม่หกเลอะเทอะ", type: "tidy" },
          { label: "คุกกี้ขิงที่เอามาแต่งหน้าไอซิ่งเป็นรูปต่างๆ ตามจินตนาการ", type: "craft" },
          { label: "ปาร์ตี้ฟองดูว์ชีสกับพิซซ่าถาดใหญ่ กินแย่งกันสนุกสุดๆ", type: "party" }
        ]
      },
      {
        chapter: "CHAPTER 5 • ของขวัญลึกลับ",
        emoji: "🪄📦",
        text: "เอลฟ์จิ๋วแอบเตรียม 'ไอเทมวิเศษ' มอบให้บ้านของ {name} คุณอยากได้ชิ้นไหนมากที่สุด?",
        choices: [
          { label: "ผ้าห่มนุ่มนิ่มที่ห่มแล้วหายเหนื่อย หลับสบายเหมือนอยู่บนก้อนเมฆ", type: "cozy" },
          { label: "ตู้เก็บของไร้ก้นบึ้ง แค่ดีดนิ้วทุกอย่างในบ้านก็เข้าที่เอง", type: "tidy" },
          { label: "พู่กันวิเศษที่แตะมุมไหนของบ้านก็เปลี่ยนสไตล์ได้ตามอารมณ์", type: "craft" },
          { label: "ลำโพงเวทมนตร์ที่เปิดเมื่อไร เพื่อนๆ ก็วาร์ปมาปาร์ตี้ได้ทันที", type: "party" }
        ]
      },
      {
        chapter: "CHAPTER 6 • คำอธิษฐานส่งท้ายปี",
        emoji: "🌟🏡",
        text: "ก่อนเอลฟ์จิ๋วจะเผยร่างจริง {name} อยากให้บ้านหลังนี้ในปีหน้าเต็มไปด้วยความรู้สึกแบบไหน?",
        choices: [
          { label: "ความสงบ ปลอดภัย เป็นเซฟโซนที่กลับมากี่ครั้งก็ฮีลใจได้เสมอ", type: "cozy" },
          { label: "ความเป็นระเบียบ โปร่งโล่ง ทำให้สมองปลอดโปร่งพร้อมรับทุกเป้าหมาย", type: "tidy" },
          { label: "แรงบันดาลใจใหม่ๆ ที่มองไปมุมไหนก็สะท้อนความเป็นตัวเอง", type: "craft" },
          { label: "เสียงหัวเราะ ความคึกคัก และความทรงจำแสนสนุกกับคนที่รัก", type: "party" }
        ]
      }
    ];

    /* =====================================================================
       2. ข้อมูลผลลัพธ์เอลฟ์จิ๋วทั้ง 4 ประเภท
       ===================================================================== */
    const RESULTS = {
      cozy: {
        name: "เอลฟ์สายชิลล์ห่มผ้า",
        en: "THE COZY BLANKET ELF",
        color: "#E8A87C",
        hatColor: "#C04A3B",
        tags: ["#อบอุ่นฮีลใจ", "#เจ้าแม่เซฟโซน", "#สายชิลล์ตัวจริง"],
        desc: "คุณคือพลังงานความอบอุ่นของบ้าน! รู้วิธีดูแลใจตัวเองและคนรอบข้างอย่างละมุนละไม เอลฟ์สายชิลล์ชอบอยู่ข้างๆ คุณในวันสบายๆ พร้อมผ้าห่มนุ่มๆ และแสงไฟสีวอร์มไวท์ เพราะแค่ได้อยู่ใกล้คุณก็เหมือนได้พักผ่อนแล้ว",
        corner: "โซฟาตัวนุ่ม & มุมดูหนัง",
        match: "เอลฟ์ช่างฝันสายอาร์ต",
        coupon: "COZYELF15"
      },
      tidy: {
        name: "เอลฟ์นักจัดระเบียบ",
        en: "THE SPARKLE ORGANIZER ELF",
        color: "#88B79B",
        hatColor: "#2E5A44",
        tags: ["#เป๊ะปังมีสไตล์", "#หัวคิดเป็นระบบ", "#รักความสบายตา"],
        desc: "คุณมีสายตาเฉียบคมและรักความลงตัว! เชื่อว่าบ้านที่เรียบร้อยจะช่วยให้ชีวิตลื่นไหลขึ้น เอลฟ์นักจัดระเบียบยกให้คุณเป็นหัวหน้าทีมในดวงใจ เพราะทุกอย่างที่คุณวางแผนไว้มักจะออกมาดูดี สะอาดตา และน่าอยู่เสมอ",
        corner: "มุมโต๊ะทำงานมินิมอล",
        match: "เอลฟ์สายชิลล์ห่มผ้า",
        coupon: "TIDYELF15"
      },
      craft: {
        name: "เอลฟ์ช่างฝันสายอาร์ต",
        en: "THE DREAMY CRAFT ELF",
        color: "#D99B52",
        hatColor: "#8C4A7E",
        tags: ["#ไอเดียล้นเหลือ", "#สายแต่งบ้านมีเทสต์", "#จินตนาการสูง"],
        desc: "หัวใจของคุณเต็มไปด้วยสีสันและความคิดสร้างสรรค์! คุณมองเห็นเสน่ห์ในรายละเอียดเล็กๆ ที่คนอื่นมองข้าม เอลฟ์สายอาร์ตหลงรักไอเดียการแต่งมุมบ้านที่ไม่ซ้ำใครของคุณ และพร้อมช่วยเสกทุกแรงบันดาลใจให้เป็นจริง",
        corner: "มุมโคมไฟ & ชั้นวางของสะสม",
        match: "เอลฟ์จอมป่วนสายปาร์ตี้",
        coupon: "CRAFTELF15"
      },
      party: {
        name: "เอลฟ์จอมป่วนสายปาร์ตี้",
        en: "THE FESTIVE CHEER ELF",
        color: "#E26D5A",
        hatColor: "#D98A2B",
        tags: ["#พลังบวกเกินร้อย", "#ตัวตึงสร้างเสียงหัวเราะ", "#เฟรนด์ลี่สุดๆ"],
        desc: "ที่ไหนมีคุณ ที่นั่นไม่มีคำว่าเหงา! คุณคือแสงสว่างและเสียงหัวเราะที่ทำให้บ้านมีชีวิตชีวา เอลฟ์สายปาร์ตี้พร้อมแท็กทีมกับคุณทุกเทศกาล เพื่อเปลี่ยนวันธรรมดาให้กลายเป็นความทรงจำสุดพิเศษของทุกคน",
        corner: "โต๊ะอาหาร & มุมต้อนรับเพื่อน",
        match: "เอลฟ์ช่างฝันสายอาร์ต",
        coupon: "PARTYELF15"
      }
    };

    /* =====================================================================
       3. State ของแอป + ตัวจัดการเสียง (Web Audio API ไม่ต้องพึ่งไฟล์ mp3)
       ===================================================================== */
    let currentIndex = 0;
    let playerName = "คุณ";
    let answersHistory = [];
    let soundEnabled = true;
    let audioCtx = null;

    function playChime(freq = 580, duration = 0.12) {
      if (!soundEnabled) return;
      try {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = "sine";
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(0.08, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {
        // ข้ามกรณีเบราว์เซอร์บล็อกเสียง
      }
    }

    function playSuccessMelody() {
      if (!soundEnabled) return;
      [523.25, 659.25, 783.99, 1046.5].forEach((note, idx) => {
        setTimeout(() => playChime(note, 0.22), idx * 110);
      });
    }

    /* =====================================================================
       4. ฟังก์ชันสร้างภาพ SVG ตัวละครเอลฟ์ (เปลี่ยนเป็นรูป <img> ได้ในอนาคต)
       ===================================================================== */
    function createElfSVG(hatColor, accentColor) {
      return `
        <svg viewBox="0 0 140 140" width="126" height="126" fill="none" xmlns="http://www.w3.org/2000/svg">
          <!-- หูเอลฟ์ -->
          <path d="M36 74L20 66L34 86Z" fill="#FAD7B9" stroke="#3D2F28" stroke-width="2.5" stroke-linejoin="round"/>
          <path d="M104 74L120 66L106 86Z" fill="#FAD7B9" stroke="#3D2F28" stroke-width="2.5" stroke-linejoin="round"/>
          <!-- ตัวเสื้อ -->
          <path d="M40 124C40 104 54 96 70 96C86 96 100 104 100 124H40Z" fill="${accentColor}" stroke="#3D2F28" stroke-width="2.8"/>
          <!-- ปกคอเสื้อหยัก -->
          <path d="M48 102L58 112L70 104L82 112L92 102" fill="#FFFDF7" stroke="#3D2F28" stroke-width="2.5" stroke-linejoin="round"/>
          <!-- ใบหน้า -->
          <circle cx="70" cy="74" r="30" fill="#FCE0C6" stroke="#3D2F28" stroke-width="2.8"/>
          <!-- แก้มชมพู -->
          <ellipse cx="52" cy="80" rx="5.5" ry="3.5" fill="#F4A59A" opacity="0.7"/>
          <ellipse cx="88" cy="80" rx="5.5" ry="3.5" fill="#F4A59A" opacity="0.7"/>
          <!-- ตา + รอยยิ้ม -->
          <circle cx="58" cy="72" r="3.2" fill="#3D2F28"/>
          <circle cx="82" cy="72" r="3.2" fill="#3D2F28"/>
          <path d="M63 81C66 85 74 85 77 81" stroke="#3D2F28" stroke-width="2.5" stroke-linecap="round"/>
          <!-- หมวกเอลฟ์ -->
          <path d="M38 56C44 26 70 16 98 20C90 30 92 44 102 56H38Z" fill="${hatColor}" stroke="#3D2F28" stroke-width="2.8" stroke-linejoin="round"/>
          <!-- ขอบหมวกขนฟู + ปอมปอม -->
          <rect x="35" y="50" width="70" height="12" rx="6" fill="#FFFDF7" stroke="#3D2F28" stroke-width="2.5"/>
          <circle cx="101" cy="21" r="7" fill="#FFFDF7" stroke="#3D2F28" stroke-width="2.5"/>
        </svg>
      `;
    }

    /* =====================================================================
       5. การควบคุมหน้าจอ (Navigation & Quiz Logic)
       ===================================================================== */
    const screens = {
      landing: document.getElementById("screen-landing"),
      name: document.getElementById("screen-name"),
      quiz: document.getElementById("screen-quiz"),
      loading: document.getElementById("screen-loading"),
      result: document.getElementById("screen-result")
    };

    const btnBack = document.getElementById("btn-back");
    const progressWrap = document.getElementById("progress-wrap");
    const progressText = document.getElementById("progress-text");
    const progressFill = document.getElementById("progress-fill");

    function showScreen(name) {
      Object.values(screens).forEach((el) => el.classList.remove("active"));
      screens[name].classList.add("active");

      // จัดการการแสดงผลแถบด้านบน
      const isQuiz = name === "quiz";
      const canGoBack = name === "name" || name === "quiz";
      btnBack.classList.toggle("hidden", !canGoBack);
      progressWrap.classList.toggle("visible", isQuiz);
    }

    function renderQuestion() {
      const q = QUESTIONS[currentIndex];
      const total = QUESTIONS.length;

      progressText.textContent = `ภารกิจที่ ${currentIndex + 1} / ${total}`;
      progressFill.style.width = `${((currentIndex + 1) / total) * 100}%`;

      document.getElementById("scene-art").innerHTML =
        `<div style="font-size: 56px; animation: floatSlow 3s ease-in-out infinite;">${q.emoji}</div>`;
      document.getElementById("question-chapter").textContent = q.chapter;
      document.getElementById("question-text").textContent = q.text.replaceAll("{name}", playerName);

      const choicesEl = document.getElementById("choices-list");
      choicesEl.innerHTML = "";

      const letters = ["A", "B", "C", "D"];
      q.choices.forEach((choice, idx) => {
        const btn = document.createElement("button");
        btn.className = "choice-btn";
        btn.innerHTML = `
          <span class="choice-dot">${letters[idx]}</span>
          <span>${choice.label}</span>
        `;
        btn.addEventListener("click", () => handleSelectChoice(choice.type));
        choicesEl.appendChild(btn);
      });
    }

    function handleSelectChoice(type) {
      playChime(660, 0.1);
      answersHistory.push(type);

      if (currentIndex < QUESTIONS.length - 1) {
        currentIndex++;
        // รีสตาร์ตอนิเมชันหน้าคำถามเบาๆ
        screens.quiz.classList.remove("active");
        void screens.quiz.offsetWidth;
        screens.quiz.classList.add("active");
        renderQuestion();
      } else {
        calculateAndShowResult();
      }
    }

    function calculateAndShowResult() {
      showScreen("loading");

      const scores = { cozy: 0, tidy: 0, craft: 0, party: 0 };
      answersHistory.forEach((t) => {
        scores[t] = (scores[t] || 0) + 1;
      });

      // หาประเภทที่ได้คะแนนสูงสุด
      let bestType = "cozy";
      let maxScore = -1;
      Object.entries(scores).forEach(([key, val]) => {
        if (val > maxScore) {
          maxScore = val;
          bestType = key;
        }
      });

      const res = RESULTS[bestType];

      setTimeout(() => {
        document.getElementById("result-owner").textContent = `เอลฟ์จิ๋วคู่ใจของ "${playerName}" คือ...`;
        document.getElementById("result-elf-name").textContent = res.name;
        document.getElementById("result-elf-en").textContent = res.en;
        document.getElementById("result-avatar").innerHTML = createElfSVG(res.hatColor, res.color);
        document.getElementById("result-desc").textContent = res.desc;
        document.getElementById("result-corner").textContent = res.corner;
        document.getElementById("result-match").textContent = res.match;
        document.getElementById("coupon-code").textContent = res.coupon;

        const tagsEl = document.getElementById("trait-tags");
        tagsEl.innerHTML = res.tags.map((tag) => `<span class="trait-tag">${tag}</span>`).join("");

        showScreen("result");
        playSuccessMelody();
      }, 1500);
    }

    /* =====================================================================
       6. Event Listeners ปุ่มต่างๆ
       ===================================================================== */
    document.getElementById("btn-start").addEventListener("click", () => {
      playChime(520, 0.12);
      showScreen("name");
      setTimeout(() => document.getElementById("player-name-input").focus(), 200);
    });

    document.getElementById("btn-go-quiz").addEventListener("click", () => {
      const val = document.getElementById("player-name-input").value.trim();
      playerName = val || "คุณ";
      currentIndex = 0;
      answersHistory = [];
      playChime(600, 0.12);
      renderQuestion();
      showScreen("quiz");
    });

    // กด Enter ในช่องชื่อเพื่อไปต่อได้เลย
    document.getElementById("player-name-input").addEventListener("keydown", (e) => {
      if (e.key === "Enter") document.getElementById("btn-go-quiz").click();
    });

    // ปุ่มย้อนกลับ
    btnBack.addEventListener("click", () => {
      playChime(440, 0.08);
      if (screens.name.classList.contains("active")) {
        showScreen("landing");
      } else if (screens.quiz.classList.contains("active")) {
        if (currentIndex === 0) {
          showScreen("name");
        } else {
          currentIndex--;
          answersHistory.pop();
          renderQuestion();
        }
      }
    });

    // ปุ่มเปิด/ปิดเสียง
    document.getElementById("btn-sound").addEventListener("click", (e) => {
      soundEnabled = !soundEnabled;
      e.currentTarget.textContent = soundEnabled ? "🔊" : "🔇";
      if (soundEnabled) playChime(700, 0.08);
    });

    // ปุ่มคัดลอกโค้ดส่วนลด
    document.getElementById("btn-copy-code").addEventListener("click", async (e) => {
      const code = document.getElementById("coupon-code").textContent;
      const btn = e.currentTarget;
      try {
        await navigator.clipboard.writeText(code);
        btn.textContent = "คัดลอกแล้ว ✓";
        playChime(880, 0.1);
        setTimeout(() => (btn.textContent = "คัดลอกโค้ด"), 2000);
      } catch {
        alert("โค้ดของคุณคือ: " + code);
      }
    });

    // ปุ่มเซฟการ์ดผลลัพธ์เป็นไฟล์รูป PNG
    document.getElementById("btn-save-card").addEventListener("click", async (e) => {
      const btn = e.currentTarget;
      const target = document.getElementById("result-card-capture");
      if (typeof html2canvas === "undefined") {
        alert("กำลังโหลดเครื่องมือบันทึกรูปภาพ ลองกดใหม่อีกครั้งนะครับ");
        return;
      }
      btn.textContent = "กำลังสร้างรูปภาพ...";
      btn.disabled = true;
      try {
        const canvas = await html2canvas(target, { scale: 2, backgroundColor: "#fdf8ee" });
        const link = document.createElement("a");
        link.download = `my-home-elf-${playerName}.png`;
        link.href = canvas.toDataURL("image/png");
        link.click();
      } catch (err) {
        alert("ไม่สามารถบันทึกรูปอัตโนมัติได้ สามารถแคปหน้าจอได้เลยครับ");
      } finally {
        btn.textContent = "📸 บันทึกการ์ดผลลัพธ์ไว้แชร์";
        btn.disabled = false;
      }
    });

    // ปุ่มเล่นใหม่
    document.getElementById("btn-restart").addEventListener("click", () => {
      playChime(500, 0.1);
      currentIndex = 0;
      answersHistory = [];
      showScreen("landing");
    });

    /* =====================================================================
       7. เอฟเฟกต์หิมะตกเบาๆ บน Canvas
       ===================================================================== */
    const snowCanvas = document.getElementById("snow-canvas");
    const ctx = snowCanvas.getContext("2d");
    let flakes = [];

    function resizeSnow() {
      snowCanvas.width = window.innerWidth;
      snowCanvas.height = window.innerHeight;
      flakes = Array.from({ length: 45 }, () => ({
        x: Math.random() * snowCanvas.width,
        y: Math.random() * snowCanvas.height,
        r: Math.random() * 2.8 + 1,
        speed: Math.random() * 0.9 + 0.4,
        drift: Math.random() * 0.6 - 0.3
      }));
    }

    function animateSnow() {
      ctx.clearRect(0, 0, snowCanvas.width, snowCanvas.height);
      ctx.fillStyle = "rgba(255, 255, 255, 0.65)";
      ctx.beginPath();
      flakes.forEach((f) => {
        ctx.moveTo(f.x, f.y);
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
        f.y += f.speed;
        f.x += f.drift;
        if (f.y > snowCanvas.height) {
          f.y = -5;
          f.x = Math.random() * snowCanvas.width;
        }
      });
      ctx.fill();
      requestAnimationFrame(animateSnow);
    }

    window.addEventListener("resize", resizeSnow);
    resizeSnow();
    animateSnow();
  </script>
</body>
</html>v
