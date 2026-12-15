<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ClipVault | خزينة الحملات والمهام الرقمية</title>
  <style>
    :root {
      --bg: #0b0f19;
      --card: #131a2a;
      --border: #1f293d;
      --primary: #3b82f6;
      --accent: #10b981;
      --text: #f3f4f6;
      --muted: #9ca3af;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); line-height: 1.6; padding-bottom: 50px; }
    header {
      background: rgba(11, 15, 25, 0.9);
      border-bottom: 1px solid var(--border);
      padding: 16px 20px;
      position: sticky; top: 0; z-index: 100;
      display: flex; justify-content: space-between; align-items: center;
    }
    .logo { font-size: 1.4rem; font-weight: 800; color: #fff; letter-spacing: 0.5px; }
    .logo span { color: var(--primary); }
    .badge {
      background: rgba(16, 185, 129, 0.15);
      color: var(--accent);
      border: 1px solid rgba(16, 185, 129, 0.3);
      padding: 5px 12px; border-radius: 20px; font-size: 0.85rem; font-weight: 600;
    }
    .container { max-width: 900px; margin: 0 auto; padding: 20px; }
    .hero {
      text-align: center; padding: 40px 15px;
      background: linear-gradient(145deg, #131a2a, #0e1422);
      border: 1px solid var(--border); border-radius: 16px; margin-bottom: 30px;
    }
    .hero h1 { font-size: 1.9rem; margin-bottom: 12px; }
    .hero p { color: var(--muted); max-width: 600px; margin: 0 auto 22px; font-size: 1rem; }
    .btn {
      display: inline-block; background: var(--primary); color: #fff;
      padding: 12px 24px; border-radius: 10px; text-decoration: none;
      font-weight: 700; transition: 0.2s; border: none; cursor: pointer;
    }
    .btn:hover { opacity: 0.9; }
    .btn-green { background: var(--accent); color: #052e16; }
    .ad-slot {
      background: #0f1523; border: 1px dashed #2d3a54; border-radius: 10px;
      padding: 18px; text-align: center; color: var(--muted); font-size: 0.85rem;
      margin: 25px 0;
    }
    .section-title { font-size: 1.3rem; margin: 30px 0 15px; display: flex; align-items: center; gap: 8px; }
    .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 16px; }
    .card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 20px; display: flex; flex-direction: column; justify-content: space-between;
    }
    .tag {
      display: inline-block; font-size: 0.75rem; padding: 3px 10px;
      border-radius: 6px; background: rgba(59, 130, 246, 0.15); color: var(--primary);
      margin-bottom: 10px; width: fit-content; font-weight: 600;
    }
    .card h3 { font-size: 1.1rem; margin-bottom: 8px; }
    .card p { color: var(--muted); font-size: 0.9rem; margin-bottom: 16px; }
    .reward { font-weight: 700; color: var(--accent); margin-bottom: 14px; font-size: 0.95rem; }
    .rules {
      background: var(--card); border: 1px solid var(--border);
      border-radius: 14px; padding: 20px; margin-top: 30px;
    }
    .rules ul { padding-right: 20px; color: var(--muted); font-size: 0.92rem; }
    .rules li { margin-bottom: 8px; }
    footer { text-align: center; color: var(--muted); font-size: 0.85rem; margin-top: 40px; }
  </style>
</head>
<body>

  <header>
    <div class="logo">Clip<span>Vault</span></div>
    <div class="badge">المقاعد المتاحة: 985 / 1000</div>
  </header>

  <div class="container">
    <!-- القسم الترحيبي -->
    <section class="hero">
      <h1>خزينة الحملات والمهام الرقمية</h1>
      <p>مجتمع مغلق يضم 1,000 صانع محتوى ومسوق فقط. نوفر لك حملات المونتاج الجاهزة، فرص التسويق بالعمولة، وأسهل طرق الربح لنتقاسم العوائد بشفافية.</p>
      <a href="#tasks" class="btn">استكشف الحملات المتاحة</a>
    </section>

    <!-- مساحة إعلانية 1 (تضع فيها كود AdSense أو Adsterra لاحقاً) -->
    <div class="ad-slot">مساحة إعلانية (Ad Space) — جاهزة لربط شبكة الإعلانات</div>

    <!-- قسم الحملات والمهام -->
    <h2 class="section-title" id="tasks">🔥 الحملات والمهام النشطة</h2>
    <div class="grid">
      <div class="card">
        <div>
          <span class="tag">حملة Whop</span>
          <h3>مونتاج ونشر مقاطع قصيرة</h3>
          <p>حمّل المقاطع الخام، أضف ترجمة ومؤثرات بسيطة، وانشرها على TikTok و Reels.</p>
          <div class="reward">التقاسم: 70% لك / 30% للمنصة</div>
        </div>
        <!-- استبدل علامة # برابط نموذج Google Form أو رابط الحملة -->
        <a href="#" class="btn">ابدأ المهمة وأرسل الرابط</a>
      </div>

      <div class="card">
        <div>
          <span class="tag">مهمة تسويق كتاب</span>
          <h3>الترويج لكتابنا على Amazon</h3>
          <p>انشر الفيديوهات والصور الجاهزة للكتاب واربح عمولتك عن كل مبيعة + مكافآت عند الوصول للهدف.</p>
          <div class="reward">عمولة مباشرة + صندوق مكافآت 5,000 مبيعة</div>
        </div>
        <a href="#" class="btn">احصل على مواد الترويج</a>
      </div>

      <div class="card">
        <div>
          <span class="tag">ربح سريع (CPA)</span>
          <h3>تنفيذ عروض وتحميل تطبيقات</h3>
          <p>مهام يومية بسيطة لا تتطلب خبرة أو متابعين، أرباح تُحتسب فور تأكيد الإكمال.</p>
          <div class="reward">الربح: من 0.50$ إلى 3$ لكل عرض</div>
        </div>
        <a href="#" class="btn btn-green">عرض المهام السريعة</a>
      </div>
    </div>

    <!-- قسم خزينة المواقع الربحية (روابط إحالتك) -->
    <h2 class="section-title">💰 مواقع وأدوات تدفع فوراً (روابط الفريق)</h2>
    <div class="grid">
      <div class="card">
        <div>
          <span class="tag">مهام وألعاب</span>
          <h3>منصة Freecash</h3>
          <p>اربح من تجربة الألعاب والاستبيانات السريعة مع إمكانية السحب من أول 0.50$.</p>
        </div>
        <!-- ضع رابط إحالتك هنا بدل # -->
        <a href="#" class="btn">التسجيل عبر رابط الفريق</a>
      </div>

      <div class="card">
        <div>
          <span class="tag">تسويق بالعمولة</span>
          <h3>برنامج Temu Affiliate</h3>
          <p>اربح عمولة عن كل تحميل جديد للتطبيق ومكافآت يومية لصناع المحتوى القصير.</p>
        </div>
        <a href="#" class="btn">انضم للبرنامج</a>
      </div>
    </div>

    <!-- مساحة إعلانية 2 -->
    <div class="ad-slot">مساحة إعلانية ثانية (Ad Space)</div>

    <!-- قوانين الموقع ونظام الدفع -->
    <section class="rules">
      <h2 class="section-title" style="margin-top:0;">⚖️ قوانين ClipVault ونظام تقاسم الأرباح</h2>
      <ul>
        <li>العضوية محدودة بـ <strong>1,000 عضو نشيط فقط</strong> لضمان جودة المتابعة وتوزيع الحملات.</li>
        <li>يتم احتساب وتوزيع أرباح حملات Whop والمبيعات فور تأكيد الدفع من المنصة المصدرية.</li>
        <li>يُمنع منعاً باتاً استخدام مشاهدات وهمية أو التلاعب بالنقرات، ويؤدي ذلك لإلغاء العضوية فوراً.</li>
        <li>سياسة الخصوصية وشروط الاستخدام: هذا الموقع منصة تعليمية وتنسيقية لتوزيع المهام الرقمية.</li>
      </ul>
    </section>

    <footer>
      © 2026 ClipVault — جميع الحقوق محفوظة | مجتمع الـ 1,000 صانع محتوى
    </footer>
  </div>

</body>
</html>