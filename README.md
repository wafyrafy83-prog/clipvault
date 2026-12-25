 <!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>عيادة الابتسامة الحديثة لطب الأسنان</title>
  <style>
    :root {
      --primary: #0ea5e9;
      --primary-dark: #0284c7;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --border: #e2e8f0;
      --whatsapp: #22c55e;
      --whatsapp-dark: #16a34a;
      --radius: 16px;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    a {
      text-decoration: none;
      color: inherit;
    }

    .container {
      width: min(1100px, 92%);
      margin-inline: auto;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 68px;
      gap: 16px;
    }

    .brand {
      font-weight: 800;
      font-size: 1.1rem;
      color: var(--primary-dark);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 20px;
      font-size: 0.95rem;
    }

    .nav-links a:hover {
      color: var(--primary-dark);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 20px;
      border-radius: 12px;
      font-weight: 700;
      border: 0;
      cursor: pointer;
      transition: transform 0.15s ease, background 0.15s ease;
    }

    .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
    }

    .btn-whatsapp {
      background: var(--whatsapp);
      color: #fff;
    }

    .btn-whatsapp:hover {
      background: var(--whatsapp-dark);
    }

    .menu-toggle {
      display: none;
      background: transparent;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 1rem;
      cursor: pointer;
    }

    /* Hero */
    .hero {
      padding: 64px 0 48px;
      background: linear-gradient(180deg, #e0f2fe 0%, var(--bg) 100%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 32px;
      align-items: center;
    }

    .badge {
      display: inline-block;
      background: #bae6fd;
      color: #0369a1;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 700;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(1.9rem, 4vw, 3rem);
      line-height: 1.2;
      margin-bottom: 14px;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      margin-bottom: 24px;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .hero-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: 0 12px 30px rgba(2, 132, 199, 0.08);
    }

    .hero-card h2 {
      font-size: 1.15rem;
      margin-bottom: 12px;
    }

    .hero-card ul {
      list-style: none;
      display: grid;
      gap: 10px;
      color: var(--muted);
      font-size: 0.95rem;
    }

    /* Sections */
    section {
      padding: 56px 0;
    }

    .section-title {
      font-size: 1.65rem;
      margin-bottom: 8px;
    }

    .section-sub {
      color: var(--muted);
      margin-bottom: 28px;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 18px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
    }

    .card h3 {
      font-size: 1.1rem;
      margin-bottom: 8px;
      color: var(--primary-dark);
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    /* Booking Form */
    .booking-box {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px;
    }

    form {
      display: grid;
      gap: 14px;
    }

    label {
      display: grid;
      gap: 6px;
      font-size: 0.92rem;
      font-weight: 600;
    }

    input,
    select,
    textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      font-family: inherit;
      font-size: 0.95rem;
      background: #fff;
    }

    input:focus,
    select:focus,
    textarea:focus {
      outline: 2px solid var(--primary);
      border-color: transparent;
    }

    .info-panel {
      background: #f0f9ff;
      border-radius: var(--radius);
      padding: 22px;
      display: grid;
      align-content: start;
      gap: 12px;
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--border);
      padding: 28px 0 92px;
      color: var(--muted);
      font-size: 0.92rem;
      text-align: center;
    }

    /* Floating WhatsApp Button */
    .float-whatsapp {
      position: fixed;
      left: 18px;
      bottom: 18px;
      z-index: 60;
      background: var(--whatsapp);
      color: #fff;
      padding: 13px 18px;
      border-radius: 999px;
      font-weight: 700;
      box-shadow: 0 10px 24px rgba(22, 163, 74, 0.35);
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    .float-whatsapp:hover {
      background: var(--whatsapp-dark);
    }

    /* Mobile */
    @media (max-width: 820px) {
      .hero-grid,
      .grid-3,
      .booking-box {
        grid-template-columns: 1fr;
      }

      .menu-toggle {
        display: inline-flex;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 68px;
        right: 0;
        left: 0;
        background: #fff;
        border-bottom: 1px solid var(--border);
        flex-direction: column;
        padding: 16px 20px;
        align-items: stretch;
      }

      .nav-links.open {
        display: flex;
      }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a href="#" class="brand">عيادة الابتسامة الحديثة</a>

      <button class="menu-toggle" id="menuToggle" aria-label="القائمة">☰</button>

      <nav class="nav-links" id="navLinks">
        <a href="#services">الخدمات</a>
        <a href="#about">عن العيادة</a>
        <a href="#booking">حجز موعد</a>
        <a href="https://wa.me/213550000000" target="_blank" rel="noopener" class="btn btn-whatsapp">واتساب</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="badge">رعاية سنية حديثة وتعقيم معتمد</span>
          <h1>ابتسامة صحية بثقة وراحة تامة</h1>
          <p>
            نقدم خدمات طب الأسنان التجميلي والعلاجي بأحدث الأجهزة لتقليل الانزعاج وضمان تشخيص دقيق يناسب كل أفراد العائلة.
          </p>
          <div class="hero-actions">
            <a href="#booking" class="btn btn-primary">احجز موعدك الآن</a>
            <a id="heroWhatsappBtn" href="#" target="_blank" rel="noopener" class="btn btn-whatsapp">
              حجز سريع عبر واتساب
            </a>
          </div>
        </div>

        <aside class="hero-card">
          <h2>لماذا يختارنا المرضى؟</h2>
          <ul>
            <li>• مواعيد مرنة وحالات طوارئ يومية</li>
            <li>• خطة علاج واضحة قبل البدء</li>
            <li>• تعقيم صارم وفق المعايير الطبية</li>
            <li>• متابعة بعد العلاج مباشرة</li>
          </ul>
        </aside>
      </div>
    </section>

    <section id="services">
      <div class="container">
        <h2 class="section-title">خدماتنا</h2>
        <p class="section-sub">حلول متكاملة للحفاظ على صحة الأسنان ومظهرها.</p>
        <div class="grid-3">
          <article class="card">
            <h3>تبييض وتجميل الأسنان</h3>
            <p>إزالة التصبغات وتناسق الابتسامة بطرق آمنة تحافظ على مينا الأسنان.</p>
          </article>
          <article class="card">
            <h3>علاج العصب والحشوات</h3>
            <p>علاج تسوّس الأسنان وحشوات تجميلية بلون مطابق للسن الطبيعي.</p>
          </article>
          <article class="card">
            <h3>التقويم والزراعة</h3>
            <p>تصحيح اصطفاف الأسنان وتعويض الأسنان المفقودة بدقة وثبات.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <div class="card">
          <h3>عن الطبيب والفريق</h3>
          <p>
            يضم فريقنا أطباء مختصين في العلاج التحفظي وتقويم الأسنان، مع تركيز واضح على الشرح البسيط للحالة وطمأنة المريض قبل أي إجراء.
          </p>
        </div>
      </div>
    </section>

    <section id="booking">
      <div class="container">
        <h2 class="section-title">حجز موعد</h2>
        <p class="section-sub">املأ البيانات وسنحوّلك مباشرة إلى واتساب لتأكيد الموعد.</p>

        <div class="booking-box">
          <form id="bookingForm">
            <label>
              الاسم الكامل
              <input type="text" id="patientName" required placeholder="مثال: ياسين منصور" />
            </label>

            <label>
              رقم الهاتف
              <input type="tel" id="patientPhone" required placeholder="0550 00 00 00" />
            </label>

            <label>
              الخدمة المطلوبة
              <select id="serviceType">
                <option value="فحص واستشارة">فحص واستشارة</option>
                <option value="تبييض الأسنان">تبييض الأسنان</option>
                <option value="علاج عصب / حشوة">علاج عصب / حشوة</option>
                <option value="تقويم أو زراعة">تقويم أو زراعة</option>
                <option value="حالة طارئة">حالة طارئة</option>
              </select>
            </label>

            <label>
              ملاحظات إضافية (اختياري)
              <textarea id="notes" rows="3" placeholder="الفترة المفضلة أو وصف بسيط للألم"></textarea>
            </label>

            <button type="submit" class="btn btn-whatsapp">إرسال طلب الحجز عبر واتساب</button>
          </form>

          <div class="info-panel">
            <h3>معلومات العيادة</h3>
            <p><strong>العنوان:</strong> وسط المدينة — شارع الصحة (عدّل العنوان)</p>
            <p><strong>ساعات العمل:</strong> السبت – الخميس، 09:00 إلى 18:00</p>
            <p><strong>تنبيه:</strong> هذا النموذج للحجز المبدئي ولا يخزّن سجلات طبية حساسة.</p>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">© <span id="year"></span> عيادة الابتسامة الحديثة لطب الأسنان. جميع الحقوق محفوظة.</div>
  </footer>

  <a id="floatWhatsappBtn" href="#" target="_blank" rel="noopener" class="float-whatsapp" aria-label="حجز عبر واتساب">
    واتساب
  </a>

  <script>
    // غيّر الرقم إلى رقم واتساب العيادة بالصيغة الدولية بدون أصفار بادئة أو +
    const CLINIC_WHATSAPP = "213550000000";

    function buildWhatsAppUrl(message) {
      return `https://wa.me/${CLINIC_WHATSAPP}?text=${encodeURIComponent(message)}`;
    }

    // ضبط أزرار واتساب المباشرة
    const defaultMsg = "مرحباً، أود حجز موعد في عيادة الأسنان.";
    document.getElementById("heroWhatsappBtn").href = buildWhatsAppUrl(defaultMsg);
    document.getElementById("floatWhatsappBtn").href = buildWhatsAppUrl(defaultMsg);

    // قائمة الجوال
    const menuToggle = document.getElementById("menuToggle");
    const navLinks = document.getElementById("navLinks");
    menuToggle.addEventListener("click", () => {
      navLinks.classList.toggle("open");
    });

    // إرسال نموذج الحجز إلى واتساب
    const bookingForm = document.getElementById("bookingForm");
    bookingForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const name = document.getElementById("patientName").value.trim();
      const phone = document.getElementById("patientPhone").value.trim();
      const service = document.getElementById("serviceType").value;
      const notes = document.getElementById("notes").value.trim();

      const text = [
        "مرحباً، أرغب في حجز موعد:",
        `• الاسم: ${name}`,
        `• الهاتف: ${phone}`,
        `• الخدمة: ${service}`,
        notes ? `• ملاحظات: ${notes}` : null
      ].filter(Boolean).join("\n");

      window.open(buildWhatsAppUrl(text), "_blank", "noopener");
    });

    // السنة الحالية
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>