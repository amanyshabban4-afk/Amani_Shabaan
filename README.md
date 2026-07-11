<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Inner Learning World - Drag & Drop</title>
    <style>
        /* تصميم نظيف، داكن، وبدون مساحات مهدرة */
        body {
            background-color: #1a1a2e;
            color: #e0e0e0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        
        .header-text {
            text-align: center;
            margin-bottom: 20px;
        }
        
        .header-text h2 {
            margin: 0 0 5px 0;
            color: #fca311;
        }
        
        .header-text p {
            margin: 0;
            font-size: 14px;
            color: #a8a8b3;
        }

        /* حاوية السحب والإفلات */
        .game-container {
            display: flex;
            gap: 20px;
            width: 90%;
            max-width: 800px;
        }

        /* البطاقة القابلة للسحب */
        .draggable-card {
            background-color: #16213e;
            border: 2px solid #0f3460;
            border-radius: 8px;
            padding: 15px;
            cursor: grab;
            width: 100%;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
            transition: transform 0.2s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .draggable-card:active {
            cursor: grabbing;
            transform: scale(0.95);
        }

        /* مناطق الإسقاط (الغرف) */
        .drop-zones {
            display: flex;
            gap: 15px;
            width: 100%;
        }

        .drop-zone {
            flex: 1;
            background-color: #1f2937;
            border: 2px dashed #4b5563;
            border-radius: 8px;
            padding: 20px 10px;
            text-align: center;
            transition: background-color 0.3s, border-color 0.3s;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            gap: 5px;
        }

        .drop-zone.drag-over {
            background-color: #374151;
            border-color: #fca311;
        }

        .icon {
            font-size: 24px;
            margin: 0;
        }

        .zone-title {
            font-weight: bold;
            font-size: 16px;
            margin: 0;
        }

        /* رسالة النجاح والأداة المكتسبة */
        .success-message {
            display: none;
            margin-top: 20px;
            background-color: #059669;
            color: white;
            padding: 15px 30px;
            border-radius: 8px;
            text-align: center;
            animation: fadeIn 0.5s ease-in-out;
        }

        .success-message h3 {
            margin: 0 0 5px 0;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(-10px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <div class="header-text">
        <h2>الخطوة 1: تصنيف التحدي</h2>
        <p>اسحب بطاقة السلوك إلى الغرفة الذهنية الصحيحة للبدء في معالجتها.</p>
    </div>

    <div class="game-container">
        <!-- العنصر القابل للسحب -->
        <div style="flex: 1; display: flex; flex-direction: column; gap: 10px;">
            <div class="draggable-card" draggable="true" id="card1">
                <span class="icon">📄</span>
                <span>الموظف يحتاج إلى استخراج أنماط أداء من تقارير سابقة</span>
            </div>
        </div>

        <!-- مناطق الإفلات -->
        <div class="drop-zones">
            <div class="drop-zone" id="analysis-room" data-target="card1">
                <span class="icon">🔍</span>
                <span class="zone-title">غرفة التحليل (Analysis)</span>
                <span style="font-size: 12px; color: #9ca3af;">لرؤية الأنماط</span>
            </div>
            
            <div class="drop-zone" id="feedback-mirror" data-target="wrong">
                <span class="icon">🪞</span>
                <span class="zone-title">مرآة الفيدباك (Mirror)</span>
                <span style="font-size: 12px; color: #9ca3af;">للوعي الذاتي</span>
            </div>
        </div>
    </div>

    <!-- رسالة النجاح -->
    <div class="success-message" id="successBox">
        <h3>✅ إجابة صحيحة!</h3>
        <p>لقد اكتسبت أداة: 🧰 <strong>Analysis Tool</strong></p>
        <p style="font-size: 13px; margin-top: 5px;">أداة التحليل ستساعدك في الخطوات الخمس القادمة لمعالجة القصور.</p>
    </div>

    <script>
        const card = document.getElementById('card1');
        const dropZones = document.querySelectorAll('.drop-zone');
        const successBox = document.getElementById('successBox');

        // أحداث السحب
        card.addEventListener('dragstart', (e) => {
            e.dataTransfer.setData('text/plain', e.target.id);
            setTimeout(() => { e.target.style.opacity = '0.5'; }, 0);
        });

        card.addEventListener('dragend', (e) => {
            e.target.style.opacity = '1';
        });

        // أحداث مناطق الإفلات
        dropZones.forEach(zone => {
            zone.addEventListener('dragover', (e) => {
                e.preventDefault();
                zone.classList.add('drag-over');
            });

            zone.addEventListener('dragleave', () => {
                zone.classList.remove('drag-over');
            });

            zone.addEventListener('drop', (e) => {
                e.preventDefault();
                zone.classList.remove('drag-over');
                
                const draggedId = e.dataTransfer.getData('text/plain');
                
                // التحقق من صحة الإفلات (غرفة التحليل هي الإجابة الصحيحة لهذا السيناريو)
                if (zone.id === 'analysis-room') {
                    zone.appendChild(document.getElementById(draggedId));
                    card.setAttribute('draggable', 'false');
                    card.style.cursor = 'default';
                    card.style.backgroundColor = '#0f3460';
                    
                    // إظهار الحصول على الأداة
                    successBox.style.display = 'block';
                } else {
                    // تأثير الخطأ (اهتزاز بصري)
                    zone.style.borderColor = '#ef4444';
                    setTimeout(() => { zone.style.borderColor = '#4b5563'; }, 500);
                }
            });
        });
    </script>
</body>
</html>
