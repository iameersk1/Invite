<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
    <title>A Special Message ❤️</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        * { 
            box-sizing: border-box; 
            touch-action: none; 
        }
        
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background: linear-gradient(180deg, #ffafbd 0%, #ffc3a0 100%);
            font-family: 'Cairo', sans-serif;
            overflow: hidden;
            text-align: center;
            min-width: 320px; /* Prevent content being cut off on small screens */
        }

        #main-content {
            background: rgba(255, 255, 255, 0.95);
            padding: 25px;
            border-radius: 30px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            width: 90%;
            max-width: 380px;
            min-height: 500px;
            z-index: 10;
            position: relative;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .fountain-icon { 
            font-size: 45px; 
            margin-bottom: 5px; 
        }
        h1 { 
            color: #d81b60; 
            font-size: 1.3rem; 
            margin: 8px 0; 
            line-height: 1.4; 
        }
        p { 
            font-size: 1rem; 
            color: #555; 
            margin: 10px 0; 
        }

        /* YES button */
        #yesBtn {
            background-color: #ff4d6d;
            color: white;
            border: none;
            padding: 16px 20px;
            font-size: 1.3rem;
            font-weight: bold;
            border-radius: 50px;
            cursor: pointer;
            width: 100%;
            box-shadow: 0 6px 20px rgba(255, 77, 109, 0.4);
            touch-action: auto;
        }

        /* Movement zone for NO button */
        .btn-container {
            position: relative;
            width: 100%;
            height: 200px;
            margin-top: 15px;
            overflow: hidden;
        }

        #noBtn {
            position: absolute;
            left: 50%;
            top: 50%;
            transform: translate(-50%, -50%);
            background-color: #fce4ec;
            color: #d81b60;
            border: 2px solid #ff4d6d;
            padding: 8px 20px;
            font-size: 0.9rem;
            border-radius: 50px;
            font-weight: bold;
            transition: all 0.2s ease;
            z-index: 5;
        }

        .no-select { 
            -webkit-user-select: none; 
            user-select: none; 
        }
    </style>
</head>

<body class="no-select">

    <div id="main-content">
        <div>
            <div class="fountain-icon">⛲️</div>
            <h1>Hey Amjad❤️</h1>

            <p>
                Will you be my Valentine?<br>
                هل تقبلين أن تكوني الفالنتاين الخاص بي؟
            </p>
        </div>

        <button id="yesBtn" onclick="redirectToWhatsApp()">YES! / نعم</button>
        
        <div class="btn-container" id="movementZone">
            <button id="noBtn" 
                    onmouseover="moveButton()" 
                    ontouchstart="moveButton()" 
                    onclick="moveButton(event)">
                No / لا
            </button>
        </div>
    </div>

    <script>
        function moveButton(e) {
            if (e) e.preventDefault();

            const noBtn = document.getElementById('noBtn');
            const container = document.getElementById('movementZone');
            
            const maxX = container.clientWidth - noBtn.offsetWidth;
            const maxY = container.clientHeight - noBtn.offsetHeight;
            
            const randomX = Math.floor(Math.random() * maxX);
            const randomY = Math.floor(Math.random() * maxY);
            
            noBtn.style.left = randomX + 'px';
            noBtn.style.top = randomY + 'px';
            noBtn.style.transition = "all 0.2s ease";  // Smooth movement
        }

        function redirectToWhatsApp() {
            window.location.href = "https://wa.me/966572765378?text=I%20accept!%20See%20you%20at%20the%20fountain%20❤️";
        }
    </script>

</body>
</html>
