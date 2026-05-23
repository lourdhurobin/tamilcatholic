<!DOCTYPE html>
<html lang="ta">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Voice of Tradition - பாரம்பரியத்தின் குரல்</title>
    <!-- Google Fonts for Traditional Serif Style -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@500;700&family=Noto+Serif+Tamil:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        /* Global Styles & Traditional Background */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            scroll-behavior: smooth;
        }

        body {
            font-family: 'Noto Serif Tamil', serif;
            color: #332211;
            line-height: 1.8;
            /* Traditional subtle parchment/damask background texture */
            background-color: #f5efe6;
            background-image: url('https://www.transparenttextures.com/patterns/cream-paper.png');
        }

        /* Header & Hero Banner */
        header {
            background: linear-gradient(rgba(44, 4, 4, 0.85), rgba(44, 4, 4, 0.95)), 
                        url('https://images.unsplash.com/photo-1548625361-155defe219f7?q=80&w=1200') no-repeat center center/cover;
            color: #d4af37; /* Gold */
            text-align: center;
            padding: 60px 20px;
            border-bottom: 4px solid #d4af37;
        }

        header h1 {
            font-family: 'Cinzel', serif;
            font-size: 3rem;
            letter-spacing: 2px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.6);
        }

        header p {
            font-size: 1.2rem;
            margin-top: 10px;
            font-style: italic;
            color: #f0e6d2;
        }

        /* Sticky Navigation Bar */
        nav {
            background-color: #4a0e17; /* Deep Traditional Catholic Crimson */
            position: sticky;
            top: 0;
            z-index: 1000;
            border-bottom: 2px solid #d4af37;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
        }

        nav ul li {
            margin: 0 5px;
        }

        nav ul li a {
            display: block;
            padding: 15px 20px;
            color: #f0e6d2;
            text-decoration: none;
            font-weight: bold;
            font-size: 1.05rem;
            transition: all 0.3s ease;
        }

        nav ul li a:hover {
            color: #d4af37;
            background-color: #31080e;
        }

        /* Content Sections */
        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 20px;
        }

        section {
            padding: 80px 40px 40px 40px;
            margin: 20px 0;
            background: rgba(255, 255, 255, 0.75);
            border-radius: 8px;
            border: 1px solid #e0d5c1;
            box-shadow: 0 2px 5px rgba(0,0,0,0.05);
        }

        section h2 {
            font-family: 'Cinzel', 'Noto Serif Tamil', serif;
            color: #4a0e17;
            border-bottom: 2px solid #d4af37;
            padding-bottom: 10px;
            margin-bottom: 20px;
            font-size: 2rem;
        }

        .latin-quote {
            font-style: italic;
            color: #7a6348;
            margin-bottom: 15px;
            font-size: 0.95rem;
        }

        /* Footer */
        footer {
            background-color: #2c0404;
            color: #baa385;
            text-align: center;
            padding: 30px 20px;
            margin-top: 50px;
            border-top: 3px solid #d4af37;
            font-size: 0.9rem;
        }

        /* Responsive adjustments */
        @media (max-width: 768px) {
            header h1 { font-size: 2rem; }
            nav ul { flex-direction: column; text-align: center; }
            nav ul li a { padding: 10px; }
            section { padding: 60px 20px 20px 20px; }
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <h1>VOICE OF TRADITION</h1>
        <p>பாரம்பரியத்தின் குரல் — கத்தோலிக்க விசுவாசத்தின் தூண்</p>
    </header>

    <!-- Page Bar / Navigation -->
    <nav>
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#our-lord">Our Lord</a></li>
            <li><a href="#our-lady">Our Lady</a></li>
            <li><a href="#saints">Lives of Saints</a></li>
            <li><a href="#sermons">Sermons</a></li>
        </ul>
    </nav>

    <!-- Main Content -->
    <div class="container">

        <!-- Home Section -->
        <section id="home">
            <h2>முகப்பு (Home)</h2>
            <p class="latin-quote">"Christus Vincit, Christus Regnat, Christus Imperat."</p>
            <p>வரவேற்கிறோம்! தூய கத்தோலிக்க திருச்சபையின் பாரம்பரிய விசுவாசம், திருவழிபாடுகள் மற்றும் புனிதர்களின் வழிகாட்டுதல்களைப் போற்றிப் பாதுகாக்கவும், அதனைத் தமிழ் மக்களுக்குக் கொண்டு சேர்க்கவும் இந்த தளம் உருவாக்கப்பட்டுள்ளது.</p>
            <p>Welcome to Voice of Tradition. Dedicated to preserving and promoting the traditional Catholic faith, timeless liturgy, and unchanging truths of the Holy Church in the Tamil language.</p>
        </section>

        <!-- Our Lord Section -->
        <section id="our-lord">
            <h2>நம் ஆண்டவர் (Our Lord)</h2>
            <p class="latin-quote">"Ego sum via, et veritas, et vita."</p>
            <p>நம் ஆண்டவராகிய இயேசு கிறிஸ்துவின் திருஇருதயம் மற்றும் அவரது சிலுவைப் பலியின் மேன்மைகளை தியானிப்போம். உலக மீட்பரின் போதனைகளும், நற்கருணை நாதரின் எல்லையற்ற அன்பும் நம்மை வழிநடத்துவதாக.</p>
        </section>

        <!-- Our Lady Section -->
        <section id="our-lady">
            <h2>நம் அன்னை (Our Lady)</h2>
            <p class="latin-quote">"Ave Maria, gratia plena, Dominus tecum."</p>
            <p>தேவ மாதாவும், ஜெபமாலை அன்னையுமான தூய கன்னி மரியாளின் பரிந்துரை நமக்குக் கேடயமாக அமைகிறது. பாரம்பரிய கத்தோலிக்க பக்திமுயற்சிகளில் அன்னையின் ஜெபமாலைக்கு மிக முக்கிய இடமுண்டு.</p>
        </section>

        <!-- Lives of Saints Section -->
        <section id="saints">
            <h2>புனிதர்களின் வரலாறு (Lives of Saints)</h2>
            <p class="latin-quote">"Laudate Dominum in sanctis eius."</p>
            <p>விசுவாசத்திற்காகத் தங்கள் உயிரைத் தியாகம் செய்த மறைசாட்சிகள் மற்றும் புனிதர்களின் தூய்மையான வாழ்வு நமக்கு முன்மாதிரி. அசிசியின் தூய பிரான்சிஸ்கோ, அர்சியின் தூய வியான்னி, தூய பிரான்சிஸ் சாவேரியார் போன்ற புனிதர்களின் வழியைப் பின்பற்றுவோம்.</p>
        </section>

        <!-- Sermons Section -->
        <section id="sermons">
            <h2>மறைவுரைகள் (Sermons)</h2>
            <p class="latin-quote">"Fides ex auditu, auditus autem per verbum Christi."</p>
            <p>ஆவிக்குரிய வாழ்க்கையை வலுப்படுத்தும் தூய பாரம்பரிய மறைவுரைகள், போதனைகள் மற்றும் ஆன்மீகக் கட்டுரைகள் இங்கே பகிர்ந்து கொள்ளப்படும்.</p>
        </section>

    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 Voice of Tradition - பாரம்பரியத்தின் குரல். All Rights Reserved.</p>
        <p style="font-size: 0.8rem; margin-top: 5px; color: #a0886b;">Ad Majorem Dei Gloriam (AMDG)</p>
    </footer>

</body>
</html>
