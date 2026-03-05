<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>نظام تشخيص المحاصيل - Crop Diagnostic System V3.1</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      padding: 0;
      background-color: #f4f4f4;
      color: #333;
      line-height: 1.6;
    }
    header {
      background: linear-gradient(135deg, #4CAF50, #2196F3);
      color: white;
      padding: 20px;
      text-align: center;
    }
    header h1 {
      margin: 0;
      font-size: 2.5rem;
    }
    nav {
      background: #333;
      color: white;
      padding: 10px;
    }
    nav ul {
      list-style: none;
      padding: 0;
      display: flex;
      justify-content: center;
      margin: 0;
    }
    nav ul li {
      margin: 0 15px;
    }
    nav ul li a {
      color: white;
      text-decoration: none;
      font-weight: bold;
    }
    nav ul li a:hover {
      text-decoration: underline;
    }
    section {
      padding: 40px 20px;
      max-width: 1200px;
      margin: 0 auto;
    }
    .hero {
      background: url('hero-bg.jpg') center/cover no-repeat;
      color: white;
      text-align: center;
      padding: 100px 20px;
    }
    .hero h2 {
      font-size: 3rem;
      margin-bottom: 20px;
    }
    .features-grid, .crops-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 20px;
    }
    .card {
      background: white;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 8px rgba(0,0,0,0.1);
      text-align: center;
    }
    .card img {
      max-width: 100%;
      border-radius: 10px;
      margin-bottom: 15px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 20px 0;
    }
    table th, table td {
      border: 1px solid #ddd;
      padding: 10px;
      text-align: center;
    }
    table th {
      background: #4CAF50;
      color: white;
    }
    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 20px;
    }
    @media (max-width: 768px) {
      .hero h2 {
        font-size: 2rem;
      }
      header h1 {
        font-size: 2rem;
      }
    }
  </style>
</head>
<body>

  <header>
    <h1>نظام تشخيص المحاصيل - Crop Diagnostic System V3.1</h1>
    <p>حل تقني متكامل لدعم الشركات الزراعية باستخدام الذكاء الاصطناعي وإنترنت الأشياء</p>
  </header>

  <nav>
    <ul>
      <li><a href="#home">الرئيسية</a></li>
      <li><a href="#features">الميزات</a></li>
      <li><a href="#crops">المحاصيل المدعومة</a></li>
      <li><a href="#livestock">الإنتاج الحيواني</a></li>
      <li><a href="#accuracy">الدقة</a></li>
      <li><a href="#contact">التواصل</a></li>
    </ul>
  </nav>

  <section id="home" class="hero">
    <h2>مرحباً بكم في نظام التشخيص الزراعي المتقدم</h2>
    <p>يسرنا تقديم نظام يساعد في تحسين جودة المحاصيل وزيادة الإنتاجية من خلال التشخيص الدقيق والفوري.</p>
    <img src="device-fruits.jpg" alt="جهاز النظام مع تحليل الفراولة والعنب والبرتقال">
  </section>

  <section id="features">
    <h2>ما الذي يقدمه النظام؟</h2>
    <div class="features-grid">
      <div class="card">
        <h3>تشخيص بصري متقدم</h3>
        <p>كاميرات عالية الدقة ونماذج AI لتحديد الأمراض والآفات بدقة 96%، مع تحديد مرحلة النضج وحجم الثمرة.</p>
      </div>
      <div class="card">
        <h3>تحليل العناصر الغذائية (NPK)</h3>
        <p>مجسات لاسلكية لتحليل النيتروجين، الفوسفور، البوتاسيوم مع خوارزمية ذكية.</p>
        <img src="npk-sensor.jpg" alt="مجس NPK مع الوصف">
      </div>
      <div class="card">
        <h3>تقييم جودة التصدير</h3>
        <p>تقييم وفق GLOBALG.A.P لأسواق الاتحاد الأوروبي والولايات المتحدة.</p>
      </div>
      <div class="card">
        <h3>واجهة تفاعلية</h3>
        <p>عرض نتائج AR على الفيديو المباشر مع شريط جانبي للعناصر الغذائية وحالة البطارية.</p>
      </div>
      <div class="card">
        <h3>توثيق وتقارير</h3>
        <p>حفظ في قاعدة بيانات SQLite لتتبع الأداء وتحليل الاتجاهات.</p>
      </div>
    </div>
    <h3>فوائد النظام</h3>
    <ul>
      <li>تقليل الخسائر من الأمراض بالكشف المبكر.</li>
      <li>تحسين جودة المحاصيل للأسواق العالمية.</li>
      <li>ترشيد استخدام الأسمدة.</li>
      <li>توفير وقت الفرق الميدانية.</li>
      <li>دعم اتخاذ القرار ببيانات موثوقة.</li>
    </ul>
  </section>

  <section id="crops">
    <h2>المحاصيل المهمة في سوق التصدير المصري</h2>
    <div class="crops-grid">
      <div class="card">
        <h3>الفراولة (Strawberry)</h3>
        <p>أصناف مدعومة: جميع المحلية، الطازجة، البيوت المحمية.</p>
        <p>أمراض: العفن الرمادي، البياض الدقيقي، ذبول الفيوزاريوم، تبقع الأوراق، تعفن الجذور.</p>
        <p>تحاليل: درجة النضج، حجم، لون، صلابة، عيوب شكلية.</p>
      </div>
      <div class="card">
        <h3>خس آيسبيرج (Iceberg Lettuce)</h3>
        <p>أصناف: آيسبيرج، رومين، باتافيا.</p>
        <p>أمراض: العفن الأبيض، البياض الزغبي، خرق الأطراف، تبقع بكتيري، ذبول فيوزاريوم.</p>
        <p>تحاليل: قطر الرأس، كثافة الأوراق، لون، سمك، حروق أو اصفرار.</p>
      </div>
      <div class="card">
        <h3>العنب (Grapes)</h3>
        <p>أصناف: أخضر، أحمر، أسود.</p>
        <p>أمراض: البياض الدقيقي، الزغبي، أنثراكنوز، عفن رمادي، لفحة أوراق، فيروس تجعد.</p>
        <p>تحاليل: حجم الحبة، لون، سكر، صلابة، بذور، شكل العنقود.</p>
      </div>
      <div class="card">
        <h3>الموالح (Citrus)</h3>
        <p>أصناف: برتقال، يوسفي، ليمون.</p>
        <p>أمراض: اصفرار، تقرح، عفن أسود، عفن جذور، نقص عناصر، صانعات أنفاق.</p>
        <p>تحاليل: قطر، لون، سمك قشرة، سهولة تقشير، نسبة عصير.</p>
      </div>
    </div>
    <h3>معايير الجودة المدعومة</h3>
    <table>
      <thead>
        <tr>
          <th>المحصول</th>
          <th>الحجم</th>
          <th>اللون</th>
          <th>الصلابة</th>
          <th>الحلاوة</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>الفراولة</td>
          <td>20-40 مم</td>
          <td>أحمر موحد</td>
          <td>1.5-2.5 كجم/سم²</td>
          <td>>7° Brix</td>
        </tr>
        <tr>
          <td>العنب</td>
          <td>16-25 مم</td>
          <td>موحد حسب الصنف</td>
          <td>1.8-2.5 كجم/سم²</td>
          <td>>16° Brix</td>
        </tr>
        <tr>
          <td>البرتقال</td>
          <td>65-85 مم</td>
          <td>برتقالي كامل</td>
          <td>سمك القشرة 4-6 مم</td>
          <td>>10° Brix</td>
        </tr>
        <tr>
          <td>الخس</td>
          <td>قطر 15-25 سم</td>
          <td>أخضر فاتح</td>
          <td>وزن 500-1000 جم</td>
          <td>خالي من الحروق</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section id="accuracy">
    <h2>دقة النظام لكل نوع</h2>
    <table>
      <thead>
        <tr>
          <th>المحصول</th>
          <th>دقة التعرف</th>
          <th>دقة كشف الأمراض</th>
          <th>سرعة المعالجة</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>الفراولة</td>
          <td>98%</td>
          <td>96%</td>
          <td>0.3 ثانية</td>
        </tr>
        <tr>
          <td>خس آيسبيرج</td>
          <td>97%</td>
          <td>95%</td>
          <td>0.3 ثانية</td>
        </tr>
        <tr>
          <td>العنب الأخضر</td>
          <td>96%</td>
          <td>94%</td>
          <td>0.4 ثانية</td>
        </tr>
        <tr>
          <td>العنب الأحمر</td>
          <td>95%</td>
          <td>93%</td>
          <td>0.4 ثانية</td>
        </tr>
        <tr>
          <td>العنب الأسود</td>
          <td>96%</td>
          <td>94%</td>
          <td>0.4 ثانية</td>
        </tr>
        <tr>
          <td>البرتقال</td>
          <td>97%</td>
          <td>95%</td>
          <td>0.3 ثانية</td>
        </tr>
        <tr>
          <td>اليوسفي</td>
          <td>96%</td>
          <td>94%</td>
          <td>0.3 ثانية</td>
        </tr>
        <tr>
          <td>الليمون</td>
          <td>97%</td>
          <td>96%</td>
          <td>0.3 ثانية</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section id="livestock">
    <h2>تحويل النظام للإنتاج الحيواني</h2>
    <p>دليل تشغيل في العلف والحظيرة، فحص العلف، مراقبة الحظيرة، فحص الأسنان للأبقار، مزارع الدواجن والأسماك.</p>
    <img src="livestock-summary.jpg" alt="ملخص أمراض الإنتاج الحيواني والزراعي مع الرسوم البيانية">
    <div class="features-grid">
      <div class="card">
        <h3>فحص العلف</h3>
        <p>كشف العفن، تحليل القيمة الغذائية بـ NIR.</p>
      </div>
      <div class="card">
        <h3>مراقبة الحظيرة</h3>
        <p>قياس درجة الحرارة، الرطوبة، الأمونيا، كشف الإجهاد الحراري.</p>
      </div>
      <div class="card">
        <h3>فحص الأسنان للأبقار</h3>
        <p>كشف التهابات، تآكل، كسور، مع توصيات.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2>للتواصل</h2>
    <p>محمد يونس: 01283519714</p>
    <p>الموقع: <a href="https://megwari.my.canva.site">megwari.my.canva.site</a></p>
    <form>
      <input type="text" placeholder="اسمك" required>
      <input type="email" placeholder="بريدك الإلكتروني" required>
      <textarea placeholder="رسالتك" required></textarea>
      <button type="submit">إرسال</button>
    </form>
  </section>

  <footer>
    <p>&copy; 2026 محمد يونس - مطور أنظمة التشخيص الزراعي</p>
  </footer>

</body>
</html>
