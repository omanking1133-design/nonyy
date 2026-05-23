<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Birthday Gannah</title>
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fredoka+One&family=Pattaya&family=Poppins:wght@400;600;700&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            font-family: 'Poppins', sans-serif;
            background-color: #f7cbd9;
            overflow-x: hidden;
            user-select: none;
        }

        /* ----------------------------------
           1. شاشة البدء (الكعكة والتحميل)
        ------------------------------------- */
        #scene-one {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(135deg, #ff6b9d, #f33b7b);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            transition: opacity 0.8s ease;
        }

        .intro-box {
            text-align: center;
            cursor: pointer;
        }

        .loading-line {
            width: 160px;
            height: 4px;
            background-color: rgba(255, 255, 255, 0.3);
            margin: 25px auto;
            position: relative;
            overflow: hidden;
            border-radius: 4px;
        }

        .loading-line::after {
            content: '';
            position: absolute;
            left: 0;
            top: 0;
            height: 100%;
            width: 50%;
            background-color: #ffffff;
            animation: loadMove 1.4s infinite ease-in-out;
        }

        @keyframes loadMove {
            0% { left: -50%; }
            100% { left: 100%; }
        }

        .cake-graphic {
            font-size: 95px;
            animation: floatUp 1.8s infinite alternate ease-in-out;
        }

        @keyframes floatUp {
            0% { transform: translateY(0px) scale(1); }
            100% { transform: translateY(-15px) scale(1.05); }
        }

        /* ----------------------------------
           2. الواجهة الرئيسية الوردية
        ------------------------------------- */
        #scene-two {
            display: none;
            min-height: 100vh;
            padding: 40px 20px;
            position: relative;
            background-color: #f7cbd9;
            background-image: radial-gradient(#f0a3b9 1px, transparent 1px);
            background-size: 24px 24px;
        }

        .bunting {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 10px;
            pointer-events: none;
        }
        .flag {
            width: 0;
            height: 0;
            border-left: 18px solid transparent;
            border-right: 18px solid transparent;
            border-top: 28px solid #de2b67;
        }

        .main-container {
            max-width: 1000px;
            margin: 60px auto 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-around;
            flex-wrap: wrap;
            gap: 40px;
        }

        .left-side {
            flex: 1;
            min-width: 320px;
            position: relative;
        }

        .badge-date {
            background-color: #df2a66;
            color: white;
            display: inline-block;
            padding: 8px 24px;
            border-radius: 25px;
            font-size: 15px;
            font-weight: 700;
            margin-bottom: 20px;
            box-shadow: 0 4px 10px rgba(223, 42, 102, 0.2);
        }

        /* ستايل كلمة هابي بيرثداي المجسمة والمتحركة بدقة كالمقطع */
        .birthday-text {
            font-family: 'Fredoka One', cursive;
            font-size: 5rem;
            color: #e5326a; 
            line-height: 1.05;
            margin-bottom: 25px;
            display: inline-block;
            position: relative;
            letter-spacing: -1px;
            
            /* طبقات ظل دائرية بيضاء لصنع حدود الـ Sticker مع ظل سفلي غامق بارز */
            text-shadow: 
                3px 3px 0px #fff, 
                -3px -3px 0px #fff, 
                3px -3px 0px #fff, 
                -3px 3px 0px #fff,
                3px 0px 0px #fff,
                -3px 0px 0px #fff,
                0px 3px 0px #fff,
                0px -3px 0px #fff,
                6px 6px 0px #b51244, 
                7px 7px 0px #b51244,
                8px 8px 15px rgba(0, 0, 0, 0.2);

            /* أنيميشن الاهتزاز والتموج المستمر المائل */
            animation: textWobble 2.5s infinite ease-in-out alternate;
            transform-origin: center center;
        }

        @keyframes textWobble {
            0% { transform: rotate(-6deg) translateY(0px); }
            50% { transform: rotate(-3deg) translateY(-10px) scale(1.03); }
            100% { transform: rotate(-8deg) translateY(5px); }
        }

        .interactive-buttons {
            display: flex;
            gap: 15px;
            margin-top: 25px;
            flex-wrap: wrap;
        }

        .control-btn {
            background-color: #de2b67;
            color: white;
            border: none;
            padding: 12px 26px;
            border-radius: 25px;
            cursor: pointer;
            font-family: 'Poppins', sans-serif;
            font-weight: 600;
            font-size: 14px;
            box-shadow: 0 5px 15px rgba(222, 43, 103, 0.3);
            transition: all 0.25s ease;
        }

        .control-btn:hover {
            transform: translateY(-4px);
            background-color: #c71f54;
            box-shadow: 0 8px 20px rgba(222, 43, 103, 0.4);
        }

        /* الجانب الأيمن وإطار الفيديو الدائري */
        .right-side {
            position: relative;
        }

        .image-frame {
            width: 290px;
            height: 290px;
            border-radius: 50%;
            border: 8px solid #ffffff;
            overflow: hidden;
            box-shadow: 0 15px 35px rgba(0,0,0,0.15);
            position: relative;
            z-index: 2;
        }

        .image-frame video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .balloon-left, .balloon-right {
            position: absolute;
            font-size: 50px;
            z-index: 3;
            animation: floatBalloon 3.5s infinite alternate ease-in-out;
        }
        .balloon-left { top: -25px; left: -25px; }
        .balloon-right { bottom: 30px; right: -30px; animation-delay: 0.8s; }

        @keyframes floatBalloon {
            0% { transform: translateY(0) rotate(0deg); }
            100% { transform: translateY(-18px) rotate(10deg); }
        }

        .name-tag {
            background-color: #de2b67;
            color: white;
            padding: 6px 25px;
            border-radius: 20px;
            font-weight: 700;
            display: inline-block;
            margin-top: 20px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        /* ----------------------------------
           النافذة المنبثقة التفاعلية (فيديو mooss ومساحة النص)
        ------------------------------------- */
        .popup-overlay {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.4);
            backdrop-filter: blur(4px);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }

        .popup-card {
            background-color: white;
            border-radius: 20px;
            box-shadow: 0 25px 60px rgba(0,0,0,0.3);
            padding: 30px;
            width: 90%;
            max-width: 480px;
            text-align: center;
            border-top: 10px solid #de2b67;
            transform: scale(0.7);
            opacity: 0;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .popup-overlay.active { display: flex; }
        .popup-overlay.active .popup-card { transform: scale(1); opacity: 1; }

        .popup-card h2 {
            font-family: 'Pattaya', cursive;
            color: #de2b67;
            margin-bottom: 15px;
            font-size: 2.4rem;
        }

        .video-container {
            width: 100%;
            border-radius: 12px;
            overflow: hidden;
            margin-bottom: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            background: #000;
            height: 200px;
        }
        .video-container video {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* صندوق إدخال النص التفاعلي المخصص المتاح للتعديل */
        .text-input-area {
            width: 100%;
            padding: 12px;
            border: 2px solid #f0a3b9;
            border-radius: 10px;
            font-family: 'Poppins', sans-serif;
            font-size: 14px;
            resize: none;
            outline: none;
            margin-bottom: 15px;
            transition: border-color 0.3s;
        }
        .text-input-area:focus { border-color: #de2b67; }

        .close-popup {
            background-color: #444;
            color: white;
            border: none;
            padding: 10px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 700;
        }

        .smiley-face {
            font-size: 60px;
            text-align: center;
            margin-top: 60px;
            color: #333;
            opacity: 0.85;
        }

        .next-page-trigger {
            margin: 40px auto;
            display: block;
            background-color: #333;
            color: white;
            border: none;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            cursor: pointer;
            font-size: 24px;
            line-height: 50px;
        }

        /* ----------------------------------
           3. الواجهة الحمراء الفاخرة والمغلف
        ------------------------------------- */
        #scene-three {
            display: none;
            min-height: 100vh;
            background: #cd001a; 
            padding: 60px 20px;
            position: relative;
        }

        .heart-geometry-loader {
            position: absolute;
            top: 25%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 100px;
            color: rgba(255, 255, 255, 0.15);
            animation: pulseHeart 1.4s infinite alternate;
            pointer-events: none;
        }

        @keyframes pulseHeart {
            0% { transform: translate(-50%, -50%) scale(1); }
            100% { transform: translate(-50%, -50%) scale(1.15); }
        }

        .envelope-container {
            max-width: 520px;
            margin: 60px auto 0 auto;
            background-color: #fff6e3; 
            border-radius: 12px;
            padding: 40px;
            box-shadow: 0 25px 50px rgba(0,0,0,0.35);
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s ease;
        }
        .envelope-container:hover { transform: translateY(-6px); }

        .envelope-title {
            font-family: 'Pattaya', cursive;
            font-size: 28px;
            color: #800010;
            margin-bottom: 5px;
        }

        .envelope-sub {
            font-size: 15px;
            color: #555;
            margin-bottom: 25px;
        }

        .letters-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
            max-width: 950px;
            margin: 50px auto 0 auto;
            opacity: 0;
            transition: opacity 1s ease;
        }
        .letters-grid.show { opacity: 1; }

        .mini-card {
            background-color: #ffffff;
            padding: 22px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.25);
            font-size: 14px;
            color: #222;
            line-height: 1.6;
            border-top: 6px solid #cd001a;
        }
        .mini-card strong {
            display: block;
            margin-top: 12px;
            color: #cd001a;
            text-align: right;
        }

        .back-btn {
            position: absolute;
            top: 20px;
            left: 20px;
            background-color: rgba(255, 255, 255, 0.2);
            color: white;
            border: none;
            padding: 10px 22px;
            border-radius: 25px;
            cursor: pointer;
            font-weight: 700;
        }
    </style>
</head>
<body>

    <div id="scene-one">
        <div class="intro-box" onclick="goToSceneTwo()">
            <div class="cake-graphic">🎂</div>
            <div class="loading-line"></div>
            <p style="color: white; font-weight: 700; font-size: 13px; letter-spacing: 2px;">اضغطي على الكيكه ي كيكه</p>
        </div>
    </div>

    <div id="scene-two">
        <div class="bunting">
            <div class="flag"></div><div class="flag"></div><div class="flag"></div>
            <div class="flag"></div><div class="flag"></div><div class="flag"></div>
            <div class="flag"></div><div class="flag"></div><div class="flag"></div>
        </div>

        <div class="main-container">
            <div class="left-side">
                <span class="badge-date">28 may</span>
                <br>
                <div class="birthday-text">
                    Happy<br>Birthday
                </div>
                
                <div class="interactive-buttons">
                    <button class="control-btn" onclick="openPopupCard()">❤️ Press here, birthday girl🎈</button>
                    <button class="control-btn" onclick="triggerPinkConfetti()">🎉 Surprise</button>
                </div>
            </div>

            <div class="right-side">
                <span class="balloon-left">🎈</span>
                <span class="balloon-right">💗</span>
                <div class="image-frame">
    <img src="nonyy.jpeg" style="width: 100%; height: 100%; object-fit: cover; border-radius: 50%;">
</div>
                <center><span class="name-tag">Happy Birthday</span></center>
            </div>
        </div>

        <div class="smiley-face">☺︎</div>

        <button class="next-page-trigger" onclick="goToSceneThree()">➔</button>
    </div>

    <div class="popup-overlay" id="popupOverlay">
        <div class="popup-card">
            <h2>Dear renadd!</h2>
            
            <div class="video-container">
                <video id="popupVideo" src="moosssa.mp4" controls loop playsinline></video>
            </div>

            <textarea class="text-input-area" rows="3" placeholder="المغرم بعيونش ❤️">كلللللل عاممممم وانتيي بخيرررررر رنودتييي ي اقوى نونه بالحياة الله يجعلها سنة خير عليش ويبعد عنش كل سوء ومكرووووووه ياررررب وسنة تحقيق الامنيات ي احلى من عرفه واحلى صدفه صارت بتاريخي واقوى صديقه ف دراسيهه واخر صديقه دراسيه بتكووون وباذن الله اشوفش ف اعلى المراتب ياررررب وافتخر فيش وبتظلي قدوتي واتعلم منش ولو كنتي اصغر منيي بس اتعلم منششش اقوى انسانه ولو نتناقر كل يوم تظلي الاقوى والافضل والوحيدهههههه الله يحفظش ويخليش لاهلش يارررررب وتستاهلي كل خيرررررر اتمنى طريقة الاحتفال بيومش تعجبش حبيت احتفل بطريقه تخص تخصصنا واعبر عن احتفاليتي واني معش بطريقتنا بتصميم موقع😂😂😂😂😂 يلاا الله يسعدش وانجووووي ف يوم لاتخلي شس يعكر مزاجش واستمعتي وعيشي لحظه واليوم وكل لايام ايامش ي اقوى شخص بتاريخ  واقوى من يشرب الماتشااااااا رناتشااااااا
 always and forever (M10)❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️❤️.</textarea>

            <button class="close-popup" onclick="closePopupCard()">Close</button>
        </div>
    </div>

    <div id="scene-three">
        <button class="back-btn" onclick="backToSceneTwo()">⬅ Back</button>
        <div class="heart-geometry-loader">♥</div>

        <div class="envelope-container" onclick="revealLoveLetters()">
            <div class="envelope-title">always and foreverrrrrrrrrrrrrrrrrrr</div>
            <div class="envelope-sub">  فتااا ااة الميلاددددد اقوى واحلى من عرفتتتتتتتتتتتتت نونه بنونهههههه</div>
            <p style="font-size: 45px;">✉️</p>
            <p style="font-size: 13px; color: #800010; margin-top: 12px; font-weight: bold;">(Enjoyyyyyyyy in your dayyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy)</p>
        </div>

        <div class="letters-grid" id="lettersGrid">
            <div class="mini-card"> افضللل من عرفتتتتتتتتتتتتتتتتتتتتتتتتتتتت                <strong>- رنوووووووووووده</strong>
            </div>
            <div class="mini-card">
                "Ever since our paths crossed, my heart knew exactly where it wanted to stay. Every soft laugh, every inside joke, every piece of forever."
                <strong>- رناتشاااااااااااااااااااا</strong>
            </div>
            <div class="mini-card">اليوم يومششششش<strong>نونهههههههه</strong>
            </div>
            <div class="mini-card">فديت رنوووده صغيرههه<strong>-big loovvveee</strong>
            </div>
        </div>
    </div>

    <script>
        function goToSceneTwo() {
            document.getElementById('scene-one').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('scene-one').style.display = 'none';
                document.getElementById('scene-two').style.display = 'block';
                triggerPinkConfetti();
            }, 800);
        }

        function triggerPinkConfetti() {
            confetti({
                particleCount: 200,
                spread: 90,
                origin: { y: 0.65 },
                colors: ['#de2b67', '#ff71a4', '#ffffff', '#ff1493', '#ffc0cb']
            });
        }

        function openPopupCard() {
            document.getElementById('popupOverlay').style.display = 'flex';
            setTimeout(() => {
                document.getElementById('popupOverlay').classList.add('active');
            }, 10);
            
            const vid = document.getElementById('popupVideo');
            if(vid) vid.play();
            
            triggerPinkConfetti();
        }

        function closePopupCard() {
            document.getElementById('popupOverlay').classList.remove('active');
            setTimeout(() => {
                document.getElementById('popupOverlay').style.display = 'none';
                const vid = document.getElementById('popupVideo');
                if(vid) vid.pause();
            }, 400);
        }

        function goToSceneThree() {
            document.getElementById('scene-two').style.display = 'none';
            document.getElementById('scene-three').style.display = 'block';
            confetti({
                particleCount: 70,
                spread: 80,
                colors: ['#ffffff', '#cd001a']
            });
        }

        function backToSceneTwo() {
            document.getElementById('scene-three').style.display = 'none';
            document.getElementById('scene-two').style.display = 'block';
        }

        function revealLoveLetters() {
            document.getElementById('lettersGrid').classList.add('show');
            confetti({
                particleCount: 140,
                spread: 110,
                origin: { y: 0.75 },
                colors: ['#ffffff', '#ff4d4d', '#cd001a']
            });
        }
    </script>
</body>
</html>
