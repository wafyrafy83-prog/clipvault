<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>متجر Twam | التوأم</title>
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
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: rgba(11, 11, 15, 0.92);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
      padding: 12px 18px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }
    .brand { font-weight: 800; font-size: 1.15rem; }
    .brand span { color: var(--accent); }
    .nav-actions { display: flex; align-items: center; gap: 8px; }
    .btn {
      border: none;
      border-radius: 10px;
      padding: 10px 14px;
      cursor: pointer;
      font-size: 0.9rem;
      font-weight: 700;
      background: var(--accent);
      color: #fff;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }
    .btn-green { background: var(--green); }
    .btn-outline {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text);
    }
    .hero {
      max-width: 1100px;
      margin: 24px auto 12px;
      padding: 0 18px;
    }
    .hero-box {
      background: linear-gradient(135deg, rgba(225, 29, 72, 0.16), rgba(245, 158, 11, 0.12));
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 24px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .hero h1 { margin: 0; font-size: 1.7rem; }
    .hero p { margin: 0; color: var(--muted); }
    .hero-links { display: flex; gap: 10px; flex-wrap: wrap; }
    .section {
      max-width: 1100px;
      margin: 20px auto 48px;
      padding: 0 18px;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(230px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .card img {
      width: 100%;
      height: 210px;
      object-fit: cover;
      background: #1f1f2b;
      display: block;
    }
    .card-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      flex: 1;
    }
    .title { font-weight: 800; font-size: 1rem; }
    .desc { color: var(--muted); font-size: 0.88rem; margin: 0; }
    .price { color: var(--accent-2); font-weight: 800; font-size: 1.05rem; margin-top: auto; }
    .drawer-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.65);
      display: none;
      justify-content: flex-end;
      z-index: 60;
    }
    .drawer-backdrop.open { display: flex; }
    .drawer {
      width: min(400px, 100%);
      height: 100%;
      background: var(--card);
      border-right: 1px solid var(--border);
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 12px;
      overflow-y: auto;
    }
    .cart-item {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
    }
    .qty-controls { display: flex; align-items: center; gap: 6px; }
    .qty-controls button {
      width: 28px;
      height: 28px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #232330;
      color: #fff;
      cursor: pointer;
    }
    input {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: #0e0e14;
      color: #fff;
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">Twam <span>@twam.19</span></div>
    <div class="nav-actions">
      <a class="btn btn-outline" id="tiktokHeaderLink" href="https://www.tiktok.com/@twam.19?_r=1&_t=ZS-9CbkieFWGWN" target="_blank" rel="noopener">تيك توك</a>
      <button class="btn" id="openCartBtn">السلة (<span id="cartCount">0</span>)</button>
    </div>
  </header>

  <section class="hero">
    <div class="hero-box">
      <h1>تشكيلة حلوى التوأم Twam</h1>
      <p>اطلب منتجاتك مباشرة وأرسل الطلب عبر واتساب. الأسعار الحالية تجريبية وقابلة للتعديل.</p>
      <div class="hero-links">
        <a class="btn btn-outline" id="tiktokHeroLink" href="https://www.tiktok.com/@twam.19?_r=1&_t=ZS-9CbkieFWGWN" target="_blank" rel="noopener">حساب التوأم على تيك توك</a>
      </div>
    </div>
  </section>

  <main class="section">
    <div class="grid" id="productsGrid"></div>
  </main>

  <div class="drawer-backdrop" id="cartBackdrop">
    <aside class="drawer">
      <div style="display:flex; justify-content:space-between; align-items:center;">
        <strong>سلة الطلبات</strong>
        <button class="btn btn-outline" id="closeCartBtn">إغلاق</button>
      </div>
      <div id="cartItems"></div>
      <div style="font-weight:800;">المجموع: <span id="cartTotal">0</span> د.ج</div>
      <input type="text" id="customerName" placeholder="الاسم الكامل" />
      <input type="text" id="customerCity" placeholder="الولاية / المدينة" />
      <button class="btn btn-green" id="sendOrderBtn">إرسال الطلب عبر واتساب</button>
    </aside>
  </div>

  <script>
    const WHATSAPP_NUMBER = "213000000000"; // غيّر الرقم إلى رقم الاستقبال الحقيقي
    const TIKTOK_URL = "https://www.tiktok.com/@twam.19?_r=1&_t=ZS-9CbkieFWGWN";

    document.getElementById("tiktokHeaderLink").href = TIKTOK_URL;
    document.getElementById("tiktokHeroLink").href = TIKTOK_URL;

    const products = [
      {
        id: "cola-lollipop",
        name: "مصاصة حامضة بذوق الكولا",
        desc: "عبوة مصاصات حامضة بنكهة الكولا من سلسلة Twam.",
        price: 350,
        img: "IMG_1889.jpeg"
      },
      {
        id: "kiwi-candy",
        name: "حلوى Twam بذوق الكيوي",
        desc: "علبة حلوى Mini Stick بنكهة الكيوي.",
        price: 250,
        img: "IMG_1888.jpeg"
      },
      {
        id: "peach-candy",
        name: "حلوى Twam بذوق الخوخ",
        desc: "علبة حلوى Mini Stick بنكهة الخوخ.",
        price: 250,
        img: "IMG_1887.jpeg"
      },
      {
        id: "sunflower-seeds",
        name: "بذور دوار الشمس Twam",
        desc: "بذور محمصة ومملحة من سلسلة التوأم.",
        price: 300,
        img: "IMG_1886.jpeg"
      },
      {
        id: "twam-gum",
        name: "علكة Twam",
        desc: "تشكيلة علكة بنكهات منعشة.",
        price: 200,
        img: "IMG_1885.jpeg"
      }
    ];

    const cart = {};

    function renderProducts() {
      const grid = document.getElementById("productsGrid");
      grid.innerHTML = products.map(p => `
        <article class="card">
          <img src="${p.img}" alt="${p.name}" onerror="this.style.opacity='0.25'" />
          <div class="card-body">
            <div class="title">${p.name}</div>
            <p class="desc">${p.desc}</p>
            <div class="price">${p.price} د.ج</div>
            <button class="btn" onclick="addToCart('${p.id}')">أضف إلى السلة</button>
          </div>
        </article>
      `).join("");
    }

    function addToCart(id) {
      cart[id] = (cart[id] || 0) + 1;
      renderCart();
    }

    function changeQty(id, delta) {
      const next = (cart[id] || 0) + delta;
      if (next <= 0) delete cart[id];
      else cart[id] = next;
      renderCart();
    }

    function renderCart() {
      const itemsEl = document.getElementById("cartItems");
      const countEl = document.getElementById("cartCount");
      const totalEl = document.getElementById("cartTotal");

      const entries = Object.entries(cart);
      let totalCount = 0;
      let totalPrice = 0;

      if (!entries.length) {
        itemsEl.innerHTML = '<p style="color:#a1a1aa;">السلة فارغة حالياً.</p>';
        countEl.textContent = "0";
        totalEl.textContent = "0";
        return;
      }

      itemsEl.innerHTML = entries.map(([id, qty]) => {
        const p = products.find(item => item.id === id);
        if (!p) return "";
        totalCount += qty;
        totalPrice += p.price * qty;
        return `
          <div class="cart-item">
            <div>
              <div style="font-weight:700;">${p.name}</div>
              <div style="color:#a1a1aa; font-size:0.85rem;">${p.price} د.ج</div>
            </div>
            <div class="qty-controls">
              <button onclick="changeQty('${id}', -1)">-</button>
              <span>${qty}</span>
              <button onclick="changeQty('${id}', 1)">+</button>
            </div>
          </div>
        `;
      }).join("");

      countEl.textContent = String(totalCount);
      totalEl.textContent = String(totalPrice);
    }

    document.getElementById("openCartBtn").onclick = () => {
      document.getElementById("cartBackdrop").classList.add("open");
    };
    document.getElementById("closeCartBtn").onclick = () => {
      document.getElementById("cartBackdrop").classList.remove("open");
    };
    document.getElementById("sendOrderBtn").onclick = () => {
      const entries = Object.entries(cart);
      if (!entries.length) return alert("أضف منتجاً واحداً على الأقل.");
      const name = document.getElementById("customerName").value.trim() || "غير محدد";
      const city = document.getElementById("customerCity").value.trim() || "غير محدد";
      let total = 0;
      const lines = entries.map(([id, qty]) => {
        const p = products.find(item => item.id === id);
        total += p.price * qty;
        return `- ${p.name} × ${qty} (${p.price * qty} د.ج)`;
      });
      const msg = `طلب جديد من متجر Twam:\nالاسم: ${name}\nالمدينة: ${city}\n\n${lines.join("\n")}\n\nالمجموع: ${total} د.ج`;
      window.open(`https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(msg)}`, "_blank");
    };

    renderProducts();
    renderCart();
  </script>
</body>
</html>