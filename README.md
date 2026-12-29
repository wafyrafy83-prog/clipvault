<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Watin Roz | ورود ساتان وربطات الجهاز وشموع الحنة</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #fdf8f9;
      --surface: #ffffff;
      --ink: #24191d;
      --muted: #6d5960;
      --rose: #c94b6b;
      --rose-soft: #f9e6ec;
      --gold: #b88b3a;
      --border: #f0dde3;
      --radius: 20px;
      --shadow: 0 12px 32px rgba(36, 25, 29, 0.07);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Cairo', sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.7;
    }

    .container {
      width: min(1120px, 92%);
      margin-inline: auto;
    }

    /* Header */
    header {
      position: sticky;
      top: 0;
      z-index: 30;
      backdrop-filter: blur(12px);
      background: rgba(253, 248, 249, 0.88);
      border-bottom: 1px solid var(--border);
    }
    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 0;
      gap: 16px;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 800;
      font-size: 1.25rem;
      color: var(--ink);
      text-decoration: none;
    }
    .brand-dot {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--rose), var(--gold));
    }
    .nav-links {
      display: flex;
      gap: 20px;
      list-style: none;
    }
    .nav-links a {
      text-decoration: none;
      color: var(--muted);
      font-weight: 600;
      font-size: 0.95rem;
    }
    .nav-links a:hover { color: var(--rose); }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      border: 0;
      border-radius: 999px;
      padding: 12px 22px;
      font-family: inherit;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      text-decoration: none;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }
    .btn:hover { transform: translateY(-2px); }
    .btn-primary {
      background: linear-gradient(135deg, var(--rose), #a83552);
      color: #fff;
      box-shadow: 0 8px 20px rgba(201, 75, 107, 0.25);
    }
    .btn-outline {
      background: #fff;
      color: var(--ink);
      border: 1px solid var(--border);
    }

    /* Hero */
    .hero {
      padding: 56px 0 40px;
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 32px;
      align-items: center;
    }
    .badge {
      display: inline-block;
      background: var(--rose-soft);
      color: var(--rose);
      font-weight: 700;
      font-size: 0.85rem;
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 14px;
    }
    h1 {
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.25;
      margin-bottom: 14px;
    }
    h1 span { color: var(--rose); }
    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      margin-bottom: 24px;
      max-width: 54ch;
    }
    .hero-actions { display: flex; flex-wrap: wrap; gap: 12px; }

    .hero-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
    }
    .hero-preview {
      width: 100%;
      aspect-ratio: 4 / 5;
      border-radius: 16px;
      object-fit: cover;
      background: var(--rose-soft);
      display: block;
    }
    .hero-caption {
      margin-top: 12px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.9rem;
      color: var(--muted);
    }

    /* Sections */
    section { padding: 48px 0; }
    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: end;
      flex-wrap: wrap;
      gap: 16px;
      margin-bottom: 26px;
    }
    .section-head h2 { font-size: 1.75rem; }
    .section-head p { color: var(--muted); }

    /* Categories */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }
    .cat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
    }
    .cat-card h3 { font-size: 1.15rem; margin-bottom: 8px; color: var(--rose); }
    .cat-card p { color: var(--muted); font-size: 0.95rem; }

    /* Products */
    .product-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: var(--shadow);
      display: flex;
      flex-direction: column;
    }
    .product-media {
      position: relative;
      aspect-ratio: 3 / 4;
      background: var(--rose-soft);
      overflow: hidden;
    }
    .product-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }
    .product-body {
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
    }
    .product-tag {
      font-size: 0.8rem;
      color: var(--gold);
      font-weight: 700;
    }
    .product-body h3 { font-size: 1.1rem; }
    .product-body p { color: var(--muted); font-size: 0.9rem; flex: 1; }

    /* Order Box */
    .order-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px;
      box-shadow: var(--shadow);
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }
    .field { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }
    label { font-weight: 700; font-size: 0.9rem; }
    input, select, textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid var(--border);
      font-family: inherit;
      background: var(--bg);
      color: var(--ink);
    }
    .summary-box {
      background: var(--rose-soft);
      border-radius: 16px;
      padding: 20px;
      font-size: 0.92rem;
      white-space: pre-line;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 26px 0;
      margin-top: 30px;
      color: var(--muted);
      font-size: 0.92rem;
    }
    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
    }
    footer a { color: var(--rose); font-weight: 700; text-decoration: none; }

    @media (max-width: 860px) {
      .hero, .grid-3, .order-box { grid-template-columns: 1fr; }
      .nav-links { display: none; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container nav">
      <a class="brand" href="#">
        <span class="brand-dot"></span>
        <span>Watin Roz</span>
      </a>
      <ul class="nav-links">
        <li><a href="#categories">التشكيلة</a></li>
        <li><a href="#products">المنتجات</a></li>
        <li><a href="#order">اطلب الآن</a></li>
      </ul>
      <a class="btn btn-primary" href="#order">احجز طلبيتك</a>
    </div>
  </header>

  <main>
    <section class="hero container">
      <div>
        <span class="badge">تصميم يدوي لكل المناسبات</span>
        <h1>لمسات <span>Watin Roz</span> لتفاصيل مناسبتك</h1>
        <p>
          تشكيلة مختارة من ورود الساتان، ربطات الجهاز، وشموع الحنة بتنسيقات أنيقة تناسب الهدايا والأعراس.
        </p>
        <div class="hero-actions">
          <a class="btn btn-primary" href="#products">تصفح المنتجات</a>
          <a class="btn btn-outline" href="https://www.tiktok.com/@watin0692?_r=1&_t=ZS-9CdbMW2mDoY" target="_blank" rel="noopener">حساب TikTok</a>
        </div>
      </div>

      <div class="hero-card">
        <img class="hero-preview" src="IMG_1943.jpeg" alt="باقة ورود ساتان Watin Roz" />
        <div class="hero-caption">
          <span>@watin0692</span>
          <span>Watin Roz</span>
        </div>
      </div>
    </section>

    <section id="categories" class="container">
      <div class="section-head">
        <div>
          <h2>ماذا نقدم؟</h2>
          <p>تنسيقات مخصصة حسب الألوان والمناسبة</p>
        </div>
      </div>
      <div class="grid-3">
        <article class="cat-card">
          <h3>ورود الساتان</h3>
          <p>باقات وسلال يدوية بتفاصيل شرائط وفراشات ذهبية تدوم طويلاً.</p>
        </article>
        <article class="cat-card">
          <h3>ربطات الجهاز</h3>
          <p>تجهيز أنيق ومرتب يليق بمناسبات الخطوبة والأعراس.</p>
        </article>
        <article class="cat-card">
          <h3>شموع الحنة</h3>
          <p>لمسات احتفالية متناسقة مع ألوان الديكور والهدايا.</p>
        </article>
      </div>
    </section>

    <section id="products" class="container">
      <div class="section-head">
        <div>
          <h2>المنتجات المعروضة</h2>
          <p>مرتبطة مباشرة بأسماء الصور الثلاث في المستودع</p>
        </div>
      </div>

      <div class="grid-3" id="productsGrid"></div>
    </section>

    <section id="order" class="container">
      <div class="section-head">
        <div>
          <h2>تجهيز طلبية</h2>
          <p>اختر المنتج وأرسل تفاصيلك لتأكيد الطلب</p>
        </div>
      </div>

      <div class="order-box">
        <form id="orderForm">
          <div class="field">
            <label for="customerName">الاسم</label>
            <input id="customerName" type="text" placeholder="اكتب اسمك" required />
          </div>
          <div class="field">
            <label for="productSelect">المنتج المطلوب</label>
            <select id="productSelect">
              <option>المنتج 1 (IMG_1943.jpeg)</option>
              <option>المنتج 2 (IMG_1944.jpeg)</option>
              <option>المنتج 3 (IMG_1945.jpeg)</option>
            </select>
          </div>
          <div class="field">
            <label for="notes">اللون أو ملاحظات التغليف</label>
            <textarea id="notes" rows="3" placeholder="مثال: إضافة شريط ذهبي أو بطاقة إهداء"></textarea>
          </div>
          <div style="display:flex;gap:10px;flex-wrap:wrap;">
            <button type="submit" class="btn btn-primary">توليد ملخص الطلب</button>
            <button type="button" id="copyBtn" class="btn btn-outline">نسخ الملخص</button>
          </div>
        </form>

        <div>
          <label style="display:block;margin-bottom:8px;">ملخص الطلب الجاهز للإرسال</label>
          <div class="summary-box" id="orderSummary">املأ النموذج لتوليد ملخص الطلب هنا.</div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <span>© <span id="year"></span> Watin Roz</span>
      <a href="https://www.tiktok.com/@watin0692?_r=1&_t=ZS-9CdbMW2mDoY" target="_blank" rel="noopener">TikTok: @watin0692</a>
    </div>
  </footer>

  <script>
    const products = [
      {
        id: 'p1',
        tag: 'IMG_1943.jpeg',
        title: 'المنتج 1',
        desc: 'تنسيق يدوي من تشكيلة Watin Roz.',
        img: 'IMG_1943.jpeg'
      },
      {
        id: 'p2',
        tag: 'IMG_1944.jpeg',
        title: 'المنتج 2',
        desc: 'تنسيق يدوي من تشكيلة Watin Roz.',
        img: 'IMG_1944.jpeg'
      },
      {
        id: 'p3',
        tag: 'IMG_1945.jpeg',
        title: 'المنتج 3',
        desc: 'تنسيق يدوي من تشكيلة Watin Roz.',
        img: 'IMG_1945.jpeg'
      }
    ];

    const grid = document.getElementById('productsGrid');
    grid.innerHTML = products.map(p => `
      <article class="product-card">
        <div class="product-media">
          <img src="${p.img}" alt="${p.title}" />
        </div>
        <div class="product-body">
          <span class="product-tag">${p.tag}</span>
          <h3>${p.title}</h3>
          <p>${p.desc}</p>
          <button class="btn btn-outline" onclick="selectProduct('${p.title} (${p.tag})')">اختيار للطلب</button>
        </div>
      </article>
    `).join('');

    function selectProduct(labelText) {
      const select = document.getElementById('productSelect');
      for (const opt of select.options) {
        if (opt.value === labelText) {
          select.value = labelText;
          break;
        }
      }
      document.getElementById('order').scrollIntoView({ behavior: 'smooth' });
    }

    const form = document.getElementById('orderForm');
    const summary = document.getElementById('orderSummary');

    form.addEventListener('submit', e => {
      e.preventDefault();
      const name = document.getElementById('customerName').value.trim();
      const product = document.getElementById('productSelect').value;
      const notes = document.getElementById('notes').value.trim() || 'لا توجد ملاحظات إضافية';
      summary.textContent = `طلب جديد - Watin Roz\nالاسم: ${name}\nالمنتج: ${product}\nالملاحظات: ${notes}`;
    });

    document.getElementById('copyBtn').addEventListener('click', async () => {
      try {
        await navigator.clipboard.writeText(summary.textContent);
        alert('تم نسخ ملخص الطلب.');
      } catch {
        alert('انسخ النص يدوياً من مربع الملخص.');
      }
    });

    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>