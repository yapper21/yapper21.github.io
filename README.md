# yapper21.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Anniversary</title>
    <meta name="description" content="Happy anniversary message">
    
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Outfit:wght@300;400;500&display=swap" rel="stylesheet">
    
    <style>
        :root {
            /* Pastel Pink Palette */
            --page-bg-start: #ffe4e8;
            --page-bg-end: #ffc4d0;
            --card-bg: rgba(255, 255, 255, 0.45);
            --card-border: rgba(255, 255, 255, 0.6);
            --text-dark: #5a3d45;
            --accent: #d86c81;
            --heart-color: #ff8ca3;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            background: linear-gradient(135deg, var(--page-bg-start) 0%, var(--page-bg-end) 100%);
            font-family: 'Outfit', sans-serif;
            color: var(--text-dark);
            overflow-x: hidden;
            padding: 20px;
        }

        /* Glassmorphism Card Container */
        .container {
            max-width: 700px;
            width: 100%;
            padding: 3rem;
            background: var(--card-bg);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-radius: 24px;
            border: 1px solid var(--card-border);
            box-shadow: 0 10px 40px rgba(216, 108, 129, 0.15);
            text-align: center;
            position: relative;
            z-index: 10;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .container:hover {
            transform: translateY(-2px);
            box-shadow: 0 15px 50px rgba(216, 108, 129, 0.2);
        }

        h1 {
            font-family: 'Dancing Script', cursive;
            font-size: 3.8rem;
            color: var(--accent);
            margin-bottom: 2rem;
            line-height: 1.2;
            text-shadow: 2px 2px 4px rgba(255, 255, 255, 0.6);
        }

        .message {
            font-size: 1.2rem;
            line-height: 1.9;
            font-weight: 400;
            position: relative;
            color: #4a333a;
        }

        .message p {
            margin: 0;
        }

        /* Decorative hearts layer */
        .hearts-container {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            pointer-events: none;
            z-index: 1;
        }

        .heart {
            position: absolute;
            color: var(--heart-color);
            opacity: 0.6;
            animation: float 6s ease-in-out infinite;
            filter: drop-shadow(0 0 5px rgba(255, 140, 163, 0.4));
        }

        @keyframes float {
            0% {
                transform: translateY(100vh) scale(0) rotate(0deg);
                opacity: 0;
            }
            15% {
                opacity: 0.7;
            }
            85% {
                opacity: 0.7;
            }
            100% {
                transform: translateY(-20vh) scale(1) rotate(360deg);
                opacity: 0;
            }
        }

        /* Translate Section Styling */
        .translate-wrapper {
            margin-top: 2.5rem;
            padding-top: 2rem;
            border-top: 1px dashed rgba(216, 108, 129, 0.3);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1rem;
        }

        .translate-label {
            font-weight: 500;
            color: var(--accent);
            font-size: 1.05rem;
            letter-spacing: 0.5px;
        }

        /* Hide the Google top banner and branding */
        .skiptranslate iframe.goog-te-banner-frame {
            display: none !important;
        }
        body {
            top: 0px !important; 
        }
        #goog-gt-tt {
            display: none !important;
        }
        
        .goog-te-gadget {
            font-family: 'Outfit', sans-serif !important;
            color: transparent !important; /* Hides the "Powered by Google" text */
        }

        .goog-te-gadget .goog-te-combo {
            padding: 10px 20px;
            border-radius: 30px;
            border: 2px solid rgba(216, 108, 129, 0.3);
            background: rgba(255, 255, 255, 0.8);
            color: var(--text-dark);
            font-family: 'Outfit', sans-serif;
            font-size: 1rem;
            outline: none;
            cursor: pointer;
            transition: all 0.3s ease;
            appearance: none;
            -webkit-appearance: none;
            padding-right: 40px;
            background-image: url("data:image/svg+xml;charset=US-ASCII,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%22292.4%22%20height%3D%22292.4%22%3E%3Cpath%20fill%3D%22%23d86c81%22%20d%3D%22M287%2069.4a17.6%2017.6%200%200%200-13-5.4H18.4c-5%200-9.3%201.8-12.9%205.4A17.6%2017.6%200%200%200%200%2082.2c0%205%201.8%209.3%205.4%2012.9l128%20127.9c3.6%203.6%207.8%205.4%2012.8%205.4s9.2-1.8%2012.8-5.4L287%2095c3.5-3.5%205.4-7.8%205.4-12.8%200-5-1.9-9.2-5.5-12.8z%22%2F%3E%3C%2Fsvg%3E");
            background-repeat: no-repeat;
            background-position: right 15px top 50%;
            background-size: 12px auto;
        }

        .goog-te-gadget .goog-te-combo:hover, .goog-te-gadget .goog-te-combo:focus {
            background-color: white;
            border-color: rgba(216, 108, 129, 0.6);
            box-shadow: 0 4px 15px rgba(216, 108, 129, 0.15);
        }

        /* Responsive */
        @media (max-width: 600px) {
            .container {
                padding: 2rem 1.5rem;
            }
            h1 {
                font-size: 2.8rem;
            }
            .message {
                font-size: 1.05rem;
            }
        }
    </style>
</head>
<body>
    <!-- Background Hearts Animation Container -->
    <div class="hearts-container" id="hearts"></div>

    <div class="container">
        <h1>Happy Anniversary</h1>
        
        <div class="message">
            <p>Happy anniversary to the love of my life. Been an year together as a halal couple wasn't easy for any of us but we made it to here and we'll make it to eternity to InshAllah. This year was a bumpy road with our career building years rushing us into a pandemic chaos but you staying by my side through all the dusts and greys through out this year meant all it was supposed to mean to me and i hope we can be each other's support till all our hair turn grey and all our belongings come to an end and may iur love flourishes in upcoming days and we never get to see each other's bad days but always the ones on which we can laugh together, create our own world with building blocks of love and support</p>
        </div>
        
        <div class="translate-wrapper">
            <span class="translate-label">Read in another language:</span>
            <!-- Google Translate Element -->
            <div id="google_translate_element"></div>
        </div>
    </div>

    <!-- Google Translate Scripts -->
    <script type="text/javascript">
        function googleTranslateElementInit() {
            new google.translate.TranslateElement({
                pageLanguage: 'en',
                layout: google.translate.TranslateElement.InlineLayout.SIMPLE,
                autoDisplay: false
            }, 'google_translate_element');
        }
    </script>
    <script type="text/javascript" src="https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

    <!-- Micro-animations Script -->
    <script>
        // Function to create floating hearts
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤'; // Can use other symbols like 💖 or ✨
            
            // Randomize position, size, and animation duration
            const leftPos = Math.random() * 100;
            const animDuration = Math.random() * 4 + 5; // betweeen 5s and 9s
            const opacity = Math.random() * 0.4 + 0.3; // between 0.3 and 0.7
            const size = Math.random() * 1.5 + 0.5; // between 0.5rem and 2rem
            
            heart.style.left = leftPos + 'vw';
            heart.style.animationDuration = animDuration + 's';
            heart.style.opacity = opacity;
            heart.style.fontSize = size + 'rem';
            
            document.getElementById('hearts').appendChild(heart);
            
            // Remove the heart from DOM after it floats up to prevent memory leaks
            setTimeout(() => {
                heart.remove();
            }, animDuration * 1000);
        }

        // Generate hearts continuously
        setInterval(createHeart, 500);
        
        // Spawn some initial hearts instantly
        for(let i=0; i<8; i++) {
            setTimeout(createHeart, Math.random() * 2000);
        }
    </script>
</body>
</html>
