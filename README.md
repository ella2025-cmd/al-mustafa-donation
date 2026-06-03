# al-mustafa-donation
al-mustafa-donation
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>مؤسسة المصطفى (ص) للطفل اليتيم</title>

<style>
body{
  margin:0;
  font-family: Arial;
  background:#f3f6f9;
  color:#222;
}

/* HEADER */
.header{
  background: linear-gradient(135deg,#0aa6a6,#066b6b);
  color:white;
  padding:40px 20px;
  text-align:center;
}

.header h1{margin:0;font-size:26px}
.header p{margin-top:10px;opacity:0.9}

/* CONTAINER */
.container{
  max-width:1000px;
  margin:auto;
  padding:20px;
}

/* CARD */
.card{
  background:white;
  padding:20px;
  margin:15px 0;
  border-radius:14px;
  box-shadow:0 3px 10px rgba(0,0,0,0.08);
}

/* DONATION BOX */
.donate-box{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:15px;
}

.amount{
  background:#e9f7f7;
  border:2px solid #0aa6a6;
  padding:15px;
  text-align:center;
  border-radius:12px;
  font-weight:bold;
}

.amount:hover{
  background:#0aa6a6;
  color:white;
  cursor:pointer;
}

/* BUTTON */
.btn{
  display:inline-block;
  padding:12px 18px;
  background:#0aa6a6;
  color:white;
  border-radius:8px;
  text-decoration:none;
  margin-top:10px;
}

/* PROGRESS BAR */
.progress{
  background:#ddd;
  border-radius:20px;
  overflow:hidden;
  height:20px;
  margin-top:10px;
}

.progress-bar{
  width:65%;
  height:100%;
  background:#0aa6a6;
  text-align:center;
  color:white;
  font-size:12px;
}

/* QR */
.qr{
  text-align:center;
}

/* FOOTER */
.footer{
  text-align:center;
  padding:20px;
  font-size:13px;
  color:#666;
}

small{color:#777}
</style>
</head>

<body>

<div class="header">
  <h1>مؤسسة المصطفى (ص) للطفل اليتيم</h1>
  <p>تبرعك اليوم يصنع حياة طفل غداً</p>
</div>

<div class="container">

  <!-- ABOUT -->
  <div class="card">
    <h2>💙 من نحن</h2>
    <p>
      مؤسسة خيرية مسجلة تهدف إلى رعاية الأيتام وتوفير الغذاء، التعليم، العلاج، والدعم النفسي والاجتماعي لهم.
    </p>
  </div>

  <!-- PROGRESS -->
  <div class="card">
    <h2>📊 هدف الحملة الشهرية</h2>
    <p>نحتاج إلى دعم مستمر لتغطية احتياجات الأيتام</p>

    <div class="progress">
      <div class="progress-bar">65% تم جمعه</div>
    </div>

    <small>الهدف: دعم 100 يتيم شهرياً</small>
  </div>

  <!-- DONATION LEVELS -->
  <div class="card">
    <h2>💰 اختر مبلغ التبرع</h2>

    <div class="donate-box">
      <div class="amount">5,000 دينار<br><small>وجبة طعام</small></div>
      <div class="amount">10,000 دينار<br><small>كسوة طفل</small></div>
      <div class="amount">25,000 دينار<br><small>دعم تعليمي</small></div>
      <div class="amount">50,000 دينار<br><small>كفالة جزئية</small></div>
    </div>

    <a class="btn" href="#">تبرع الآن</a>
  </div>

  <!-- BANK -->
  <div class="card">
    <h2>🏦 طرق التبرع</h2>
    <p><b>الحساب البنكي:</b> اكتب رقم الحساب هنا</p>
    <p><b>اسم المستفيد:</b> مؤسسة المصطفى (ص) للطفل اليتيم</p>
    <p><b>تحويل مباشر أو إيداع بنكي</b></p>
  </div>

  <!-- QR -->
  <div class="card qr">
    <h2>📱 تبرع سريع</h2>
    <p>امسح الكود للتبرع مباشرة</p>
    <img src="qr-code.png" width="180">
  </div>

  <!-- CONTACT -->
  <div class="card">
    <h2>📞 تواصل معنا</h2>
    <p>📍 النجف - العراق</p>
    <p>📱 رقم الهاتف: 07XXXXXXXXX</p>
    <p>✉️ البريد: example@email.com</p>
  </div>

</div>

<div class="footer">
  © مؤسسة المصطفى (ص) للطفل اليتيم - جميع الحقوق محفوظة
</div>

</body>
</html>
