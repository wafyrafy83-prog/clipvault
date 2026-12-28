<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>التوأم | Twam — متجر الحلوى والمنتجات</title>
  <style>
    :root {
      --bg: #0b0b0f;
      --card: #15151d;
      --accent: #e11d48;
      --accent-2: #f59e0b;
      --text: #f9fafb;
      --muted: #a1a1aa;
      --border: #272733;
      --green: #16a34a;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; }
    a { color: inherit; text-decoration: none; }

    /* Header */
    header {
      position: sticky; top: 0; z-index: 40;
      background: rgba(11,11,15,0.9); backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
      padding: 12px 20px; display: flex; align-items: center; justify-content: space-between; gap: 12px;
    }
    .brand { display: flex; align-items: center; gap: 10px; font-weight: 800; font-size: 1.1rem; }
    .brand span { color: var(--accent); }
    .nav-actions { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .btn {
      border: none; border-radius: 10px; padding: 9px 14px; font-weight: 700;
      cursor: pointer; font-size: 0.9rem; transition: 0.2s;
    }
    .btn-primary { background: var(--accent); color: #fff; }
    .btn-primary:hover { opacity: 0.9; }
    .btn-outline { background: transparent; color: var(--text); border: 1px solid var(--border); }
    .btn-green { background: var(--green); color: #fff; width: 100%; padding: 12px; font-size: 1rem; }

    /* Hero */
    .hero {
      position: relative; min-height: 320px; display: flex; align-items: flex-end;
      overflow: hidden; border-bottom: 1px solid var(--border);
    }
    .hero img.banner {
      position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; filter: brightness(0.45);
    }
    .hero-content {
      position: relative; z-index: 2; width: 100%; max-width: 1100px; margin: 0 auto;
      padding: 36px 20px; display: flex; flex-wrap: wrap; gap: 20px; align-items: flex-end; justify-content: space-between;
    }
    .hero h1 { font-size: clamp(1.6rem, 4vw, 2.5rem); font-weight: 900; }
    .hero p { color: #e4e4e7; max-width: 620px; margin-top: 6px; }
    .stats { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 14px; }
    .stat {
      background: rgba(21,21,29,0.85); border: 1px solid var(--border);
      padding: 8px 14px; border-radius: 12px; font-size: 0.9rem;
    }
    .stat strong { color: var(--accent-2); }

    /* Sections */
    .container { max-width: 1100px; margin: 0 auto; padding: 36px 20px; }
    .section-title { display: flex; align-items: center; justify-content: space-between; margin-bottom: 18px; gap: 10px; flex-wrap: wrap; }
    .section-title h2 { font-size: 1.4rem; }
    .badge { font-size: 0.8rem; color: var(--muted); background: var(--card); border: 1px solid var(--border); padding: 4px 10px; border-radius: 999px; }

    /* Products Grid */
    .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(240px, 1fr)); gap: 18px; }
    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: 16px;
      overflow: hidden; display: flex; flex-direction: column;
    }
    .card img { width: 100%; height: 210px; object-fit: cover; background: #1c1c26; }
    .card-body { padding: 14px; display: flex; flex-direction: column; gap: 8px; flex: 1; }
    .card-title { font-weight: 800; font-size: 1rem; }
    .card-desc { color: var(--muted); font-size: 0.86rem; flex: 1; }
    .price-row { display: flex; align-items: center; justify-content: space-between; margin-top: 6px; }
    .price { font-weight: 800; color: var(--accent-2); }

    /* Order / Cart Box */
    .order-box {
      background: var(--card); border: 1px solid var(--border); border-radius: 18px;
      padding: 22px; margin-top: 28px;
    }
    .cart-list { display: flex; flex-direction: column; gap: 10px; margin: 14px 0; }
    .cart-item {
      display: flex; align-items: center; justify-content: space-between; gap: 10px;
      background: var(--bg); border: 1px solid var(--border); padding: 10px 12px; border-radius: 12px;
      font-size: 0.92rem;
    }
    .qty-controls { display: flex; align-items: center; gap: 8px; }
    .qty-controls button {
      width: 28px; height: 28px; border-radius: 8px; border: 1px solid var(--border);
      background: var(--card); color: var(--text); cursor: pointer; font-weight: 700;
    }
    .form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin: 14px 0; }
    input, textarea, select {
      width: 100%; background: var(--bg); color: var(--text); border: 1px solid var(--border);
      border-radius: 10px; padding: 10px 12px; font-size: 0.95rem;
    }
    .note { color: var(--muted); font-size: 0.82rem; margin-top: 10px; }

    footer {
      border-top: 1px solid var(--border); padding: 24px 20px; text-align: center;
      color: var(--muted); font-size: 0.88rem; margin-top: 40px;
    }
  </style>
</head>
<body>

  <header>
    <div class="brand">التوأم <span>| Twam</span></div>
    <div class="nav-actions">
      <a class="btn btn-outline" href="https://www.tiktok.com/@twam.19?_r=1&_t=ZS-9CbgFTAteDv" target="_blank" rel="noopener">تيك توك @twam.19</a>
      <button class="btn btn-primary" onclick="document.getElementById('order-section').scrollIntoView({behavior:'smooth'})">
        السلة (<span id="cart-count">0</span>)
      </button>
    </div>
  </header>

  <section class="hero">
    <!-- استبدل banner.jpg برابط صورة البانر الحقيقي بعد رفع الصور -->
    <img class="banner" src="banner.jpg" alt="بانر التوأم Twam" onerror="this.style.display='none'" />
    <div class="hero-content">
      <div>
        <h1>التوأم | Twam</h1>
        <p>توأم واحد... عقلية مختلفة · محتوى | تحديات | أعمال — نبني TWAM من الجزائر إلى العالم.</p>
        <div class="stats">
          <div class="stat"><strong>785.4 ألف</strong> متابع</div>
          <div class="stat"><strong>21.4 مليون</strong> إعجاب</div>
          <div class="stat"><strong>kiousqueTwam</strong></div>
        </div>
      </div>
      <a class="btn btn-primary" href="#products">تصفّح المنتجات</a>
    </div>
  </section>

  <main class="container">
    <div class="section-title" id="products">
      <h2>منتجات TWAM</h2>
      <span class="badge">نسخة عرض أولية — عدّل الأسعار والصور قبل التسليم</span>
    </div>

    <div class="grid" id="products-grid"></div>

    <section class="order-box" id="order-section">
      <h3>إتمام الطلب عبر واتساب</h3>
      <p class="note">اختر المنتجات من الأعلى ثم أدخل بيانات التوصيل لإرسال الطلب مباشرة إلى واتساب.</p>

      <div class="cart-list" id="cart-list"></div>

      <div class="form-grid">
        <input type="text" id="customer-name" placeholder="الاسم الكامل" required />
        <input type="tel" id="customer-phone" placeholder="رقم الهاتف (مثال: 0550000000)" required />
        <input type="text" id="customer-city" placeholder="الولاية / المدينة والعنوان" required />
        <select id="order-type">
          <option value="طلب بالتجزئة">طلب بالتجزئة</option>
          <option value="طلب جملة / كشك (kiousqueTwam)">طلب جملة / كشك</option>
        </select>
      </div>
      <textarea id="customer-notes" rows="2" placeholder="ملاحظات إضافية (اختياري)"></textarea>

      <div style="margin-top: 14px;">
        <button class="btn btn-green" onclick="sendWhatsAppOrder()">إرسال الطلب عبر واتساب</button>
      </div>
      <p class="note">ملاحظة: غيّر <code>WHATSAPP_NUMBER</code> داخل الكود إلى رقم التوأم/المبيعات الرسمي بصيغة دولية (مثل <code>213550000000</code>).</p>
    </section>
  </main>

  <footer>
    التوأم | Twam — Born Together, Built Different · نسخة تجريبية للعرض
  </footer>

  <script>
    // ضع رقم واتساب الاستقبال بصيغة دولية بدون + أو أصفار بادئة
    const WHATSAPP_NUMBER = "213000000000";

    const products = [
      {
        id: "lollipop-cola",
        name: "مصاصة حامضة بذوق الكولا",
        desc: "عبوة مصاصات حامضة بنكهة الكولا من سلسلة Twam.",
        price: 0, // ضع السعر الحقيقي بالدينار أو العملة المعتمدة
        img: "lollipop-cola.jpg"
      },
      {
        id: "kiwi-candy",
        name: "حلوى Twam بذوق الكيوي",
        desc: "علبة حلوى Mini Stick بنكهة الكيوي (Goût Kiwi).",
        price: 0,
        img: "kiwi-candy.jpg"
      },
      {
        id: "peach-candy",
        name: "حلوى Twam بذوق الخوخ",
        desc: "علبة حلوى Mini Stick بنكهة الخوخ (Pêche).",
        price: 0,
        img: "peach-candy.jpg"
      },
      {
        id: "sunflower-seeds",
        name: "بذور دوار الشمس محمصة ومملحة",
        desc: "أكياس بذور دوار الشمس من Twam.",
        price: 0,
        img: "sunflower-seeds.jpg"
      },
      {
        id: "chewing-gum",
        name: "علكة Twam (النعناع القوي / البطيخ / النعناع الأخضر)",
        desc: "تشكيلة علكة بنكهات متعددة بالتعاون مع el Karama.",
        price: 0,
        img: "chewing-gum.jpg"
      }
    ];

    const cart = {};

    function renderProducts() {
      const grid = document.getElementById("products-grid");
      grid.innerHTML = products.map(p => `
        <article class="card">
          <img src="${p.img}" alt="${p.name}" onerror="this.src='data:image/svg+xml;utf8,<svg xmlns=%22http://www.w3.org/2000/svg%22 width=%22400%22 height=%22240%22><rect width=%22100%25%22 height=%22100%25%22 fill=%22%231c1c26%22/><text x=%2250%25%22 y=%2250%25%22 fill=%22%23a1a1aa%22 font-size=%2218%22 text-anchor=%22middle%22>Twam</text></svg>'" />
          <div class="card-body">
            <div class="card-title">${p.name}</div>
            <div class="card-desc">${p.desc}</div>
            <div class="price-row">
              <span class="price">${p.price > 0 ? p.price + " د.ج" : "السعر عند الطلب"}</span>
              <button class="btn btn-primary" onclick="addToCart('${p.id}')">أضف للطلب</button>
            </div>
          </div>
        </article>
      `).join("");
    }

    function addToCart(id) {
      cart[id] = (cart[id] || 0) + 1;
      renderCart();
    }

    function changeQty(id, delta) {
      cart[id] = (cart[id] || 0) + delta;
      if (cart[id] <= 0) delete cart[id];
      renderCart();
    }

    function renderCart() {
      const list = document.getElementById("cart-list");
      const countEl = document.getElementById("cart-count");
      const entries = Object.entries(cart);
      const totalQty = entries.reduce((sum, [, q]) => sum + q, 0);
      countEl.textContent = totalQty;

      if (!entries.length) {
        list.innerHTML = `<div class="note">السلة فارغة حالياً. اضغط «أضف للطلب» على أي منتج.</div>`;
        return;
      }

      list.innerHTML = entries.map(([id, qty]) => {
        const p = products.find(item => item.id === id);
        return `
          <div class="cart-item">
            <div><strong>${p.name}</strong></div>
            <div class="qty-controls">
              <button onclick="changeQty('${id}', -1)">-</button>
              <span>${qty}</span>
              <button onclick="changeQty('${id}', 1)">+</button>
            </div>
          </div>
        `;
      }).join("");
    }

    function sendWhatsAppOrder() {
      const entries = Object.entries(cart);
      if (!entries.length) {
        alert("أضف منتجاً واحداً على الأقل قبل إرسال الطلب.");
        return;
      }
      const name = document.getElementById("customer-name").value.trim();
      const phone = document.getElementById("customer-phone").value.trim();
      const city = document.getElementById("customer-city").value.trim();
      const orderType = document.getElementById("order-type").value;
      const notes = document.getElementById("customer-notes").value.trim();

      if (!name || !phone || !city) {
        alert("يرجى تعبئة الاسم ورقم الهاتف والعنوان.");
        return;
      }

      const itemsText = entries.map(([id, qty]) => {
        const p = products.find(item => item.id === id);
        return `- ${p.name} × ${qty}`;
      }).join("\n");

      const msg =
`طلب جديد — التوأم | Twam
النوع: ${orderType}
الاسم: ${name}
الهاتف: ${phone}
العنوان: ${city}

المنتجات:
${itemsText}
${notes ? "ملاحظات: " + notes : ""}`;

      const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`;
      window.open(url, "_blank");
    }

    renderProducts();
    renderCart();
  </script>
</body>
</html>
    