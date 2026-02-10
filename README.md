# Tomato-pro
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>تشخيص أمراض الطماطم - AI Pro</title>
    <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;900&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary: #00d9ff; 
            --secondary: #7a04eb; 
            --dark-bg: #0a0a16;
            --card-bg: rgba(20, 20, 35, 0.7);
            --text-light: #f0f5ff; 
            --accent: #ff00aa; 
            --success: #00ff9d;
            --danger: #ff0066;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Tajawal', sans-serif; }
        
        body { 
            background-color: var(--dark-bg); 
            background-image: radial-gradient(circle at 10% 20%, rgba(122, 4, 235, 0.1) 0%, transparent 20%), 
                              radial-gradient(circle at 90% 80%, rgba(0, 217, 255, 0.1) 0%, transparent 20%);
            color: var(--text-light); 
            min-height: 100vh; 
            padding: 20px; 
        }

        .container { max-width: 1200px; margin: 0 auto; }
        
        /* Header */
        header { 
            display: flex; justify-content: space-between; align-items: center; 
            padding-bottom: 20px; border-bottom: 1px solid rgba(0,217,255,0.2); 
            margin-bottom: 30px; 
        }
        
        .logo { display: flex; align-items: center; gap: 15px; }
        .logo i { font-size: 2.5rem; color: var(--primary); text-shadow: 0 0 15px var(--primary); }
        .logo h1 { font-size: 1.8rem; font-weight: 800; background: linear-gradient(to right, #fff, var(--primary)); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }

        /* Status Badge */
        .status-badge {
            background: rgba(255,255,255,0.05); padding: 8px 15px; border-radius: 20px;
            font-size: 0.9rem; border: 1px solid rgba(255,255,255,0.1); display: flex; align-items: center; gap: 8px;
        }

        /* Main Layout */
        .main-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 30px; }
        
        /* Cards */
        .glass-card { 
            background: var(--card-bg); 
            backdrop-filter: blur(10px);
            border-radius: 20px; padding: 25px; 
            border: 1px solid rgba(255,255,255,0.08); 
            box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            transition: transform 0.3s ease;
        }
        
        /* Preview Area */
        .media-container { 
            width: 100%; height: 350px; background: #000; border-radius: 15px; 
            margin: 20px 0; overflow: hidden; position: relative; 
            border: 2px dashed rgba(0,217,255,0.3);
            display: flex; align-items: center; justify-content: center;
        }
        
        .media-container.active { border-style: solid; border-color: var(--primary); box-shadow: 0 0 20px rgba(0,217,255,0.1); }
        
        video, img { width: 100%; height: 100%; object-fit: contain; display: none; }
        
        .placeholder { 
            text-align: center; color: rgba(255,255,255,0.4); 
            display: flex; flex-direction: column; align-items: center; gap: 10px;
        }

        /* Controls */
        .control-btns { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
        
        .mode-btn { 
            background: rgba(255,255,255,0.05); padding: 15px; border-radius: 12px; 
            text-align: center; cursor: pointer; border: 1px solid transparent; transition: 0.3s;
        }
        .mode-btn:hover, .mode-btn.active { border-color: var(--primary); background: rgba(0,217,255,0.1); }
        .mode-btn i { font-size: 1.5rem; margin-bottom: 5px; color: var(--primary); }

        .action-btn { 
            width: 100%; padding: 15px; border-radius: 50px; border: none; cursor: pointer; 
            font-weight: 700; font-size: 1rem; margin-top: 10px; transition: 0.3s;
            display: flex; align-items: center; justify-content: center; gap: 10px;
        }
        
        .btn-glow { background: linear-gradient(90deg, var(--secondary), var(--primary)); color: white; box-shadow: 0 4px 15px rgba(0,217,255,0.3); }
        .btn-glow:hover { transform: translateY(-2px); box-shadow: 0 6px 20px rgba(0,217,255,0.5); }
        .btn-glow:disabled { opacity: 0.5; cursor: not-allowed; transform: none; box-shadow: none; }
        
        .btn-outline { background: transparent; border: 1px solid rgba(255,255,255,0.2); color: white; }
        .btn-outline:hover { background: rgba(255,255,255,0.05); }

        /* Results Styles */
        .result-item { margin-bottom: 15px; }
        .bar-container { background: rgba(255,255,255,0.1); height: 10px; border-radius: 5px; overflow: hidden; margin-top: 5px; }
        .bar-fill { height: 100%; width: 0%; background: linear-gradient(90deg, var(--primary), var(--accent)); transition: width 0.8s ease; }
        .result-header { display: flex; justify-content: space-between; font-size: 0.9rem; margin-bottom: 3px; }

        .info-box {
            background: rgba(122, 4, 235, 0.1); border: 1px solid var(--secondary);
            border-radius: 10px; padding: 15px; margin-top: 20px; display: none;
        }
        .info-box h4 { color: var(--primary); margin-bottom: 10px; display: flex; align-items: center; gap: 10px; }

        /* Responsive */
        @media (max-width: 768px) {
            .main-grid { grid-template-columns: 1fr; }
            header { flex-direction: column; gap: 15px; text-align: center; }
            .logo { flex-direction: column; }
        }

        /* Utility */
        .hidden { display: none !important; }
        .loader { width: 18px; height: 18px; border: 2px solid #fff; border-bottom-color: transparent; border-radius: 50%; display: inline-block; animation: rotation 1s linear infinite; }
        @keyframes rotation { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body>

<div class="container">
    <header>
        <div class="logo">
            <i class="fas fa-leaf"></i>
            <div>
                <h1>طماطم AI</h1>
                <p style="color: rgba(255,255,255,0.5); font-size: 0.9rem;">نظام التشخيص الذكي للأمراض</p>
            </div>
        </div>
        <div class="status-badge">
            <span id="model-status-icon">🟠</span>
            <span id="model-status-text">جاري تحميل النموذج...</span>
        </div>
    </header>

    <div class="main-grid">
        <div class="glass-card">
            <h3 style="margin-bottom: 20px; border-right: 3px solid var(--primary); padding-right: 10px;">
                1. مصدر الصورة
            </h3>
            
            <div class="control-btns">
                <div class="mode-btn" onclick="openCamera()" id="btn-cam">
                    <i class="fas fa-camera"></i>
                    <div>الكاميرا</div>
                </div>
                <div class="mode-btn" onclick="document.getElementById('file-upload').click()" id="btn-upload">
                    <i class="fas fa-upload"></i>
                    <div>رفع صورة</div>
                </div>
            </div>
            <input type="file" id="file-upload" accept="image/*" class="hidden" onchange="handleFileUpload(this)">

            <div class="media-container" id="media-box">
                <div class="placeholder" id="placeholder">
                    <i class="fas fa-image" style="font-size: 3rem; opacity: 0.5;"></i>
                    <p>اختر طريقة الإدخال لعرض الصورة هنا</p>
                </div>
                <video id="webcam" autoplay playsinline></video>
                <img id="image-preview" alt="Preview">
            </div>

            <div style="display: flex; gap: 10px;">
                <button class="action-btn btn-glow" id="predict-btn" onclick="predict()" disabled>
                    <i class="fas fa-wand-magic-sparkles"></i> تشخيص المرض
                </button>
                <button class="action-btn btn-outline" onclick="resetApp()" style="width: auto;">
                    <i class="fas fa-undo"></i>
                </button>
            </div>
        </div>

        <div class="glass-card">
            <h3 style="margin-bottom: 20px; border-right: 3px solid var(--secondary); padding-right: 10px;">
                2. تقرير التحليل
            </h3>

            <div id="loading-spinner" style="text-align: center; display: none; padding: 40px;">
                <div class="loader" style="width: 40px; height: 40px; border-width: 4px; border-color: var(--primary); border-bottom-color: transparent;"></div>
                <p style="margin-top: 15px; color: var(--text-light);">جاري تحليل الأوراق...</p>
            </div>

            <div id="results-content">
                <div style="text-align: center; padding: 40px; color: rgba(255,255,255,0.3);">
                    <i class="fas fa-chart-bar" style="font-size: 4rem; margin-bottom: 15px;"></i>
                    <p>ستظهر النتائج هنا بعد التحليل</p>
                </div>
            </div>

            <div id="disease-details" class="info-box">
                <h4 id="d-name"><i class="fas fa-virus"></i> اسم المرض</h4>
                <p id="d-desc" style="font-size: 0.9rem; color: #ddd; margin-bottom: 10px;"></p>
                <div style="background: rgba(0,0,0,0.2); padding: 10px; border-radius: 5px;">
                    <strong style="color: var(--success); font-size: 0.85rem;">💡 العلاج المقترح:</strong>
                    <p id="d-treat" style="font-size: 0.85rem; margin-top: 5px;"></p>
                </div>
            </div>
        </div>
    </div>

    <footer style="text-align: center; margin-top: 50px; color: rgba(255,255,255,0.3); font-size: 0.8rem;">
        Powered by Teachable Machine & TensorFlow.js
    </footer>
</div>

<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>

<script>
    // --- إعدادات النموذج ---
    const URL = "https://teachablemachine.withgoogle.com/models/ZyT9_W2BT/";
    let model, maxPredictions;
    let webcamStream = null;

    // --- قاعدة بيانات المعلومات (مطابقة تماماً لأسماء الكلاسات في الصورة) ---
    // تم نسخ المفاتيح حرفياً من السكرين شوت (بما في ذلك الأخطاء الإملائية والمسافات)
    const diseaseDB = {
        "bacterial spot": {
            ar: "التبقع البكتيري",
            desc: "
1. استخدام مبيدات بكتيرية نحاسية: رش النباتات بمبيدات تحتوي على مركبات النحاس مثل أوكسي كلورور النحاس أو هيدروكسيد النحاس، والتي تعمل على وقف انتشار البكتيريا عند استخدامها مبكراً وبشروع وقائي.
2. الممارسات الزراعية الصحية: إزالة الأجزاء المصابة والأوراق والسيقان المريضة والتخلص منها بعيداً عن الحقل أو حرقها لمنع انتشار العدوى.
3. تناوب المحاصيل: عدم زراعة الطماطم أو المحاصيل العائلة الباذنجانية (مثل البطاطس والفلفل) في نفس التربة لمدة 3 سنوات على الأقل لتقليل مصدر البكتيريا في التربة.
4. استخدام بذور وبادرات سليمة: التأكد من خلو البذور والشتلات من الأمراض، ويفضل استخدام بذور معتمدة أو معقمة.
5. الري السليم: تجنب الري العلوي (الرشاشي) الذي يبلل الأوراق ويساعد على انتشار البكتيريا، والاعتماد على أنظمة الري بالتنقيط أو الري في قاعدة النبات.
6. تهوية النباتات: ترك مسافات مناسبة بين النباتات لتحسين دوران الهواء وتقليل الرطوبة حول الأوراق، مما يحد من البيئة المثلى للبكتيريا.
7. التسميد المتوازن: تجديد التسميد الزائد بالنيتروجين الذي يشجع على نمو أوراق غضة سهلة الاختراق، والاعتماد على تسميد متوازن يعزز صحة النبات.
8. استخدام مستخلصات نباتية طبيعية: كإجراء مكمل، يمكن رش مستخلصات مثل مستخلص الثوم أو مستخلص الشيح التي لها خصائص مضادة للميكروبات.
9. تعقيم الأدوات: تطهير أدوات التقليم وغيرها بمطهر (كالكحول أو مبيض مخفف) قبل الانتقال من نبات لآخر، خاصة عند إزالة الأجزاء المصابة.
10. الحراثة العميقة: حراثة بقايا المحصول السابق بعد الحصاد بعمق لتسريع تحللها والقضاء على مصدر محتمل للبكتيريا.
11. استخدام الأصناف المقاومة: عند التخطيط للزراعة، اختيار أصناف الطماطم التي تتحمل أو تقاوم الأمراض البكتيرية إن وجدت.
12. التحكم في الأعشاب الضارة: إزالة الأعشاب، خاصة تلك التي تنتمي للعائلة الباذنجانية، لأنها قد تكون عوائل للبكتيريا.

ملاحظة مهمة: تعتبر الأمراض البكتيرية صعبة العلاج، لذا الوقاية والممارسات الزراعية الجيدة هي أساس المكافحة. يجب البدء بالعلاج عند أولى علامات الإصابة، كما أن الجمع بين عدة إجراءات معاً يعطي أفضل النتائج.",
            treat: "استخدم المركبات النحاسية، تجنب الري بالرش، تخلص من الأجزاء المصابة."
        },
        "Early blight": {
            ar: "اللفحة المبكرة",
            desc: "
1. استخدام مبيدات الفطريات الوقائية والعلاجية: الرش بمبيدات فطرية فعالة مثل مبيدات مجموعة الـStrobilurins (مثل أزوكسيستروبين) أو مبيدات مجموعة التريازول (مثل ديفينوكونازول أو تيبوكونازول)، مع التركيز على البدء قبل ظهور المرض في الظروف الملائمة له (دافئ ورطب).
2. تناوب المحاصيل الطويل: عدم زراعة الطماطم أو أي محاصيل عائلة الباذنجانيات (مثل البطاطس والفلفل والباذنجان) في نفس الأرض لمدة 3 إلى 4 سنوات على الأقل لتقليل تركيز أبواغ الفطر في التربة.
3. الإزالة والتدمير الفوري للأجزاء المصابة: إزالة الأوراق والسيقان والأثمار التي تظهر عليها أعراض المرض (بقع مستديرة ذات حلقات متداخلة مثل "عين الهدف") وإخراجها من الحقل وحرقها أو دفنها بعمق.
4. الري السليم وتجنب الرطوبة على الأوراق: استخدام الري بالتنقيط أو الري السطحي في الصباح الباكر لتجنب ابتلال الأوراق وتقليل فترات الندى التي يحتاجها الفطر للإنبات والعدوى.
5. تهوية جيدة للزراعة: ترك مسافات مناسبة بين النباتات وضبط نظام التدعيم (التسلق) لتحسين دوران الهواء وتقليل الرطوبة النسبية حول الأوراق.
6. التسميد المتوازن وخاصة البوتاسيوم: تجنب زيادة التسميد النيتروجيني الذي يجعل النباتات غضة وأكثر عرضة، مع ضمان تسميد كافٍ بالبوتاسيوم الذي يقوي جدران الخلايا ويزيد من مقاومة النبات.
7. استخدام بذور معتمدة وخالية من الأمراض: شراء بذور من مصادر موثوقة، ويمكن نقع البذور في ماء دافئ (حوالي 50 مئوية) لمدة 25 دقيقة أو معالجتها بمبيدات فطرية مخصصة للبذور لقتل الأبواغ العالقة.
8. تعقيم الأدوات: تطهير أدوات التقليم بمطهر (كحول 70% أو محلول مبيض مخفف 1:9) بعد كل استخدام على نبات مصاب لمنع نقل العدوى ميكانيكياً.
9. استخدام المهاد (التغطية): وضع غطاء عضوي (مثل القش النظيف) أو بلاستيكي على سطح التربة تحت النباتات لمنع تناثر تربة محتوية على أبواغ الفطر على الأوراق السفلية أثناء الري أو المطر.
10. الحرث العميق وتحسين صرف التربة: حراثة بقايا المحاصيل المصابة بعد الحصاد بعمق لتسريع تحللها، وضمان تصريف جيد للمياه لعدم تشبع التربة.
11. الرش بالمستخلصات أو البدائل الطبيعية: كإجراء تكميلي، يمكن استخدام رشاشات تحتوي على مستخلصات نباتية (مثل مستخلص بذور الجريب فروت) أو بيكربونات البوتاسيوم أو الزيوت النباتية (زيت النيم) التي لها خصائص مضادة للفطريات.
12. استخدام الأصناف المقاومة أو المتحملة: عند التخطيط للزراعة، اختيار أصناف الطماطم التي تحمل صفة المقاومة لمرض اللفحة المبكرة، وهو الحل الأكثر فعالية على المدى الطويل.",
            treat: "إزالة الأوراق المصابة، استخدام مبيدات المانكوزيب، وتحسين التهوية."
        },
        "late blight": {
            ar: "اللفحة المتأخرة",
            desc: "بقع كبيرة غير منتظمة بنية أو سوداء تبدو كأنها محروقة، تظهر في الجو البارد والرطب.",
            treat: "مرض خطير جداً. استخدم مبيدات فطرية متخصصة فوراً وازل النباتات المصابة."
        },
        "leaf mold": {
            ar: "عفن الأوراق",
            desc: "بقع صفراء باهتة على السطح العلوي، يقابلها نمو عفني بني مخملي في الأسفل.",
            treat: "تقليل الرطوبة في البيوت المحمية هو الحل الأهم، مع استخدام المبيدات."
        },
        "septoria leaf spot": {
            ar: "تبقع الأوراق السبتوري",
            desc: "بقع دائرية صغيرة عديدة بمركز رمادي/أبيض وحافة داكنة.",
            treat: "التخلص من بقايا المحصول السابق، واستخدام مبيدات وقائية."
        },
        // انتبه: تم نسخ الاسم التالي كما هو مكتوب في النموذج الخاص بك (يحتوي خطأ إملائي tow spottel)
        "spider mites tow spottel": {
            ar: "العنكبوت الأحمر (الحلم)",
            desc: "نقاط صفراء دقيقة جداً (تنميش) على الأوراق، مع وجود خيوط عنكبوتية عند الإصابة الشديدة.",
            treat: "استخدم مبيدات العناكب (Acaricides) أو الزيوت الصيفية، ورش النبات بالماء."
        },
        "Target spot": {
            ar: "التبقع الهدفي",
            desc: "بقع بنية داكنة ذات حلقات دائرية تشبه الهدف، تصيب الأوراق والسيقان.",
            treat: "تحسين تدفق الهواء بين النباتات واستخدام مبيدات الفطريات."
        },
        "mosaic virus": {
            ar: "فيروس الموزاييك",
            desc: "تظهر الأوراق مبرقشة (أخضر فاتح وداكن) ومشوهة، مع تقزم النبات.",
            treat: "لا يوجد علاج كيميائي. احرق النباتات المصابة وعقم الأدوات لمنع الانتشار."
        },
        "yellow leaf curl virus": {
            ar: "فيروس تجعد الأوراق الأصفر",
            desc: "تجعد الأوراق للأعلى (شكل الملعقة)، اصفرار الحواف، تقزم شديد، وتساقط الأزهار.",
            treat: "كافح الذبابة البيضاء التي تنقل الفيروس، واستخدم أصناف مقاومة."
        }
    };

    // --- تهيئة الصفحة ---
    window.onload = init;

    async function init() {
        try {
            const modelURL = URL + "model.json";
            const metadataURL = URL + "metadata.json";
            model = await tmImage.load(modelURL, metadataURL);
            maxPredictions = model.getTotalClasses();
            
            // تحديث واجهة المستخدم
            document.getElementById("model-status-text").innerText = "النموذج جاهز";
            document.getElementById("model-status-icon").innerText = "🟢";
            console.log("Model Loaded. Classes found:", model.getClassLabels());
        } catch (e) {
            document.getElementById("model-status-text").innerText = "خطأ في الاتصال!";
            document.getElementById("model-status-icon").innerText = "🔴";
            alert("فشل تحميل النموذج. يرجى التحقق من اتصال الإنترنت.");
        }
    }

    // --- وظائف الكاميرا والصور ---
    function stopWebcam() {
        if (webcamStream) {
            webcamStream.getTracks().forEach(track => track.stop());
            webcamStream = null;
        }
        document.getElementById('webcam').style.display = 'none';
    }

    async function openCamera() {
        stopWebcam(); 
        const video = document.getElementById('webcam');
        const img = document.getElementById('image-preview');
        const placeholder = document.getElementById('placeholder');
        const mediaBox = document.getElementById('media-box');

        try {
            webcamStream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment" } });
            video.srcObject = webcamStream;
            video.style.display = 'block';
            img.style.display = 'none';
            placeholder.style.display = 'none';
            mediaBox.classList.add('active');
            
            document.getElementById('predict-btn').disabled = false;
            document.getElementById('btn-cam').classList.add('active');
            document.getElementById('btn-upload').classList.remove('active');
        } catch (err) {
            alert("لا يمكن الوصول للكاميرا. تأكد من السماح بالصلاحيات.");
        }
    }

    function handleFileUpload(input) {
        if (input.files && input.files[0]) {
            stopWebcam();
            const reader = new FileReader();
            
            reader.onload = function(e) {
                const img = document.getElementById('image-preview');
                img.src = e.target.result;
                img.style.display = 'block';
                document.getElementById('webcam').style.display = 'none';
                document.getElementById('placeholder').style.display = 'none';
                document.getElementById('media-box').classList.add('active');
                
                document.getElementById('predict-btn').disabled = false;
                document.getElementById('btn-upload').classList.add('active');
                document.getElementById('btn-cam').classList.remove('active');
            };
            
            reader.readAsDataURL(input.files[0]);
        }
    }

    // --- عملية التحليل (الذكاء الاصطناعي) ---
    async function predict() {
        if (!model) return;

        document.getElementById('results-content').style.display = 'none';
        document.getElementById('loading-spinner').style.display = 'block';
        document.getElementById('disease-details').style.display = 'none';

        let imageElement;
        const video = document.getElementById('webcam');
        const img = document.getElementById('image-preview');

        if (video.style.display === 'block') {
            imageElement = video;
        } else {
            imageElement = img;
        }

        setTimeout(async () => {
            const prediction = await model.predict(imageElement);
            
            // ترتيب النتائج
            prediction.sort((a, b) => b.probability - a.probability);
            
            displayResults(prediction);
            
            document.getElementById('loading-spinner').style.display = 'none';
            document.getElementById('results-content').style.display = 'block';
        }, 600);
    }

    function displayResults(predictions) {
        const container = document.getElementById('results-content');
        container.innerHTML = ""; 

        // عرض أعلى 3 نتائج
        for (let i = 0; i < Math.min(3, predictions.length); i++) {
            const className = predictions[i].className;
            const probability = (predictions[i].probability * 100).toFixed(1);
            
            // البحث عن الاسم العربي
            const info = diseaseDB[className] || { ar: className }; 
            const displayName = info.ar;

            const div = document.createElement('div');
            div.className = 'result-item';
            div.innerHTML = `
                <div class="result-header">
                    <span>${displayName}</span>
                    <span>${probability}%</span>
                </div>
                <div class="bar-container">
                    <div class="bar-fill" style="width: ${probability}%; background: ${i === 0 ? 'linear-gradient(90deg, var(--primary), var(--secondary))' : '#555'};"></div>
                </div>
            `;
            container.appendChild(div);
        }

        // تفاصيل المرض (النتيجة الأولى)
        const topPrediction = predictions[0];
        const topClass = topPrediction.className;
        
        if (diseaseDB[topClass] && topPrediction.probability > 0.4) {
            const details = document.getElementById('disease-details');
            document.getElementById('d-name').innerHTML = `<i class="fas fa-notes-medical"></i> ${diseaseDB[topClass].ar}`;
            document.getElementById('d-desc').innerText = diseaseDB[topClass].desc;
            document.getElementById('d-treat').innerText = diseaseDB[topClass].treat;
            details.style.display = 'block';
        } else if (topPrediction.probability > 0.4) {
            // في حال تم التعرف على مرض غير موجود في القائمة
            const details = document.getElementById('disease-details');
            document.getElementById('d-name').innerText = topClass;
            document.getElementById('d-desc').innerText = "تم التعرف على هذا التصنيف، لكن لا توجد بيانات مسجلة له.";
            document.getElementById('d-treat').innerText = "";
            details.style.display = 'block';
        }
    }

    function resetApp() {
        stopWebcam();
        document.getElementById('image-preview').style.display = 'none';
        document.getElementById('image-preview').src = "";
        document.getElementById('placeholder').style.display = 'flex';
        document.getElementById('media-box').classList.remove('active');
        document.getElementById('results-content').innerHTML = `
            <div style="text-align: center; padding: 40px; color: rgba(255,255,255,0.3);">
                <i class="fas fa-chart-bar" style="font-size: 4rem; margin-bottom: 15px;"></i>
                <p>ستظهر النتائج هنا بعد التحليل</p>
            </div>
        `;
        document.getElementById('disease-details').style.display = 'none';
        document.getElementById('predict-btn').disabled = true;
        document.getElementById('btn-cam').classList.remove('active');
        document.getElementById('btn-upload').classList.remove('active');
        document.getElementById('file-upload').value = "";
    }
</script>

</body>
</html>
