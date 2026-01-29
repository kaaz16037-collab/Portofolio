<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Maula Azka Yaseer - Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --ocean-blue: #0077BE;
            --deep-ocean: #004E7A;
            --light-ocean: #3A9BD4;
            --foam-white: #FFFFFF;
            --wave-gradient: linear-gradient(135deg, #0077BE 0%, #00A8E8 100%);
            --text-dark: #1a1a1a;
            --text-light: #666;
        }

        body {
            font-family: 'Outfit', sans-serif;
            background: var(--foam-white);
            color: var(--text-dark);
            overflow-x: hidden;
        }

        /* Animated Ocean Wave Background */
        .wave-background {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            overflow: hidden;
        }

        .wave {
            position: absolute;
            bottom: 0;
            left: 0;
            width: 200%;
            height: 300px;
            background: var(--wave-gradient);
            opacity: 0.05;
            animation: wave 15s cubic-bezier(0.36, 0.45, 0.63, 0.53) infinite;
        }

        .wave:nth-child(2) {
            opacity: 0.08;
            animation-delay: -5s;
            animation-duration: 20s;
        }

        .wave:nth-child(3) {
            opacity: 0.05;
            animation-delay: -10s;
            animation-duration: 25s;
        }

        @keyframes wave {
            0% {
                transform: translateX(0) translateY(0);
            }
            50% {
                transform: translateX(-25%) translateY(-20px);
            }
            100% {
                transform: translateX(-50%) translateY(0);
            }
        }

        /* Navigation */
        nav {
            position: fixed;
            top: 0;
            width: 100%;
            padding: 2rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            z-index: 1000;
            backdrop-filter: blur(10px);
            background: rgba(255, 255, 255, 0.9);
            border-bottom: 1px solid rgba(0, 119, 190, 0.1);
            animation: slideDown 0.8s ease-out;
        }

        @keyframes slideDown {
            from {
                transform: translateY(-100%);
                opacity: 0;
            }
            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            font-weight: 900;
            color: var(--ocean-blue);
            letter-spacing: -0.5px;
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-dark);
            font-weight: 500;
            position: relative;
            transition: color 0.3s ease;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--ocean-blue);
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--ocean-blue);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 0 5%;
            position: relative;
        }

        .hero-content {
            max-width: 1200px;
            text-align: center;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(40px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .hero-greeting {
            font-size: 1.2rem;
            color: var(--ocean-blue);
            font-weight: 500;
            margin-bottom: 1rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        .hero-name {
            font-family: 'Playfair Display', serif;
            font-size: 5rem;
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--deep-ocean) 0%, var(--ocean-blue) 50%, var(--light-ocean) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            animation: fadeInUp 1s ease-out 0.5s both;
        }

        .hero-tagline {
            font-size: 1.5rem;
            color: var(--text-light);
            margin-bottom: 1rem;
            font-weight: 300;
            animation: fadeInUp 1s ease-out 0.7s both;
        }

        .hero-birthdate {
            font-size: 1rem;
            color: var(--text-light);
            margin-bottom: 3rem;
            animation: fadeInUp 1s ease-out 0.9s both;
        }

        .cta-button {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            padding: 1.2rem 3rem;
            background: var(--wave-gradient);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.1rem;
            transition: all 0.4s ease;
            box-shadow: 0 10px 30px rgba(0, 119, 190, 0.2);
            position: relative;
            overflow: hidden;
            animation: fadeInUp 1s ease-out 1.1s both;
        }

        .cta-button::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.3), transparent);
            transition: left 0.6s ease;
        }

        .cta-button:hover::before {
            left: 100%;
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(0, 119, 190, 0.4);
        }

        /* About Section */
        .about-section {
            padding: 8rem 5%;
            background: linear-gradient(180deg, rgba(0, 119, 190, 0.02) 0%, rgba(255, 255, 255, 1) 100%);
        }

        .section-title {
            font-family: 'Playfair Display', serif;
            font-size: 3.5rem;
            font-weight: 900;
            text-align: center;
            margin-bottom: 4rem;
            color: var(--ocean-blue);
            position: relative;
            display: inline-block;
            left: 50%;
            transform: translateX(-50%);
        }

        .section-title::after {
            content: '';
            position: absolute;
            bottom: -15px;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--wave-gradient);
            border-radius: 2px;
        }

        .about-content {
            max-width: 900px;
            margin: 0 auto;
        }

        .info-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .info-card {
            background: white;
            padding: 2.5rem;
            border-radius: 20px;
            box-shadow: 0 10px 40px rgba(0, 119, 190, 0.08);
            transition: all 0.4s ease;
            border: 1px solid rgba(0, 119, 190, 0.1);
            position: relative;
            overflow: hidden;
        }

        .info-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--wave-gradient);
            transform: scaleX(0);
            transition: transform 0.4s ease;
        }

        .info-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 50px rgba(0, 119, 190, 0.15);
        }

        .info-card:hover::before {
            transform: scaleX(1);
        }

        .info-label {
            font-size: 0.9rem;
            color: var(--ocean-blue);
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin-bottom: 0.8rem;
        }

        .info-value {
            font-size: 1.3rem;
            color: var(--text-dark);
            font-weight: 500;
        }

        /* Contact Section */
        .contact-section {
            padding: 8rem 5%;
            background: white;
        }

        .contact-container {
            max-width: 600px;
            margin: 0 auto;
            text-align: center;
        }

        .contact-text {
            font-size: 1.2rem;
            color: var(--text-light);
            margin-bottom: 3rem;
            line-height: 1.8;
        }

        .whatsapp-button {
            display: inline-flex;
            align-items: center;
            gap: 15px;
            padding: 1.5rem 4rem;
            background: #25D366;
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 600;
            font-size: 1.2rem;
            transition: all 0.4s ease;
            box-shadow: 0 10px 30px rgba(37, 211, 102, 0.3);
        }

        .whatsapp-button:hover {
            transform: translateY(-5px) scale(1.05);
            box-shadow: 0 15px 40px rgba(37, 211, 102, 0.5);
        }

        .whatsapp-icon {
            width: 28px;
            height: 28px;
        }

        /* Footer */
        footer {
            padding: 3rem 5%;
            background: linear-gradient(135deg, var(--deep-ocean) 0%, var(--ocean-blue) 100%);
            color: white;
            text-align: center;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }

        .footer-text {
            font-size: 1rem;
            opacity: 0.9;
        }

        /* Decorative Elements */
        .ocean-circle {
            position: absolute;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(0, 119, 190, 0.1) 0%, transparent 70%);
            pointer-events: none;
        }

        .circle-1 {
            width: 500px;
            height: 500px;
            top: 10%;
            right: -10%;
            animation: float 20s ease-in-out infinite;
        }

        .circle-2 {
            width: 300px;
            height: 300px;
            bottom: 20%;
            left: -5%;
            animation: float 15s ease-in-out infinite reverse;
        }

        @keyframes float {
            0%, 100% {
                transform: translateY(0) rotate(0deg);
            }
            50% {
                transform: translateY(-30px) rotate(5deg);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero-name {
                font-size: 3rem;
            }

            .section-title {
                font-size: 2.5rem;
            }

            .nav-links {
                gap: 1.5rem;
            }

            .info-grid {
                grid-template-columns: 1fr;
            }
        }

        /* Smooth scroll */
        html {
            scroll-behavior: smooth;
        }
    </style>
</head>
<body>
    <!-- Wave Background -->
    <div class="wave-background">
        <div class="wave"></div>
        <div class="wave"></div>
        <div class="wave"></div>
    </div>

    <!-- Decorative Ocean Circles -->
    <div class="ocean-circle circle-1"></div>
    <div class="ocean-circle circle-2"></div>

    <!-- Navigation -->
    <nav>
        <div class="logo">MAY</div>
        <ul class="nav-links">
            <li><a href="#home">Beranda</a></li>
            <li><a href="#about">Tentang</a></li>
            <li><a href="#contact">Kontak</a></li>
        </ul>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="hero-content">
            <div class="hero-greeting">Halo, Saya</div>
            <h1 class="hero-name">Maula Azka Yaseer</h1>
            <p class="hero-tagline">Creative | Passionate | Innovative</p>
            <p class="hero-birthdate">📅 10 Maret 2008</p>
            <a href="#contact" class="cta-button">
                <span>Mari Terhubung</span>
                <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                    <path d="M5 12h14M12 5l7 7-7 7"/>
                </svg>
            </a>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="about-section">
        <h2 class="section-title">Tentang Saya</h2>
        <div class="about-content">
            <div class="info-grid">
                <div class="info-card">
                    <div class="info-label">Nama Lengkap</div>
                    <div class="info-value">Maula Azka Yaseer</div>
                </div>
                <div class="info-card">
                    <div class="info-label">Tanggal Lahir</div>
                    <div class="info-value">10 Maret 2008</div>
                </div>
                <div class="info-card">
                    <div class="info-label">Email</div>
                    <div class="info-value">kaaz16037@gmail.com</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact-section">
        <h2 class="section-title">Hubungi Saya</h2>
        <div class="contact-container">
            <p class="contact-text">
                Tertarik untuk berkolaborasi atau sekadar ingin berbicara? 
                Jangan ragu untuk menghubungi saya melalui WhatsApp!
            </p>
            <a href="https://wa.me/6285606178650" target="_blank" class="whatsapp-button">
                <svg class="whatsapp-icon" viewBox="0 0 24 24" fill="currentColor">
                    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/>
                </svg>
                Hubungi via WhatsApp
            </a>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <p class="footer-text">© 2026 Maula Azka Yaseer. Dibuat dengan passion.</p>
        </div>
    </footer>
</body>
</html>

