<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FlipSites | مواقع إلكترونية فاخرة</title>
  <style>
    :root {
      --bg: #070709;
      --card: #121216;
      --gold: #d4af37;
      --gold-soft: #f3dc8a;
      --text: #f7f4ec;
      --muted: #b6ae96;
      --border: rgba(212, 175, 55, 0.28);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: radial-gradient(circle at top, #1d1708 0%, var(--bg) 55%);
      color: var(--text);
      line-height: 1.65;
      padding: 20px;
    }

    .container { max-width: 1050px; margin: 0 auto; }

    header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      padding: 14px 20px;
      background: rgba(18, 18, 22, 0.9);
      border: 1px solid var(--border);
      border-radius: 16px;
      margin-bottom: 28px;
      position: sticky;
      top: 12px;
      backdrop-filter: blur(10px);
      z-index: 10;
    }

    .brand {
      font-weight: 800;
      font-size: 1.25rem;
      color: var(--gold-soft);
      letter-spacing: 0.5px;
    }

    .lang-btn {
      background: linear-gradient(135deg, var(--gold), #9c7918);
      color: #09090b;
      border: none;
      padding: 8px 16px;
      border-radius: 999px;
      font-weight: 700;
      cursor: pointer;
    }

    .hero {
      text-align: center;
      padding: 46px 22px;
      background: linear-gradient(180deg, rgba(212,175,55,0.12), rgba(18,18,22,0.92));
      border: 1px solid var(--border);
      border-radius: 24px;
      margin-bottom: 28px;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid var(--gold);
      color: var(--gold-soft);
      font-size: 0.9rem;
      margin-bottom: 14px;
    }

    h1 {
      font-size: clamp(1.8rem, 4vw, 3rem);
      color: var(--gold-soft);
      margin-bottom: 12px;
    }

    .hero p {
      color: var(--muted);
      max-width: 680px;
      margin: 0 auto 24px;
    }

    .actions {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 12px;
    }

    .btn-gold, .btn-outline {
      padding: 12px 22px;
      border-radius: 12px;
      font-weight: 700;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid var(--gold);
      display: inline-block;
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold-soft), var(--gold));
      color: #09090b;
    }

    .btn-outline {
      background: transparent;
      color: var(--gold-soft);
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 18px;
      margin-bottom: 30px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .card h3 { color: var(--gold-soft); font-size: 1.15rem; }
    .card p { color: var(--muted); font-size: 0.95rem; }

    .order-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 26px;
    }

    .order-box h2 { color: var(--gold-soft); margin-bottom: 6px; }
    .guarantee { color: var(--gold); font-weight: 700; margin-bottom: 18px; }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 14px;
    }

    .field { display: flex; flex-direction: column; gap: 6px; }
    .field.full { grid-column: 1 / -1; }

    label { font-size: 0.92rem; color: var(--gold-soft); }

    input, select, textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: #0b0b0e;
      color: var(--text);
      font-size: 0.95rem;
    }

    .discount-row {
      display: flex;
      gap: 10px;
    }

    .discount-note {
      margin-top: 8px;
      font-size: 0.9rem;
      color: var(--gold-soft);
    }

    .submit-btn {
      margin-top: 18px;
      width: 100%;
      padding: 14px;
      border: none;
      border-radius: 14px;
      background: linear-gradient(135deg, var(--gold-soft), var(--gold));
      color: #09090b;
      font-weight: 800;
      font-size: 1rem;
      cursor: pointer;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
      margin-top: 26px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">FlipSites • @flipsites5</div>
      <button class="lang-btn" id="langToggle" type="button">English</button>
    </header>

    <section class="hero">
      <div class="badge" id="badgeText">الدفع بعد أن يعجبك الموقع</div>
      <h1 id="heroTitle">مواقع ترفع مبيعات محلك من أول نظرة</h1>
      <p id="heroDesc">
        نصمم مواقع فاخرة وسريعة للمحلات والأنشطة التجارية، مع إرسال طلبك مباشرة إلى واتساب واستفساراتك عبر تيك توك.
      </p>
      <div class="actions">
        <a class="btn-gold" href="#orderForm" id="ctaOrder">اطلب موقعك الآن</a>
        <a class="btn-outline" href="https://www.tiktok.com/@flipsites5?_r=1&_t=ZS-9CiTFDYXCXY" target="_blank" rel="noopener" id="ctaTiktok">استفسار عبر تيك توك</a>
      </div>
    </section>

    <section class="grid">
      <article class="card">
        <div>
          <h3 id="s1Title">1. موقع تعريفي للمحل</h3>
          <p id="s1Desc">صفحة سريعة تعرض موقعك، ساعات العمل، وأفضل منتجاتك مع زر تواصل مباشر.</p>
        </div>
        <button class="btn-outline" type="button" onclick="selectService('موقع تعريفي للمحل', 'Landing Page')" id="s1Btn">اطلب موقعك التعريفي</button>
      </article>

      <article class="card">
        <div>
          <h3 id="s2Title">2. كتالوج رقمي / قائمة QR</h3>
          <p id="s2Desc">اعرض منتجاتك أو أطباقك وأسعارها بوضوح وعدّلها في ثوانٍ دون إعادة طباعة.</p>
        </div>
        <button class="btn-outline" type="button" onclick="selectService('كتالوج رقمي / قائمة QR', 'QR Menu / Catalog')" id="s2Btn">اطلب كتالوج QR</button>
      </article>

      <article class="card">
        <div>
          <h3 id="s3Title">3. نظام حجز مواعيد</h3>
          <p id="s3Desc">نظّم حجوزات الزبائن وقلّل الفوضى والرسائل المتكررة لعيادتك أو مركزك.</p>
        </div>
        <button class="btn-outline" type="button" onclick="selectService('نظام حجز مواعيد', 'Booking System')" id="s3Btn">اطلب صفحة الحجز</button>
      </article>
    </section>

    <section class="order-box" id="orderForm">
      <h2 id="formTitle">نموذج طلب الموقع</h2>
      <div class="guarantee" id="guaranteeText">✓ الدفع بعد أن يعجبك الموقع — بدون مخاطرة</div>

      <form onsubmit="sendToWhatsApp(event)">
        <div class="form-grid">
          <div class="field">
            <label for="service" id="lblService">الخدمة المطلوبة</label>
            <select id="service" required>
              <option value="موقع تعريفي للمحل">موقع تعريفي للمحل</option>
              <option value="كتالوج رقمي / قائمة QR">كتالوج رقمي / قائمة QR</option>
              <option value="نظام حجز مواعيد">نظام حجز مواعيد</option>
            </select>
          </div>

          <div class="field">
            <label for="budget" id="lblBudget">الميزانية المقترحة (د.ج / USD)</label>
            <input id="budget" type="number" min="1" placeholder="مثال: 15000" oninput="updateDiscount()" required />
          </div>

          <div class="field">
            <label for="discountCode" id="lblDiscount">كود الخصم</label>
            <div class="discount-row">
              <input id="discountCode" type="text" placeholder="FLIP10 / VIP20" />
              <button class="btn-outline" type="button" onclick="updateDiscount()" id="applyBtn">تطبيق</button>
            </div>
            <div class="discount-note" id="discountResult"></div>
          </div>

          <div class="field">
            <label for="clientName" id="lblName">اسمك أو اسم المحل</label>
            <input id="clientName" type="text" placeholder="مثال: محل الأناقة" required />
          </div>

          <div class="field full">
            <label for="description" id="lblDesc">الوصف: كيف يجب أن أخدم لك الموقع؟</label>
            <textarea id="description" rows="4" placeholder="اشرح فكرة الموقع، الألوان، المنتجات أو المواعيد المطلوبة..." required></textarea>
          </div>
        </div>

        <button class="submit-btn" type="submit" id="submitBtn">إرسال الطلب إلى واتساب (0671959853)</button>
      </form>
    </section>

    <footer>
      <span id="footerText">FlipSites (@flipsites5) — واتساب: 0671959853</span> •
      <a href="https://www.tiktok.com/@flipsites5?_r=1&_t=ZS-9CiTFDYXCXY" target="_blank" rel="noopener" style="color:var(--gold-soft);">TikTok</a>
    </footer>
  </div>

  <script>
    const WHATSAPP_NUMBER = "213671959853"; // 0671959853 بصيغة دولية للجزائر
    let currentLang = "ar";

    const codes = { FLIP10: 0.10, GOLD15: 0.15, VIP20: 0.20 };

    const i18n = {
      ar: {
        dir: "rtl", lang: "ar", toggle: "English",
        badge: "الدفع بعد أن يعجبك الموقع",
        heroTitle: "مواقع ترفع مبيعات محلك من أول نظرة",
        heroDesc: "نصمم مواقع فاخرة وسريعة للمحلات والأنشطة التجارية، مع إرسال طلبك مباشرة إلى واتساب واستفساراتك عبر تيك توك.",
        ctaOrder: "اطلب موقعك الآن", ctaTiktok: "استفسار عبر تيك توك",
        s1Title: "1. موقع تعريفي للمحل", s1Desc: "صفحة سريعة تعرض موقعك، ساعات العمل، وأفضل منتجاتك مع زر تواصل مباشر.", s1Btn: "اطلب موقعك التعريفي",
        s2Title: "2. كتالوج رقمي / قائمة QR", s2Desc: "اعرض منتجاتك أو أطباقك وأسعارها بوضوح وعدّلها في ثوانٍ دون إعادة طباعة.", s2Btn: "اطلب كتالوج QR",
        s3Title: "3. نظام حجز مواعيد", s3Desc: "نظّم حجوزات الزبائن وقلّل الفوضى والرسائل المتكررة لعيادتك أو مركزك.", s3Btn: "اطلب صفحة الحجز",
        formTitle: "نموذج طلب الموقع",
        guarantee: "✓ الدفع بعد أن يعجبك الموقع — بدون مخاطرة",
        lblService: "الخدمة المطلوبة", lblBudget: "الميزانية المقترحة (د.ج / USD)",
        lblDiscount: "كود الخصم", applyBtn: "تطبيق", lblName: "اسمك أو اسم المحل",
        lblDesc: "الوصف: كيف يجب أن أخدم لك الموقع؟",
        submitBtn: "إرسال الطلب إلى واتساب (0671959853)",
        footerText: "FlipSites (@flipsites5) — واتساب: 0671959853"
      },
      en: {
        dir: "ltr", lang: "en", toggle: "العربية",
        badge: "Pay only after you love the website",
        heroTitle: "Luxury Websites That Convert at First Glance",
        heroDesc: "High-impact websites for shops and businesses, with instant WhatsApp order routing and TikTok inquiries.",
        ctaOrder: "Order Your Website", ctaTiktok: "Ask on TikTok",
        s1Title: "1. Store Landing Page", s1Desc: "Fast single page showcasing your location, hours, top items, and direct contact.", s1Btn: "Order Landing Page",
        s2Title: "2. Digital Catalog / QR Menu", s2Desc: "Display products or dishes with clear pricing and instant updates without reprinting.", s2Btn: "Order QR Catalog",
        s3Title: "3. Booking System", s3Desc: "Organize appointments and reduce repetitive messages for clinics or studios.", s3Btn: "Order Booking Page",
        formTitle: "Website Order Form",
        guarantee: "✓ Pay after you approve the site — zero risk",
        lblService: "Required Service", lblBudget: "Estimated Budget (DZD / USD)",
        lblDiscount: "Discount Code", applyBtn: "Apply", lblName: "Your Name or Shop Name",
        lblDesc: "Description: How should I build your website?",
        submitBtn: "Send Order to WhatsApp (0671959853)",
        footerText: "FlipSites (@flipsites5) — WhatsApp: 0671959853"
      }
    };

    document.getElementById("langToggle").addEventListener("click", () => {
      currentLang = currentLang === "ar" ? "en" : "ar";
      const t = i18n[currentLang];
      document.documentElement.dir = t.dir;
      document.documentElement.lang = t.lang;
      Object.entries(t).forEach(([k, v]) => {
        const el = document.getElementById(k);
        if (el) el.textContent = v;
      });
      updateDiscount();
    });

    function selectService(arVal, enVal) {
      const sel = document.getElementById("service");
      sel.value = currentLang === "ar" ? arVal : enVal;
      document.getElementById("orderForm").scrollIntoView({ behavior: "smooth" });
    }

    function updateDiscount() {
      const budget = parseFloat(document.getElementById("budget").value) || 0;
      const code = document.getElementById("discountCode").value.trim().toUpperCase();
      const out = document.getElementById("discountResult");

      if (!code) { out.textContent = ""; return; }
      if (codes[code]) {
        const rate = codes[code];
        const finalPrice = (budget * (1 - rate)).toFixed(0);
        out.textContent = currentLang === "ar"
          ? `تم تطبيق خصم ${rate * 100}% — المبلغ بعد الخصم: ${finalPrice}`
          : `${rate * 100}% discount applied — Final estimate: ${finalPrice}`;
      } else {
        out.textContent = currentLang === "ar" ? "كود غير صالح (جرّب FLIP10)" : "Invalid code (try FLIP10)";
      }
    }

    function sendToWhatsApp(e) {
      e.preventDefault();
      const service = document.getElementById("service").value;
      const budget = document.getElementById("budget").value;
      const code = document.getElementById("discountCode").value.trim().toUpperCase() || "لا يوجد";
      const name = document.getElementById("clientName").value.trim();
      const desc = document.getElementById("description").value.trim();

      const msg =
        `طلب موقع جديد - FlipSites\n` +
        `الاسم/المحل: ${name}\n` +
        `الخدمة: ${service}\n` +
        `الميزانية: ${budget}\n` +
        `كود الخصم: ${code}\n` +
        `الوصف: ${desc}\n` +
        `الشرط: الدفع بعد أن يعجبني الموقع`;

      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
      window.open(url, "_blank", "noopener");
    }
  </script>
</body>
</html>