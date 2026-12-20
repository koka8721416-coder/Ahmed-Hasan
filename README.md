<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Gio Ahmed Hasan</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#020617;
overflow-x:hidden;
color:white;
}

/* ================= CANVAS BACKGROUND ================= */
canvas{
position:fixed;
top:0;
left:0;
z-index:0;
}

/* ================= APP ================= */
.app{
position:relative;
z-index:2;
min-height:100vh;
display:flex;
flex-direction:column;
align-items:center;
padding:20px;
}

/* PROFILE */
.profile{
width:90px;
height:90px;
border-radius:50%;
margin-top:10px;
border:2px solid #38bdf8;
box-shadow:0 0 20px rgba(56,189,248,.4);
}

/* 🔥 FIRE NAME */
.title{
font-size:24px;
font-weight:bold;
margin-top:10px;
min-height:35px;
background:linear-gradient(90deg,#ff4500,#ffae00,#ff0000,#38bdf8);
background-size:300% 300%;
-webkit-background-clip:text;
-webkit-text-fill-color:transparent;
animation:fireGlow 1.5s infinite alternate;
text-shadow:0 0 20px rgba(255,100,0,.5);
}

@keyframes fireGlow{
0%{
transform:scale(1);
text-shadow:0 0 5px #38bdf8;
}

50%{
transform:scale(1.08);
text-shadow:0 0 20px #ff4500, 0 0 30px #ff0000;
}

100%{
transform:scale(1.1);
text-shadow:0 0 10px #ff6a00, 0 0 25px #ff0000;
}
}

/* GRID */
.grid{
display:grid;
grid-template-columns:repeat(2,1fr);
gap:12px;
width:100%;
max-width:520px;
margin-top:20px;
}

@media(max-width:520px){
.grid{grid-template-columns:1fr;}
}

/* CARD */
.card{
background:rgba(255,255,255,.06);
backdrop-filter:blur(15px);
border:1px solid rgba(255,255,255,.1);
border-radius:15px;
padding:12px;
cursor:pointer;
transition:.3s;
position:relative;
}

.card:hover{
transform:translateY(-5px);
border-color:#38bdf8;
box-shadow:0 0 20px rgba(56,189,248,.25);
}

.icon{
font-size:20px;
}

.card-title{
font-size:14px;
margin-top:5px;
}

/* SUBMENU */
.submenu{
max-height:0;
overflow:hidden;
transition:.4s ease;
margin-top:8px;
opacity:0;
}

.card.active .submenu{
opacity:1;
}

.submenu a{
display:block;
padding:7px;
margin:5px 0;
border-radius:10px;
background:rgba(255,255,255,.08);
text-decoration:none;
color:white;
font-size:12px;
}

.submenu a:hover{
background:#38bdf8;
color:black;
}

/* ================= BANK OVERLAY ================= */
.bank-overlay{
position:fixed;
top:0;
left:0;
width:100%;
height:100%;
background:#eef5f0;
z-index:9999;
overflow-y:auto;
display:none;
padding:20px 10px;
direction:rtl;
}

.bank-overlay.active{
display:block;
}

/* BANK CONTAINER */
.bank-container{
max-width:900px;
width:100%;
background:#ffffff;
border-radius:24px;
box-shadow:0 10px 30px rgba(0,30,20,0.15);
padding:30px 25px;
margin:0 auto;
color:#0a2e2a;
}

.bank-container h1{
text-align:center;
color:#1e4a4a;
font-weight:700;
font-size:2rem;
margin-top:0;
border-bottom:3px solid #2e8b7a;
padding-bottom:10px;
}

.bank-container h2{
color:#1e4a4a;
margin-top:35px;
border-right:6px solid #2e8b7a;
padding-right:15px;
font-size:1.5rem;
}

.question-box{
background:#f9fdfb;
border:1px solid #cde8e0;
border-radius:16px;
padding:18px 20px;
margin-bottom:18px;
transition:0.2s;
box-shadow:0 2px 6px rgba(0,60,40,0.03);
}

.question-box:hover{
border-color:#2e8b7a;
background:#f6fcf9;
}

.question-text{
font-weight:600;
color:#0a2e2a;
margin-bottom:12px;
font-size:1.1rem;
}

.options{
display:flex;
flex-wrap:wrap;
gap:10px 15px;
margin-bottom:12px;
}

.option-btn{
background:#ffffff;
border:2px solid #b8d9d0;
border-radius:40px;
padding:8px 18px;
font-size:0.95rem;
color:#1a3b35;
cursor:pointer;
transition:0.15s;
font-weight:500;
flex:0 1 auto;
}

.option-btn:hover{
background:#d7f0e9;
border-color:#2e8b7a;
}

.option-btn.selected{
background:#2e8b7a;
border-color:#2e8b7a;
color:white;
}

.feedback{
margin-top:10px;
font-weight:600;
padding:8px 12px;
border-radius:12px;
font-size:0.95rem;
display:none;
}

.feedback.correct{
display:block;
background:#d4edda;
color:#0b5e2e;
border-right:6px solid #1e8b4c;
}

.feedback.wrong{
display:block;
background:#f8d7da;
color:#9b1c2c;
border-right:6px solid #c0392b;
}

.tf-buttons{
display:flex;
gap:20px;
margin:12px 0 8px;
}

.tf-btn{
background:white;
border:2px solid #b8d9d0;
border-radius:40px;
padding:10px 30px;
font-size:1.1rem;
font-weight:700;
cursor:pointer;
transition:0.15s;
flex:0 0 auto;
color:#1a3b35;
}

.tf-btn:hover{
background:#d7f0e9;
}

.term-input-area{
display:flex;
flex-wrap:wrap;
align-items:center;
gap:15px;
margin:10px 0;
}

.term-input{
flex:1 1 250px;
padding:12px 18px;
border:2px solid #b8d9d0;
border-radius:40px;
font-size:1rem;
outline:none;
transition:0.15s;
}

.term-input:focus{
border-color:#2e8b7a;
box-shadow:0 0 0 3px rgba(46,139,122,0.2);
}

.check-btn{
background:#2e8b7a;
color:white;
border:none;
border-radius:40px;
padding:12px 28px;
font-size:1rem;
font-weight:600;
cursor:pointer;
transition:0.15s;
white-space:nowrap;
}

.check-btn:hover{
background:#1e6b5e;
}

.back-btn{
background:#1e4a4a;
color:white;
border:none;
border-radius:40px;
padding:12px 28px;
font-size:1rem;
font-weight:600;
cursor:pointer;
transition:0.15s;
margin-bottom:15px;
display:inline-block;
}

.back-btn:hover{
background:#0b2e2a;
}

.footer-note{
text-align:center;
margin-top:30px;
color:#5a7a72;
font-size:0.9rem;
border-top:1px dashed #b8d9d0;
padding-top:18px;
}

@media (max-width:600px){
.bank-container{padding:18px 12px;}
.bank-container h1{font-size:1.5rem;}
.option-btn{font-size:0.85rem;padding:6px 14px;}
.tf-btn{padding:8px 18px;font-size:1rem;}
}
</style>
</head>

<body>

<!-- PARTICLES -->
<canvas id="canvas"></canvas>

<div class="app">

<img class="profile" src="https://i.postimg.cc/R0ch4s5D/Snapchat-1619378186.jpg">

<div class="title">
<span id="typing"></span>
</div>

<div class="grid">

<div class="card" onclick="toggle(this)">
<div class="icon">🪨</div>
<div class="card-title">حفريات</div>
<div class="submenu">
<a href="https://koka8721416-coder.github.io/Exam/">اختياري + صح وغلط</a>
<a href="https://koka8721416-coder.github.io/gh/">الشيت والتكليف</a>
<a href="https://koka8721416-coder.github.io/cr7/">استراكودا</a>
</div>
</div>

<div class="card" onclick="toggle(this)">
<div class="icon">🐛</div>
<div class="card-title">حشرات</div>
<div class="submenu">
<a href="https://koka8721416-coder.github.io/Ahmed-Hasan/">بنك الحشرات</a>
<a href="#">امتحانات</a>
<a href="#">الشيتات</a>
</div>
</div>

<div class="card" onclick="toggle(this)">
<div class="icon">🌿</div>
<div class="card-title">بيئة نباتية</div>
<div class="submenu">
<a href="https://koka8721416-coder.github.io/Gioo-koka5/">امتحان سابق</a>
<a href="https://koka8721416-coder.github.io/Gio-koka/">بنك الأسئلة</a>
<a href="https://koka8721416-coder.github.io/Gioo-Koka2/">امتحانات شاملة</a>
</div>
</div>

<div class="card" onclick="toggle(this)">
<div class="icon">🌱</div>
<div class="card-title">فسيولوجي نبات</div>
<div class="submenu">
<a href="https://koka8721416-coder.github.io/physiology-/">بنك الأسئلة</a>
<a href="https://koka8721416-coder.github.io/Exam-physiology-/">امتحان سابق</a>
</div>
</div>

<!-- ✅ كارد أحياء مائية مع رابط سابق أحياء مائية -->
<div class="card" onclick="toggle(this)">
<div class="icon">🐟</div>
<div class="card-title">أحياء مائية</div>
<div class="submenu">
<a href="javascript:void(0)" onclick="openBank();event.stopPropagation();">📗 بنك أسئلة الأحياء المائية</a>
<a href="javascript:void(0)" onclick="openPrevExam();event.stopPropagation();">📘 سابق أحياء مائية</a>
</div>
</div>

</div>
</div>

<!-- ================= BANK OVERLAY ================= -->
<div class="bank-overlay" id="bankOverlay">
<div class="bank-container">
<button class="back-btn" onclick="closeBank()">⬅ رجوع</button>
<h1>📘 بنك أسئلة الأحياء المائية</h1>

<h2>أولاً: أسئلة الاختيار من متعدد</h2>
<div id="mcq-container"></div>

<h2>ثانيًا: أسئلة الصواب والخطأ</h2>
<div id="tf-container"></div>

<h2>ثالثًا: أسئلة المصطلح العلمي</h2>
<div id="term-container"></div>

<div class="footer-note">✅ اختر الإجابة الصحيحة أو اكتب المصطلح ثم اضغط "تحقق"</div>
</div>
</div>

<script>

/* TOGGLE */
function toggle(card){
document.querySelectorAll(".card").forEach(c=>{
if(c!==card){
c.classList.remove("active");
c.querySelector(".submenu").style.maxHeight=null;
}
});

let menu=card.querySelector(".submenu");
let open=card.classList.contains("active");

if(open){
card.classList.remove("active");
menu.style.maxHeight=null;
}else{
card.classList.add("active");
menu.style.maxHeight=menu.scrollHeight+"px";
}
}

/* فتح بنك الأسئلة */
function openBank(){
document.getElementById("bankOverlay").classList.add("active");
document.body.style.overflow="hidden";
}

/* قفل بنك الأسئلة */
function closeBank(){
document.getElementById("bankOverlay").classList.remove("active");
document.body.style.overflow="auto";
}

/* ================= فتح الامتحان السابق (أحياء بيئية وبيئة) في نافذة جديدة ================= */
function openPrevExam(){
const newWindow = window.open('', '_blank');
newWindow.document.open();
newWindow.document.write(`<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>امتحان أحياء بيئية وبيئة - جامعة سوهاج</title>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f4f7f6; color: #333; line-height: 1.6; margin: 0; padding: 20px; }
        .container { max-width: 900px; margin: auto; background: #fff; padding: 30px; border-radius: 10px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); }
        h1, h2 { text-align: center; color: #2c3e50; }
        .header-info { text-align: center; background: #e8f4f8; padding: 10px; border-radius: 5px; margin-bottom: 20px; font-weight: bold; }
        .section-title { background-color: #34495e; color: white; padding: 10px; border-radius: 5px; margin-top: 30px; margin-bottom: 15px; }
        .question { margin-bottom: 20px; padding: 15px; border-bottom: 1px solid #eee; }
        .question-text { font-weight: bold; margin-bottom: 10px; font-size: 1.1em; }
        .options label { display: block; margin-bottom: 8px; cursor: pointer; padding: 5px; border-radius: 4px; transition: background 0.2s; }
        .options label:hover { background-color: #f0f0f0; }
        input[type="radio"] { margin-left: 10px; }
        .true-false-options { display: flex; gap: 20px; }
        .essay-answer { width: 100%; padding: 10px; border: 1px solid #ccc; border-radius: 5px; font-family: inherit; resize: vertical; min-height: 60px; margin-top: 10px; display: none; }
        .model-answer { display: none; background-color: #e8f8f5; border-right: 5px solid #1abc9c; padding: 10px; margin-top: 10px; border-radius: 4px; font-size: 0.95em; }
        .feedback { margin-top: 10px; font-weight: bold; display: none; }
        .correct { color: #27ae60; }
        .incorrect { color: #c0392b; }
        .btn-submit { display: block; width: 100%; padding: 15px; background-color: #2980b9; color: white; border: none; border-radius: 8px; font-size: 1.2em; cursor: pointer; margin-top: 30px; transition: background 0.3s; }
        .btn-submit:hover { background-color: #1c5980; }
        .result-box { display: none; text-align: center; font-size: 1.5em; font-weight: bold; margin-top: 20px; padding: 20px; border-radius: 8px; background-color: #fcf3cf; border: 2px solid #f1c40f; }
        .correct-answer { background-color: #d4edda !important; border: 1px solid #c3e6cb; }
        .wrong-answer { background-color: #f8d7da !important; border: 1px solid #f5c6cb; }
    </style>
</head>
<body>
<div class="container">
    <h1>امتحان مادة أحياء بيئية وبيئة</h1>
    <div class="header-info">جامعة سوهاج - كلية العلوم<br>الفصل الدراسي الأول 2024-2025 | الزمن: 2 ساعات | الدرجة: 70</div>
    <form id="examForm">
        <div class="section-title">السؤال الأول: اختر الإجابة الصحيحة (30 درجة)</div>
        <div id="mcq-section"></div>
        <div class="section-title">السؤال الثاني: ضع علامة (✓) أمام العبارة الصحيحة أو (✗) أمام الخاطئة (20 درجة)</div>
        <div id="tf-section"></div>
        <div class="section-title">السؤال الثالث: أجب عن الأسئلة الآتية (20 درجة)</div>
        <div id="essay-section"></div>
        <button type="button" class="btn-submit" onclick="checkExam()">تصحيح الامتحان وعرض النتيجة</button>
        <div id="resultBox" class="result-box"></div>
    </form>
</div>
<script>
    const mcqs = [
        { q: "1) التكيف الرئيسي للنباتات الصحراوية هو:", options: ["أ) زيادة عدد الأوراق", "ب) امتلاك جذور سطحية", "ج) تقليل النتح عبر تحويل الأوراق إلى أشواك", "د) تخزين الأملاح"], answer: 2 },
        { q: "2) الأنواع التي تعيش لفترات قصيرة في التربة تسمى:", options: ["أ) المفترسة", "ب) الاستوائية", "ج) الاستيطانية", "د) المؤشرة"], answer: 2 },
        { q: "3) أعلى مستويات التنوع الحيوي توجد في:", options: ["أ) الغابات الاستوائية", "ب) الشعاب المرجانية", "ج) البحيرات", "د) القطب الجنوبي"], answer: 0 },
        { q: "4) أي مما يلي يعد مثالاً على نظام بيئي بسيط؟", options: ["أ) الغابة الاستوائية", "ب) الشعاب المرجانية", "ج) حوض السمك المنزلي", "د) البحيرات المالحة"], answer: 2 },
        { q: "5) تسمى الكائنات التي تقوم بإعادة تدوير المواد في البيئة بـ:", options: ["أ) المحللات", "ب) المستهلكات", "ج) المحللات (أو المفترسات حسب صياغة الامتحان)", "د) المفترسات"], answer: 0 },
        { q: "6) تعتمد الأنواع المتخصصة على:", options: ["أ) غذاء واحد أو بيئة واحدة", "ب) غذاء متنوع", "ج) هجرة موسمية", "د) مفترسات قوية"], answer: 0 },
        { q: "7) الأنواع التي تنتشر بسرعة وتزداد أعدادها محلياً:", options: ["أ) مفتاحية", "ب) غازية", "ج) مستوطنة", "د) متخصصة"], answer: 1 },
        { q: "8) أي الأنواع التالية يعد نوعاً مفتاحياً؟", options: ["أ) الجراد", "ب) الفطر", "ج) النحل", "د) البهام"], answer: 2 },
        { q: "9) وجود سمك التاوروت في الأنهار يعد دليلاً على:", options: ["أ) تلوث شديد", "ب) قلة الأكسجين", "ج) ماء بارد ونظيف", "د) ملوحة مرتفعة"], answer: 2 },
        { q: "10) من أمثلة الأنواع الغازية في المياه العذبة:", options: ["أ) الشعاب المرجانية", "ب) ورد النيل", "ج) التوتية", "د) الأخطبوط"], answer: 1 },
        { q: "11) أي من التالي يسبب 'انفجاراً في أعداد نوع معين'؟", options: ["أ) زيادة الافتراس", "ب) إزالة النوع المفتاحي", "ج) ثبات المناخ", "د) زيادة التنوع"], answer: 1 },
        { q: "12) السلاحف الذي يتكاثر فقط في البرك الخالية من الأسماك هو مثال على:", options: ["أ) النوع المفتاحي", "ب) تعايش", "ج) استيطان", "د) افتراس"], answer: 0 },
        { q: "13) تعد درجة حرارة 113°C و pH 2 مثالاً على:", options: ["أ) بيئة معتدلة", "ب) بيئة قارية", "ج) بيئة متطرفة", "د) بيئة مائية"], answer: 2 },
        { q: "14) تتميز الغابات الاستوائية بارتفاع التنوع الحيوي بسبب:", options: ["أ) قلة الأمطار", "ب) البرودة الشديدة", "ج) ثبات الظروف المناخية", "د) انخفاض الإنتاجية الأولية"], answer: 2 },
        { q: "15) ما المقصود بالمستوى الغذائي (Trophic Level)؟", options: ["أ) نوع من العلاقات التكافلية", "ب) مرحلة انتقال الطاقة في السلسلة الغذائية", "ج) وحدة القياس البيئية", "د) نوع من التنوع الحيوي"], answer: 1 }
    ];
    const tfs = [
        { q: "1) المتخصصون أكثر قابلية للانقراض من الأنواع العامة.", answer: true },
        { q: "2) الطيور من أوضح الأنواع الدالة على التلوث.", answer: true },
        { q: "3) الأنواع المفتاحية يمكن الاستغناء عنها دون تأثير كبير.", answer: false },
        { q: "4) الأنواع الأساسية تغيّر شكل المجتمع البيئي.", answer: true },
        { q: "5) البرك التي تحتوي على الأسماك مناسبة لتكاثر السلمندر.", answer: false },
        { q: "6) الكائنات المتطرفة قليلة جداً في التنوع.", answer: true },
        { q: "7) إزالة أحد المفترسات لا يؤثر على النظام البيئي.", answer: false },
        { q: "8) التنوع الحيوي في القطبين أعلى منه في المناطق الاستوائية.", answer: false },
        { q: "9) الصحاري تتميز بانعدام النشاط التحللي تقريباً.", answer: true },
        { q: "10) الشعاب المرجانية تعتمد على طحالب تكافلية للتمثيل الضوئي.", answer: true }
    ];
    const essays = [
        { q: "1) حلل كيف يؤدي غياب المفترسات العلية إلى خلل في السلسلة الغذائية.", model: "يؤدي غيابها إلى زيادة أعداد الكائنات التي تتغذى عليها (الفرائس) بشكل غير طبيعي، مما يسبب استنزاف الموارد الغذائية (النباتات أو المستهلكات الأولى) وخلل في توازن النظام البيئي بأكمله." },
        { q: "2) فسّر لماذا تسبب الأنواع الغازية تدهوراً كبيراً في الأنواع المحلية.", model: "لأنها تنافس الأنواع المحلية على الغذاء والمكان، وقد تفترسها، وتتكاثر بسرعة لعدم وجود أعداء طبيعيين لها في البيئة الجديدة، مما يؤدي إلى انقراض الأنواع المحلية." },
        { q: "3) وضّح دور الأنواع الدالة في مراقبة صحة النظم البيئية.", model: "الأنواع الدالة هي كائنات حساسة للتغيرات البيئية (مثل التلوث)، فظهورها أو اختفاؤها أو تغير أعدادها يعطي مؤشراً مبكراً على تدهور أو تحسن صحة النظام البيئي." },
        { q: "4) فسّر كيف يساهم اختلاف النيتش البيئي في تقليل التنافس بين الأنواع داخل النظام البيئي.", model: "اختلاف النيتش (الإطار البيئي) يعني أن كل نوع يستخدم مصادر مختلفة (غذاء مختلف، مكان مختلف، وقت نشاط مختلف)، مما يقلل من التنافس المباشر على نفس الموارد ويسمح بالتعايش." },
        { q: "5) قارن بين دور الكائنات المحللة ودور الكائنات المنتجة داخل السلسلة الغذائية.", model: "الكائنات المنتجة (مثل النباتات) تصنع غذاءها بنفسها من مواد غير عضوية (التمثيل الضوئي) وتكون أساس السلسلة الغذائية. الكائنات المحللة (مثل البكتيريا والفطريات) تقوم بتحليل المواد العضوية الميتة وإعادة تدوير العناصر الغذائية إلى البيئة لتعود للاستخدام مرة أخرى." }
    ];
    function renderExam() {
        const mcqContainer = document.getElementById('mcq-section');
        mcqs.forEach((item, index) => {
            let optionsHtml = '';
            item.options.forEach((opt, i) => {
                optionsHtml += '<label id="mcq-label-' + index + '-' + i + '"><input type="radio" name="mcq_' + index + '" value="' + i + '">' + opt + '</label>';
            });
            mcqContainer.innerHTML += '<div class="question" id="mcq-q-' + index + '"><div class="question-text">' + item.q + '</div><div class="options">' + optionsHtml + '</div><div class="feedback" id="mcq-feedback-' + index + '"></div></div>';
        });
        const tfContainer = document.getElementById('tf-section');
        tfs.forEach((item, index) => {
            tfContainer.innerHTML += '<div class="question" id="tf-q-' + index + '"><div class="question-text">' + item.q + '</div><div class="options true-false-options"><label id="tf-label-' + index + '-true"><input type="radio" name="tf_' + index + '" value="true"> صح (✓)</label><label id="tf-label-' + index + '-false"><input type="radio" name="tf_' + index + '" value="false"> خطأ (✗)</label></div><div class="feedback" id="tf-feedback-' + index + '"></div></div>';
        });
        const essayContainer = document.getElementById('essay-section');
        essays.forEach((item, index) => {
            essayContainer.innerHTML += '<div class="question" id="essay-q-' + index + '"><div class="question-text">' + item.q + '</div><textarea class="essay-answer" id="essay-input-' + index + '" placeholder="اكتب إجابتك هنا (اختياري)..."></textarea><div class="model-answer" id="essay-model-' + index + '"><strong>الإجابة النموذجية:</strong><br>' + item.model + '</div></div>';
        });
    }
    function checkExam() {
        let mcqPoints = 0; let tfPoints = 0;
        mcqs.forEach((item, index) => {
            const selected = document.querySelector('input[name="mcq_' + index + '"]:checked');
            const feedback = document.getElementById('mcq-feedback-' + index);
            feedback.style.display = 'block';
            item.options.forEach((_, i) => { document.getElementById('mcq-label-' + index + '-' + i).classList.remove('correct-answer', 'wrong-answer'); });
            document.getElementById('mcq-label-' + index + '-' + item.answer).classList.add('correct-answer');
            if (selected) {
                if (parseInt(selected.value) === item.answer) { mcqPoints += 2; feedback.innerHTML = "✅ إجابة صحيحة"; feedback.className = "feedback correct"; }
                else { feedback.innerHTML = "❌ إجابة خاطئة. الإجابة الصحيحة هي: " + item.options[item.answer]; feedback.className = "feedback incorrect"; document.getElementById('mcq-label-' + index + '-' + selected.value).classList.add('wrong-answer'); }
            } else { feedback.innerHTML = "⚠️ لم تقم بالإجابة. الإجابة الصحيحة هي: " + item.options[item.answer]; feedback.className = "feedback incorrect"; }
        });
        tfs.forEach((item, index) => {
            const selected = document.querySelector('input[name="tf_' + index + '"]:checked');
            const feedback = document.getElementById('tf-feedback-' + index);
            feedback.style.display = 'block';
            document.getElementById('tf-label-' + index + '-true').classList.remove('correct-answer', 'wrong-answer');
            document.getElementById('tf-label-' + index + '-false').classList.remove('correct-answer', 'wrong-answer');
            const correctLabel = item.answer ? 'tf-label-' + index + '-true' : 'tf-label-' + index + '-false';
            document.getElementById(correctLabel).classList.add('correct-answer');
            if (selected) {
                const isCorrect = (selected.value === "true" && item.answer === true) || (selected.value === "false" && item.answer === false);
                if (isCorrect) { tfPoints += 2; feedback.innerHTML = "✅ إجابة صحيحة"; feedback.className = "feedback correct"; }
                else { feedback.innerHTML = "❌ إجابة خاطئة. الإجابة الصحيحة هي: " + (item.answer ? 'صح (✓)' : 'خطأ (✗)'); feedback.className = "feedback incorrect"; const wrongLabel = selected.value === "true" ? 'tf-label-' + index + '-true' : 'tf-label-' + index + '-false'; document.getElementById(wrongLabel).classList.add('wrong-answer'); }
            } else { feedback.innerHTML = "⚠️ لم تقم بالإجابة. الإجابة الصحيحة هي: " + (item.answer ? 'صح (✓)' : 'خطأ (✗)'); feedback.className = "feedback incorrect"; }
        });
        essays.forEach((item, index) => {
            document.getElementById('essay-input-' + index).style.display = 'block';
            document.getElementById('essay-model-' + index).style.display = 'block';
        });
        const totalScore = mcqPoints + tfPoints;
        const resultBox = document.getElementById('resultBox');
        resultBox.style.display = 'block';
        resultBox.innerHTML = 'درجتك في الأسئلة الموضوعية (MCQ + صح/خطأ): ' + totalScore + ' من 50<br><span style="font-size:0.7em; font-weight:normal;">(يُرجى مراجعة إجاباتك المقالية يدوياً بالأسفل، حيث تم تخصيص 20 درجة لها)</span>';
        window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    window.onload = renderExam;
<\/script>
</body>
</html>`);
newWindow.document.close();
}

/* TYPING */
let text="Gio Ahmed Hasan";
let i=0;

function typing(){
if(i<text.length){
document.getElementById("typing").innerHTML+=text.charAt(i);
i++;
setTimeout(typing,120);
}
}
typing();

/* PARTICLES */
const canvas=document.getElementById("canvas");
const ctx=canvas.getContext("2d");

canvas.width=window.innerWidth;
canvas.height=window.innerHeight;

let particles=[];

for(let i=0;i<80;i++){
particles.push({
x:Math.random()*canvas.width,
y:Math.random()*canvas.height,
r:Math.random()*2,
dx:(Math.random()-0.5),
dy:(Math.random()-0.5)
});
}

function draw(){
ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="rgba(56,189,248,.6)";

particles.forEach(p=>{
p.x+=p.dx;
p.y+=p.dy;

if(p.x<0||p.x>canvas.width)p.dx*=-1;
if(p.y<0||p.y>canvas.height)p.dy*=-1;

ctx.beginPath();
ctx.arc(p.x,p.y,p.r,0,Math.PI*2);
ctx.fill();
});

requestAnimationFrame(draw);
}
draw();

window.addEventListener("resize",()=>{
canvas.width=window.innerWidth;
canvas.height=window.innerHeight;
});

/* ==================== بيانات الاختيار من متعدد ==================== */
const mcqData = [
{ q: "النظام البيئي هو:", options: ["مجموعة كائنات فقط", "كائنات حية مع بيئتها غير الحية", "بيئة غير حية فقط", "أنواع مفترسة فقط"], correct: 1 },
{ q: "أي مما يلي يُعد مثالاً على نظام بيئي بسيط يحتاج إلى رعاية بشرية؟", options: ["الغابة الاستوائية", "الشعب المرجانية", "حوض السمك المنزلي", "البحيرات المالحة"], correct: 2 },
{ q: "تُسمى الكائنات التي تقوم بإعادة تدوير المواد الغذائية في البيئة بـ:", options: ["المنتجات", "المستهلكات", "المحلات", "المفترسات"], correct: 2 },
{ q: "أصغر وحدة في مستويات التنظيم البيئي هي:", options: ["الجماعة السكانية", "الفرد", "المجتمع الحيوي", "البيوم"], correct: 1 },
{ q: "مجموعة من الكائنات الحية من نفس النوع تعيش معًا في نفس الموطن تُسمى:", options: ["المجتمع الحيوي", "النظام البيئي", "الجماعة السكانية", "المحيط الحيوي"], correct: 2 },
{ q: "جذع شجرة متحلل داخل الغابة يعيش فيه ديدان وفطريات يُعد مثالاً على:", options: ["البيوم", "الموطن الدقيق (Microhabitat)", "المحيط الحيوي", "السلسلة الغذائية"], correct: 1 },
{ q: "الحيوانات التي تتغذى على كل من النباتات والحيوانات معًا تُسمى:", options: ["العواشب", "اللاحمات", "القوارت (Omnivores)", "المحلات"], correct: 2 },
{ q: "من أمثلة النباتات المائية الكبيرة المغمورة كليًا في النظام البيئي للبركة:", options: ["اللوتس", "الهيدريلا (Hydrilla)", "الصبار", "المانغروف"], correct: 1 },
{ q: "تُسمى الكائنات التي تعيش في قاع البركة وتقتات على بقايا المواد العضوية الميتة ب:", options: ["العوالق النباتية", "الكائنات المترممة أو الكانسة", "المنتجات الأولية", "الطفيليات"], correct: 1 },
{ q: "العامل غير الحي الذي يحفّز الإزهار في النباتات ويساعد في تكوين فيتامين (د) وتنظيم هجرة الطيور هو:", options: ["التربة", "الضوء", "الرطوبة", "الرياح"], correct: 1 },
{ q: "المادة العضوية الغنية الناتجة عن تحلل بقايا الكائنات الميتة والتي تحسّن خصوبة التربة تُسمى:", options: ["النترات", "الدبال (Humus)", "الأمونيا", "الكربوهيدرات"], correct: 1 },
{ q: "الهرم البيئي الذي يكون دائمًا قائمًا ولا يمكن أن يكون مقلوبًا هو:", options: ["هرم الأعداد", "هرم الكتلة الحيوية", "هرم الطاقة", "هرم الكثافة"], correct: 2 },
{ q: "يحصل كل مستوى غذائي في هرم الطاقة على ما يقارب كم من طاقة المستوى الذي يسبقه؟", options: ["50%", "25%", "10%", "90%"], correct: 2 },
{ q: "ما المقصود بالمستوى الغذائي (Trophic Level)?", options: ["نوع من العلاقات التكافلية", "مرحلة انتقال الطاقة في السلسلة الغذائية", "وحدة قياس الكتلة", "نوع من التنوع الحيوي"], correct: 1 },
{ q: "العلاقة بين النمل الأبيض والأوليات السوطية التي تهضم السليلوز في أمعانه مثال على:", options: ["التطفل", "التعايش", "التبادلية (Mutualism)", "التنافس"], correct: 2 },
{ q: "العلاقة بين السمكة الماصة (الريمورا) وسمكة القرش مثال على:", options: ["التبادلية", "التعايش (Commensalism)", "التطفل", "الافتراس"], correct: 1 },
{ q: "يُعد البلازموديوم (Plasmodium) المسبب لمرض الملاريا مثلاً على:", options: ["طفيلي خارجي", "طفيلي داخلي (Endoparasite)", "كائن منتج", "كائن متعايش"], correct: 1 },
{ q: "تنافس الأسود والضباع على نفس الفريسة في السهول الإفريقية يُعرف ب:", options: ["التنافس داخل النوع", "التنافس بين الأنواع (Inter-Specific)", "التبادلية", "التطفل"], correct: 1 },
{ q: "العملية التي تتحول فيها جزيئات النيتروجين الجوي إلى نترات بواسطة البكتيريا أو البرق تُسمى:", options: ["نزع النيتروجين", "تثبيت النيتروجين", "التكاثف", "النتح"], correct: 1 },
{ q: "البكتيريا التي تعيد النيتروجين الحر (N₂) من التربة إلى الغلاف الجوي هي:", options: ["بكتيريا النترجة", "بكتيريا تثبيت النيتروجين", "بكتيريا نزع النيتروجين", "الطحالب الخضراء المزرقة"], correct: 2 },
{ q: "العملية التي تعيد بها النباتات جزءاً من الماء إلى الجو عبر أوراقها تُسمى:", options: ["التكاثف", "الهطول", "النتح (Transpiration)", "التسرب"], correct: 2 },
{ q: "تُعد درجة حرارة pH = 2°C أو درجة حموضة (بيئة قاسية) مثالاً على:", options: ["بيئة معتدلة", "بيئة قارية", "بيئة متطرفة / قاسية", "بيئة مائية عذبة"], correct: 2 },
{ q: "الكائنات التي تستطيع العيش في الظروف القاسية تُسمى:", options: ["كائنات متطفلة", "كائنات غازية", "كائنات كائسة", "كائنات محبة للظروف القاسية (Extremophiles)"], correct: 3 },
{ q: "أي البيئات التالية تُعد الأقل قابلية لدعم الحياة؟", options: ["الصحارى", "الغابات", "الشعب المرجانية", "البحيرات"], correct: 0 },
{ q: "من أهم طرق تكيف الحيوانات في المناطق القطبية:", options: ["امتلاك جلد رقيق", "وجود طبقات سميكة من الدهون والفراء", "أرجل قصيرة", "جلد خال من الشعر"], correct: 1 },
{ q: "التكيف الرئيسي للنباتات الصحراوية مثل الصبار هو:", options: ["زيادة عدد الأوراق", "امتلاك أوراق عريضة", "تقليل النتح عبر تحويل الأوراق إلى أشواك", "تخزين الأملاح"], correct: 2 },
{ q: "يمكن الجمل من النجاة أسبوعًا بدون ماء وطعام:", options: ["تخزين الدهون في السنام وانخفاض التعرق", "سرعة الأيض", "صغر الحجم", "وجود الخياشيم"], correct: 0 },
{ q: "يُعْرَف النوع (Species) بأنه أكبر مجموعة من الكائنات يمكن لأفرادها:", options: ["العيش في مكان واحد فقط", "التكاثر وإنتاج نسل خصب بصورة طبيعية", "إنتاج غذائها", "الهجرة لمسافات طويلة"], correct: 1 },
{ q: "الأنواع واسعة الحيز البيئي والقادرة على التكيف مع بيئات وأغذية متنوعة تُسمى:", options: ["متخصصة", "استوائية", "عامة (Generalists)", "متطفلة"], correct: 2 },
{ q: "تعتمد الأنواع المتخصصة (Specialists) على:", options: ["غذاء محدد أو بيئة محددة جدًا", "غذاء متنوع", "هجرة موسمية", "مفترسات قوية"], correct: 0 },
{ q: "الباندا العملاقة في الصين مثال على:", options: ["نوع غازي", "نوع عام", "نوع متخصص", "نوع محلل"], correct: 2 },
{ q: "سمندل النمر الذي يتكاثر فقط في البرك الخالية من الأسماك يُعد مثلاً على:", options: ["انتقائية الموائل والتخصص البيئي", "التعايش", "التطفل", "التنافس"], correct: 0 },
{ q: "أي العوامل التالية الأقل تأثيرًا سلبًا على بقاء الأنواع المتخصصة؟", options: ["فقدان الموطن", "تغير مفاجئ في المناخ", "وفرة الغذاء الخاص بها", "انتشار الأنواع الغازية"], correct: 2 },
{ q: "الأنواع التي تحافظ على توازن النظام البيئي بقوة رغم قلة عددها تُسمى:", options: ["السائدة", "الأساسية", "المفتاحية / المحورية (Keystone)", "المحللة"], correct: 2 },
{ q: "النحل مثال على نوع مفتاحي لأن له دورًا أساسيًا في:", options: ["التطفل", "الافتراس", "البناء الضوئي", "التلقيح"], correct: 3 },
{ q: "أي مما يلي يسبب 'انفجارًا في أعداد نوع معين' واختلالاً في التنوع الحيوي؟", options: ["زيادة الافتراس", "إزالة النوع المفتاحي", "ثبات المناخ", "زيادة التنوع"], correct: 1 },
{ q: "الأنواع التي تعمل كأجهزة إنذار مبكر للتلوث تُسمى:", options: ["المفترسة", "الاستوائية", "المستوطنة", "الدالة / المؤشرة (Indicator)"], correct: 3 },
{ q: "وجود أسماك التروت (Trout) في الأنهار يُعد دليلاً على:", options: ["تلوث شديد", "قلة الأكسجين", "ماء بارد ونظيف وغني بالأكسجين", "ملوحة مرتفعة"], correct: 2 },
{ q: "الأنواع التي تنشئ موائل لكائنات أخرى وتُعرف بالمهندسين البيئيين (مثل المانغروف والفيلة) تُسمى:", options: ["المنتجة", "المؤسسة / الداعمة (Foundation)", "الغازية", "الطفيلية"], correct: 1 },
{ q: "الأنواع التي تنتشر بسرعة في بيئة جديدة وتزاحم الأنواع المحلية تسمى:", options: ["مفتاحية", "غازية / دخيلة", "مستوطة", "متخصصة"], correct: 1 },
{ q: "أحد أمثلة الأنواع الغازية في المياه العذبة في مصر هو:", options: ["المرجان الأحمر", "ورد النيل", "البلطي النيلي", "العقرب الأصفر"], correct: 1 },
{ q: "الأنواع التي توجد طبيعيًا فقط في منطقة جغرافية محددة تسمى:", options: ["مستوطة", "مهاجرة", "غازية", "مفتاحية"], correct: 0 },
{ q: "أعلى مستويات التنوع الحيوي على اليابسة توجد في:", options: ["الصحارى", "الغابات الاستوائية المطيرة", "البحيرات", "القطب الجنوبي"], correct: 1 },
{ q: "تحتوي الغابات الاستوائية المطيرة على:", options: ["نصف أنواع الكائنات الحية في العالم تقريبًا", "ثلث الأنواع فقط", "أنواع قليلة", "الثدييات فقط"], correct: 0 },
{ q: "من أسباب غنى الشعب المرجانية بالأحياء:", options: ["نقص الضوء وبرودة المياه", "صفاء المياه وعلاقة التكافل مع الطحالب", "غياب العلاقات التكافلية", "الحموضة العالية"], correct: 1 },
{ q: "أكبر نظام شعب مرجانية في العالم هو:", options: ["الحاجز السعودي", "شعاب البحر الأحمر", "الحاجز المرجاني العظيم في أستراليا", "الشعاب الكاريبية"], correct: 2 },
{ q: "المناطق التي يلتقي فيها الماء العذب مع الماء المالح مثل مصبات الأنهار تُسمى:", options: ["المياه العذبة", "المياه الجوفية", "المياه المختلطة", "القمم الجليدية"], correct: 2 },
{ q: "من أمثلة الأسماك الغضروفية:", options: ["البلطي والسردين", "القرش والشفنين", "القرموط والتونة", "السلمون والماكريل"], correct: 1 },
{ q: "العضو الذي يساعد الأسماك على الإحساس بالذبذبات المائية هو:", options: ["المثانة الهوائية", "الخياشيم", "الخط الجانبي", "الحراشف"], correct: 2 },
{ q: "من أمثلة الرخويات المائية التي تُفرز لؤلؤاً طبيعياً دفاعاً ضد الأجسام الغريبة:", options: ["بلح البحر", "المحار", "البزاق البحري", "قنفذ البحر"], correct: 1 }
];

/* ==================== بيانات الصواب والخطأ ==================== */
const tfData = [
{ statement: "الأنواع المتخصصة أكثر قابلية للانقراض من الأنواع العامة.", correct: true },
{ statement: "تخزن الجمال الماء مباشرةً في السنام.", correct: false, explanation: "تخزن الدهون كمصدر للطاقة والماء" },
{ statement: "تتميز الصحارى بضعف شديد في نشاط التحلل العضوي.", correct: true },
{ statement: "الدب القطبي من الأنواع العامة (Generalists).", correct: false, explanation: "نوع متخصص في البيئة القطبية" },
{ statement: "تعتمد الشعاب المرجانية على الطحالب التكافلية في عملية التمثيل الضوئي.", correct: true },
{ statement: "تُعد الطيور من أوضح الأنواع الدالة على تدهور الموائل والتلوث.", correct: true },
{ statement: "يمكن الاستغناء عن الأنواع المفتاحية دون تأثير كبير على النظام البيئي.", correct: false, explanation: "اختفاؤها يؤدي لانهيار التوازن البيئي" },
{ statement: "الغابات الاستوائية هي أقل البيئات من حيث التنوع الحيوي.", correct: false, explanation: "أعلاها تنوعًا حيويًا" },
{ statement: "ورد النيل نوع مستوطن طبيعيًا في مصر.", correct: false, explanation: "نوع دخيل/غاز" },
{ statement: "تغيّر الأنواع المؤسسة (Foundation species) شكل المجتمع البيئي وتنشئ الموائل لغيرها.", correct: true },
{ statement: "النحل نوع متخصص يتغذى على نوع واحد فقط من الأزهار.", correct: false },
{ statement: "الضفادع حساسة لتغيرات البيئة المائية.", correct: true },
{ statement: "البرك التي تحتوي على الأسماك مناسبة لتكاثر سمندل النمر.", correct: false, explanation: "يتكاثر فقط في البرك الخالية من الأسماك" },
{ statement: "الارتفاع الشديد والمفرط في درجات الحرارة يقلل من التنوع البيولوجي.", correct: true },
{ statement: "الماموث من الأنواع المنقرضة.", correct: true },
{ statement: "يمكن تقييم جودة ونقاء الماء باستخدام أسماك التروت (Trout).", correct: true },
{ statement: "تستطيع جميع الكائنات الحية العيش في البيئات شديدة الملوحة.", correct: false },
{ statement: "البيئة القطبية فقيرة بالأنواع الحية.", correct: true },
{ statement: "أوراق النباتات الصحراوية كبيرة لزيادة معدل التبخر.", correct: false, explanation: "متحورة لأشواك لتقليل فقد الماء" },
{ statement: "الكائنات القادرة على العيش في البيئات القاسية قليلة جدًا مقارنة بالبيئات المعتدلة.", correct: true },
{ statement: "تستطيع الأنواع المتخصصة التكيف بسهولة مع التغيرات البيئية المفاجئة.", correct: false },
{ statement: "قد تكون الأنواع المفتاحية صغيرة الحجم لكن تأثيرها البيئي كبير جدًا.", correct: true },
{ statement: "الأنواع الدخيلة/الغازية ضارة دائمًا في كل البيئات دون استثناء.", correct: false, explanation: "قد تكون محايدة في بعض الحالات" },
{ statement: "التنوع الحيوي في القطبين أعلى منه في المناطق الاستوائية.", correct: false },
{ statement: "وجود أو اختفاء طيور معينة يُعد مؤشرًا على تدهور الموائل.", correct: true },
{ statement: "يؤدي التنافس دائمًا إلى انقراض أحد النوعين المتنافسين.", correct: false, explanation: "قد يحدث تقاسم للنيتش البيئي" },
{ statement: "كان عمال مناجم الفحم يستخدمون طائر الكناري كنوع دال لاكتشاف الغازات السامة.", correct: true },
{ statement: "الأنواع المستوطنة غالبًا ما تكون واسعة الانتشار جغرافيًا.", correct: false, explanation: "نطاقها الجغرافي ضيق" },
{ statement: "تمتلك الحيوانات العامة التغذية (Generalists) مرونة غذائية عالية.", correct: true },
{ statement: "إزالة أحد المفترسات العليا لا يؤثر على النظام البيئي.", correct: false, explanation: "يسبب خلالًا في السلسلة الغذائية" },
{ statement: "المحيط الحيوي (Biosphere) هو المجموع الكلي لجميع النظم البيئية على سطح الأرض.", correct: true },
{ statement: "تُعد النباتات الخضراء والطحالب من الكائنات غير ذاتية التغذية.", correct: false, explanation: "كائنات ذاتية التغذية" },
{ statement: "في النظام البيئي للبركة، تحتل الأسماك جميع مستويات المستهلكين (الأولية والثانوية والثالثية).", correct: true },
{ statement: "تتأثر الحيوانات المائية بتغيرات درجة الحرارة أكثر من الحيوانات البرية.", correct: false, explanation: "البرية أكثر تأثرًا لأن الماء يثبت الحرارة" },
{ statement: "يؤدي ارتفاع الرطوبة في الهواء إلى زيادة معدل النتح والتبخر.", correct: false, explanation: "يقلل من النتح والتبخر" },
{ statement: "تمثل الشبكة الغذائية صورة أكثر واقعية للعلاقات الغذائية من سلسلة الغذاء.", correct: true },
{ statement: "قد يكون هرم الكتلة الحيوية مقلوبًا في الأنظمة البيئية المائية.", correct: true },
{ statement: "يمكن أن يكون هرم الطاقة مقلوبًا في البحيرات والمحيطات.", correct: false, explanation: "دائمًا قائم" },
{ statement: "أدى إدخال الأرانب إلى أستراليا إلى اختلال بيئي كبير بسبب غياب مفترساتها الطبيعية.", correct: true },
{ statement: "يُعد البعوض والعلق من أمثلة الطفيليات الداخلية (Endoparasites).", correct: false, explanation: "طفيليات خارجية (Ectoparasites)" },
{ statement: "في الحوض المائي المنزلي (Aquarium)، تلعب المحلات دورًا رئيسيًا في تحليل الكائنات الميتة.", correct: false, explanation: "لا يُسمح بتحللها حفاظًا على نظافة الحوض ومنع نقص الأكسجين" },
{ statement: "يُشكل النيتروجين الجوي حوالي 78% من الغلاف الجوي وتستطيع النباتات امتصاصه مباشرةً.", correct: false, explanation: "غير قابل للاستخدام المباشر" },
{ statement: "تعمل عمليتا البناء الضوئي والتنفس معًا على استمرار دورة الكربون والأكسجين في الطبيعة.", correct: true },
{ statement: "تقوم السيقان الخضراء العصارية في نبات الصبار بعملية التمثيل الضوئي بدلاً من الأوراق.", correct: true },
{ statement: "يُغطي الحاجز المرجاني العظيم نحو 0.1% فقط من مساحة المحيطات ويضم حوالي 8% من أنواع الأسماك في العالم.", correct: true },
{ statement: "يُعد وجود بلح البحر في المياه مؤشرًا بيولوجيا على نظافة الماء.", correct: true },
{ statement: "يُعد الحوت الأزرق أكبر حيوان على وجه الأرض، ويتنفس الأكسجين الذائب في الماء بواسطة الخياشيم.", correct: false, explanation: "يتنفس الهواء الجوي عبر الفتحات التنفسية" },
{ statement: "تمتلك الديدان المفلطحة مثل البلاناريا جسمًا مقسمًا إلى حلقات.", correct: false, explanation: "جسمها رفيع ومسطح، أما المقسم لحلقات فهو الديدان الحلقية" },
{ statement: "تتحرك شوكيات الجلد مثل نجم البحر وقنفذ البحر بوساطة الأقدام الأنبوبية.", correct: true },
{ statement: "تستطيع بعض الأسماك مثل سمك الأناباس التنفس خارج الماء لفترة قصيرة.", correct: true }
];

/* ==================== بيانات المصطلح العلمي ==================== */
const termData = [
{ definition: "دراسة العلاقات بين الكائنات الحية وبيئتها الفيزيائية.", answer: "علم البيئة (Ecology)" },
{ definition: "أصغر وحدة في مستويات التنظيم البيئي، ويُقصد بها كائن حي واحد قادر على القيام بجميع الوظائف الحيوية.", answer: "الفرد (Organism)" },
{ definition: "مجموعة من الكائنات الحية من نفس النوع تعيش معًا في نفس الموطن.", answer: "الجماعة السكانية (Population)" },
{ definition: "اتحاد جماعات سكانية لاثنين أو أكثر من الأنواع المختلفة التي تشغل نفس المنطقة الجغرافية في نفس الوقت.", answer: "المجتمع الحيوي (Community)" },
{ definition: "موطن صغير داخل موطن آخر يتميز بخصائص فريدة تتيح ظهور تنوعات جديدة من الحياة (مثل جذع شجرة متحلل).", answer: "الموطن الدقيق (Microhabitat)" },
{ definition: "منطقة جغرافية محددة تتميز بمناخ ونباتات وحياة حيوانية معينة.", answer: "البيوم (Biome)" },
{ definition: "المجموع الكلي لجميع النظم البيئية على سطح الأرض.", answer: "المحيط الحيوي (Biosphere)" },
{ definition: "كائنات حية تصنع غذاءها بنفسها من الماء وثاني أكسيد الكربون باستخدام ضوء الشمس.", answer: "المنتجون / ذاتية التغذية (Producers / Autotrophs)" },
{ definition: "الحيوانات التي تتغذى على كل من النباتات والحيوانات معًا (مثل الإنسان والدببة).", answer: "القوارت (Omnivores)" },
{ definition: "نباتات مائية جزئية كبيرة الحجم تنمو داخل المياه أو على سطحها مثل الهيدريلا واللوتس.", answer: "الماكروفايت / النباتات الكبيرة (Macrophytes)" },
{ definition: "كائنات نباتية مجهرية تطفو في الماء وتقوم بالبناء الضوئي وتشكل قاعدة السلسلة الغذائية المائية.", answer: "العوالق النباتية (Phytoplanktons)" },
{ definition: "كائنات تعيش في قاع البركة وتقتات على بقايا الكائنات الميتة والمواد العضوية المتساقطة.", answer: "الكائنات المترمّمة / الكانسة (Scavengers / Detritivores)" },
{ definition: "العوامل الفيزيائية والكيميائية المحيطة بالكائنات الحية والتي تؤثر في حياتها وتوزيعها.", answer: "العوامل غير الحية (Abiotic Factors)" },
{ definition: "مادة عضوية غنية ناتجة عن تحلل بقايا النباتات والحيوانات الميتة تعمل على تحسين خصوبة التربة.", answer: "الدبال (Humus)" },
{ definition: "عملية فقدان الماء على هيئة بخار من أوراق النباتات إلى الهواء الجوي.", answer: "النتح (Transpiration)" },
{ definition: "حالة سكون تدخل فيها بعض الثدييات والطيور خلال فصل الشتاء لتجنب البرودة الشديدة.", answer: "البيات الشتوي (Hibernation)" },
{ definition: "مسار واحد تنتقل فيه الطاقة والغذاء من مستوى غذائي إلى آخر عن طريق الأكل أو الافتراس.", answer: "سلسلة الغذاء (Food Chain)" },
{ definition: "نظام مترابط يضم العديد من سلاسل الغذاء المتداخلة داخل المجتمع البيئي.", answer: "الشبكة الغذائية (Food Web)" },
{ definition: "هرم بيئي يكون دائمًا قائمًا ولا يمكن أن يكون مقلوبًا لأن الطاقة تتناقص تدريجيًا بالصعود لأعلى.", answer: "هرم الطاقة (Pyramid of Energy)" },
{ definition: "علاقة حيوية بين كائنين من نوعين مختلفين يستفيد فيها كلاهما من العيش معًا (مثل النحل والأزهار).", answer: "التبادلية (Mutualism)" },
{ definition: "علاقة حيوية يستفيد فيها أحد الكائنين بينما لا يتأثر الآخر لا بالنفع ولا بالضرر (مثل سمكة الريمورا والقرش).", answer: "التعايش (Commensalism)" },
{ definition: "طفيلي يعيش داخل جسم العائل ويتغذى عليه مسببًا له الضرر (مثل البلازموديوم المسبب للملاريا).", answer: "الطفيلي الداخلي (Endoparasite)" },
{ definition: "التنافس الذي يحدث بين أفراد من نفس النوع على الموارد مثل الغذاء أو شريك التزاوج.", answer: "التنافس داخل النوع (Intra-Specific Competition)" }
];

/* ==================== بناء واجهة الاختيار من متعدد ==================== */
const mcqContainer = document.getElementById('mcq-container');
mcqData.forEach((item, idx) => {
const box = document.createElement('div');
box.className = 'question-box';
box.dataset.index = idx;
box.dataset.answered = 'false';

const qText = document.createElement('div');
qText.className = 'question-text';
qText.textContent = `${idx + 1}. ${item.q}`;
box.appendChild(qText);

const optionsDiv = document.createElement('div');
optionsDiv.className = 'options';
item.options.forEach((opt, optIdx) => {
const btn = document.createElement('button');
btn.className = 'option-btn';
btn.textContent = opt;
btn.dataset.optIndex = optIdx;
btn.addEventListener('click', function() {
if (box.dataset.answered === 'true') return;
optionsDiv.querySelectorAll('.option-btn').forEach(b => b.classList.remove('selected'));
this.classList.add('selected');
const selectedIdx = parseInt(this.dataset.optIndex);
const isCorrect = selectedIdx === item.correct;
const feedback = box.querySelector('.feedback');
if (isCorrect) {
feedback.className = 'feedback correct';
feedback.textContent = '✅ صح';
} else {
feedback.className = 'feedback wrong';
const correctText = item.options[item.correct];
feedback.textContent = `❌ غلط — الإجابة الصحيحة: ${correctText}`;
}
box.dataset.answered = 'true';
});
optionsDiv.appendChild(btn);
});
box.appendChild(optionsDiv);

const feedback = document.createElement('div');
feedback.className = 'feedback';
box.appendChild(feedback);

mcqContainer.appendChild(box);
});

/* ==================== بناء واجهة الصواب والخطأ ==================== */
const tfContainer = document.getElementById('tf-container');
tfData.forEach((item, idx) => {
const box = document.createElement('div');
box.className = 'question-box';
box.dataset.index = idx;
box.dataset.answered = 'false';

const qText = document.createElement('div');
qText.className = 'question-text';
qText.textContent = `${idx + 1}. ${item.statement}`;
box.appendChild(qText);

const btnGroup = document.createElement('div');
btnGroup.className = 'tf-buttons';

const trueBtn = document.createElement('button');
trueBtn.className = 'tf-btn';
trueBtn.textContent = '✔ صواب';
trueBtn.dataset.value = 'true';

const falseBtn = document.createElement('button');
falseBtn.className = 'tf-btn';
falseBtn.textContent = '✘ خطأ';
falseBtn.dataset.value = 'false';

btnGroup.appendChild(trueBtn);
btnGroup.appendChild(falseBtn);
box.appendChild(btnGroup);

const feedback = document.createElement('div');
feedback.className = 'feedback';
box.appendChild(feedback);

const handleAnswer = (selectedValue) => {
if (box.dataset.answered === 'true') return;
const isCorrect = (selectedValue === 'true' && item.correct === true) || (selectedValue === 'false' && item.correct === false);
if (isCorrect) {
feedback.className = 'feedback correct';
feedback.textContent = '✅ صح';
} else {
feedback.className = 'feedback wrong';
let msg = '❌ غلط';
if (item.explanation) {
msg += ` — ${item.explanation}`;
} else {
msg += ` — الإجابة الصحيحة: ${item.correct ? 'صواب' : 'خطأ'}`;
}
feedback.textContent = msg;
}
box.dataset.answered = 'true';
trueBtn.disabled = true;
falseBtn.disabled = true;
trueBtn.style.opacity = '0.7';
falseBtn.style.opacity = '0.7';
};

trueBtn.addEventListener('click', () => handleAnswer('true'));
falseBtn.addEventListener('click', () => handleAnswer('false'));

tfContainer.appendChild(box);
});

/* ==================== بناء واجهة المصطلح العلمي ==================== */
const termContainer = document.getElementById('term-container');
termData.forEach((item, idx) => {
const box = document.createElement('div');
box.className = 'question-box';
box.dataset.index = idx;
box.dataset.answered = 'false';

const qText = document.createElement('div');
qText.className = 'question-text';
qText.textContent = `${idx + 1}. ${item.definition}`;
box.appendChild(qText);

const inputArea = document.createElement('div');
inputArea.className = 'term-input-area';

const input = document.createElement('input');
input.type = 'text';
input.className = 'term-input';
input.placeholder = 'اكتب المصطلح العلمي...';

const checkBtn = document.createElement('button');
checkBtn.className = 'check-btn';
checkBtn.textContent = 'تحقق';

inputArea.appendChild(input);
inputArea.appendChild(checkBtn);
box.appendChild(inputArea);

const feedback = document.createElement('div');
feedback.className = 'feedback';
box.appendChild(feedback);

checkBtn.addEventListener('click', function() {
if (box.dataset.answered === 'true') return;
const userAnswer = input.value.trim();
if (!userAnswer) {
feedback.className = 'feedback wrong';
feedback.textContent = '❌ الرجاء كتابة إجابة أولاً';
return;
}
const normalize = (s) => {
return s.replace(/[\(\)\[\]\{\}]/g, '')
.replace(/\s+/g, ' ')
.replace(/[أإآ]/g, 'ا')
.replace(/ة/g, 'ه')
.replace(/ى/g, 'ي')
.trim();
};
const userNorm = normalize(userAnswer);
const correctNorm = normalize(item.answer);
const isCorrect = userNorm === correctNorm || userNorm.includes(correctNorm) || correctNorm.includes(userNorm);
if (isCorrect) {
feedback.className = 'feedback correct';
feedback.textContent = '✅ صح';
} else {
feedback.className = 'feedback wrong';
feedback.textContent = `❌ غلط — الإجابة الصحيحة: ${item.answer}`;
}
box.dataset.answered = 'true';
input.disabled = true;
checkBtn.disabled = true;
checkBtn.style.opacity = '0.7';
});

termContainer.appendChild(box);
});

</script>

</body>
</html>