<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>منصة الاختبارات الذكية</title>
    <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
    <style>
        :root { --primary: #2c3e50; --success: #27ae60; --danger: #e74c3c; }
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background: #ecf0f1; padding: 20px; text-align: right; }
        .container { background: white; max-width: 700px; margin: auto; padding: 30px; border-radius: 15px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); }
        .timer { font-size: 24px; color: var(--danger); font-weight: bold; text-align: center; margin-bottom: 20px; }
        .question { background: #f9f9f9; padding: 15px; border-radius: 8px; margin-bottom: 15px; border-right: 5px solid var(--primary); }
        button { width: 100%; padding: 15px; background: var(--primary); color: white; border: none; border-radius: 8px; cursor: pointer; font-size: 18px; transition: 0.3s; }
        button:hover { background: #34495e; }
        input[type="text"], input[type="password"] { width: 95%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 5px; }
    </style>
</head>
<body>

<div class="container">
    <div id="login-section">
        <h2>مرحباً بك في المنصة</h2>
        <input type="text" id="student-name" placeholder="ادخل اسمك الثلاثي" required><br>
        <input type="password" id="student-pass" placeholder="كلمة سر الاختبار (2026)"><br>
        <button onclick="startQuiz()">ابدأ الاختبار الآن</button>
    </div>

    <div id="quiz-section" style="display:none;">
        <div class="timer">الوقت المتبقي: <span id="time">05:00</span></div>
        <form id="quizForm">
            <div class="question">
                <p>1. عاصمة مصر هي مدينة القاهرة؟</p>
                <input type="radio" name="q1" value="صح"> صح <br>
                <input type="radio" name="q1" value="خطأ"> خطأ
            </div>
            
            <div class="question">
                <p>2. ما هو ناتج ضرب 6 × 7؟</p>
                <input type="radio" name="q2" value="42"> 42 <br>
                <input type="radio" name="q2" value="48"> 48 <br>
                <input type="radio" name="q2" value="54"> 54
            </div>

            <button type="button" onclick="finishQuiz()">إنهاء وإرسال النتيجة</button>
        </form>
    </div>

    <div id="result-section" style="display:none; text-align:center;">
        <h2 id="final-score"></h2>
        <p>تم إرسال نتيجتك للمعلم بنجاح.</p>
    </div>
</div>

<script>
    let timeLeft = 300; // 5 دقائق بالثواني
    let timerId;

    function startQuiz() {
        const name = document.getElementById('student-name').value;
        const pass = document.getElementById('student-pass').value;
        
        if(name && pass === "2026") {
            document.getElementById('login-section').style.display = 'none';
            document.getElementById('quiz-section').style.display = 'block';
            startTimer();
        } else {
            alert("يرجى التأكد من الاسم وكلمة السر!");
        }
    }

    function startTimer() {
        timerId = setInterval(() => {
            if(timeLeft <= 0) {
                clearInterval(timerId);
                finishQuiz();
            } else {
                let mins = Math.floor(timeLeft / 60);
                let secs = timeLeft % 60;
                document.getElementById('time').innerText = `${mins}:${secs < 10 ? '0' : ''}${secs}`;
                timeLeft--;
            }
        }, 1000);
    }

    function finishQuiz() {
        clearInterval(timerId);
        let score = 0;
        const q1 = document.querySelector('input[name="q1"]:checked');
        const q2 = document.querySelector('input[name="q2"]:checked');

        if(q1 && q1.value === "صح") score += 50;
        if(q2 && q2.value === "42") score += 50;

        const name = document.getElementById('student-name').value;
        
        // هنا يمكنك ربط EmailJS لإرسال النتيجة لإيميلك
        console.log(`الطالب: ${name} حصل على ${score}%`);

        document.getElementById('quiz-section').style.display = 'none';
        document.getElementById('result-section').style.display = 'block';
        document.getElementById('final-score').innerText = `أحسنت يا ${name}! نتيجتك هي: ${score}%`;
    }
</script>
</body>
</html>
